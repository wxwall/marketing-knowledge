---
title: 招商选品搜索 searchOnlineGoods 返回空 — skuSet 用错列 + 展示时间不匹配（038273254）
tags: [trace, marketing-bidding, searchOnlineGoods, activity-management, skuSet, tmDisplay, 选品]
created: 2026-11-23
updated: 2026-11-23
sources:
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/service/impl/BidInviteItemServiceImpl.java
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/manager/ExternalGoodsManager.java
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/mapstruct/GoodsSearchMapStruct.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/service/impl/ActivityGoodsServiceImpl.java
  - marketing-activity-management/marketing-management-dal/src/main/resources/mapper/SyncGoodsInfoMapper.xml
  - 线上库: marketing_activity_manage (polarDB 488)
---

## 问题

招商「选品/在线商品」搜索接口 `POST /bidding/bid/invite/searchOnlineGoods`，skuSn `038273254` 查不到数据。请求关键参数：skuSet=["038273254"]、saleRegion=101、tmDisplayStart/End=2026-11-23 全天、bidInviteId=1107484、actInfoId=1607536、dataStatusList 含 CONFIRMING。

注意：此接口与 [[wiki/traces/bid-item-activity-not-returned-38273254]] 的 `queryItemActivityInfo` 不是同一个——本接口查的是**可选品池（统合商品 `t_sync_goods_info`）**，不是"已报名"。

## 结论

**不是数据权限。** 是本请求自身有两个硬性不匹配，任一都足以让结果为空：

1. **`skuSet` 用错列**：后端 `skuSet` 对应商铺 `sku`（总部SKU）列，而 `038273254` 是 **skuSn**（其总部SKU为 `500942770`）。`WHERE sku='038273254'` → 0 条；`WHERE skuSn='038273254'` → 1 条。要按 skuSn 搜应传 `skuSns`（后端映射到 `skuSn` 列）。
2. **商品展示时间不落在查询窗口**：查询用"展示期与窗口重叠"过滤，窗口=2026-11-23。该商品展示期是 **2026-11-20**，不重叠 → 被过滤。（对照 038273176 展示期 11-25，同样不重叠）

## 调用链（结合代码）

- `BidInviteItemController.searchOnlineGoods` → `BidInviteItemServiceImpl.searchOnlineGoods:184` → `mergeCategory`（把招商配置的品类与请求品类取交集）
- → `ExternalGoodsManager.queryScheduleItem:345`：取招商区域 `t_activity_bid_invite_region.secondSaleRegionCode` 作为 operateAreaIds；`onlineGoodsSearchRequestConvert:150` 设 includeVersion=V3
- → `GoodsClient.queryGoodsPageData` → 活动管理中心 `ActivityGoodsFacade.queryGoodsPageData` → `ActivityGoodsServiceImpl.queryGoodsPageData:44` → `requestConvertQueryDTO:116`（同名字段直转）
- → SQL `SyncGoodsInfoMapper.xml` `page_query_where`，最终作用于 `t_sync_goods_info`

## 请求字段 → 实际过滤（映射关系）

`GoodsSearchMapStruct.request2Request(SearchOnlineGoodsRequest)`（marketing-bidding）：
- `skuSns` → `skuSnSet`（→ SQL `skuSn in`，第 374 行）—— **本次请求未传**
- `skuSet` → `skuSet`（同名自动映射 → SQL `sku in`，第 380 行，总部SKU列）—— 本次传的是 skuSn 值
- `goodsSku` → `sku`；`categoryList/secondCategoryList` → `firstCategoryIds/secondCategoryIds`；`saleRegion` → `areaId`；`secondSaleRegionCodes` → `operateAreaIds`
- `tmDisplayStart/End` 同名直接透传 → SQL `tmDisplayStart <= 查询End AND tmDisplayEnd >= 查询Start`（第 434 行，重叠语义）
- `dataStatusList` → `dataStatus in (...)`（第 425 行）；`includeVersion=V3` → `version='V3'`（第 443 行）

## 数据核实（2026-11-23 线上实测）

| 检查 | 结果 |
|---|---|
| `WHERE sku='038273254'` | 0 条 |
| `WHERE skuSn='038273254'` | 1 条（总部SKU=500942770） |
| 038273254 展示期 vs 窗口 11-23 重叠 | 否（展示期 11-20） |
| 038273176 展示期 vs 窗口 11-23 重叠 | 否（展示期 11-25） |

其余条件均满足（非排除原因）：品类 645「08佐餐食材」在招商已配品类内；operateAreaIds=101002 与招商区域配置一致；saleRegion=101 一致；dataStatus=CONFIRMING 在请求名单内；version=V3 一致。

> 另有一层"类目/经营单元数据权限"（`processCategoryPermissionAndReturnFalseIfNotNeedQueryDb`，受 Apollo `enableCategoryPermission` 控制，默认关），若线上开启需另查；但它不影响上面两个硬性不匹配的结论。

## 复现 / 修正建议

- 按 skuSn 搜索：把 `skuSet` 换成 `skuSns`（传 `038273254`）；或继续用 `skuSet` 但传总部SKU `500942770`。
- 时间窗：把 `tmDisplayStart/End` 调整为覆盖该商品展示期（11-20）；或确认该商品是否应重新提报到 11-23 档期。

## 相关页面

- [[wiki/traces/bid-item-activity-not-returned-38273254]] — 同一商品/运营的另一接口 `queryItemActivityInfo`（已报名查询）
- [[wiki/traces/supply-chain-ops-sync-goods-sku-impact]] — `t_sync_goods_info.sku`（总部SKU）与 skuSn 的区别及下游影响
- [[wiki/entities/marketing-activity-management]] — 活动管理中心（统合商品查询）
