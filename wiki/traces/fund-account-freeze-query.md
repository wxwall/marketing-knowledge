---
title: 资金账号冻结金额查询
tags: [trace, funds, query, database]
created: 2026-09-28
updated: 2026-09-28
sources: [marketing-funds/marketing-funds-dal/src/main/java/com/frxs/marketing/funds/dal/entity/MarketingBudgetJournal.java]
---

## 概述

查询营销工具创建时冻结的金额明细。数据存储在 **marketing-funds** 项目的 **polarDB（实例 488）** 的 `marketing_funds` 数据库中。

## 核心表结构

### t_marketing_budget_journal（预算操作流水记录）

| 字段 | 类型 | 说明 |
|------|------|------|
| journalId | varchar(64) | 流水ID |
| planId | bigint | 预算计划ID |
| budgetId | bigint | 预算ID |
| tagType | varchar(16) | 操作类型（见下方枚举） |
| accountNo | varchar(32) | 资金账号 |
| accountType | varchar(32) | 账户类型（如 TICKET_FUND_ACCOUNT） |
| amount | bigint | 操作金额（单位：**分**） |
| status | varchar(16) | INIT / FINISH |
| operator | varchar(36) | 操作人 |
| tmCreate | timestamp | 创建时间 |

### tagType 操作类型枚举

| 枚举值 | 含义 | 说明 |
|--------|------|------|
| ACTIVE | 激活冻结 | 工具激活时冻结金额 |
| INCREASE | 增资 | 工具创建时的首次资金注入 |
| REFUND_INCREASE | 退还增资 | 券核销后退还的冻结金额 |

### 关联表

- **t_marketing_budget_plan**（资金预算计划）— `id` ↔ `journal.planId`，含 `funderAccount`（出资方账号）、`frozenAmount`、`maxAmount`
- **t_marketing_budget**（资金预算）— `id` ↔ `journal.budgetId`，含 `accountNo`、`frozenAmount`、`usedAmount`、`refundAmount`

## 常用查询

### 按资金账号查最近 N 天流水汇总

```sql
SELECT tagType, COUNT(*) AS cnt, SUM(amount) / 100 AS totalAmountYuan,
       MIN(tmCreate) AS firstTime, MAX(tmCreate) AS lastTime
FROM t_marketing_budget_journal
WHERE accountNo = '${资金账号}'
  AND tmCreate >= DATE_SUB(NOW(), INTERVAL ${N} DAY)
GROUP BY tagType
ORDER BY tagType
```

### 查冻结（ACTIVE）明细

```sql
SELECT j.journalId, j.planId, j.amount / 100 AS amountYuan,
       j.tmCreate, p.businessId, p.funderAccount
FROM t_marketing_budget_journal j
LEFT JOIN t_marketing_budget_plan p ON j.planId = p.id
WHERE j.accountNo = '${资金账号}'
  AND j.tagType = 'ACTIVE'
  AND j.tmCreate >= DATE_SUB(NOW(), INTERVAL ${N} DAY)
ORDER BY j.tmCreate DESC
```

### 查增资（INCREASE）明细

```sql
SELECT j.journalId, j.planId, j.amount / 100 AS amountYuan,
       j.tmCreate, p.businessId, p.funderAccount
FROM t_marketing_budget_journal j
LEFT JOIN t_marketing_budget_plan p ON j.planId = p.id
WHERE j.accountNo = '${资金账号}'
  AND j.tagType = 'INCREASE'
  AND j.tmCreate >= DATE_SUB(NOW(), INTERVAL ${N} DAY)
ORDER BY j.tmCreate DESC
```

## 数据示例

资金账号 **10040104001**（出资方 **34013465**），账户类型 `TICKET_FUND_ACCOUNT`：

- ACTIVE（冻结）：每笔 500 元/50,000 分，一个活动一笔
- INCREASE（增资）：每笔 100 元/10,000 分
- REFUND_INCREASE（退还）：小额 0.01~0.40 元不等