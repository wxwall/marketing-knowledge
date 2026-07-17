---
title: 追加出资批量性能优化需求
tags: [synthesis, megrez, tool-activity, performance, batch]
created: 2026-06-25
updated: 2026-06-25
sources: []
---

## 1. 背景

运营人员在营销活动中进行追加出资操作时，如果一次性追加的 SKU 数量较大（数千条），接口响应极慢，甚至超时。

## 2. 问题根因

### 2.1 `appendActivityFundDetail` 中的循环调用

追加出资入口为 megrez 的 `SubmissionServiceImpl.appendActivityFundDetail()`。当工具已创建时（`else` 分支），代码按 rowIndex 分组后**逐行循环处理**，每行包含两次调用：

- `appendToolFunds(batchList)` — 经过 4 次 Dubbo RPC（megrez → marketing-activity → marketing-tool-activity → marketing-funds）
- `saveSubmissionFund()` — 覆盖写入 bidding 系统的 marketing_fund_info/marketing_fund_detail 表

N 个 rowIndex 产生 N 次循环，每次 5 次顺序 RPC，N=1000 时约 5000 次 Dubbo 调用。

### 2.2 `saveSubmissionFund` 数据量 O(N²)

循环内 `fundDTO.getFundDetailList().addAll(batchList)` 导致写入数据逐轮膨胀：
- 第 1 次写入 N 行
- 第 2 次写入 2N 行
- 第 K 次写入 K×N 行

而 `saveSubmissionFund` 是"先删后增"的覆盖写入，总数据量随循环次数平方增长。

### 2.3 与下游实际能力脱节

代码注释"工具侧不支持批量追加"与实际下游代码不符：marketing-tool-activity 的 `appendBearerAndFunds` 完全支持一次性处理多条数据（`buildToolFundBusinessList` 将所有入参合并、`appendBudgetRate` 的 `Set<BudgetConfigDTO>` 天然支持多配置、`saveBatchFundBusiness` 批量 insert）。

## 3. 优化方案

### 3.1 方案一：移出 `saveSubmissionFund` + 合并 `appendToolFunds`（推荐）

将 `else` 分支的循环改为无循环结构：

- **`appendToolFunds` 一次性调用**：将所有追加明细（所有 rowIndex）合并到一次调用中传给工具侧。下游 `appendBearerAndFunds` 已支持批量处理。
- **`saveSubmissionFund` 移出循环**：所有追加明细合并到 fundDTO 后，只在循环外调用一次覆盖写入。

改动范围：仅修改 `SubmissionServiceImpl.appendActivityFundDetail()` 约 10 行代码，不涉及下游接口变更。

### 3.2 方案二：仅移出 `saveSubmissionFund`（保守）

保留 rowIndex 循环，`appendToolFunds` 仍逐行调用，但 `saveSubmissionFund` 移出循环只调用一次。

效果：将 O(N²) 降为 O(N)，但仍保留 N 次 RPC（N=1000 时 ~1000 次）。作为过渡方案。

### 3.3 方案三：保留循环但加入并行

如果逐 rowIndex 调用有不可消除的业务原因（如部分 rowIndex 失败不影响其他），可在循环内使用 `CompletableFuture` 或线程池并行调用 `appendToolFunds`，再将 `saveSubmissionFund` 移出循环。

## 4. 效果预估

以 1000 个 SKU 为例：

| 指标 | 当前 | 方案一 | 方案二 |
|------|------|--------|--------|
| appendToolFunds 调用次数 | 1000 | 1 | 1000 |
| saveSubmissionFund 调用次数 | 1000 | 1 | 1 |
| Dubbo 总调用次数 | ~5000 | ~5 | ~4001 |
| 预估耗时 | ~12 分钟 | ~1 秒 | ~2 分钟 |

## 5. 影响范围

| 系统 | 影响 |
|------|------|
| marketing-megrez | `SubmissionServiceImpl.appendActivityFundDetail()` 约 10 行代码修改 |
| marketing-activity | 无变更 |
| marketing-tool-activity | 无变更 |
| marketing-funds | 无变更 |
| 招商/bidding | 无变更 |

## 6. 风险与注意事项

1. **排重检查无冲突**：`appendActivityFundDetail` 入口已校验追加 SKU 不重复（不在现有出资明细中、不在活动商品列表中），合批后 marketing-activity 侧的 `isExists` 排重检查仍能通过。
2. **事务一致性**：当前逐行调用时，某行失败不影响其他行。合批后变为"全有或全无"。方案三（并行）可保留部分失败的隔离性。
3. **业务锁**：`appendActivityFundDetail` 有 `@DistributedLock`（SECOND_CHECK_LOCK_KEY），`appendBearerAndFunds` 内有 Redis 锁，合批后锁范围不变。
4. **回滚**：此优化不涉及接口协议变更，仅内部逻辑重组，可随时回退。

## 7. 测试要点

- [ ] 1000+ SKU 追加出资的响应时间（预期 < 5s）
- [ ] 追加出资后导出出资信息正确性
- [ ] 追加出资后算价（BudgetRateConfigManager.queryBudgetRate）正确性
- [ ] 兴站 SKU 追加出资逻辑（appendXzSkuSnFund）不受影响
- [ ] nonCreateTool 分支（工具未创建）不受影响
- [ ] 并发追加出资（同一活动多人操作）不产生脏数据
