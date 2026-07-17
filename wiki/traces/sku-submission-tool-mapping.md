---
title: 按 SKU 查提报活动及对应营销工具 ID
tags: [trace, megrez, submission, tool, sku]
created: 2026-06-29
updated: 2026-06-29
sources: []
---

## 适用场景

已知商品 SKU 编码，想查它在某天报名了哪些提报活动、是谁报的名、以及对应的营销工具 ID（券 ID）。

## 全链路

```
SKU → 提报表(t_submission_activity_item) → 提报活动(t_submission_activity)
  → 营销工具ID：玩法系统(t_activity_submission_ext)
```

## 查询步骤

### 第 1 步：查报名记录

在 **polarDB(488) → frxs_marketing_megrez** 中查 `t_submission_activity_item`，找到 SKU 报名了哪些提报活动：

```sql
SELECT item.skuSn, item.submissionActivityId, item.operatorId, item.operatorName, item.tmCreate,
       act.activityCode, act.activityName, act.activityType, act.activityDate, act.businessStatus
FROM t_submission_activity_item item
JOIN t_submission_activity act ON item.submissionActivityId = act.id
WHERE item.skuSn = '{SKU}'
ORDER BY act.activityDate DESC;
```

关键字段：
- `operatorName` / `operatorId` — 报名人（谁把这个 SKU 报进活动的）
- `activityCode` — 提报活动编码
- `activityDate` — 活动日期
- `activityType` — 活动类型（DAN_CX=单次促销, CG=常规活动, DUO_PQ=多品促销等）
- `businessStatus` — `WAIT_SUBMIT_RD`=待研发同步

### 第 2 步：查对应营销工具 ID

提报活动编码 → 营销工具 ID 的映射存在 **营销基础领域(150) → frxs_marketing_node** 的玩法系统表中。

先在 `t_activity_submission` 找到提报活动记录：

```sql
SELECT id, submissionActivityCode, businessStatus
FROM t_activity_submission
WHERE submissionActivityCode = '{提报活动编码}';
```

`businessStatus` 含义：
- `ACTIVATED` — 已激活，工具已创建
- `WAIT_CREATE` — 待创建（CG 常规活动需搜推词触发）
- `FREEZE` — 冻结

再通过 `id`（即 `activitySubmissionId`）查扩展表拿到工具 ID：

```sql
SELECT activityExt
FROM t_activity_submission_ext
WHERE activitySubmissionId = {上一步的id};
```

`activityExt` 的 JSON 格式：`{"toolActivityId":["2026062500144350799"]}`

每个商品 SKU 对应的提报可能会产生 2 条记录（1 条 ACTIVATED + 1 条 FREEZE），都有各自的 toolActivityId。

### 第 3 步：在工具表验证（可选）

```sql
-- 营销券领域(162) → frxs_marketing_tool
SELECT activityId, activityName, toolType, toolName, activityStatus, businessStatus
FROM t_marketing_tool_activity
WHERE activityId = '{toolActivityId}';
```

## 注意事项

- 只有 `ACTIVATED` 状态的记录对应的工具 ID 是真正生效的，`FREEZE` 的是冻结/作废版本
- `WAIT_CREATE` 表示工具尚未创建，CG 类型活动需要搜推词触发，不会自动建券
- 查之前先看 wiki 中有没有现成的流程记录，避免重复摸索
