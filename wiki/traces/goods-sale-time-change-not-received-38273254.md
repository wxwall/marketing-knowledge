---
title: 038273254 改售卖时间后未同步 — 排查结论：未收到变更消息（非处理异常）
tags: [trace, marketing-activity-management, t_sync_goods_info, MQ, 售卖时间, 未收到消息]
created: 2026-11-23
updated: 2026-11-23
sources:
  - 线上库: marketing_activity_manage (polarDB 488)
  - 线上库: marketing_bid_invite (polarDB 488)
  - Track 日志: businessLine-95:marketing-activity-management
  - Track 日志: businessLine-95:marketing-megrez
---

## 问题

运营在**其他系统**更新了 skuSn `038273254` 的售卖时间后，我们这边（`t_sync_goods_info`）没有同步。要判断：是"没收到消息"还是"收到了但处理出问题"。

## 结论

**没收到消息。** 我们这侧从消费入口到写库，全链路都没有该商品（skuSn 或 spuSn）的任何日志；`t_sync_goods_info` 也没被重写。不是我们处理出错。

## 证据

### 1. 数据未更新

`t_sync_goods_info` 中 `038273254`：`tmBuyStart/End`、`tmDisplayStart/End` 仍是 `2026-11-20`，**`tmSmp = 2026-11-18 16:50:01`**（最后修改时间是 11-18，今天没被动过）。对照其 `spuSn = 20261117110374101259613`、`reportScheduleId = 559`。

### 2. 消费日志：全窗口为空（2026-11-23 10:00~14:30，逐小时排查）

| 检索（activity-management） | 命中 |
|---|---|
| message=skusn `038273254`（INFO） | 仅 18 条，且**全部是 `ActivityGoodsServiceImpl.queryGoodsPageData` 搜索请求**日志（10:17/10:31/10:36~10:38），**无一条同步消费日志** |
| message=`待入库数据 038273254`（INFO） | 0 |
| message=spuSn `20261117110374101259613`（INFO） | 0（全部窗口） |
| message=spuSn `20261117110374101259613`（WARN） | 0 |
| message=spuSn `20261117110374101259613`（ERROR） | 0 |
| message=`商品变更 038273254`（活动平台 item-operate 路径） | 0 |
| megrez 同 skuSn / 同 spuSn（INFO） | 0 |

### 3. 消费者是健康的（排除"整体停摆"）

同期 activity-management 的「待入库数据」类同步日志量很大：10:00-11:00、11:00-11:30、12:00-12:30、13:30-14:00、14:00-14:30 各数百~数千条 → 商品同步消费者在正常跑，只是**没有这一条**。

## 判定逻辑（为什么能确定"没收到"）

只要能进到我们的消费链路，必然至少留下一条日志：
- 收到消息：入口 `SupplyGoodsDataSyncListener.onMessage` 必打 INFO `jsonMsg`（含 **reportSpuSn**）；商品线路径 `ItemOperateSyncMarketingConsumer` 也必打「活动平台商品变更消息…message」（含 skuSn/beanId）。
- 走到写库：`syncSupplyGoodsData` / `syncSaleGoodsData` 必打 INFO「待入库数据…syncGoodsInfo=…」（含 **skuSn**）。
- 中途丢弃：回查为空/异常必打 WARN（含 reportSpuSn）；锁冲突 WARN。

以上三类（按 skuSn 和 spuSn）在 10:00~14:30 全为 0 → **消息根本没到活动管理中心**。

## 可能原因（指向源端/链路，非本系统）

1. 源系统改售卖时间后**没有发出**我们订阅的商品变更消息（topic 未触发 / 变更未真正提交或待审核）。
2. 源系统发到了**我们未订阅的 topic**（我们只消费 3 个商品相关 topic：`SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`、`MARKETING_ACTIVITY_PLATFORM_ITEM_OPERATE_TOPIC`、`ITEM_PRICE_CHANGE_TOPIC`；价格 topic 不含时间）。
3. RocketMQ 侧未投递/投递到别的 topic。

## 建议 / 下一步

- 先找**改售卖时间的那个系统**：确认它在该动作上是否发消息、发到哪个 topic；拿它和我们订阅的 3 个 topic 对一下。
- 到 RocketMQ 控制台查 `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`（或该源系统实际 topic）当日是否有该 `reportSpuSn=20261117110374101259613` 的消息。
- 若确认源端没发：推动源端在售卖/展示时间变更时补发商品变更消息；我们消费端已支持整行覆盖（含 `tmBuy*`、`tmDisplay*`）。

## 相关页面

- [[wiki/traces/goods-sale-time-sync]] — 售卖时间变更的同步机制（三条消息路径）
- [[wiki/traces/goods-sync-logging]] — 同步链路日志埋点
- [[wiki/traces/search-online-goods-empty-38273254]] — 因展示时间不匹配导致搜不到
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
