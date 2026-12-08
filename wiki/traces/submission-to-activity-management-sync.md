---
title: 提报活动数据同步到活动管理中心（t_sync_activity_item_info）
tags: [trace, activity-management, megrez, mq-sync, table-source]
created: 2026-07-31
updated: 2026-07-31
sources:
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/listener/SubmissionDbSyncListener.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/manager/ActivityDataSyncManager.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/dto/OpsMsgDTO.java
---

## 问题

提报表（megrez 侧 t_submission_activity / t_submission_activity_item）的数据是怎么同步到活动管理中心（t_sync_activity_item_info）的？

## 结论

「数据库变更事件 + MQ 消费 + Dubbo 回查」模式：提报表变更触发事件消息（只带 activityId/itemId 两个 ID）→ 活动管理中心 MQ 监听 → 加锁 → 回查 megrez 接口拿全量数据 → upsert 到 t_sync_activity_item_info。

## 链路

```
提报表数据变更
  → MQ: MARKETING_SUBMISSION_DB_SYNC_TOPIC（消息体仅 activityId / itemId）
  → SubmissionDbSyncListener（group: MARKETING_SUBMISSION_DB_SYNC_ACT_MANAGE_GROUP，单线程）
  → ActivityDataSyncManager.syncSubmissionData() — Redis 锁（key 按 activityId）
      ├─ 活动级（无 itemId）: queryActivityInfoById() 回查 → updateSubmissionInfoByActivityId 更新公共字段
      └─ 商品级（有 itemId）: querySubmissionItemWideList() 回查 → upsert（queryByItemId 存在判断）
            回查不到 → deleteByItemId 删除
```

## 关键点

- **发送方不在营销代码仓库**：OpsMsgDTO 只出现在活动管理中心消费侧，megrez 无发送代码，属 binlog 订阅类基础设施事件（类 Canal 机制）
- **upsert 逻辑**（saveSyncItemInfo:228）：按 `itemId + activityChannel` 判断，无则 insert、有则 update
- **两级同步**：活动级只更新 t_sync_activity_item_info 该活动下记录的公共字段，不新增记录；商品级按条 upsert/删除
- **状态映射**（convertSubmissionStatus:320）：提报 businessStatus + secondCheckFlag → FAILURE / SECOND_AUDITED / CANCEL_SECOND_AUDIT / WAIT_SECOND_AUDIT；商品 tagSyncStatus=DELETE → FAILURE，否则 PASS
- **过滤**：Apollo `excludeActivityType` 配置的活动类型不同步（syncSubmissionItemData:221）
- **锁**：MKT_SUBMISSION_SYNC_LOCK_KEY + activityId，同活动串行
- 招商（BID_INVITE）和活动管理中心自身（ACTIVITY_MANAGE）走同 Manager 的另外两个方法（syncBidInviteData / syncActMngData），同样的 Ops 消息机制，topic 不同
- `t_sync_goods_info`（商品信息）是平行链路：GoodsDataSyncManager + GoodsDataInitListener / SupplyGoodsDataSyncListener / ItemPriceChangeListener

## 相关页面

- [[wiki/traces/activity-item-wide-page-query]] — queryActivityItemWidePage 就是读这张同步宽表（三渠道汇总）
- [[wiki/traces/submission-create-flow]] — 提报系统创建活动全流程（megrez 5 步）
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
