---
title: 提报系统"修改通知人"接口入参分析
tags: [trace, megrez, submission, notifier, 30C]
created: 2026-11-25
updated: 2026-11-25
sources:
  - marketing-megrez/marketing-megrez-facade-api/src/main/java/com/frxs/marketing/megrez/api/dto/NotifierInfo.java
  - marketing-megrez/marketing-megrez-facade-api/src/main/java/com/frxs/marketing/megrez/api/dto/ActivityExt.java
  - marketing-megrez/marketing-megrez-facade-api/src/main/java/com/frxs/marketing/megrez/api/request/submission/ActivityInfoRequest.java
  - marketing-megrez/marketing-megrez-facade-api/src/main/java/com/frxs/marketing/megrez/api/request/KylinBaseRequest.java
  - marketing-megrez/marketing-megrez-app/src/main/java/com/frxs/marketing/web/controller/submission/ActivityChangeController.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/support/SubmissionSupport.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/mapstruct/SubmissionMapStruct.java
  - marketing-megrez/marketing-megrez-dal/src/main/java/com/frxs/marketing/megrez/mapper/SubmissionActivityExtMapper.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/elasticjob/SubmissionNotifierJob.java
---

## 背景

30C 需求：在提报系统（marketing-megrez）新增一个**"修改通知人"接口**。提出方设想入参为「对应活动 + 人名 + userId」，需确认是否还有其他参数。结论：**入参实质就是「活动标识 + 通知人列表」，无需额外业务字段；但通知人应是列表、活动标识需在 id 与 activityCode 间选定，另有两处实现/校验注意点。**

## 通知人的数据结构（决定入参）

- 通知人存在扩展表 `t_submission_activity_ext` 的 `activityExt`（JSON 大字段）里，字段名 `notifierList`（`ActivityExt.java:187`）。
- 列表元素是 `NotifierInfo`，**只有两个属性：`userId`、`userName`**（`NotifierInfo.java`）。所以"人名 + userId"就是通知人本身，不多不少。
- `userId` 是 **Kylin 用户 ID**（选人组件解析后的值），非系统自增 ID；`userName` 仅展示用。
- 现状：通知人目前只能在**整单保存/提交活动**时随全量 `ActivityInfoRequest.notifierList`（`ActivityInfoRequest.java:220`）经 MapStruct 同名映射写入 ext，**没有单独的修改通知人接口**。

## 入参建议

| 参数 | 是否必须 | 说明 |
|------|---------|------|
| 活动标识 | 是 | 推荐传提报活动 ID（`submissionActivityId`，Long）。详见下方"活动标识" |
| 通知人列表 | 是 | `[{userId, userName}, ...]`，覆盖式。**应是列表而非单个** |

### 活动标识：用 id 还是 activityCode

- 扩展表 `t_submission_activity_ext` 按 **`submissionActivityId`（Long）** 关联（见 `SubmissionActivityExtMapper.getExtByActivityId / updateByActivityId / updateExtById`）。
- 因此接口若能拿到活动 ID 最省事；若前端只有 `activityCode`（业务编码 String，如详情/日志中常见），需多一次按编码查活动 ID（`SubmissionSupport.queryWideByActivityCode` 有此能力）。**二选一，建议传 ID。**

### 不需要传的参数

- **操作人（operator）userId / userName**：若接口需记操作记录，需要"当前操作人"，但该信息**不由请求体传**，由 Kylin 登录态切面自动注入（同 `doReceive` 等接口，见 [[submission-activity-receive]]）。请求继承 `KylinBaseRequest` 即可，前端不必显式传。
- **其他 ext 字段**：不需要。改通知人只动 `notifierList` 一项。

## 实现要点（非入参，但接口必然涉及）

1. **必须合并写，不能整段覆盖**：`activityExt` 是一个 JSON 大字段，内含品牌白名单、人群规则、门店标签等。若把入参拼成新的 `ActivityExt` 直接 `updateByActivityId` 覆盖，会把其它 ext 字段全部冲掉。正确做法是「读旧 ext → 反序列化 → set `notifierList` → 序列化 → 按活动 ID 更新」（`SubmissionSupport.updatePrecreateActivity` 是此模式的现成样板：取旧 ext、只改少数字段、再 `updateByActivityId`；`createSkuSnTag` 用 `updateExtById` 亦同）。
2. **状态 / 权限校验**（产品决策）：是否允许任意业务状态修改、是否校验操作人是活动创建人/处理人。参考 `doReceive` 的校验风格——只拦"失效活动"，无角色校验（`SubmissionChecker`）。
3. **不影响下游**：改通知人只影响 `SubmissionNotifierJob` 的次日提醒（该 Job 每天 10:00 扫 `activityDate=明天` 的活动，读 `notifierList` 的 userId 发企微消息），**不触发建券 / MQ / 状态流转**。

