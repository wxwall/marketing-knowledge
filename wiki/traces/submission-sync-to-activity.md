---
title: 提报复审同步到营销活动
tags: [trace, sync, mq, megrez, activity, submission]
created: 2026-05-20
updated: 2026-05-20
sources: [C:\Users\pc\IdeaProjects\demo\marketing-megrez, C:\Users\pc\IdeaProjects\demo\marketing-activity-management]
---

## 问题

创建提报单品促销活动时，在哪个流程完成后才会同步到 `marketing-activity`？

## 结论

**复审通过（second audit）** 是触发同步的唯一节点。

## 排查路径

### 1. 提报活动创建入口 — SubmissionExternalServiceImpl

```java
create() → processCreateNew()
  → createActivity()
  → firstAudit()       // 初审
  → bindItem()         // 绑定商品
  → secondAudit()      // 复审 ← 触发同步
```

### 2. 复审更新表字段 — SubmissionSupport.haSecondCheckPass()

更新 `t_submission_activity` 表：

| 字段 | 设值 | 说明 |
|------|------|------|
| `secondCheckFlag` | `1`（PASS） | 复审确认状态 |
| `secondCheckUserId` | 复审人ID | 复审人 |
| `secondCheckUserName` | 复审人姓名 | 复审人 |

### 3. 同步路径分岔

复审完成后，两条路径：

**主流：MQ 异步（80% 场景）**

```
SubmissionServiceImpl.haSecondCheckPass()
  → SubmissionBroadcastMng.sendChangeMq()
  → MQ Topic: MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC
  → marketing-activity: SubmissionActivityChangeListener
    → SubmissionActivityServiceImpl.syncSubmissionChange()
      → changeType = SECOND_CHECK
      → 按活动类型分发（PROMOTION_SINGLE / DAN_PQ / DAN_CX / DAN_SJYH）
        → 1. saveActivity() → 创建玩法实例
        → 2. doCreateToolAndActivity() → 创建工具活动
        → 3. doActiveActivity() → 激活活动（触发资金冻结）
```

**旁路：兴站四要素（直接调用 activity-management）**

```
FourFactorSupport.batchCreateXzSingleActivity()
  → xzActivityClient.create()
  → marketing-activity-management: ActivityFacade.create()
    → 编排层统一处理
```

### 4. 未使用的 Direct RPC

`ActivityClient.syncSubmission()` 定义了 Dubbo 调用 `SubmissionActivityFacade.syncSubmission()`，但代码中没有任何调用方引用它。

## 涉及系统

| 系统 | 领域 | 角色 |
|------|------|------|
| marketing-megrez | [[wiki/concepts/招商提报域|招商提报域]] | 提报活动审批流 |
| marketing-activity | [[wiki/concepts/营销玩法域|营销玩法域]] | 玩法实例管理 |
| marketing-activity-management | [[wiki/concepts/招商提报域|招商提报域]] | 活动编排层（兴站旁路） |
| marketing-tool-activity | [[wiki/concepts/营销工具域|营销工具域]] | 工具活动创建 |
| marketing-funds | [[wiki/concepts/招商提报域|招商提报域]] | 资金预算冻结 |
