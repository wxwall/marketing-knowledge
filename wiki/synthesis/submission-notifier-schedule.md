---
title: 提报活动企微通知人定时提醒
tags: [megrez, 提报, 企微通知, 定时任务]
created: 2026-11-04
updated: 2026-11-05
sources: []
---

## 需求陈述

marketing-megrez 提报活动创建时，支持运营录入通知人（通过选人组件）。每个活动在活动日期前一天早上 10:00，通过企业微信应用消息向指定通知人发送提醒，消息含提示信息和活动信息，支持点击跳转活动详情页。

## 领域模型

### 核心概念

| 概念 | 说明 |
|------|------|
| **提报活动 (SubmissionActivity)** | 现有实体，`activityExt` JSON 中新增通知人列表 |
| **通知人 (NotifierInfo)** | 企业微信用户（Kylin UID），通过选人组件选择，存在 `activityExt` JSON 中 |
| **通知消息** | 通过已有 MQ 通道发往 marketing-batch，最终由 Octopus 章鱼消息中心推送到企微 |

### 通知人存储位置

**不新建表。** 通知人列表存入 `t_submission_activity_ext.activityExt` JSON 字段。

`ActivityExt` 是 megrez 已有的扩展 DTO，`activityExt` 字段已是 JSON 大字段存了大量扩展属性（品牌白名单、人群规则、门店标签等）。新增字段完全符合现有模式。

**新增 NotifierInfo DTO：**
```java
@Data
public class NotifierInfo implements Serializable {
    /** Kylin 用户 ID（选人组件解析后的值） */
    private String userId;
    /** 用户显示名称 */
    private String userName;
}
```

**ActivityInfoRequest 和 ActivityExt 各加一个字段：**
```java
/** 通知人列表（选人组件选择的企微用户） */
private List<NotifierInfo> notifierList;
```

两者通过 `SubmissionMapStruct.request2Ext()` 同名自动映射（MapStruct），零额外代码。

**DB 中存储示例：**
```json
{
  "notifierList": [
    {"userId": "kylin_uid_123", "userName": "张三"},
    {"userId": "kylin_uid_456", "userName": "李四"}
  ]
}
```

### 为什么不用独立表

- 定时任务通过 **活动日期** 扫描（`WHERE activityDate = tomorrow`），不是按人扫
- 通知人数极少（单个活动最多几十人），JSON 字段查询一次即可取出全部
- 零 schema 变更，零新实体/DAO/Mapper/XML，改造成本最低

## 现有可复用基础设施

### 1. ElasticJob 定时任务（megrez 已有 14 个 Job）

megrez 项目已有完整的 ElasticJob 能力，所有 Job 在 `marketing-megrez-service-impl/.../elasticjob/` 包下，统一注解模式：

```java
@ElasticJobInfo(name = "activityFullAuditRemindJob",
        cron = "0 15 17 * * ? ",
        description = "提报活动全量审批提醒",
        shardingTotalCount = 1)
public class ActivityFullAuditRemindJob implements SimpleJob {
    @Override
    public void execute(ShardingContext context) { ... }
}
```

**结论：** 每天 10 点扫描，只需新增一个 ElasticJob（`cron = "0 0 10 * * ?"`），零框架引入成本。

### 2. 企微应用消息推送（已有完整通道）

marketing-batch 已封装完整的企微应用消息通道：

```
发 MQ → topic: MARKETING_NOTIFICATION_MSG_TOPIC
  → marketing-batch NotificationMsgListener 消费
    → NoticeInfoServiceImpl 落库 + 调度
      → WechatWorkAppChannelManager
        → OctopusDubboV2Client（章鱼消息中心）
          → 企微应用消息推送到用户（按 Kylin UID）
```

marketing-tool-activity 已有现成的 `MarketingNotificationService` 封装了上述流程，`send0()` 方法就是标准样板：

```json
{
  "noticeUserId": "kylinUid",
  "noticeUserType": "USER_ID",
  "configType": "OTHER",
  "noticeTime": "2026-11-05 10:00:00",
  "noticeMsgExt": {
    "channel": "WECHAT_WORK_APP",
    "templateName": "营销通用企微模板",
    "contentConfig": "[{\"templateKey\":\"messageContent\",\"valueType\":\"fixed\",\"value\":\"..."}]"
  }
}
```

**megrez 接入方式：** 在 megrez 中使用 `RocketMqClientManager`（megrez 已有 MQ 发送能力）直接发消息到 `MARKETING_NOTIFICATION_MSG_TOPIC`。

**消息模板：**
```
【活动提醒】
您负责的提报活动「{activityName}」将于明天（{date}）开始，请做好准备。

活动信息：
- 活动名称：{activityName}
- 活动时间：{startDate} ~ {endDate}
- 活动类型：{activityType}
- 活动编号：{activityCode}

点击此处查看活动详情 → [跳转链接]
```

### 3. megrez 自带的 RobotSendMessageUtils（不适用本需求）

`marketing-megrez/.../util/RobotSendMessageUtils.java` 只支持发**群机器人 webhook**（markdown），不能发个人应用消息，无定时能力。仅适合监控告警群。

