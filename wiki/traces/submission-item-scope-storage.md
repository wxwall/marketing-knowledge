---
title: 30C 提报活动提交时 itemScopeList 落库位置
tags: [trace, megrez, submission, item-scope, 30C]
created: 2026-10-22
updated: 2026-10-22
sources:
  - marketing-megrez/marketing-megrez-facade-api/src/main/java/com/frxs/marketing/megrez/api/request/submission/ActivityInfoRequest.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/support/SubmissionSupport.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/service/impl/SubmissionItemScopeServiceImpl.java
  - marketing-megrez/marketing-megrez-dal/src/main/java/com/frxs/marketing/megrez/entity/SubmissionActivityItemScope.java
---

## 问题

30C 提报活动提交（创建/编辑）时，请求里的 `itemScopeList` 字段存到哪张表？

## 结论

存到 megrez 库的 **`t_submission_activity_item_scope`**（提报活动橱窗表），写入的是**二级橱窗**（`scopeLevel` 固定为二级）。

## 保存链路

1. 提交入口请求 `ActivityInfoRequest` 携带 `itemScopeList`（`List<ActivityItemScopeRequest>`），字段定义在 ActivityInfoRequest.java:180（facade-api）
2. 创建活动 `SubmissionSupport.createActivity()`（SubmissionSupport.java:254）和编辑活动 `updateActivity()`（:287）都调用 `submissionItemScopeService.saveSecondItemScopeByAct()`
3. `SubmissionItemScopeServiceImpl.saveSecondItemScopeByAct()`（SubmissionItemScopeServiceImpl.java:126）为**全删全插**模式：
   - 单品类型活动（DAN_PQ 立减 / DAN_CX 限量促销 / DAN_SJYH）直接跳过，`itemScopeList` 不落库
   - 先做橱窗合法性校验（activityScopeCheck）
   - 按活动 ID 删除已有二级橱窗（delSecondScopeByActivityId）
   - 再逐条插入，每条绑定 `submissionActivityId`，`scopeLevel` 固定写二级（SCOPE_LEVEL_SECOND）
4. 落库实体 `SubmissionActivityItemScope`，`@TableName` 为 `t_submission_activity_item_scope`

## 表主要字段

| 字段 | 说明 |
|------|------|
| businessCode | 商品线橱窗业务 ID |
| submissionActivityId | 提报活动 ID |
| scopeName | 橱窗名称 |
| scopeLevel | 橱窗等级（一级/二级） |
| scopeType | 橱窗类型 |
| sortSeq | 排序号 |

## 补充

- **30C 走同一创建链路**：30C 拍档活动与普通提报共用 `createActivity()` 入口，仅在参数校验层有 30C 专属规则（如活动开始/结束时间不得晚于当日 22:59:59，AbstractActivitySaveParamCheckStrategy.java:110）
- **一级橱窗不来自该字段**：`batchCreateFirstItemScope()`（SubmissionItemScopeServiceImpl.java:149）在创建活动时为非单品、非聚合（JH）活动自动生成一级橱窗，橱窗名取活动名
- **详情查询读回同一张表**：SubmissionQueryServiceImpl.java:592 / :627 → queryItemScopeByActId
- **报名（bindItem）时传的是橱窗 ID（itemScopeId）**，不是 itemScopeList，注意区分

## 相关页面

- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/traces/submission-create-flow]] — 提报创建全流程（createActivity 同时写主体/扩展/橱窗）
- [[wiki/synthesis/multi-activity-bind-item]] — 30C 多活动批量报名（报名时按橱窗绑定商品）
