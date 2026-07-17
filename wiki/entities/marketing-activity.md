---
title: marketing-activity — 营销玩法系统
tags: [entity, system, marketing-activity, user-operations, domain-play]
created: 2026-05-18
updated: 2026-05-18
sources: []
---

## 项目定位

**用户运营玩法系统**，负责建立用户可参与的活动（玩法）。核心能力是定义玩法模板、管理玩法实例、接收用户事件驱动玩法流转。

**所属领域**: [[wiki/concepts/营销玩法域|营销玩法域]]

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-activity`

**数据库**: `frxs_marketing_node`（营销基础领域，实例 ID 150）

## 核心模型

参见 [[wiki/concepts/营销玩法|营销玩法]]：

```
玩法 = 一组任务，每个任务 = 人群 + 任务条件 + 发放奖励
```

marketing-activity 就是这套模型的落地系统：

- **模板** → 一种玩法类型的结构定义（如"真心实意"有分享→踩链接→核销→售后等节点）
- **实例** → 模板跑起来的具体活动，运营在 Boss 后台创建和管理
- **流转** → 接收 C 端事件（`acceptEvent`），驱动实例按节点逻辑执行

## 三个核心 Facade

| Facade                           | 端    | 角色                               |
| -------------------------------- | ---- | -------------------------------- |
| `ActivityBossFlowTemplateFacade` | BOSS | **模板管理** — 定义玩法的节点结构、属性、规则、前端渲染  |
| `ActivityBossFlowInstanceFacade` | BOSS | **实例管理** — 玩法实例的创建/编辑/审批/状态/资源配置 |
| `ActivityFlowFacade`             | C 端  | **用户交互** — 玩法实例查询、事件接收、奖品获取（走缓存） |

---

## ActivityBossFlowTemplateFacade — 玩法模板定义

作者 yangzhilong, 2021-09-16。共 **18 个方法**，定义一种玩法的结构。

### 节点定义

一个玩法由多个节点组成（如"真心实意"=分享→踩链接→核销→售后），每个节点有：

- `queryLeftNodeList()` — 左侧节点列表（可用的节点类型）
- `getConvertList()` — convert 列表
- `queryNodeSaveAttr(Long)` — 节点的运营配置属性
- `queryNodeProcessAttr(Long)` — 节点的运行处理属性
- `queryNodeRule(Long)` — 节点规则
- `queryNodeDetail(Long)` — 节点详情

### 模板 CRUD

- `save(TemplateRequest)` → `FacadeResult<Long>` — 保存模板
- `update(Object)` → `FacadeResult<Boolean>` — 修改
- `list(TemplateListRequest)` → `FacadeResult<List<TemplateResult>>`
- `detail(Long)` → `FacadeResult<TemplateResult>`
- `exportDetailV2(String)` — 导出
- `disableTemplate(String)` — 禁用
- `status(TemplateStatusRequest)` — 修改状态

### 业务类型与模板选择

- `getActivityBusinessTypeList(...)` — 玩法业务类型列表
- `getActivityTemplateSwitchList(...)` — 活动创建入口，查询可用模板（默认 enabled=1, primaryChannel=XSYX）
- `getTemplateByType(TemplateListRequest)` — 按业务类型+渠道查模板

### 前端渲染（webMapper）

玩法在 Boss 后台的配置页面由节点动态渲染：

- `getWebMapperList(ActivityWebNodeFieldListRequest)` — 渲染前端页面
- `saveWebMapper(List<ActivityNodeSortRequest>, Long)` — 创建渲染配置
- `saveTemplateAndWebMapper(TemplateAndWebMapperRequest)` — 同时保存模板+渲染

### 其他

- `getTemplateInfoMap()` — 模板所有属性
- `getTemplateAttrValueByKey(String, String)` — 按 key 查属性值
- `editTemplateInfo(EditActivityTemplateRequest)` — 编辑模板附加信息
- `batchCheckIncludeAwardType(BatchCheckAwardTypeRequest)` — 校验奖品类型支持
- `resourceConfigTypeList(TemplateListRequest)` — 有资源配置的玩法模板

---

## ActivityBossFlowInstanceFacade — 玩法实例管理

作者 yangzhilong, 2021-09-16。共 **18 个方法**，运营在 Boss 后台管理玩法活动。

### 实例 CRUD

- `save(InstanceSaveRequest)` → `FacadeResult<Long>` — 创建玩法实例
- `edit(InstanceSaveRequest)` → `FacadeResult<Long>` — 编辑
- `editExt(InstanceSaveRequest)` → `FacadeResult<Void>` — 编辑扩展信息
- `list(InstanceQueryRequest)` → `FacadeResult<Page<InstanceResult>>` — 实例列表
- `detail(Long id)` → `FacadeResult<InstanceDetailResult>` — 详情
- `getDetail(ActivityNodeDetailRequest)` → 节点编排详情

### 状态管理

- `status(InstanceStatusRequest)` — 变更实例状态

### 审批流

玩法实例上线需审批（Galaxy 审批流）：

- `audit(InstanceAuditRequest)` — 审核
- `submitAudit(InstanceSubmitAuditRequest)` — 提交审核
- `auditCallback(GalaxyCallbackRequest)` — 审批结果回调
- `queryChecker(GalaxyCallbackRequest)` — 查询审批人
- `logList(InstanceOperationLogRequest)` — 操作日志

### 资源与奖品

- `resourceDetail(ResourceQueryRequest)` — 玩法资源详情
- `saveResource(InstanceSaveRequest)` — 保存默认资源
- `queryRefDetail(RefAwardQueryRequest)` — 关联奖品明细
- `queryAndImportRefAward(RefAwardSaveRequest)` — 查询并导入关联奖品

### 其他

- `getZxsyRewardType(InstanceQueryRequest)` — "真心实意"阶梯奖励类型
- `cmsQueryTglqActivityInfo(CmsQueryTglqActivityInfoRequest)` — CMS 推广领券信息

---

## ActivityFlowFacade — C 端玩法交互

作者 yangzhilong, 2021-09-22。**12 个方法**，面向 C 端（用户端/会场），**走缓存**。

### 实例查询

- `selectListToC(InstanceRequest)` — 条件查询玩法列表（使用人：小威-会场，时间跨度≤7天）
- `getInstanceByCode(String)` — 按 code 查玩法实例（含主表+节点+树结构）
- `getInstanceById(Long)` — 按 id 查
- `findInstanceWithBaseNode(BaseNodeQueryDto)` — 按 base node 查符合条件实例
- `findFutureInstanceWithBaseNode(BaseNodeQueryDto)` — 未来实例
- `findHistoryInstanceWithBaseNode(BaseNodeQueryDto)` — 历史实例
- `findActiveInstanceByActivityType(String, String)` — 按类型+渠道查生效中实例
- `listInstanceWithEventNode(EventNodeQueryDto)` — 按事件节点查实例

### 事件与奖品

- `acceptEvent(EventRequest)` → `FacadeResult<FlowExecutorResponse>` — **接收用户事件**，驱动玩法流转
- `getAwardInfoByActivityCode(String)` → 查玩法奖品信息
- `queryDefaultResource(DefaultResourceQueryRequest)` → 默认资源查询

---

## Dubbo 配置

[[web-marketing-boss]] 的 Integration 层通过 `@DubboReference` 调用 BOSS 端 Facade：

```java
@Reference(timeout = 60000, check = false, version = "1.0.0", retries = 0)
private ActivityBossFlowInstanceFacade activityBossFlowInstanceFacade;
```

- **version**: 1.0.0
- **timeout**: 60s
- **retries**: 0
- **check**: false

## 与 marketing-tool-activity 的关系

历史上 `marketing-activity` 是最早的营销系统单体，后分离出工具生命周期管理（[[marketing-tool-activity]]），但原始代码未清理。两者目前并存：

- **marketing-activity** — 玩法系统：用户运营活动的模板 → 实例 → 事件驱动
- **marketing-tool-activity** — 工具管理：券/促销的创建→激活→冻结→失效

## 上下游依赖关系

```
上游调用方               marketing-activity             下游依赖
                                 │
        ┌───────────────────────┤
        │                       │
   marketing-venue         Dubbo 调用                    marketing-draw-engine
   (ActivityFlowFacade)                                   (LotteryFacade / AwardFacade)
                                 │
                                 └─────────────────────── marketing-issue-award
                                                          (ActivityAwardFacade)
