---
title: 售卖时间变更会不会同步到 t_sync_goods_info（消费端行为）
tags: [trace, activity-management, t_sync_goods_info, 售卖时间, MQ, sync]
created: 2026-11-23
updated: 2026-11-23
sources:
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/listener/SupplyGoodsDataSyncListener.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/listener/ItemOperateSyncMarketingConsumer.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/listener/ItemPriceChangeListener.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/manager/GoodsDataSyncManager.java
  - marketing-activity-management/marketing-management-dal/src/main/resources/mapper/SyncGoodsInfoMapper.xml
---

## 问题

更改"售卖时间"后，我们（活动管理中心）这边会不会同步更新 `t_sync_goods_info`？

## 结论

**会同步——前提是源系统（供应链/活动平台）发了对应的商品变更消息。** 我们这侧是被动消费：收到消息就**回查源系统取最新快照、整行覆盖**，售卖时间（`tmBuyStart/End`）和展示时间（`tmDisplayStart/End`）都在同步字段里。

要点：
- 消费端**不做时间计算**，时间的值来自消息里的键（`reportSpuSn` / `externalSkuSn`）**回查源系统**拿到的当前档期信息。所以"消息一到，时间即为最新"。
- 触发条件（改售卖时间时源端是否发消息）**不在本仓库**——生产端在供应链/商品平台（如 product-schedule 等），需与源头系统按 topic 确认。
- 若源端改时间**没有**发这三个商品 topic 之一，则 `t_sync_goods_info` 保持旧值，不会更新。

## 会写 `t_sync_goods_info` 的三条消息路径（marketing-activity-management）

| 路径 | topic / 监听器 | 是否带时间 |
|---|---|---|
| 供应链提报信息变更 | `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC` → `SupplyGoodsDataSyncListener` → `syncSupplyGoodsData` | **是**：回查 `queryProductReportDetail` 后 `supplyGoodsInfo2Entity` 写 `tmBuyStart/End`、`tmDisplayStart/End`（来自 `scheduleInfo`） |
| 活动平台商品变更 | `MARKETING_ACTIVITY_PLATFORM_ITEM_OPERATE_TOPIC` → `ItemOperateSyncMarketingConsumer`（beanId `actManageGoodsDataSync` → `GoodsDataSyncImpl`） | **是**：`DELETE_SKUSN` 标记删除；其它操作走 `syncSaleGoodsData` → `saleGoodsInfo2Entity` 写 `tmBuyStart/End`、`tmDisplayStart/End` |
| 商品价格变更 | `ITEM_PRICE_CHANGE_TOPIC` → `ItemPriceChangeListener` → `syncGoodsPriceChange` | **否**：仅 `updatePriceData` 更新 saleAmt/supplyAmt/perCommission/perServiceAmt/marketAmt/deposit，**不含时间** |

> 注：`MARKETING_ACTIVITY_PLATFORM_ITEM_OPERATE_TOPIC` 在 megrez 也有一个消费者（`MARKETING_SUBMISSION_ITEM_OPERATE_GROUP`），与本系统的商品同步不是同一作用对象。

## 写库行为

- `GoodsDataSyncManager.saveGoodsData`（`:606`）：按 skuSn 判存 → `updateBySkuSnSelective`（存在）或 `insert`（不存在）。
- `updateBySkuSnSelective` 对时间列是"非空才更新"：`tmBuyStart/tmBuyEnd/tmDisplayStart/tmDisplayEnd` 在 update 集合内（`SyncGoodsInfoMapper.xml:180-191`）。回查快照有值则覆盖。
- 该写库方法本身**不打日志**；同步轨迹看消费层 INFO「待入库数据…」（见 [[wiki/traces/goods-sync-logging]]）。

## 排查提示

- 若怀疑某商品 `t_sync_goods_info` 里售卖/展示时间是旧值：先看活动管理中心是否有对应变更消息到达（`待入库数据` INFO），再看源系统是否真的发过消息。
- 价格变更不会刷新时间——仅有价格 topic 不足以更新售卖时间。

## 相关页面

- [[wiki/traces/goods-sync-logging]] — 同步链路日志埋点
- [[wiki/traces/supply-chain-ops-sync-goods-sku-impact]] — 供应链 topic 消费方
- [[wiki/traces/search-online-goods-empty-38273254]] — 查询侧按展示时间过滤（时间不匹配导致搜不到）
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
