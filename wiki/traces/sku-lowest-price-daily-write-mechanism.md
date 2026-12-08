---
title: t_sku_lowest_price_daily 的写入机制（消息驱动，非定时任务）
tags: [trace, marketing-price, t_sku_lowest_price_daily, 券后价, MQ]
created: 2026-11-28
updated: 2026-11-28
sources:
  - marketing-price/marketing-price-service-impl/src/main/java/com/frxs/marketing/price/service/mq/listener/ProductInfoListener.java
  - marketing-price/marketing-price-service-impl/src/main/java/com/frxs/marketing/price/service/impl/LowestProductPriceServiceImpl.java
  - marketing-price/marketing-price-service-impl/src/main/java/com/frxs/marketing/price/service/support/SkuLowestPriceSupport.java
  - marketing-price/marketing-price-service-impl/src/main/java/com/frxs/marketing/price/service/constants/RocketMqConstant.java
  - marketing-price/marketing-price-facade-impl/src/main/java/com/frxs/marketing/price/facade/impl/LowestProductPriceFacadeImpl.java
---

## 问题

`t_sku_lowest_price_daily` 在 marketing-price 里是不是定时任务跑出来的？多久跑一次？

## 结论

**不是 marketing-price 里的定时任务。** 这张表是**消息驱动**的——写入只有一个入口：消费 RocketMQ 主题 `PORTAL_PRODUCT_INFO_ETL` 的消息。

- 每来一条商品消息 → 针对该 SKU 重算一次券后价 → 写/更新**当天**（`dt` = 计算当时业务日）的记录。
- 所以刷新节奏 = **消息到达频率**，没有固定的"每天几点跑一次"；同一天内会随消息不断被刷新为当天最低价。

**关于"多久跑一次"：** marketing-price 侧不存在调度周期；即使上游 `PORTAL_PRODUCT_INFO_ETL` 是定时生产的，其生产端也不在本仓库（marketing-price 及 demo 下 portal-common / promotion-datasyn / batch / task 等模块均未找到该 topic 的生产者）。要确认固定周期，需看**上游商品门户 ETL 系统**的调度配置。

## 写入链路

```
[上游生产方: 商品门户 ETL —— 不在本仓库]
        │ 发消息 topic = PORTAL_PRODUCT_INFO_ETL
        ▼
ProductInfoListener (营销价格侧消费)
   @MqConsumer(group = PORTAL_PRODUCT_INFO_ETL_MARKETING_PRICE_GROUP,
               topic = PORTAL_PRODUCT_INFO_ETL)
        ▼
LowestProductPriceService.recordDiscountPrice
        ▼
SkuLowestPriceSupport.saveRecord / updateRecord
   （插入/更新 t_sku_lowest_price_daily + t_sku_lowest_price_journal）
```

## 明细

- **写入逻辑**（`LowestProductPriceServiceImpl.recordDiscountPrice`）：按 `skuSn + dt + saleAreaId` 查当天记录——
  - 无记录 → insert：同时写 `t_sku_lowest_price_daily`（最低/最后售价、最低/最后券后价、可用券 JSON）与 `t_sku_lowest_price_journal`（本次计算快照流水）。
  - 已有记录 → 比较 `salePrice` / `discountsPrice`：更低才更新 `lowestSalePrice` / `lowestDiscountsPrice`；`last*` 与 `availableTicket` 随最新一次刷新、`version` 自增。
- **`dt` 语义**：取计算当时业务日（`AccountUtil.format(tmCurrent)`），即"当天"，故同一 SKU 每天一条、日内反复更新。
- **唯一写入入口**：全模块内 `recordDiscountPrice` 的调用方**只有** `ProductInfoListener`；Dubbo Facade（`LowestProductPriceFacadeImpl`）只暴露查询方法 `getSingleDiscountSkuSn`，**不暴露写入** → 没有"外部调度通过 RPC 触发写入"的通道。
- **无定时框架痕迹**：marketing-price 内搜索 `@Scheduled` / ElasticJob / xxl-job / quartz / 定时线程池 均无命中。
- **表的读取用途**：`getSingleDiscountSkuSn` 按区域 + 当天查 SKU 列表；券后价/可用券明细查询另见 [[wiki/traces/sku-price-service-coupon-query]]。

## 排查提示

- 若怀疑某 SKU 当天最低价"没更新"：先确认营销价格侧是否收到了该 SKU 的 `PORTAL_PRODUCT_INFO_ETL` 消息（本仓库看不到生产端行为，需与上游门户 ETL 确认是否发出）。
- 该表**没有自带调度任务**——找不到定时任务是对的，不要据此判断表"停更"。
- 表按天增量（`dt` 分区式），当天数据来自当天消息的累积更新，不是某一次快照。

## 相关页面

- [[wiki/traces/sku-price-service-coupon-query]] — 用该表 + journal 查 SKU 券后价与可用券
- [[wiki/entities/marketing-price|marketing-price]] — 商品券后价展示系统
- [[wiki/traces/goods-sync-logging]] — 对比：另一套"被动消费消息落库"链路（t_sync_goods_info）