```

### 被调用（上游）

- [[marketing-venue]] — 通过 `ActivityFlowFacade` 查询玩法实例、接收用户事件

### 调用（下游）

- [[marketing-draw-engine]] — 通过 `LotteryFacade` / `AwardFacade` / `AwardPoolFacade` 执行抽奖
- [[marketing-issue-award]] — 通过 `ActivityAwardFacade` 发放奖品；通过 `ReliableIssueSuccessRecordFacade` / `ReliableIssueFailRecordFacade` 查询发放记录

### 不依赖

- **marketing-venue** — marketing-activity 不依赖 venue，是 venue 反过来依赖 activity

## 提报活动同步消费端

marketing-activity 作为消费端，接收 [[marketing-megrez]] 复审通过后发出的 MQ 消息。

### 入口

- **MQ Topic**: `MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC`
- **监听器**: `SubmissionActivityChangeListener`
- **分发器**: `SubmissionActivityServiceImpl.syncSubmissionChange()`

### 按变更类型分发

| 变更类型 | 处理方法 | 触发时机 |
|---------|---------|---------|
| `SECOND_CHECK` | `secondAuditChangSync()` | 复审通过 |
| `FIRST_CHECK` | `firstAuditChangSync()` | 初审通过 |
| 其他 | 按类型分发 | — |

### SECOND_CHECK 处理流程

复审通过后，按活动业务类型分发：

- `PROMOTION_SINGLE` / `DAN_PQ` / `DAN_CX` / `DAN_SJYH` 等

每个业务类型有对应的 `SubmissionActivityTypeService` 策略实现，依次：
1. `saveActivity()` → `instanceService.saveInstance()` — 创建 marketing-activity 玩法实例
2. `doCreateToolAndActivity()` — 通过活动管理中心或直接创建工具活动
3. `doActiveActivity()` — 激活活动（触发资金预算系统冻结）

### Direct RPC（未使用）

`SubmissionActivityService.syncSubmission()` 作为 Dubbo 服务提供方方法定义存在，但 [[marketing-megrez]] 侧虽然定义了 `ActivityClient.syncSubmission()` 客户端，实际未被任何调用方引用。
