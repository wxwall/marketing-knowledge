---
title: SKU 在价格服务中的优惠/券使用查询
tags: [trace, marketing-price, sku, coupon, share]
created: 2026-11-05
updated: 2026-11-05
sources: []
---

## 适用场景

已知 SKU 编码，想查它在价格服务（marketing-price）中使用了哪些优惠券/促销、券后价是多少、分享场景下为什么某张券没返回。

## 数据源

| # | 数据源 | 内容 |
|---|--------|------|
| 1 | `marketing_price`(polarDB 488) → `t_sku_lowest_price_daily` | 商品每天最低价汇总（最低售价、最低券后价、可用券 JSON） |
| 2 | `marketing_price`(polarDB 488) → `t_sku_lowest_price_journal` | 商品最低价流水（每条记录是一次计算的快照，含可用券 JSON） |
| 3 | `frxs_marketing_tool`(162) → `t_marketing_tool_activity` | 工具活动主表（rightsType、toolType、activityStatus 等） |
| 4 | `frxs_marketing_tool`(162) → `t_marketing_tool_custom_rule` | 工具个性化规则（ruleCode 1=折扣金额, 12=使用范围, 16=券域配置） |

## 查询步骤

### 第 1 步：查 SKU 的券后价和可用券

```sql
-- 日汇总表
SELECT dt, skuSn, saleAreaId, lowestSalePrice, lastSalePrice,
       lowestDiscountsPrice, lastDiscountsPrice, availableTicket
FROM t_sku_lowest_price_daily
WHERE skuSn = '{SKU}'
ORDER BY dt DESC;

-- 流水表（更详细，每条记录是一次计算快照）
SELECT dt, skuSn, salePrice, discountsPrice, availableTicket, tmCreate
FROM t_sku_lowest_price_journal
WHERE skuSn = '{SKU}'
ORDER BY dt DESC;
```

`availableTicket` 是 JSON 数组，格式：
```json
[{"ticketId":"2026110400158029032","usedAmt":200,"toolType":"PRICE","ticketType":9}]
```

字段含义：
- `ticketId` — 券/活动 ID（对单品促销，ticketId == activityId）
- `usedAmt` — 使用金额（单位：分）
- `toolType` — 工具类型
- `ticketType` — 券类型编号（9=PROMOTION_SINGLE 单品促销，15=FULL_REDUCTION_PRTN 满减促销等，见 [[wiki/concepts/电子券类型体系|电子券类型体系]]）

### 第 2 步：查工具活动详情

```sql
SELECT activityId, activityName, toolType, rightsType, activityStatus
FROM t_marketing_tool_activity
WHERE activityId = '{ticketId}';
```

关键字段：
- `rightsType` — `PROMOTION`=促销, `COUPON`=优惠券
- `toolType` — `PRICE`=定价, `COUPON`=优惠券等
- `activityStatus` — `ACTIVE`=激活中

### 第 3 步：查规则详情

```sql
SELECT ruleCode, ruleValue FROM t_marketing_tool_custom_rule
WHERE activityId = '{ticketId}';
```

关键规则编码：
- `ruleCode=1` — 折扣金额（`singleToolAmount`面额, `maxAmount`最大优惠, `useOrderAmountLimit`门槛）
- `ruleCode=12` — 使用范围（`saleRegionCode`销售区域, `metadata.operatingAreas`运营区域, `scope`范围类型, `skusComputingData`关联SKU, `metadata.crowdRule`人群规则）
- `ruleCode=16` — 券域配置（`ticketDomain.promotionSingle`单品促销参数: `stockLimit`库存, `endLimit`用户限购, `startLimit`起购数量）
- `ruleCode=14` — 动态时间（`dynamicTime`）
- `ruleCode=7` — 使用渠道（`usedChannel`）

## 分享场景（PRODUCT_PAGE_SHARE）券过滤逻辑

### 调用链路

```
queryProductPriceWithShare
  → request.setScene(PRODUCT_PAGE_SHARE), request.setUserId("-1")
  → getVirtualTicket（查工具活动）
  → toolActivityFilter（工具活动过滤，三层过滤链）
  → recommendService.recommendTicket（调用 RecommendEngine 推荐计算）
  → afterHandle（可用券过滤 → 券后价计算 → 展示券过滤 → 排序）
```

### 关键过滤代码

`ProductItemShareFilter.java` — 分享场景独有过滤器（文件路径 `marketing-price-service-impl/.../filter/ProductItemShareFilter.java`）

规则：如果活动的 `rightsType == PROMOTION` **且**配置了人群规则（`useScopeMetadata.crowdRule.ruleCode` 不为空），则该活动的所有券在分享场景下被移除。

### 各场景过滤链差异

| 场景 | availableTicketFilter 额外项 | showTicketFilter |
|------|---------------------------|-----------------|
| PRODUCT_ITEM（商卡） | 标准4项 | NEW_USER + CHOOSE_ONE + SHOW_TICKET + TAG |
| PRODUCT_PAGE（商详） | 标准4项 + COUPON_POP | NEW_USER + CHOOSE_ONE + TAG |
| **PRODUCT_PAGE_SHARE（分享）** | **标准4项 + PRODUCT_PAGE_SHARE** | **空（无展示过滤）** |

标准4项 = SINGLE_PROMOTION_TICKET + SHIELD_PLAN + AUTOMATIC_RECEIVE_TICKET_STATS + FULL_PIECE_DISCOUNT_TICKET

### 排查思路

如果分享场景没有返回预期中的券，按以下顺序排查：

1. **查 DB 确认券存在** — 用第1步查 `t_sku_lowest_price_journal` 是否包含该 ticketId
2. **确认活动没有人群规则** — 查 `t_marketing_tool_custom_rule` ruleCode=12 的 `metadata` 中是否有 `crowdRule` 字段
3. **确认库存充足** — 查 ruleCode=16 的 `ticketDomain.promotionSingle.stockLimit`
4. **确认屏蔽计划** — ShieldPlanTicketFilter 调用了工具活动的屏蔽计划服务，看 SKU 是否在屏蔽名单中

## 注意事项

- 对单品促销（ticketType=9），ticketId == activityId，两者是同一个 ID
- `t_sku_lowest_price_journal` 是日流水，每天凌晨计算前一天的快照。当天的数据来自前一天夜间的计算
- `availableTicket` 中的 `usedAmt` 是推荐计算出来的使用金额，不是券面额。券面额在 `t_marketing_tool_custom_rule` ruleCode=1 的 `singleToolAmount` 字段
