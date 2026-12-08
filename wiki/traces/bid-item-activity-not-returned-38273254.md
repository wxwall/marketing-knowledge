---
title: 按 SKU 查招商活动信息返回空 — 038273254 无报名记录（非数据权限）
tags: [trace, marketing-bidding, queryItemActivityInfo, data-permission, NEW_PRODUCT_CHANNEL]
created: 2026-11-23
updated: 2026-11-23
sources:
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/service/impl/BidInviteItemServiceImpl.java
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/manager/BidInviteItemManager.java
  - marketing-bidding/marketing-bidding-dal/src/main/resources/mapper/BidInviteItemMapper.xml
  - 线上库: marketing_bid_invite (polarDB 488)
---

## 问题

运营【饶心仪】在「30G」搜索商品时，skuSn `038273254` 查不到（同批的 `038273176` 能查到）。怀疑是数据权限问题。
Track 日志 traceId `6b03a1cda4b92f2bbe677a2aea9ddda6`（2026-11-23 10:15:41）显示调用 `BidInviteItemServiceImpl.queryItemActivityInfo`，入参 skuSns=[`038273254`,`038273176`]，耗时 3ms。

## 结论

**不是数据权限问题。**

1. 该查询的 SQL **没有任何数据权限过滤**（无 KylinSubType、无按用户可查区域/子类型的 IN 条件）。只过滤三件事：商品状态 `status='PASSED'` + 档期开始时间 `scheduleStartTime` 落在查询区间内 + `skuSn` 命中。
2. `038273254` 在招商商品表 `t_activity_bid_invite_item` 里**一条记录都没有**（不限状态、不限日期均为 0 条），历史表 `t_activity_bid_invite_item_history` 也为 0 条 → 该商品从未进入过任何招商活动报名，自然查不出来。
3. 对照 `038273176`：有 **14 条 PASSED** 记录，挂在饶心仪自己创建的两个新品频道（NEW_PRODUCT_CHANNEL）活动下——「一口尝鲜」(code 202610128915, id 1104982)、「宝藏新品福利券」(code 202610223071, id 1107484)，所以能返回。

## 代码链路

- 入口 `BidInviteItemFacadeImpl.java:33` → 委托 `BidInviteItemServiceImpl.queryItemActivityInfo`（`BidInviteItemServiceImpl.java:1275`）
- 打印入参（:1278）→ 调 `bidInviteItemManager.queryItemActivityList`（:1281）→ 结果为空则直接返回空集合（:1282-1284）→ 末尾只打印耗时（:1313），**日志不打印查询结果**
- Manager `BidInviteItemManager.java:1374` 只做 request→DTO 映射后转 Mapper，无权限逻辑
- SQL `BidInviteItemMapper.xml:754`：`t_activity_bid_invite_item` a、`t_activity_bid_invite_activity_information` d、`t_activity_bid_invite` c 三表关联

## 数据核实（2026-11-23 线上实测）

| skuSn | t_activity_bid_invite_item 记录数 | 状态 |
|---|---|---|
| 038273254 | **0**（主表）/ 0（history） | 无 |
| 038273176 | 14 | 全部 PASSED |

- 两商品均在活动管理中心 `t_sync_goods_info`（goods 同步，version=V3，2026-11-17 建，供应商 0015461 林结巴），但「在 goods 同步表」≠「已报名招商活动」。
- 两商品在提报表 `frxs_marketing_megrez.t_submission_activity_item` 均无记录 → 不是走提报，`038273176` 的报名来自新品频道（NEW_PRODUCT_CHANNEL）招商。
- 复现：按日志入参区间（tmStart 2026-11-23）查 SQL，只返回 `038273176` 的 12 条，`038273254` 0 条。

## 提示 / 下一步

- `038273254` 从未被报名进任何招商活动。若运营认为"本应能搜到"，需确认它是否真的被加进了目标活动（报名保存是否成功）——当前主表、历史表、提报表均无痕迹，说明报名动作没有落库。
- 与 2026-07-11「平价菜场福利券」看不到自己活动的问题不同：那是 `BidInviteServiceImpl.list()` 有 Kylin 子类型权限过滤；本接口 `queryItemActivityInfo` 无权限过滤，不能用权限解释。

## 相关页面

- [[wiki/traces/bid-invite-data-permission-filter]] — 招商列表数据权限过滤（相反结论：列表查询才有权限过滤）
- [[wiki/traces/submission-business-type]] — BusinessSubTypeEnum（NEW_PRODUCT_CHANNEL 等）
- [[wiki/entities/marketing-bidding]] — 招商系统
