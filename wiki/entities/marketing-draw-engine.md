---
title: marketing-draw-engine — 营销抽兑奖系统
tags: [entity, system, marketing-draw-engine, lottery, claim, domain-play]
created: 2026-05-18
updated: 2026-05-18
sources: []
---

## 项目定位

**所属领域**: [[wiki/concepts/营销玩法域|营销玩法域]]

**营销抽兑奖系统**，提供抽奖和直接发奖两大核心能力。区别于 [[marketing-venue]] 中各玩法模块自带的抽奖逻辑，draw-engine 是独立的通用抽奖服务。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-draw-engine`

## 模块结构

| 模块 | 说明 |
|------|------|
| `marketing-draw-facade-api` | Facade 接口 + Request/Result DTO |
| `marketing-draw-facade-impl` | Facade 实现，编排流程 |
| `marketing-draw-service-impl` | 核心业务逻辑 |
| `marketing-draw-integration` | 外部 Dubbo 集成 |
| `marketing-draw-dal` | 数据访问层 |

## 两个核心接口

Dubbo 配置：version=1.0.0, validation=true

### draw — 抽奖

```java
FacadeResult<ClaimResult> draw(DirectLotteryRequest request);
```

| 字段 | 类型 | 说明 |
|------|------|------|
| requestId | String | 幂等请求ID |
| drawId | Long | 抽奖活动ID（必填） |
| drawer | Subject | 抽奖者 |
| referrer | Subject | 推荐者 |
| drawNumber | Long | 抽奖次数 |
| drawTime | Date | 抽奖时间 |
| dynamicTime | Date | 动态时间 |

**流程**: `draw()` → `DirectLotteryProcess.process()` → `AbstractLotteryProcess.doProcess()`

1. `checkActivity()` — 活动准入检查（活动状态、时间、人群等）
2. `buildDrawDto()` — 构建抽奖上下文（含 drawer/referrer/channel/动态时间等）
3. `drawActivityService.draw()` — **执行抽奖算法**，返回抽中奖品
4. `drawActivityService.claim()` — **兑奖**（发券/发奖励），支持灰度异步：部分用户同步兑奖，部分异步兑奖（CompletableFuture）
5. `postDraw()` — 抽奖后流程（目前为空实现，预留扩展点）

### claim — 直接发奖

```java
FacadeResult<ClaimResult> claim(DirectClaimRequest request);
```

| 字段 | 类型 | 说明 |
|------|------|------|
| requestId | String | 幂等请求ID |
| drawId | Long | 抽奖活动ID（必填） |
| drawer | Subject | 抽奖者 |
| claimTime | Date | 发放时间 |
| awardPrice | Long | 指定奖品单价（分） |

**流程**: `claim()` → `DirectClaimProcess.process()`

1. `getActivityConfig()` — 获取活动配置（含奖池、指标配置）
2. `buildComputeResult()` — **构建要发放的奖品**（奖池只能有一个奖品，指定发放；如果配了 ruleId 则走规则算法）
3. `activityQuotaService.checkChance()` — 校验抽奖机会
4. `chanceService.decrChance()` — 扣减机会
5. `lotteryRecordService.save()` — 保存奖品单记录
6. `drawActivityService.claim()` — 兑奖

## draw 与 claim 的区别

| | draw | claim |
|------|------|------|
| 场景 | 用户主动抽奖 | 确定奖品直接发放 |
| 奖池 | 支持多个奖品，由算法决定 | 只支持一个奖品，指定发放 |
| 是否抽奖 | 是（走算法抽奖） | 否（跳过抽奖步骤） |
| 幂等 | @Idempotent | @Idempotent |
| 机会校验 | 抽奖算法内部处理 | 独立 checkChance + decrChance |

## 上下游依赖关系

```
上游调用方               marketing-draw-engine          下游依赖
        │                       │
   marketing-activity      Dubbo 调用                    marketing-issue-award
   (LotteryFacade)                                       (PlatformAwardClaimFacade
   marketing-venue                                        / ReliableClaimV1Facade)
   (LotteryFacade)
