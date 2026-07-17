---
title: marketing-activity-management — 活动管理中心
tags: [entity, system, activity-management, domain-recruitment]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/招商提报域|招商提报域]]

活动管理中心，是**整合提报、招商、圈品的统一运营平台**，作为 Dubbo 服务对外提供 API。

本质是一个**编排层**（Orchestration Layer），不直接管理数据，而是协调下游系统：
- 提报活动 → 委派 [[marketing-megrez]]
- 招商报名 → 委派 [[marketing-bidding]]（招商计划管理平台）
- 工具活动 → 委派 [[marketing-tool-activity]]

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-activity-management`

---

## 12 个 Facade 总览

| Facade | 作者 | 日期 | 职责 |
|--------|------|------|------|
| **ActivityFacade** | huangxuwei | 2024-01-10 | 活动创建/失效/冻结/解冻/报名 |
| **ActivityGoodsFacade** | Niko Ren | 2024-02-24 | 商品统合数据查询（含价格往期/履约成本） |
| **ActivityItemFacade** | Niko Ren | 2024-03-18 | 活动商品单品优惠金额查询 |
| **ActivityRelationFacade** | huangxuwei | 2024-01-10 | 活动与场馆/提报关联关系 |
| **BiddingNodeFacade** | buer | 2023-05-26 | 招商节点绑定、招商-活动关联 |
| **BiddingShoppingFacade** | yangzhilong | — | 导购选品/会场搭建回调 |
| **MktTagFacade** | buer | 2022-10-22 | 营销标签全生命周期管理 |
| **PlanFacade** | 杜盼 | 2023-05-25 | 活动策划信息批量查询 |
| **PlanCalendarFacade** | — | — | 计划日历 |
| **RightsFacade** | 杜盼 | 2023-02-14 | 活动权益详情查询 |
| **WhiteBrandFacade** | — | — | 白名单品牌管理 |
| **XingDianActivityFacade** | — | — | 兴店活动管理 |

---

## ActivityFacade（核心入口）

作者: huangxuwei, Dubbo 服务 v1.0.0

基路径: `com.frxs.marketing.management.api.facade.ActivityFacade`

| 方法 | 委派给 | 说明 |
|------|--------|------|
| `create()` | `ActivityService.create()` | 创建活动 |
| `expire()` | `ActivityService.expireV2()` | 失效活动 |
| `freeze()` | `ActivityService.freezeV2()` | 冻结活动 |
| `unFreeze()` | `ActivityService.unFreezeV2()` | 解冻活动 |
| `bid()` | `BiddingV2Service.bidV2()` | 招商报名 |

实现中每个方法用 `ErrorUtils.resultWithDefaultError()` 包装异常，统一使用 `MarketingManagementError.REQUEST_ERROR` 错误码。

---

## 核心功能域

### 活动流程管理（ActivityService）

活动创建/失效/冻结/解冻，抽象了下游 [[marketing-tool-activity]] 的 ToolActivity 生命周期操作，对外提供统一的"活动管理"视图。

### 招商报名（BiddingV2Service）

委派到 [[marketing-bidding]] 的招商报名能力。请求模型为 `BidV2Request`，与 bidding 的 `BidInviteBidRequest` 对应。

### 活动-场馆关联（ActivityRelationFacade）

管理活动与"场馆"（Venue）的关联关系，支持按场馆编码查活动、按提报编码查关联关系。

### 招商节点（BiddingNodeFacade）

招商节点绑定：将招商活动绑定到运营节点，支持按活动查招商、按招商查活动。

### 导购对接（BiddingShoppingFacade）

对接导购系统的回调接口：
- `choiceCallback()` — 导购选品回调
- `venueCallback()` — 导购会场搭建回调

### 营销标签（MktTagFacade）

标签全生命周期管理：
- 创建标签（支持幂等）
- 编辑标签规则
- 发布标签规则
- 查询标签详情/列表
- 导出标签数据
- 校验标签商品冲突

### 活动权益（RightsFacade）

查询活动配置的权益详情。

### 活动策划（PlanFacade / PlanCalendarFacade）

活动策划信息批量查询、计划日历管理。

### 商品查询（ActivityGoodsFacade）

商品统合数据查询，**整合了价格往期数据和履约成本数据**，是运营选品的重要数据支撑。

### 单品优惠金额查询（ActivityItemFacade）

提供两个查询：
- `queryActivityItemMaxSingleAmount()` — 最大单品优惠金额（批量）
- `queryActivityItemSingleAmount()` — 所有单品优惠金额

---

## 与相关系统的关系

```
运营前端（Vue）
      │ HTTP
      ▼
web-marketing-boss（运营后台）
      │
      ├──→ marketing-tool-activity（工具活动）
      │
活动管理中心（Dubbo 编排层）
      │
      ├──→ marketing-megrez（提报系统）
      ├──→ marketing-bidding（招商计划管理）
      └──→ marketing-tool-activity（工具活动）
```

这个项目填补了"统一活动管理"的空白。在此之前，megrez（提报）、bidding（招商计划管理）、tool-activity（工具）各自独立，运营人员需要在多个系统间切换。活动管理中心将这三者整合到统一的 API 门面下。

## 关键设计特点

1. **编排层定位**：不做业务存储，只做服务编排
2. **V2 版本演进**：方法名带 V2 后缀（expireV2/freezeV2/unFreezeV2/bidV2），说明经历了接口迭代
3. **多作者协作**：不同功能域由不同作者维护（huangxuwei 负责核心活动+关联，杜盼负责策划+权益，buer 负责标签+节点，Niko Ren 负责商品）
4. **兴店活动独立**：兴店（兴盛优选电商平台）的活动管理有独立的 Facade 和请求模型