## 核心流程

### 1. 创建提报活动 → 存储通知人

```
运营提交表单（选人组件选通知人）
    │
    ├── ActivityInfoRequest.notifierList = [{userId, userName}, ...]
    │
    ├── SubmissionMapStruct.request2Ext() 同名映射
    │   → ActivityExt.notifierList
    │
    └── JsonUtil.objToString() → t_submission_activity_ext.activityExt
        通知人列表随活动扩展信息一起落库
```

### 2. 定时任务扫描（每天 10:00，新增 ElasticJob）

```
每天 10:00 ElasticJob 执行
    │
    ├── 查 t_submission_activity WHERE activityDate = 明天
    │   AND businessStatus 为有效状态
    │
    ├── 关联 t_submission_activity_ext 取 activityExt
    │
    ├── 解析 JSON → ActivityExt → getNotifierList()
    │
    └── 逐通知人发 MQ 到 MARKETING_NOTIFICATION_MSG_TOPIC
         ├── noticeUserId = Kylin UID
         ├── configType = "OTHER"
         ├── channel = "WECHAT_WORK_APP"
         └── templateName = "营销通用企微模板"
```

### 3. 当天创建的兜底处理

- 当天 10:00 **之前**创建、活动日期=明天的 → 由当天 10:00 的定时任务正常处理
- 当天 10:00 **之后**创建、活动日期=明天的 → 定时任务已错过 → **创建时立即发送** MQ 消息

## 影响分析

### 需新增

| 产出 | 说明 | 工作量 |
|------|------|--------|
| `NotifierInfo` DTO | facade-api，userId + userName 两个字段 | 1 个类 |
| `ActivityInfoRequest.notifierList` | 入参新增字段 | 1 行 |
| `ActivityExt.notifierList` | JSON 存储新增字段 | 1 行 |
| 选人组件 UI 集成 | 活动创建表单新增选人组件 | 前端 |
| `SubmissionNotifierJob` | ElasticJob，每天 10:00 扫明天活动发 MQ | 1 个 Job 类 |
| 创建时兜底判断 | 创建逻辑追加几行：判断是否要立即发 MQ | 几行代码 |
| MQ 消息发送 | 发到 `MARKETING_NOTIFICATION_MSG_TOPIC`，复用 `RocketMqClientManager` | 几行代码 |

### 需新增（基础设施 — 无需改动）

| 已有能力 | 说明 |
|----------|------|
| ElasticJob 框架 | megrez 已有，`@ElasticJobInfo` 注解即用 |
| RocketMQ 客户端 | megrez 已有 `RocketMqClientManager` |
| 企微应用消息通道 | marketing-batch 已有，消费 `MARKETING_NOTIFICATION_MSG_TOPIC` 推送 Octopus |

### 受影响模块

- **marketing-megrez-facade-api** — 新增 `NotifierInfo` DTO，`ActivityExt` 加字段
- **marketing-megrez-app** — 活动创建/编辑表单 UI 集成选人组件
- **marketing-megrez-service-impl** — 新增 ElasticJob，创建兜底逻辑
- **marketing-batch**（无需改动）— 已有消费者 `NotificationMsgListener` 处理消息

### 数据流全景

```
创建活动
  │
  ├─ 前端选人 → ActivityInfoRequest.notifierList
  │
  ├─ MapStruct → ActivityExt.notifierList → JSON 落库 t_submission_activity_ext
  │
  ├─ [若创建时间>10:00 且活动日期=明天] → 立即发 MQ
  │
  └─ [当天 10:00] → ElasticJob 扫描 → 发 MQ
       │
       └─ MQ: MARKETING_NOTIFICATION_MSG_TOPIC
            │
            └─ marketing-batch → Octopus → 企微应用消息 → 通知人
```

## 待确认的设计点

| 问题 | 建议 |
|------|------|
| 通知人数上限 | 建议设一个上限（如 50 人/活动），避免通知人过多 |
| 消息跳转链接 | 需确认 megrez 详情页 URL 格式，对接企微应用消息的跳转能力 |

---

## 接口文档

### 概览

涉及 3 个接口变更 + 1 个 DTO 新增 + 1 个 ElasticJob 新增，**无新 API 端点**，全部是现有接口的字段扩展。

### 1. NotifierInfo DTO（新增）

**所属模块**: `marketing-megrez-facade-api`

| 字段 | 类型 | 说明 |
|------|------|------|
| `userId` | String | Kylin 用户 ID（选人组件解析后的值） |
| `userName` | String | 用户显示名称 |

### 2. 创建/保存提报活动（REST API）

**所属模块**: `marketing-megrez-app`
**Controller**: `ActivityChangeController.java`
**现有端点（入参扩展）：**

| 方法 | 路径 | 原入参 | 变更 |
|------|------|--------|------|
| `activitySave()` | `POST /save` | `@RequestBody ActivityInfoRequest` | 新增字段 `notifierList` |
| `activitySubmit()` | `POST /submit` | `@RequestBody ActivityInfoRequest` | 同上 |
| `temporarySubmitActivity()` | `POST /temporarySubmit` | `@RequestBody ActivityInfoRequest` | 同上 |

