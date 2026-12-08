---
title: t_sync_goods_info 的售卖/展示时间字段来源（镜像自源系统档期）
tags: [trace, activity-management, t_sync_goods_info, 售卖时间, 字段来源, sync]
created: 2026-11-23
updated: 2026-11-23
sources:
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/manager/GoodsDataSyncManager.java
  - marketing-activity-management/marketing-management-integration/src/main/java/com/frxs/marketing/management/integration/item/PromotionClient.java
---

## 问题

`t_sync_goods_info` 表里的售卖时间（`tmBuyStart/tmBuyEnd`）和展示时间（`tmDisplayStart/tmDisplayEnd`）是从哪来的？

## 结论

**不是本系统产生的，是从源系统"回查—镜像"落库的。** 本系统（活动管理中心）只做同步搬运，权威源在**供应链**（V3 提报商品）和**商品线/活动平台**（商品线活动商品）。时间值是消息到达时**用消息里的键回查源系统**拿到的当前档期信息，不是消息体里直接带的。

## 字段 → 来源

| `t_sync_goods_info` 字段 | 含义 | 来源 |
|---|---|---|
| `tmBuyStart` / `tmBuyEnd` | 售卖开始/结束时间 | 源商品**档期**的售卖时间 |
| `tmDisplayStart` / `tmDisplayEnd` | 商品展示开始/结束时间 | 源商品**档期**的展示时间 |

## 两条写入路径与取值位置（marketing-activity-management，`GoodsDataSyncManager`）

**① 供应链路径（version=V3）** `supplyGoodsInfo2Entity`（`:317`）
- 时间取 `supplyGoodsInfo.getScheduleInfo()`（`ProductReportScheduleDto`）的 `tmBuyStart/End`、`tmDisplayStart/End`（`:384-389`）
- 数据来自 `promotionClient.queryProductReportDetail`（`:111`）→ `productReportQueryFacade.queryProductReportDetail`（`PromotionClient.java:106`，注释"查询提报商品详情-供应链"）

**② 商品线路径** `saleGoodsInfo2Entity`（`:456`）
- 时间取 `saleGoodsParam.getTmBuyStart/End()`、`getTmDisplayStart/End()`（`:479-482`）
- 数据来自 `promotionClient.queryActivityProductDetailByEskuSns`（`:200`）→ `itemSaleQueryFacade.queryActivityProductDetailByEskuSns`（`PromotionClient.java:138`，注释"查询商品线skuSn，Redis查询"）

两条都会在写库前打 INFO「待入库数据，参数打印，syncGoodsInfo=…」（见 [[wiki/traces/goods-sync-logging]]）。

## 触发方式（消息驱动）

- 只有收到商品变更消息才回查重刷，时间才会更新：`SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`（走①）、`MARKETING_ACTIVITY_PLATFORM_ITEM_OPERATE_TOPIC`（走②，`DELETE_SKUSN` 除外）。
- `ITEM_PRICE_CHANGE_TOPIC`（价格变更）只改金额字段，**不碰时间**。
- 详见 [[wiki/traces/goods-sale-time-sync]]。

## 推论

- 表里的时间是源系统档期的**快照**；源端改了但若没发消息，这里就是旧值（见 [[wiki/traces/goods-sale-time-change-not-received-38273254]] 实例）。
- 想追某个商品时间的来源，就看它 `version`：`V3` → 供应链档期；否则 → 商品线活动商品档期。`reportScheduleId` 指向提报档期（如 038273254 的 559）。

## 相关页面

- [[wiki/traces/goods-sale-time-sync]] — 售卖时间变更的同步机制
- [[wiki/traces/goods-sale-time-change-not-received-38273254]] — 改时间未同步的排查实例
- [[wiki/traces/goods-sync-logging]] — 同步日志埋点
- [[wiki/traces/supply-chain-ops-sync-goods-sku-impact]] — 供应链 topic 消费方
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
