---
title: CG 常规活动 WAIT_CREATE 状态分析
tags: [trace, megrez, activity, cg, hot_world, search_terms]
created: 2026-06-06
updated: 2026-06-06
sources: [C:\Users\pc\IdeaProjects\demo\marketing-megrez, C:\Users\pc\IdeaProjects\demo\marketing-activity]
---

## 问题

CG（常规活动不含券）类型提报活动，复审通过后（`secondCheckFlag=1`），在 marketing-activity 侧状态为 `WAIT_CREATE`，未自动创建并激活 Instance。

## 根因

CG 类型在 marketing-activity 侧走的是 `CgImpl` 策略，复审通过后的 `processSecondAudit()` 方法会判断活动是否有搜索热词（搜推词）：

```java
if (CollectionUtils.isNotEmpty(singleReq.getSerachTermsList())) {
    // 有搜推词 → 创建并激活 HOT_WORLD 类型的 Instance
    createInstance(...);
    activeInstance(...);
    businessStatus = ACTIVATED;
} else {
    // 无搜推词 → 设为 WAIT_CREATE，卡住不动
    businessStatus = WAIT_CREATE;
}
```

活动无搜推词（`hasSearchTerms=0`）时，不会走创建分支，直接卡在 `WAIT_CREATE`。

## 影响

- 活动在 marketing-activity 侧有记录（`activity_submission`），但 HOT_WORLD 类型的编排实例未被创建
- 活动不会真正上线，无 C 端影响
- 后续通过搜推词变更 MQ（`SEARCH_TERMS_CHANGE`）可触发 `CgImpl.hotWorldChangeSync()` 重新进入 `processSecondAudit()`，带搜推词即可完成创建和激活

## 涉及代码

### megrez — 搜推词变更入口

- `SubmissionSearchTermsController.java` — `POST /submission/searchTerms/add`
- `SubmissionSearchTermsServiceImpl.addSearchTerms()` — 添加搜推词，发送 `SEARCH_TERMS_CHANGE` MQ
- `SubmissionSearchTermsServiceImpl.delSearchTerms()` — 删除搜推词，发送 `SEARCH_TERMS_CHANGE` MQ

### marketing-activity — 消费端

- `SubmissionActivityChangeListener.java` — MQ 消费，按 `changeType` 分发
- `CgImpl.processSecondAudit()` — 根据是否有搜推词决定创建 Instance 还是设 `WAIT_CREATE`
- `CgImpl.hotWorldChangeSync()` — 搜推词变更处理，可二次进入创建逻辑
- `CgImpl.firstAuditChangSync()` — 初审通过时创建 `ActivitySubmission` 记录，activityType = `HOT_WORLD`

## 排查方法

```sql
-- marketing-activity 库
select * from activity_submission where submission_id = {megrez_submission_id};
-- 看 business_status 是否为 WAIT_CREATE，activity_type 是否为 HOT_WORLD

-- megrez 库
select hasSearchTerms from t_submission_activity where id = {megrez_submission_id};
-- 看是否为 0
```

## 解决路径

1. **推荐**：在 megrez 运营后台给活动添加搜推词 → 触发 `SEARCH_TERMS_CHANGE` MQ → marketing-activity 自动创建并激活 Instance
2. **不推荐**：直接调 Dubbo 接口模拟 `SEARCH_TERMS_CHANGE` 消息
3. **不推荐**：直接改 DB（状态不一致，Instance 未真正创建）

## 相关

- [[wiki/traces/submission-sync-to-activity]] — 提报复审同步到营销活动通用流程
- [[wiki/entities/marketing-megrez]] — 提报系统
- [[wiki/entities/marketing-activity]] — 营销玩法系统
