---
title: marketing-issue-award — 营销活动奖品发放工程
tags: [entity, system, marketing-issue-award, claim, award, domain-play]
created: 2026-05-18
updated: 2026-05-18
sources: []
---

## 项目定位

**所属领域**: [[wiki/concepts/营销玩法域|营销玩法域]]

**营销活动奖品发放服务**，提供可靠的奖品发放能力——支持同步发放和异步发放两种模式。承接 [[marketing-draw-engine]] 兑奖能力和 [[marketing-venue]] 各玩法的发奖需求。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-issue-award`

## 模块结构

| 模块 | 说明 |
|------|------|
| `marketing-issue-award-facade-api` | Facade 接口 + Request/Result DTO |
| `marketing-issue-award-facade-impl` | Facade 实现 |
| `marketing-issue-award-service-impl` | 核心业务逻辑 |
| `marketing-issue-award-dal` | 数据访问层 |
| `marketing-issue-award-integration` | 外部 Dubbo 集成 |

## 核心入口：ReliableClaimV1Facade

```java
FacadeResult<ReliableClaimResult> reliableClaim(ReliableClaimRequest request);
```

Dubbo 配置：version=1.0.0, validation=true

### ReliableClaimRequest 请求参数

| 字段 | 类型 | 说明 |
|------|------|------|
| requestId | String | 请求ID（幂等） |
| channel | String | 渠道编号 |
| trace | String | 链路ID |
| activity | String | 活动ID |
| templateCode | String | 模板编码 |
| awardInfo | AwardInfo | 奖励信息 |
| awardInfos | List\<AwardInfo\> | 批量奖励信息 |
| drawInfo | DrawInfo | 抽奖信息（drawer/referrer/drawDate） |
| tmDynamic | Date | 动态截单时间 |
| storeId | String | 门店ID |
| ext | Map | 扩展数据 |

### AwardInfo

| 字段 | 说明 |
|------|------|
| awardId | 奖励ID |
| activityId | 奖品对应 activityId |
| awardType | 奖品类型（TICKET/X_COIN/CASH/PACKAGE等，共 17 种）|
| awardPrice | 奖品单价（分）|
| awardAmount | 奖品总数 |
| toolNo | 券工具ID |
| tmExpire | 奖励失效时间 |
| syncIssue | **是否同步发放**（核心开关） |
| filingDays | 归档天数 |

### 响应结果

| 字段 | 说明 |
|------|------|
| claimResult | 调用结果（boolean） |
| claimMessage | 调用消息 |
| idempotent | 是否幂等 |

## 处理流程

```
reliableClaim(request)
  → SynchronousCallRequestProcess.process()           [facade-impl]
    → AutoSaveRequestProcess.requestParameterConversion()
    → SynchronousCallRequestProcess.doProcess()
```

### 参数转换阶段

`requestParameterConversion()`（定义在 `AutoSaveRequestProcess.java`）：

1. 根据 `awardInfo.awardId` 查询 `ActivityAwardDto`（活动奖品配置）
2. 如果 `awardInfo.isSyncIssue=true`，在 `activityAwardDto` 上也标记同步
3. 现金校验：CASH/FOOD_CASH 金额不能大于配置最大金额，单价转总额
4. 类型转换：FREE_GIFT → TICKET、CERTIFICATE → TICKET
5. 构建 `ReliableClaimContext`

### 发放阶段（核心）

根据 `awardInfo.syncIssue` 路由：

```
doProcess()
  ├── syncIssue=true  → doSycnProcess()       // 同步发放
  └── syncIssue=false → super.doProcess()      // 异步兜底（AbstractAutoSaveRequestProcess）
```

#### 同步发放流程（doSycnProcess）

```
SynchronousCallRequestProcess.doSycnProcess()
  ├── 1. paramCheck()               — 参数校验
  ├── 2. decreaseAwardQuota()       — 扣减奖品库存
  ├── 3. reliableIssueManage.issue() — 执行发放（策略模式）
  ├── 4. 成功 → saveSyncRecord()    — 记录发放成功记录
  └── 5. 失败 → rollbackQuota()     — 回滚库存
```

#### 异步发放流程（旧版兜底）

1. **`paramCheck()`** — 参数校验
2. **`idempotentCheck()`** — Redis 幂等校验
3. **`saveRequestRecord()`** — 保存请求记录（DB unique key 防重，DuplicateKeyException 触发幂等）
4. **`timeProcess()`** — 提交到线程池异步处理（TimeClaimManage）

异步发放的可靠保证细节见 [[wiki/traces/async-award-guarantee|async-award-guarantee]]。

### 发放策略模式

`ReliableIssueManage.issue()` 按奖品类型选择发放策略：

- Key 规则：`RELIABLE_` + awardType
- 执行器分发策略，17 种奖品类型各有不同处理方式

## 上下游依赖关系

```
上游调用方               marketing-issue-award           下游依赖
          │                       │
     marketing-activity      Dubbo 调用                   marketing-draw-engine
     (ActivityAwardFacade)                                (ChanceFacade)
     marketing-venue
     (ReliableClaimV1Facade)
     marketing-draw-engine
     (PlatformAwardClaimFacade)
```

### 被调用（上游）

- [[marketing-activity]] — 通过 `ActivityAwardFacade` / `ReliableIssueSuccessRecordFacade` 发奖和查记录
- [[marketing-venue]] — 通过 `ReliableClaimV1Facade` / `ActivityAwardFacade` 发奖
- [[marketing-draw-engine]] — 通过 `PlatformAwardClaimFacade` / `ReliableClaimV1Facade` 发奖

### 调用（下游）

- [[marketing-draw-engine]] — 通过 `ChanceFacade` 扣减抽奖机会（注意：与 draw-engine 存在**循环依赖**）

### 循环依赖说明

marketing-issue-award 与 marketing-draw-engine 存在双向依赖：
- draw-engine → issue-award：发奖
- issue-award → draw-engine：扣机会

这可能是因为"扣机会"和"发奖"在某些流程中是原子操作的一部分。

### 扩展参数校验

月卡（MONTHLY_CARD）发放需要额外参数：
- `areaId`（区域ID）
- `createCardPrice`（开卡金额）
- `orderId`（开卡订单号）