## 实现（分支 feature/submission-notifier-modify-interface）

- **分支**：基于 `origin/master`（c8ba4f685）拉出 `feature/submission-notifier-modify-interface`。通知人功能此前已合入 master（commit 39ca1fae4 → 经 release_32123 合入），故 master 已含 `NotifierInfo` / `ActivityExt.notifierList`。
- **端点**：`POST /activity/change/modifyNotifier`（`ActivityChangeController`，类上 `@RequestMapping({"/activity/change","/tjhl/activity/change"})`，故同时映射 `/tjhl/activity/change/modifyNotifier`）。
- **新增请求 DTO**：`NotifierModifyRequest extends KylinBaseRequest`，字段 `submissionActivityId`(Long) + `notifierList`(List<NotifierInfo>)，位于 facade-api `.../api/request/submission/`。
- **调用链**：`ActivityChangeController.modifyNotifier` → `SubmissionServiceImpl.modifyNotifier`（transactionTemplate 事务）→ `SubmissionChecker.modifyNotifierCheck`（非空 + 活动存在/失效校验，复用 `checkFailureStatus`）→ `SubmissionSupport.modifyNotifier`。
- **写入方式**：`getExtBySubmissionId` 读旧 ext → `JsonUtil.stringToObj` 反序列化为 `ActivityExt` → `setNotifierList` → `updateExtBySubmissionId`（XML 仅 `set activityExt=#{activityExt} where submissionActivityId=#{...}`，只动这一列）→ `addRecord` 记操作记录。
- **新增操作场景枚举**：`OperateSceneStatusEnum.UPDATE_NOTIFIER`（"修改通知人"）。
- **改动清单（6 改 1 增）**：ActivityChangeController、SubmissionService、SubmissionServiceImpl、SubmissionChecker、SubmissionSupport、OperateSceneStatusEnum（改）；NotifierModifyRequest（增）。
- **未做**：未编译验证（Qoder 加密，外部 javac 读不到明文源码），需在 IDE 内编译；未 commit。

## 结论

入参 = **活动标识（建议活动 ID）+ 通知人列表（每项 userId + userName，覆盖式）**。提出方设想的"活动 + 人名 + userId"方向正确，需把"单个通知人"改为"列表"；操作人不需前端传；实现上务必按字段合并更新 ext。

## 接口文档（对接用）

### 基本信息

| 项 | 内容 |
|----|------|
| 接口名 | 修改提报活动通知人 |
| 请求方式 | POST |
| 请求路径 | `/megrez/activity/change/modifyNotifier`（网关前缀 `/megrez`；控制器类同时映射 `/tjhl/activity/change`，故也有 `/megrez/tjhl/activity/change/modifyNotifier`） |
| Content-Type | `application/json` |

### 请求入参（Body）

```json
{
  "submissionActivityId": 10630,
  "notifierList": [
    { "userId": "kylin_uid_123", "userName": "张三" },
    { "userId": "kylin_uid_456", "userName": "李四" }
  ]
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|:---:|------|
| `submissionActivityId` | Long | 是 | 提报活动 ID |
| `notifierList` | Array | 是 | 通知人列表，**覆盖式**（传空数组即清空该活动全部通知人） |
| `notifierList[].userId` | String | 是 | 通知人的 Kylin 用户 ID（选人组件解析后的值） |
| `notifierList[].userName` | String | 是 | 通知人显示名称 |

> **注意**：操作人（当前登录人）的 `userId` / `userName` **由登录态自动注入，请求体不用传**（与 megrez 其它接口一致）。

### 返回结构

统一包装 `WebResult<Void>`，字段：`rspCode`（`success`/`failed`）、`rspDesc`、`record`（本接口恒为 null）。

成功：

```json
{ "rspCode": "success", "rspDesc": "操作成功", "record": null }
```

失败：

```json
{ "rspCode": "failed", "rspDesc": "当前活动已失效，无法进行此操作", "record": null }
```

可能的失败原因：`submissionActivityId` 为空 / `notifierList` 为空；活动不存在（"非法活动！"）；活动已失效（"当前活动已失效，无法进行此操作"）；活动扩展信息不存在（"活动扩展信息不存在"）。

### 行为说明

- 只更新该活动扩展信息（`activityExt`）里的 `notifierList`，**不改活动状态、不触发建券/MQ**。
- 影响面：仅次日 10:00 `submissionNotifierJob` 的企微提醒接收人。

## 相关页面

- [[wiki/synthesis/submission-notifier-schedule]] — 提报活动企微通知人定时提醒（通知人功能的完整方案）
- [[wiki/entities/marketing-megrez]] — 提报系统
- [[wiki/traces/submission-activity-receive]] — 提报活动"接收"接口（操作人注入 / 校验风格参考）
- [[wiki/traces/submission-item-scope-storage]] — 30C 提报提交时 itemScopeList 存量（同类 ext/子表写入范式）
