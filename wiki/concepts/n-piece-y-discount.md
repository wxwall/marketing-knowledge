---
title: N件Y折（满件折扣）
tags: [concept, marketing-tool, promotion, piece-discount]
created: 2026-06-18
updated: 2026-06-18
sources: [marketing-tool-activity, marketing-activity]
---

## 定义

**N件Y折** 是营销工具域中的一种促销工具类型，用户购买指定数量（N件）商品时享受特定折扣（Y折）。

## 数据结构

### 决策阶梯（discountItemList）

由 1~3 个阶梯组成，每个阶梯包含：

| 字段 | 含义 |
|------|------|
| `quantityLimit` | 满件数量（买 N 件触发该折扣） |
| `discount` | 折扣力度（10~99，表示1折~9.9折），值越小折扣越大 |

**规则**：阶梯按折扣力度递增排列，下一个阶梯的折扣必须大于上一个，购买数量也必须大于上一个。例如：
- 买2件打8折（quantityLimit=2, discount=80）
- 买3件打7折（quantityLimit=3, discount=70）

### 每单最高优惠（maxAmount）

每单最多可优惠的金额，单位元。填 0 表示不限制，系统默认为 10 万元。

### 用户优惠限购（userIssuedLimitAmount）

每个用户在**整个活动周期**内最多可享受该折扣的次数。存为 Rule2（用户维度指标），由 Redis 计数器跟踪（key: `TOOL_ACTIVITY_USER_STATS:{activityId}:{userId}`）。

- **值为 1** → 每个用户在整个活动期间只能享受 1 次该折扣
- **值为 0** → 不限次数

### 活动总参与次数（issueUserNumber）

所有用户可享受该折扣的总次数上限，默认 99999999（约 1 亿次）。

### 用户日/月限购

默认值为 1（即每日/每月限 1 次），但 N件Y折 主要受 `userIssuedLimitAmount`（总周期限购）控制。

## 技术实现

- **初始器**: `FullPieceDiscountInitializer` — 从请求参数构建工具活动
- **限购校验**: `UserStatsSupport.isOutOfLimit()` — 查 Redis 判断用户是否超出限制
- **TicketDomain 构建**: `PieceDiscountTicketDomainBuilder` — 校验阶梯合理性（折扣递增、数量递增、折扣范围 10~99）

## 源码位置

- `marketing-tool-activity/marketing-tool-activity-service-impl/src/main/java/com/frxs/marketing/tool/activity/service/handler/initializer/FullPieceDiscountInitializer.java`
- `marketing-tool-activity/marketing-tool-activity-sdk/src/main/java/com/frxs/marketing/tool/activity/sdk/stats/UserStatsSupport.java`
- `marketing-tool-activity/marketing-tool-activity-service-impl/src/main/java/com/frxs/marketing/tool/activity/service/handler/group/tool/rule/create/builder/PieceDiscountTicketDomainBuilder.java`
