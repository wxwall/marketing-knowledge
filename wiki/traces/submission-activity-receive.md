---
title: 提报活动"接收"接口（doReceive）逻辑
tags: [trace, megrez, submission, receive]
created: 2026-10-20
updated: 2026-10-20
sources:
  - marketing-megrez/marketing-megrez-app/src/main/java/com/frxs/marketing/web/controller/submission/ActivityChangeController.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/service/impl/SubmissionServiceImpl.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/support/SubmissionSupport.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/support/check/SubmissionChecker.java
---

## 概述

`POST /megrez/activity/change/doReceive` 是提报系统（megrez）里提报活动的**"接收"操作**：把当前登录人记为活动的接收人，并在列表/导出里把"是否接收"由否变是。**它不改活动业务状态、不建券、不发 MQ**，是一条轻量的"认领"记录。

---

## 请求

- 路径：`/activity/change/doReceive`，同时映射 `/tjhl/activity/change/doReceive`（`ActivityChangeController.java:32`、`:185`）
- 入参只有 `activityIds`（数组，支持批量），见 `SubmissionAuditRequest`
- 操作人的 `userId` / `userName` **不从请求体传**，由控制器切面从 Kylin 登录态（TokenAnalysisContext）注入（`SubmissionHttpInvokeAspect.java:31-32`）。所以抓包只看到 `{"activityIds":[10630]}` 是正常的

## 处理步骤

1. **参数校验**（`SubmissionChecker.java:413`）
   - `activityIds` 不能为空
   - 批量查出活动，只要有一条是"失效"（`FAILURE`）就整体报错"当前活动已失效，无法进行此操作"（`SubmissionChecker.java:484`）
   - **没有角色校验、没有状态白名单、没有重复接收校验**
2. **事务内更新接收人**（`SubmissionServiceImpl.java:369` → `SubmissionSupport.java:587`）
   - 把 `receiveUserId` / `receiveUserName` 写入活动处理人表 `t_submission_activity_handler`（按 `submissionActivityId` 批量更新）
   - 更新影响行数必须等于去重后的活动数，否则报错"保存活动处理人信息异常"；有任何一个 ID 不存在都会整批回滚
3. **写操作记录**（`SubmissionSupport.java:1342`）
   - 操作场景 `RECEIVE_ACTIVITY`（"活动接收"，`OperateSceneStatusEnum.java:36`），状态前后都为空，记录操作人

## 业务上的影响

- **列表 / 导出可见**：提报活动列表返回的 `receiveStatus` 由 `receiveUserId != null` 推导为"是/否"（`SubmissionQueryServiceImpl.java:918`）；导出 Sheet1 / Sheet4 的"是否接收"列同源
- **接收人姓名只落库，页面列表不返回**：`receiveUserName` 目前没有在页面查询结果里暴露，只存在于处理人表和操作记录里
- **重复点击会覆盖**：再次接收不会拦截，直接把接收人改成当前操作人；虽然定义了"重复接收活动异常"错误码（`Errors.java:64`），但该路径并未使用
- **不触发下游**：流程状态、工具建券、招商商品、资金都没有变化

## 与 MQ 的"活动接收"不是同一条链路

同名的"接收"还有一个 MQ 版本：营销玩法域为单品提报活动创建工具成功后，发 `MARKETING_SUBMISSION_RECEIVE_ACTIVITY_TOPIC`（`SubmissionToolActivityServiceImpl.java:211-226`）。这条消息会让 megrez 写入接收人并绑定"商品-工具活动"关系（`ReceiveActivityListener`），招商侧再更新报名商品状态并触发投放同步（`SubmissionReceiveConsumer.java:87`）。这条链路由系统自动触发，和页面上的接收按钮互相独立。

## 相关页面

- [[wiki/traces/submission-create-flow]] — 提报系统创建活动全流程
- [[wiki/entities/marketing-megrez]] — 提报系统
- [[wiki/traces/submission-sync-to-activity]] — 提报复审同步到营销活动