**入参新增字段（ActivityInfoRequest 第 220 行）：**

```json
{
  "notifierList": [
    {"userId": "kylin_uid_123", "userName": "张三"},
    {"userId": "kylin_uid_456", "userName": "李四"}
  ]
}
```

**出参**: 无变化（仍为 `WebResult<String>`，返回 activityCode）

**映射链路**:
```
ActivityInfoRequest.notifierList
  → SubmissionMapStruct.request2Ext() 同名映射
    → ActivityExt.notifierList
      → JsonUtil.objToString() → t_submission_activity_ext.activityExt JSON
```

### 3. 提报活动详情查询（REST API）

**所属模块**: `marketing-megrez-app`
**Controller**: `SubmissionQueryController.java:76`

| 方法 | 路径 | 说明 |
|------|------|------|
| `queryDetail()` | `GET detail` | 查看活动详情 |

**出参（SubmissionDetailResult）中**：`activityExt` 字段（String JSON）反序列化为 `ActivityExt` 后，包含 `notifierList`：

```json
{
  "activityExt": {
    "notifierList": [
      {"userId": "kylin_uid_123", "userName": "张三"},
      {"userId": "kylin_uid_456", "userName": "李四"}
    ]
  }
}
```

前端拿到后可根据 `notifierList` 回显选人组件已选用户。

### 4. 外部创建提报活动（Dubbo Facade）

**所属模块**: `marketing-megrez-facade-api`
**Facade**: `SubmissionExternalFacade`

| 方法 | 入参 | 说明 |
|------|------|------|
| `create()` | `ExternalCreateRequest` | 外部系统创建提报活动 |

`ExternalCreateRequest` 通过 MapStruct 自动映射到 `ActivityInfoRequest`，因此 `ExternalCreateRequest` 的扩展字段如果与 `ActivityInfoRequest.notifierList` 同名，自动映射无需额外代码。如果外部系统不传入 `notifierList`，值为 null，不影响现有逻辑。

### 5. SubmissionNotifierJob（ElasticJob，新增）

**所属模块**: `marketing-megrez-service-impl`
**包路径**: `.../elasticjob/SubmissionNotifierJob.java`

| 属性 | 值 |
|------|-----|
| Job 名称 | `submissionNotifierJob` |
| Cron | `0 0 10 * * ?`（每天 10:00） |
| ShardingTotalCount | 1 |
| 描述 | 提报活动企微通知人定时提醒 |

**执行逻辑**：

```
每天 10:00 触发
  1. 查 t_submission_activity WHERE activityDate = CURDATE()+1
     AND businessStatus IN (有效状态集合)
  2. 关联 t_submission_activity_ext 取 activityExt JSON
  3. 解析 JSON → ActivityExt → getNotifierList()
  4. 逐通知人发 MQ → MARKETING_NOTIFICATION_MSG_TOPIC
```

**MQ 消息体**（复用 `MarketingNotificationService.send0()` 格式）：

```json
{
  "noticeUserId": "kylinUid",
  "noticeUserType": "USER_ID",
  "configType": "OTHER",
  "noticeTime": "2026-11-06 10:00:00",
  "noticeMsgExt": {
    "channel": "WECHAT_WORK_APP",
    "templateName": "营销通用企微模板",
    "contentConfig": "..."
  }
}
```

**创建时兜底**：当天 10:00 之后创建的、活动日期为明天的活动，在创建流程末尾直接发送上述 MQ 消息（不依赖定时任务）。

### 6. 消息模板

企微应用消息内容：

```
【活动提醒】
您负责的提报活动「{activityName}」将于明天（{date}）开始，请做好准备。

活动信息：
- 活动名称：{activityName}
- 活动时间：{startDate} ~ {endDate}
- 活动类型：{activityType}
- 活动编号：{activityCode}

点击此处查看活动详情 → [跳转链接]
```

### 7. 数据流全貌

```
[前端]
  创建/编辑表单 → 选人组件选择通知人
    │ POST /save 或 /submit
    │ ActivityInfoRequest.notifierList = [{userId, userName}, ...]
    ▼
[ActivityChangeController]
    │ SubmissionMapStruct.request2Ext() 同名映射
    ▼
[ActivityExt.notifierList]
    │ JsonUtil.objToString() → 存入 t_submission_activity_ext.activityExt
    ▼
[MySQL]
    │
    ├─ [每天 10:00] → SubmissionNotifierJob (ElasticJob)
    │     │ 扫描 activityDate = 明天的活动
    │     │ 解析 activityExt → notifierList
    │     │ 逐人发 MQ
    │     ▼
    │   MARKETING_NOTIFICATION_MSG_TOPIC
    │     │ → marketing-batch → Octopus → 企微应用消息
    │
    └─ [创建时间 > 10:00 且 activityDate = 明天]
          │ 创建流程末尾直接发 MQ（兜底）
          ▼
        MARKETING_NOTIFICATION_MSG_TOPIC
          │ → marketing-batch → Octopus → 企微应用消息
