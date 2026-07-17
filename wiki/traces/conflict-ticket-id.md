---
title: 购物车推荐接口 conflictTicketId 字段说明
tags: [购物车, 算价, 券冲突, trace]
created: 2026-06-03
updated: 2026-06-03
sources: []
---

## 字段定义

`conflictTicketId` 是购物车推荐接口（查券接口）返回的电子券信息中的一个字段，表示**当前券与另一张券存在商品维度的冲突**。

## 业务逻辑

同一个商品（SKU）可以被多张券适用，但用户只能选择其中一张使用。当系统推荐券时发现某 SKU 已被另一张券占用，则后续适用该 SKU 的券会被标记为"冲突"。

### 判断流程（以单品券为例，`ListSingleCouponSelector`）

1. 遍历未选中的券，检查每张券适用的 SKU
2. 如果该 SKU 在 `skuSnTicketMap` 中已关联了其他券 → 发生冲突
3. 如果当前券满足该商品的门槛 → 标记为冲突
4. 设置 `conflictTicketId` = 已占用该商品的那张券的 ID
5. 设置 `unAvailableCode` = `CONFLICT`

### `ConflictInfo` 结构

- `ticketId` — 冲突的那张券的 ID
- `skuSns` — 发生冲突的商品 SKU 列表
- `conflictPrice` — 冲突金额

### C 端表现

- 该券显示为**不可用**
- `unAvailableCode` 标识为冲突
- `conflictTicketId` 指向已被选用的那张券
- 前端可展示类似"该券与 XX 券冲突，已为您推荐更优的券"

## 涉及的关键代码

- `marketing-ticket-query-facade-api/.../result/recommend/ticket/TicketVo.java:81` — 返回值 DTO
- `marketing-ticket-query-algorithm-sdk/.../model/coupon/AbstractCouponTicket.java:64,112` — 领域模型，`putConflictTicket()` 设置冲突
- `marketing-ticket-query-algorithm-sdk/.../model/ConflictInfo.java` — 冲突信息对象
- `marketing-ticket-query-algorithm-sdk/.../selector/single/ListSingleCouponSelector.java:73-80` — 单品券冲突判断
- `marketing-ticket-query-algorithm-sdk/.../selector/multiple/ListMultipleItemSelector.java:158` — 多品券冲突判断
- 多品券 V2 版本：`V2ListMultipleItemSelector.java:115`
- 门店推荐引擎：`AbstractStoreRecommendEngine.java:94-98`
- 通用推荐引擎：`AbstractRecommendEngine.java:107-109`
