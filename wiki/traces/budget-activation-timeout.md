---
title: 资金计划激活超时
tags: [trace, timeout, dubbo, funds, tool-activity]
created: 2026-05-20
updated: 2026-05-20
sources: [C:\Users\pc\IdeaProjects\demo\marketing-funds]
---

## 症状

创建优惠工具活动时报错：

```
活动对应优惠工具激活失败
失败原因: 营销活动更新异常 激活营销资金计划失败 计划激活失败
```

错误码：`BUDGET_ACTIVE_ERR`（347-020-003）

## 排查路径

### 1. 异常抛出点 — marketing-funds Facade 层

`BudgetPlanFacadeImpl.activeBudgetPlan()` 捕获到异常后包装为 `BUDGET_ACTIVE_ERR`：

```
activeBudgetPlan → BudgetService.activePlan() → ActiveBudgetProcessor.execute()
```

### 2. 核心调用 — ActiveBudgetProcessor

`ActiveBudgetProcessor.execute()` 调用 `fundClient.activityAccount()` 向资金系统发起冻结请求。

### 3. 根因 — FundClient Dubbo 超时

在 [[wiki/entities/marketing-funds-facade-api|marketing-funds-facade-api]] 的 `FundClient.java` 中：

```java
@DubboReference(version = "1.0.0", check = false, timeout = 3000, retries = 0)
private MarketingAccountFacade marketingAccountFacade;  // ← 仅 3 秒超时
```

资金系统的冻结操作（活动激活场景）消耗时间较长，3 秒不够。对比同一类中的其他资金调用：

```java
@DubboReference(version = "1.0.0", check = false, timeout = 6000, retries = 0)
private ChargeFacade chargeFacade;  // ← 6 秒超时
```

### 4. 代码缺陷

`ActiveBudgetProcessor` 中，当 `chargeResult.isSuccess()` 为 `false` 时，异常被静默吞掉，没有抛出或兜底处理，导致排查时缺少关键的失败原因信息。

## 调用全链路

```
web-marketing-boss（运营后台 REST）
  → marketing-tool-activity（工具活动激活）
    → marketing-funds: BudgetPlanFacade.activeBudgetPlan()
      → BudgetService.activePlan()
        → ActiveBudgetProcessor.execute()
          → FundClient.activityAccount()  ← Dubbo timeout=3000ms
            → MarketingAccountFacade（资金系统）
```

## 涉及系统

| 系统 | 领域 | 角色 |
|------|------|------|
| web-marketing-boss | 跨域 | REST 入口 |
| marketing-tool-activity | [[wiki/concepts/营销工具域|营销工具域]] | 工具活动激活 |
| marketing-funds | [[wiki/concepts/招商提报域|招商提报域]] | 资金预算计划激活 |
| MarketingAccountFacade | 外部资金系统 | 资金冻结 |

## 修复方案

**紧急修复**：将 `FundClient` 中 `MarketingAccountFacade` 的 Dubbo timeout 从 `3000` 提升到 `6000`（与 `ChargeFacade` 同级别）。