```

### 被调用（上游）

- [[marketing-activity]] — 通过 `LotteryFacade` / `AwardFacade` / `AwardPoolFacade` 抽奖
- [[marketing-venue]] — 通过 `LotteryFacade` / `ChanceFacade` / `AwardFacade` 抽奖和查机会

### 调用（下游）

- [[marketing-issue-award]] — 通过 `PlatformAwardClaimFacade` / `ReliableClaimFacade` / `ReliableClaimV1Facade` 发放奖品

### 不依赖

- **marketing-activity** — draw-engine 不依赖 activity（注意：activity 依赖 draw-engine，但反之不成立）

## Facade 接口清单

draw-engine 对外暴露 4 个 Dubbo Facade（version=1.0.0, validation=true）：

### LotteryFacade — 抽奖/兑奖

```java
public interface LotteryFacade {
    // === C端核心接口 ===
    FacadeResult<ClaimResult> draw(DirectLotteryRequest request);          // 抽奖（多奖品走算法）
    FacadeResult<ClaimResult> claim(DirectClaimRequest request);           // 直接发奖（指定奖品）
    FacadeResult<UnifiedDrawResult> openLottery(UnifiedDrawRequest req);  // 统一抽奖
    FacadeResult<ParticipateDrawResult> participateDraw(ParticipateDrawRequest req);  // 参与抽奖

    // === 查询接口 ===
    FacadeResult<DrawDetailResult> getDrawDetail(Long drawId);             // 抽奖详情
    FacadeResult<DrawBaseResult> getDrawBaseInfoById(Long drawId);         // 抽奖基本信息
    FacadeResult<List<DrawBaseResult>> getDrawBaseInfoListByIds(List<Long> drawIds);
    FacadeResult<List<QuotaQueryResult>> batchQueryQuotas(List<QuotaQueryRequest> req);
    FacadeResult<Page<LotteryRecordResult>> getLotteryRecord(LotteryRecordRequest req);
    FacadeResult<Page<LotteryRecordResult>> getAllLotteryRecord(LotteryRecordRequest req);
    FacadeResult<List<LotteryRecordResult>> getLotteryRecordByActivity(Long activityId, Long limitCount);
    FacadeResult<Page<LotteryRecordResult>> getExcludeAwardTypeLotteryRecord(LotteryRecordRequest req);

    // === B端管理接口 ===
    @Deprecated FacadeResult<List<Long>> saveDraw(List<DrawBaseRequest> req);
    FacadeResult<Long> saveDrawV2(DrawBaseRequest req);
    FacadeResult<Boolean> editDraw(EditDrawRequest req);
    FacadeResult<Boolean> editDrawV2(EditDrawRequest req);
}
```

### AwardFacade — 奖品/奖池管理（B端）

```java
public interface AwardFacade {
    FacadeResult<Long> saveAwardList(List<AwardRequest> requests);
    FacadeResult<Long> saveAward(AwardRequest request);
    FacadeResult<Integer> delAward(Long awardId);
    FacadeResult<Page<AwardResult>> getAwardList(AwardPoolRequest req);
    FacadeResult<List<AwardResult>> getAwardListByAwardPoolId(Long poolId);
    FacadeResult<AwardResult> getAwardInfoById(Long awardId);
    FacadeResult<TicketInfoResult> queryToolActivityTicketInfo(String toolActivityId);
    FacadeResult checkAwardQuotaById(Long awardId);
}
```

### AwardPoolFacade — 奖池管理（B端）

奖池配置的增删改查（详见源码 `marketing-draw-facade-api` 包）。

### ChanceFacade — 抽奖机会管理

```java
public interface ChanceFacade {
    FacadeResult<Boolean> incrChance(IncrChanceRequest request);
    FacadeResult<List<IncrChanceResult>> incrBatchChance(List<IncrChanceRequest> req);
}
```

## 共性能力

- **幂等**：两个接口都通过 `@Idempotent` 注解和 `requestId` 保证幂等
- **Subject 模型**：抽奖者/推荐者统一为 `{subjectId, subjectType, clientType, riskFlag}` 结构
- **兑奖**：共用 `drawActivityService.claim()` 进行奖品的实际发放
