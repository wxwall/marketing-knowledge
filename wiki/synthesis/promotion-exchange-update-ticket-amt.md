---
title: 超值换购活动未开始时修改优惠金额接口方案
tags: [超值换购, promotion-exchange, ticketAmt, 优惠金额, 技术方案]
created: 2026-11-17
updated: 2026-11-17
sources: []
---

# 超值换购 — 活动未开始时修改优惠金额接口方案

## 背景

运营需要在超值换购活动**未开始之前**，修改换购品的优惠金额（`ticketAmt`）。当前服务层无改金额接口，改库存/改排序只做补丁式缓存更新，而 `ticketAmt` 无现成刷新路径。借用已有的**冻结→解冻**机制保证缓存一致性。

## 约束

- 仅支持**单个商品**修改（JSON body），不提供批量 Excel 导入
- 仅允许**活动未开始时**修改，已开始则报错
- **接口金额单位为元**（`BigDecimal`），内部转换成分落库
- 优惠金额必须 **≥ 0.01 元**（即 > 0 分），不允许为 0 或负数，最多两位小数
- 冻结→改金额→解冻期间，该商品在 C 端不可见（缓存被删除）

## 接口设计

```
POST /marketing/toolActivity/promotionExchange/exchangeGoods/updateTicketAmt
```

### 请求参数

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityId | String | 是 | 活动ID |
| skuSn | String | 是 | 商品SKU |
| ticketAmt | BigDecimal | 是 | 新优惠金额（**元**，≥ 0.01，最多两位小数） |

> 单位说明：接口入参为**元**，内部经 `MoneyUtil.convertFromYuan()` 转成分落库。`longValueExact()` 在超过两位小数时抛异常，天然拦截非法精度。

### 响应

`BossResult<Void>` — 成功或错误信息。

## 处理流程（1步原子操作）

```
┌────────────────────────────────────────────────────┐
│                 updateTicketAmt                     │
│                                                     │
│  1. 校验 ticketAmt ≥ 0.01 元，转成分（MoneyUtil）    │
│  2. 查活动实例，校验活动尚未开始                     │
│  3. 查商品是否存在（queryByActivityIdAndSkuSn）      │
│  4. 调用 updateStatus(FROZEN) → 删缓存 + 发 DELETE  │
│  5. 更新 DB 中 ticketAmt 字段                       │
│  6. 调用 updateStatus(UNFROZEN) → 重建缓存 + 发 ADD │
└────────────────────────────────────────────────────┘
```

关键点：
- **不新增缓存刷新方法**：复用已有的 `updateStatus` 的冻结/解冻逻辑。冻结时删除 Redis 缓存（`removeMarketingGoods`），解冻时从 DB 全量重载到 Redis（`cacheMarketingGoods`），改过的 ticketAmt 自然生效
- **原子性**：整个流程在 `@Transactional` 内，异常时事务回滚，不会出现"冻结了没解冻"的中间态
- **仅生效中商品可改**：仅 `ACTIVE` 状态允许改金额（内部冻结→改→解冻）；`FROZEN` 报错"请先解冻商品后再修改优惠金额"；`ANOMALOUS`/状态异常报错
- **金额上限**：与导入一致，优惠金额不得大于 `商品售价(分) - 1`，复用 `ProductQueryService.getProductsBySkuSns` 查售价
- **分布式锁**：与 `updateStatus` 使用同一把锁 key（`PROMOTION_EXCHANGE_GOODS_LOCK:{activityId}:{skuSn}`），避免与冻结操作并发冲突

## 活动时间校验

查 `ToolActivityDTO`（营销工具活动表 `t_marketing_tool_activity`）的 `tmStart` 字段：

```
活动开始时间 > 当前时间 → 允许修改
活动开始时间 ≤ 当前时间 → 报错"活动已开始，不允许修改优惠金额"
```

## 改动清单

| 层 | 模块 | 改动 | 文件 |
|----|------|------|------|
| **Boss Controller** | web-marketing-boss | 新增 `updateTicketAmt()` 接口 | `PromotionExchangeController.java` |
| **Integration Client** | web-marketing-boss | 新增 `updateTicketAmt()` 封装 | `ToolActivityMarketingGoodsClient.java` |
| **Facade API** | marketing-tool-activity | 新增 `MarketingGoodsUpdateTicketAmtRequest` DTO | 新文件 |
| **Facade API** | marketing-tool-activity | 新增 `updateTicketAmt()` 接口方法 | `MarketingGoodsFacade.java` |
| **Facade Impl** | marketing-tool-activity | 实现代理方法 | `MarketingGoodsFacadeImpl.java` |
| **Service** | marketing-tool-activity | 新增 `updateTicketAmt()` 接口 | `MarketingGoodsService.java` |
| **Service Impl** | marketing-tool-activity | 核心逻辑（校验+冻结+更新+解冻） | `MarketingGoodsServiceImpl.java` |
| **Mapper** | marketing-tool-activity | 新增 `updateTicketAmt()` SQL | `ToolActivitySkuSnRelMapper.java/.xml` |

### Request DTO 定义

```java
@Data
public class MarketingGoodsUpdateTicketAmtRequest implements Serializable {
    private static final long serialVersionUID = 1L;

    @NotNull @NotBlank
    private String activityId;

    @NotNull @NotBlank
    private String skuSn;

    @NotNull
    @DecimalMin(value = "0.01", message = "优惠金额不能小于0.01元")
    @Digits(integer = 10, fraction = 2, message = "优惠金额最多两位小数")
    private BigDecimal ticketAmt;  // 单位：元
}
```

### Mapper SQL

> `#{ticketAmt}` 为 Service 层 `MoneyUtil.convertFromYuan()` 转换后的**分**值，DB 列 `ticketAmt` 始终以分存储。该表列名为驼峰命名（非下划线）。

```xml
<update id="updateTicketAmt">
    update
        t_marketing_tool_activity_skusn_rel
    set
        ticketAmt = #{ticketAmt}
    where
          toolActivityId = #{toolActivityId}
    and
        skuSn = #{skuSn}
</update>
```

## 缓存一致性说明

| 步骤 | 操作 | 缓存状态 |
|------|------|---------|
| 冻结 | `updateStatusFrozen` → `removeMarketingGoods` | 删除 Redis key |
| 改金额 | DB UPDATE `ticket_amt` | （无缓存） |
| 解冻 | `updateStatusUnfrozen` → `cacheMarketingGoods` | 从 DB 全量重建 |

解冻时 `cacheMarketingGoods(toolActivitySkuSnRel)` 会从 DB 读取单条商品的全部字段（含更新后的 ticketAmt），写入 Redis key `MARKETING:GOODS:DETAIL:TOOL:{activityId}:{skuSn}`，并发送 MQ `ADD` 事件。

## 影响评估

| 维度 | 评估 |
|------|------|
| **C 端可见性** | 冻结→解冻期间（<1s），该商品不可见。用户已确认可接受 |
| **数据一致性** | 事务保障：冻结/改金额/解冻在同一事务内，任一失败回滚 |
| **MQ 事件** | 复用冻结/解冻自带的 DELETE/ADD 事件，无需额外 MQ |
| **并发** | `updateStatus` 内部已有 Redis 分布式锁（key 粒度 skuSn），防重入 |
| **活动已开始** | 由 `tmStart` 前置校验兜底，代码层面拦截 |
| **跨仓库发版** | `web-marketing-boss` 依赖 `marketing-tool-activity.api.version`（当前 2.40.2-SNAPSHOT），需发布并在 boss 升级到含 `updateTicketAmt` 的 facade-api 版本 |
