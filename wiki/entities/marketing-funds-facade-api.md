---
title: marketing-funds-facade-api
tags: [entity, funds, dubbo, rpc, domain-recruitment]
created: 2026-05-18
updated: 2026-05-18
sources: [marketing-funds/marketing-funds-facade-api/src/main/java/]
---

## 概述

**所属领域**: [[wiki/concepts/招商提报域|招商提报域]]

营销资金预算服务（marketing-funds）的 **Dubbo RPC 接口层**，归属于湖南兴盛优选电子商务有限公司。负责营销活动中的预算管理、资金分配、工具申请、券核销与退款等核心资金链路的对外 API 定义。

所属项目：`marketing-funds`，共 5 个模块：

| 模块 | 职责 |
|------|------|
| `marketing-funds-facade-api` | **对外暴露的 Dubbo RPC 接口 & DTO 定义** |
| `marketing-funds-facade-impl` | Facade 接口实现层 |
| `marketing-funds-service-impl` | 核心业务逻辑层 |
| `marketing-funds-dal` | 数据访问层 (MyBatis) |
| `marketing-funds-integration` | 外部系统集成层 |

## Facade 接口一览

### BudgetInfoFacade — 预算信息管理

预算申请人、审核人、组织的 CRUD 配置。

```java
// 预算申请人
addBudgetApplyUser(UserApplyCreateRequest)
deleteBudgetApplyUser(Long)
queryBudgetApplyUserPageList(UserApplySearchRequest) → Page<UserApplyResult>

// 预算组织
addBudgetOrg(OrganizationCreateRequest)
queryOrgPageList(OrganizationSearchRequest) → Page<OrgResult>

// 审核人
addBudgetApprovalUser(UserApprovalCreateRequest)
deleteBudgetApprovalUser(Long)
queryUserApprovalList(Long) → List<UserApprovalResult>

// 账户查询
queryAllAccount() → List<AccountResult>
queryUserInfo(UserInfoQueryRequest) → UserInfoResult
```

### BudgetOrgFacade — 营销预算组织查询

```java
queryList(BudgetOrgRequest) → List<BudgetOrgResult>
```
按账户 ID、组织类型、业务方类型过滤。

### BudgetPlanFacade — 预算计划管理

预算计划的完整生命周期：

```java
createAutoBudgetPlan(ApplyBudgetPlanReq)   // 创建(自动/审批)
approvalBudget(BaseBudgetReq)              // 审核
getBudgetApprovalDetail(BaseBudgetReq)     // 审核流水
getBudgetPlanCapitalResult(BaseBudgetReq)  // 计划使用金额(DB+Redis)
increaseBudget(FundsBudgetRequest)         // 增资(退券场景)
activeBudgetPlan(BaseBudgetReq)            // 激活
```

### MarketingFundBudgetFacade — 营销资金预算

```java
appendBudgetRate(BudgetRateAppendRequest)  // 追加出资方
```

### BudgetToolRequestNoteFacade — 工具申请单

工具预算申请单全流程：

```java
createToolRequestNote(ToolRequestNoteCreateRequest)
deleteToolRequestNote(ToolRequestNoteDeleteRequest)
createBudgetPlan(ToolRequestNoteCreatePlanRequest) // 申请单→预算计划
auditRequestNote(ToolRequestNoteAuditRequest)
queryToolRequestNotePageList(ToolRequestNoteQueryRequest)
queryToolActivityPageList(ToolRequestNoteQueryRequest) // 已审核通过的工具
```

### UsedTicketFacade — 券核销

```java
useTicket(UseTicketReq) → Boolean
```

### TicketRefundFacade — 售后退款

```java
refundHandle(RefundReq) → TicketRefundResult
```

## 核心数据模型

### 枚举

| 枚举 | 说明 |
|------|------|
| `PlantBusinessTypeEnum` | 业务类型: `TOOL`(营销工具) |

### DTO

**BudgetConfigDTO** — 预算出资/承担配置
- `orgType` / `orgCode` / `orgName` — 组织类型/编码/名称
- `rate` — 出资/承担比例
- `rowIndex` — 配置行号

### 主要 Request

| Request | 用途 | 关键字段 |
|---------|------|---------|
| `ApplyBudgetPlanReq` | 创建预算计划 | businessType/businessId, strategy(AUTO\|APPROVAL), maxAmount/frozenAmount, funderType/account, budgetRateDTOList, bearRateDTOList |
| `BaseBudgetReq` | 通用预算请求 | businessId + businessType |
| `FundsBudgetRequest` | 增资 | 场景/科目/金额/账户日期 |
| `BudgetRateAppendRequest` | 追加出资方 | businessId/businessType + budgetConfigs |
| `ToolRequestNoteCreateRequest` | 创建申请单 | 文件 + 表单 Map 数据 |
| `ToolRequestNoteAuditRequest` | 审核申请单 | requestNoteId + auditStatus + remark |
| `ToolRequestNoteQueryRequest` | 申请单查询 | 多维度 + 分页, status 状态机 |
| `UseTicketReq` | 券核销 | 核销请求 + 资金传递信息 |
| `RefundReq` | 售后退款 | 子订单 + 多工具退款明细 |

### 主要 Result

| Result | 用途 | 关键字段 |
|--------|------|---------|
| `BudgetPlanCapitalResult` | 计划资金使用 | status, usedDBAmount, usedRedisAmount, frozenAmount, refundAmount, accountInfo |
| `BudgetApprovalJournalResult` | 审核流水 | planId, approvalUserNameList, status, auditor, remark, auditTime |
| `ToolRequestNoteResult` | 申请单详情 | 活动/工具/金额/审批进度/使用量 |
| `AccountResult` | 账户信息 | balanceAmt, availableAmt, unAvailableAmt, overdraftAmt |
| `OrgResult` | 组织+账户 | 含 approvalUserCount |
| `TicketRefundResult` | 退款结果 | 出资方+承担方分摊明细 |

## 与出资体系的关系

在 [[wiki/synthesis/营销资金出资体系|营销资金出资体系]] 中提及的调用点：

| 阶段 | 调用的 Facade |
|------|-------------|
| 活动激活(冻结资金) | `BudgetPlanFacade.activeBudgetPlan()` |
| 核销 | `UsedTicketFacade.useTicket()` |
| 退券(增资) | `BudgetPlanFacade.increaseBudget()` |
| 出资方账户验证 | `BudgetInfoFacade.queryAllAccount()` / `queryUserInfo()` |

## 通用约定

- 统一返回包装: `FacadeResult<T>`，泛型结果包装
- 分页统一: `FacadeResult<Page<T>>`
- 接口风格: **Dubbo RPC**，`Facade` 后缀命名
- 包名: `com.frxs.marketing.funds.api`
