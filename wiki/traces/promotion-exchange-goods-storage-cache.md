---
title: 超值换购商品清单存储与缓存机制（skusn_rel + Redis 无 DB 兜底）
tags: [trace, tool-activity, promotion-exchange, cache, redis]
created: 2026-11-06
updated: 2026-11-06
sources: []
---

## 问题

1. 给定超值换购工具 ID，如何查它的商品清单、判断某 SKU 在不在里面？
2. 改某商品的换购金额（ticketAmt），直接提 SQL 工单会不会因缓存不一致出错？

## 结论一：商品清单的存储位置

超值换购（PROMOTION_EXCHANGE）工具的商品清单**不在工具规则表**（custom_rule 的 R12 范围规则只存区域 scope），而在专属表 `t_marketing_tool_activity_skusn_rel`（营销工具域，marketing-tool-activity 模块）：

| 字段 | 说明 |
|------|------|
| toolActivityId | 工具活动 ID |
| skuSn / spuSn / externalSkuSn | 商品标识 |
| ticketAmt | 换购优惠金额（**单位分**） |
| stockTotal | 活动库存 |
| bearerRate | 出资比例 |
| sort / tabName / tabSort | 排序与 Tab 分组 |
| status | **ACTIVE / FROZEN / ANOMALOUS** |
| crowdId / crowdName | 人群 |

库与实例：`frxs_marketing_tool`，按工具 ID 尾数分片（尾数 0-1 → DMS 实例 162，2-3 → 149，4-5 → 148，6-7 → 147）。判断"SKU 在不在活动里"必须同时看 **status**——FROZEN/ANOMALOUS 的商品在 C 端不生效。

工具本身在 `t_marketing_tool_activity`（toolType=PRICE、toolName=超值换购、R16 规则 ticketDomain.type=PROMOTION_EXCHANGE）。

## 结论二：缓存机制与改金额的安全路径

### 缓存结构（marketing-tool-activity）

- **Redis**：key 格式 `MARKETING:GOODS:DETAIL:TOOL:{toolActivityId}:{skuSn}`（`ToolInvertedIndexConstant.PROMOTION_EXCHANGE_GOODS`，facade-api 第 178 行），value 为商品缓存 DTO（含 ticketAmt/stock/sort/tab）。**写入无 TTL，不会自动过期**。
- **本地 Caffeine**：`MarketingGoodsCacheSupport.marketingGoodsLoadedCache`，10 秒过期，容量 1000。
- **读路径无 DB 兜底**：`getMarketingGoodsCacheMap` 依次查 Caffeine → Redis，两者都未命中只打日志（"Redis 无法查询到这些商品的缓存信息"），**不回源数据库**。即 Redis 缓存是运行时唯一数据源，缓存缺失 = 商品不生效。
- **读方**：marketing-ticket-query（购物车算价，algorithm-sdk 的 MarketingGoodsCache）、marketing-tool-ticket（锁券/虚拟换购券构建）。
- **MQ**：`MARKETING_TOOL_ACTIVITY_GOODS_EVENT_TOPIC`，事件类型 ADD/UPDATE/DELETE，消息只带 activityId+saleRegionCode+eventType（不带金额）；营销线仓库内无消费方，由外部索引系统消费。

### 写路径（MarketingGoodsServiceImpl）

| 操作 | DB | 缓存 | MQ |
|------|----|------|----|
| 加商品 insertBatch（append=true，工具 ACTIVE） | 插入 | Redis 覆盖写 | ADD |
| insertBatch（append=false 全量覆盖） | 全删全插 | **不刷缓存不发 MQ** | 无 |
| 冻结 updateStatus(FROZEN) | 改状态 | **删 Redis key** | DELETE |
| 解冻 updateStatus(UNFROZEN) | 改状态 | **从 DB 重读整行重建缓存** | ADD |
| 失效 updateStatus(ANOMALOUS) | 改状态 | 删 Redis key | DELETE |
| 改库存 updateStock / 改排序 updateSort(One) | 更新 | **在现有缓存对象上打补丁，不回源 DB 重读金额** | UPDATE |

