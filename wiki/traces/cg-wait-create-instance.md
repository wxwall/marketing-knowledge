---
title: CG 常规活动 WAIT_CREATE 实例排查（260605143855）
tags: [trace, megrez, activity, cg, wait_create, search_terms, real-case]
created: 2026-06-08
updated: 2026-06-08
---

## 背景

提报活动 `260605143855`（鲜粽抢先享）复审通过后，营销工具未创建。运营反馈需要排查原因。

## 排查路径

### 第 1 步：查 marketing-activity 侧同步状态

**库**: `frxs_marketing_node`（实例 150）
**表**: `t_activity_submission`

| 字段 | 值 | 说明 |
|------|----|------|
| `submissionActivityCode` | 260605143855 | 提报活动编码 |
| `submissionBusinessStatus` | SECOND_CHECK_PASS | 提报侧已复审通过 |
| `submissionActivityType` | CG | 常规活动 |
| `activityType` | HOT_WORLD | 玩法类型 |
| `businessStatus` | **WAIT_CREATE** | 营销玩法待创建 |
| `activityCode` | null | 活动编码未生成，说明 Instance 未创建 |

`businessStatus=WAIT_CREATE` 说明 marketing-activity 收到了提报的同步 MQ，但未完成创建。

### 第 2 步：查 megrez 侧搜推词设置

**库**: `frxs_marketing_megrez`（实例 488）
**表**: `t_submission_activity`

| 字段 | 值 |
|------|----|
| `id` | 1373292 |
| `hasSearchTerms` | **0** |

确认活动**没有设置搜推词**。

## 根因

CG 常规活动在 `CgImpl.processSecondAudit()` 中有分支判断：

- `hasSearchTerms > 0` → 创建并激活 `HOT_WORLD` Instance，`businessStatus = ACTIVATED`
- `hasSearchTerms = 0` → **不创建 Instance**，`businessStatus = WAIT_CREATE`

该活动 `hasSearchTerms = 0`，走了无搜推词分支，所以营销工具未被创建。

## 解决路径

在 megrez 运营后台给活动添加搜推词 → 触发 `SEARCH_TERMS_CHANGE` MQ → marketing-activity 消费后自动调用 `CgImpl.hotWorldChangeSync()` → 走 `processSecondAudit()` 带搜推词分支 → 创建 Instance → 创建营销工具。

## 相关

- [[wiki/traces/cg-wait-create|cg-wait-create]] — CG WAIT_CREATE 状态原理解析
- [[wiki/traces/submission-sync-to-activity|submission-sync-to-activity]] — 提报复审同步通用流程
- [[wiki/traces/submission-to-tool-mapping|submission-to-tool-mapping]] — 提报活动→工具 ID 映射查询
