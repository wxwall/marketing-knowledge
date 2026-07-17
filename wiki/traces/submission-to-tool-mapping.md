---
title: 提报活动 → 营销工具 ID 映射查询
tags: [trace, megrez, marketing-activity, tool, submission, log-query]
created: 2026-06-06
updated: 2026-06-06
---

## 问题

已知提报活动编码（如 `260607155716`），如何找到它创建的营销工具 ID？

## 结论

在 **marketing-activity**（玩法系统）或 **marketing-megrez**（提报系统）的日志中，以提报活动编码搜索，都可以找到营销工具 ID 的映射记录。

- **marketing-activity**: `submissionAutoCreateToolJob` 建券后发送回执 MQ 前输出的日志
- **marketing-megrez**: `ReceiveActivityListener` 收到回执 MQ 时输出的日志

不建议在 marketing-tool-activity 中搜索。

## 全链路

```
提报活动（marketing-megrez）
  → SECOND_CHECK（二审通过）
    → MQ: MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC
      → marketing-activity: SubmissionActivityChangeListener
        → submissionAutoCreateToolJob（约 3 分钟延迟）
          → 创建工具活动 → 得到 toolActivityId
            → MarketingSubmissionReceiveActProducer.sendReceiveActivityMsg()
              → 日志: SubmissionReceiveDto(toolActivityId=xxx)  ← **marketing-activity**
        ↓ 回执 MQ
    → marketing-megrez: ReceiveActivityListener.onMessage()
      → 日志: 活动运营平台接收活动操作MQ收到消息(toolActivityId=xxx)  ← **marketing-megrez**
```

## 日志查询方式

### marketing-activity（玩法系统）

**应用**: `marketing-activity`
**搜索**: `queryStr = {提报活动编码}`
**时间窗口**: 从二审通过时间往后推 3~5 分钟

日志样本：
```
MarketingSubmissionReceiveActProducer.sendReceiveActivityMsg
开始发送活动接收的MQ: message:
SubmissionReceiveDto(
  activityIds=[1382955],
  submissionId=1382955,
  submissionCode=260607155716,
  toolActivityId=2026060600143787863,
  userId=-1,
  userName=提报自动化
)
```

### marketing-megrez（提报系统）

同样可以用活动编码搜索，`ReceiveActivityListener` 会收到回执 MQ：

**应用**: `marketing-megrez`
**搜索**: `queryStr = {提报活动编码}`
**时间窗口**: 同 marketing-activity，建券后立即回执

日志样本：
```
ReceiveActivityListener.onMessage
活动运营平台接收活动操作MQ收到消息：
{"activityIds":[1382955],"submissionId":1382955,
 "submissionCode":"260607155716","toolActivityId":"2026060600143787863"}
```

`userName=提报自动化` 说明是自动创建的，一个提报活动可能对应多个工具（按商品维度）。

## 数据库查询方式

也可以通过数据库查询提报活动 → 工具 ID 映射，无需查日志。

### 数据库映射

| 系统 | 数据库 | 分组 | 实例 ID |
|------|--------|------|---------|
| [[marketing-megrez]] | `frxs_marketing_megrez` | polardb | 488 |
| [[marketing-activity]] | `frxs_marketing_node` | 营销基础领域 | 150 |
| 营销工具 | `frxs_marketing_tool` | 营销券领域 | 162 |

### 查询步骤

**第 1 步：在 marketing-activity 库查提报记录**

```sql
-- frxs_marketing_node.t_activity_submission
SELECT id, submissionActivityCode, submissionBusinessStatus, 
       activityCode, businessStatus
FROM t_activity_submission
WHERE submissionActivityCode = '{提报活动编码}';
```

返回多条记录（重试/状态变更），关注 `businessStatus=ACTIVATED` 那条。

**第 2 步：在扩展表中取 toolActivityId**

在第 1 步找到的 `id` 对应 `activitySubmissionId`，查扩展表：

```sql
-- frxs_marketing_node.t_activity_submission_ext
SELECT activityExt 
FROM t_activity_submission_ext 
WHERE activitySubmissionId = {第1步的id};
```

`activityExt` 为 JSON 格式，包含 `toolActivityId` 数组：

```json
{"toolActivityId":["2026060600143792920"]}
```

**第 3 步：在工具表验证**

```sql
-- frxs_marketing_tool.t_marketing_tool_activity
SELECT activityId, activityName, toolType, activityStatus, 
       businessStatus, creatorUserName
FROM t_marketing_tool_activity 
WHERE activityId = '{toolActivityId}';
```

### 状态对应关系

| marketing-activity 侧状态 | 含义 |
|--------------------------|------|
| `FAILURE` | 创建玩法失败 |
| `WAIT_CREATE` | 玩法待创建（如 CG 活动需搜推词触发） |
| `ACTIVATED` | 玩法已激活，工具已创建 |

## 涉及系统

| 系统 | 角色 |
|------|------|
| [[marketing-megrez]] | 提报活动审批流，二审后发 MQ |
| [[marketing-activity]] | 消费 MQ，执行 `submissionAutoCreateToolJob` 创建工具，数据库 `frxs_marketing_node` |
| [[marketing-tool-activity]] | 工具活动生命周期管理（下游，日志不直接记录映射） |