**没有"改金额"接口**：服务层只有上述操作，mapper（ToolActivitySkuSnRelMapper.xml）没有任何更新 ticketAmt 的语句。后台（web-marketing-boss PromotionExchangeController，`/marketing/toolActivity/promotionExchange/exchangeGoods/*`）暴露 list/upload/remove/status/updateSort/updateStock，同样无改金额入口。

### 改金额安全路径

商品处于 **FROZEN** 时其 Redis key 已被删除（冻结动作删缓存），此时直接改 DB 金额不会产生任何缓存不一致：

1. 冻结态提 SQL 工单改 `ticketAmt`（UPDATE 带 `status='FROZEN'` 条件做守卫，防执行时已被解冻）
2. 后台对该 SKU 执行**解冻**（exchangeGoods/status，status=UNFROZEN）→ 系统从 DB 重读整行（含新金额）覆盖写 Redis，事务提交后发 ADD 事件
3. Caffeine 10 秒自动过期，算价/锁券链路读到新金额

### 禁止事项

- **禁止 ACTIVE 态直接 SQL 改金额**：Redis 无 TTL，旧金额被 C 端一直使用；且改库存/改排序只补丁缓存、无任何后台操作会回源重读金额——缓存旧值无自愈手段，只能靠 冻结→解冻 / 删除→重加 / 工具级重新激活 重建。
- **禁止用 SQL 把 status 改成 ACTIVE（SQL 解冻）**：解冻动作负责重建缓存，SQL 解冻不会触发缓存重建，商品在 C 端直接"不存在"。
- 顺序必须是 **先 SQL 改金额 → 再后台解冻**；反过来会进入 ACTIVE 态改 DB 的坑。
- 金额单位是分（100 = 1 元），改错单位是高频事故。
- 活动进行中改金额有资损/客诉风险（已展示价格与已锁券金额不一致），应在活动开始前完成。

## 实例（2026-11-06 核查）

工具 `2026110600158540120`「湘中超值换购1111」（湘中运营区 101002，活动时间 2026-11-11 当天，MEMBER 渠道，每单换购限 30 件，用户限领 3 张）：

- 共 6 个商品、4 个 Tab（果蔬肉蛋/粮油佐餐/零食乳饮/日用家清），全部 ticketAmt=100（1 元）
- **SKU 038070589 在活动内**（id=132391，零食乳饮 Tab，sort=2，库存 1000），但 **status=FROZEN**：14:29:54 加入，14:49:21 被冻结；同 Tab 的 038263275（sort=1，库存 10000）于 14:48:59 刚加入——疑似运营换品，改金额前需与运营确认该 SKU 是否还用
- 工具无定时任务记录（t_marketing_tool_activity_timing_task 无该 activityId 行），FROZEN 状态稳定，不会自动解冻
- 该工具非提报活动创建（t_activity_submission_ext 无映射），为后台直建

## 关键文件

- `marketing-tool-activity-service-impl/.../support/persistent/MarketingGoodsCacheSupport.java` — 缓存读写/删除/补丁，Caffeine 定义
- `marketing-tool-activity-service-impl/.../service/impl/MarketingGoodsServiceImpl.java` — insertBatch/updateStatus/updateStock/updateSort 全部写路径
- `marketing-tool-activity-dal/.../mapper/ToolActivitySkuSnRelMapper.xml` — 仅 updateStatus/updateSortBatch/updateSortOne/updateStockBatch 四个 update
- `marketing-tool-activity-facade-api/.../constant/ToolInvertedIndexConstant.java:178` — Redis key 常量
- `marketing-tool-activity-service-impl/.../handler/create/PromotionExchangeActiveHandler.java` — 工具激活时全量重建商品缓存
- `web-marketing-boss/.../controller/marketing/PromotionExchangeController.java` — 后台商品操作入口

## 相关页面

- [[wiki/entities/marketing-tool-activity|marketing-tool-activity]] — 工具生命周期、KV 存储模式
- [[wiki/entities/marketing-ticket-query|marketing-ticket-query]] — 算价读缓存
- [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] — 锁券读缓存
- [[wiki/concepts/电子券类型体系|电子券类型体系]] — 超值换购 typeNo 13
- [[wiki/traces/sku-submission-tool-mapping|sku-submission-tool-mapping]] — 提报活动与工具 ID 映射（本工具不适用，后台直建）
