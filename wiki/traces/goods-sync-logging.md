---
title: t_sync_goods_info 同步链路的日志埋点（哪些会打日志、打在哪个类）
tags: [trace, activity-management, t_sync_goods_info, logging, MQ, sync]
created: 2026-11-23
updated: 2026-11-23
sources:
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/mq/listener/SupplyGoodsDataSyncListener.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/manager/GoodsDataSyncManager.java
---

## 问题

向表 `t_sync_goods_info` 同步商品数据时，会不会打印日志？想在日志里追某条 skuSn 的同步轨迹。

## 结论

**会打日志，但都在"消费/服务层"，不在真正写表的 insert/update 上。**

- 每条写入路径在**转换出待入库实体后、调用写库前**都有一行 `INFO` 打印整条 `SyncGoodsInfo` 实体（含 skuSn），可用来追同步轨迹。
- 真正的写库方法 `saveGoodsData`（`GoodsDataSyncManager.java:606`）**没有任何日志**——它只按 skuSn 判存：存在则 `updateBySkuSnSelective`、不存在则 `insert`，也不区分/打印"新增 or 更新"。

## 写入路径与对应日志（marketing-activity-management）

### 1. 供应链提报同步（topic `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`）

- 监听器 `SupplyGoodsDataSyncListener.onMessage:35` — INFO 打印原始 MQ 报文 `jsonMsg`（含 activityId/itemId/reportSpuSn，注意是 reportSpuSn 不是 skuSn）
- `GoodsDataSyncManager.syncSupplyGoodsData`：
  - `:125` **INFO「…商品提报信息变更，待入库数据，参数打印，syncGoodsInfo={}」** ← 关键，打印即将写入 t_sync_goods_info 的实体（含 skuSn）
  - `:95` WARN 消息对象为空；`:113` WARN 回查结果为空丢弃；`:119` WARN 回查信息异常丢弃；`:128` WARN 锁冲突；`:132` ERROR 异常
  - 之后 `:126` 调 `saveGoodsData`（无日志）

### 2. 商品线同步 / 初始化（`syncSaleGoodsData`，消息 GoodsDataSyncMsg）

- `:214` **INFO「…商品线商品信息变更/初始化消息，待入库数据，参数打印，syncGoodsInfo={}」** ← 同样打印待入库实体
- `:191` WARN 消息为空；`:202` WARN 反查（Redis）为空丢弃；`:217` WARN 锁冲突；`:221` ERROR 异常

### 3. 商品价格变更（`syncGoodsPriceChange`）

- 只按 skuSn 更新价格字段（`updatePriceData`），不重建整行
- `:154` INFO skuSn 不存在库中；`:160` INFO 价格信息不存在重试；`:174` WARN 锁冲突；`:178` ERROR；`:145` WARN 消息空

### 4. 初始化任务（ElasticJob，只发消息不直接写表）

- `supplyItemDataInitJob` / `goodsDataInitJob`：`:231/:251/:258/:268/:284/:301` INFO（开始/结束/开关/计数/待发送 eSkuSn）

### 写库动作本身

- `saveGoodsData`（`:606`）：存在判重用 `getSkuSnBySkuSns`，然后 `updateBySkuSnSelective` 或 `insert` —— **无 log**。

## 排查提示

- 追某 skuSn 的同步：在 marketing-activity-management 日志里按 `待入库数据`（INFO）筛，报文体里含 skuSn；供应链入口那行 `jsonMsg` 里只有 reportSpuSn，需回查对应 skuSn。
- 「待入库数据」是 INFO 级、且在写库前打印，因此即便后续 insert/update 失败（异常走 `:132`/`:221` ERROR），也能看到"本应写入"的数据。
- 丢弃类路径（`:113/:119/:202`）是 WARN，表示消息未落库。

## 相关页面

- [[wiki/traces/supply-chain-ops-sync-goods-sku-impact]] — 该 topic 的消费方与 goodsSku 影响
- [[wiki/traces/search-online-goods-empty-38273254]] — 查询侧用到的 t_sync_goods_info 字段
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
