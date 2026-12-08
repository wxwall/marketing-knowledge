---
title: 提报活动出资明细查询（activityCode → t_marketing_fund_info/detail）
tags: [trace, megrez, bidding, fund, table-source]
created: 2026-10-14
updated: 2026-10-14
---

## 问题

给定提报活动 code，如何查它的出资明细（谁出资、按什么维度、各出资方比例）？

## 结论

提报活动出资数据**不落在 megrez 主表**，而是存在**招商（bidding）库 `marketing_bid_invite`** 的两张表，按 `instanceId + instanceType` 关联：

| 表 | 库 | 用途 |
|----|----|------|
| t_submission_activity | frxs_marketing_megrez（polarDB 488） | 提报活动主体，`activityCode` 唯一键 |
| t_marketing_fund_info | marketing_bid_invite（488） | 出资主表：`instanceId`=提报活动 id，`instanceType`='SUBMISSION'，`fundType` 出资模式 |
| t_marketing_fund_detail | marketing_bid_invite（488） | 出资明细：`fundInfoId`→主表 id，`rowIndex`=SKU 序号，`fundKey`=出资方，`fundValue`=比例，`skuSn`=SKU |

## 查询链路

```
activityCode → t_submission_activity.id
  → t_marketing_fund_info WHERE instanceId=<活动id> AND instanceType='SUBMISSION'
  → t_marketing_fund_detail WHERE fundInfoId=<主表id>
```

## 关键点

- **出资模式 `fundType`**：ALL_SAME（所有供应商同比例）/ NOT_ALL_SAME / GOODS_RATE_BEARER（按 SKU 维度，最常见于 DUO_PQ 多品活动）
- **明细按 SKU 展开**：GOODS_RATE_BEARER 模式下每个 SKU 一行 `rowIndex`，同一 SKU 可有多行（如 VENDOR 100% 或 XBSQ_SPYYB 100% + VENDOR 0%）
- **出资方 key（fundKey）**：VENDOR（供应商）、XBSQ_SPYYB（商品运营部通道，非 DefaultFundKeyEnum 记录值，含义按 SPYYB 后缀推断）、以及 [[wiki/entities/marketing-megrez|marketing-megrez]] 记录的 HEADQUARTERS/PROVINCES/BWXD 等
- **付款状态**：主表 `paidFlag` 与活动表 `isPaid` 是否已收款
- 注意 `rowIndex`+`fundKey` 组合代表一个出资分配，同 SKU 多行时比例加总应 = 100

## 实例（2026-10-14 核查）

活动 `261012361485`（零食果饮日，DUO_PQ，区域 101，活动日 10-12，提交人 毛亚迪，状态 WAIT_SUBMIT_RD）：
- fundInfo.id=1734615，fundType=GOODS_RATE_BEARER，已收款=否
- 75 个 SKU：50 个 VENDOR 100%；25 个 XBSQ_SPYYB 100%（VENDOR 0%）
- 全部为 100%/0% 固定比例，无按比例拆分

## 注意

- 活动 code 可能漏位（如 261012361485 与 261012361850 并存），查不到时先 `LIKE '%code%'` 确认
- 本链路只覆盖**提报活动**；招商（bidding）计划走 `instanceId`=计划 id / `instanceType`=BID 侧
- **后加商品无出资坑**：出资快照在创建时生成（fund_info.tmCreate），此后才加入活动的商品（t_submission_activity_item 晚于快照时间）不会自动补出资记录——表现为"活动里有商品但 fund_detail 无对应 skuSn 记录"，且 editSwitch=0 后出资不可改。核查好物无出资时先比对这两个时间。
- **追加出资失败排查方法**（2026-10-12 实战，零食果饮日 261012361485）：
  - 判定是否落库：看 `t_marketing_fund_info.tmSmp`（带 ON UPDATE CURRENT_TIMESTAMP）与 `updateUsername`。追加发生在固定时间而两者未变 ⇒ **追加从未写入**。
  - 追加在 megrez `SubmissionServiceImpl.appendActivityFundDetail`（只打"追加出资参数打印"INFO），最终写库在 bidding 侧 saveSubmissionFund；megrez 只有参数打印、bidding/工具侧无落库日志、无 ERROR ⇒ 追加在校验阶段被拒。
  - 已见失败根因：**追加出资发生在商品绑定（temporaryBindItem / item 落库）之前**，排重校验要求追加 SKU 已在活动商品列表中 ⇒ 直接返回不改库。商品绑定后重试追加即可。

## 相关页面

- [[wiki/entities/marketing-megrez|marketing-megrez]] — 出资模式 / 出资方键值体系
- [[wiki/traces/non-vendor-fund-ratio-validation|non-vendor-fund-ratio-validation]] — 非供应商出资比例 ≥1% 校验（VENDOR 可为 0）
- [[wiki/traces/sku-submission-tool-mapping|sku-submission-tool-mapping]] — 按 SKU 查提报活动及工具 ID