---
title: queryPassedItemPage 返回的 scheduleStartDate 字段来源
tags: [trace, marketing-bidding, BidInviteFacade, schedule]
created: 2026-07-02
updated: 2026-07-02
sources: [marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/service/impl/BidInviteServiceImpl.java, marketing-bidding/marketing-bidding-dal/src/main/resources/mapper/BidInviteMapper.xml]
---

## 背景

`BidInviteFacade.queryPassedItemPage` 接口返回的 `goodsInstances` 中包含 `scheduleStartDate` / `scheduleEndDate` 字段。日志中 `scheduleStartDate: "2026-07-03"` 的来源追踪。

## 数据流向

### 1. 数据库原始字段

`t_activity_bid_invite_activity_information` 表（招商活动信息表）的 4 个字段：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| `scheduleStartTime` | datetime | 活动档期开始时间 |
| `scheduleStartType` | varchar(32) | NORMAL（自然日）/ DYNAMIC（动态日） |
| `scheduleEndTime` | datetime | 活动档期结束时间 |
| `scheduleEndType` | varchar(32) | NORMAL（自然日）/ DYNAMIC（动态日） |

### 2. SQL 查询

`BidInviteMapper.xml` 中 `selectPassedGoodsPageList`（第 357 行）：

```sql
select
  t3.scheduleStartTime, t3.scheduleStartType,
  t3.scheduleEndTime, t3.scheduleEndType
from t_activity_bid_invite t1
left join t_activity_bid_invite_item t2 on t1.id = t2.bidInviteId
left join t_activity_bid_invite_activity_information t3 on t2.actInfoId = t3.id
```

### 3. Java 计算逻辑

`BidInviteServiceImpl.handleOneAndSetScheduleDate()`（第 1881 行）：

**非 OTHER 业务主类型**（如 MARKETING_CHANNEL、MARKETING_ACTIVITY 等）：
- `scheduleStartDate` = `scheduleEndDate` = `scheduleEndTime` 的日期（同一天）
- 代码逻辑：档期没有真正意义上的跨天，开始和结束日期都取结束时间的日期

**OTHER 业务主类型**（走 `handleSpanDaySchedule`）：
- `scheduleStartType` = DYNAMIC（动态截单）：`scheduleStartDate` = `scheduleStartTime` 次日的日期
- `scheduleStartType` = NORMAL（自然日）：`scheduleStartDate` = `scheduleStartTime` 当天的日期
- `scheduleEndDate` = `scheduleEndTime` 当天的日期（无论何种类型）

### 4. 返回对象

`GoodsInstanceQueryResult` 中
- `scheduleStartDate` (LocalDate) — 由 Java 计算得出
- `scheduleEndDate` (LocalDate) — 由 Java 计算得出
- `scheduleStartTime` (Date) — 数据库原始值
- `scheduleEndTime` (Date) — 数据库原始值

## 日志示例验证

日志中的招商 `202412310887` 的 `businessMainType` = `MARKETING_CHANNEL`（非 OTHER），所以走非 OTHER 逻辑：
- `scheduleStartDate` = `scheduleEndDate` = `scheduleEndTime` 的日期 → `2026-07-03`
- 与日志输出一致：`"scheduleStartDate":"2026-07-03"`, `"scheduleEndDate":"2026-07-03"`