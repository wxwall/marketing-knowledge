---
title: 门店发券包过期退款全链路（两阶段售后）
tags: [xsyx-million-coupon, coupon-group, refund, after-sale]
created: 2026-09-16
updated: 2026-09-16
sources:
  - xsyx-million-coupon
  - marketing-batch
---

## 背景

门店发券包（百万兴店发券包）是指门店老板付费创建券包，分享给用户领取使用的营销玩法。券包过期后，未使用完的资金需要退还给门店。

业务类型编码：`BWXD_QB`

## 券包状态（t_coupon_group.status）

| 值 | 含义 |
|:--:|------|
| 0 | 待支付 |
| 1 | 待生效 |
| 2 | 生效中 |
| 3 | 已失效（LOSE_EFFECT） |
| 4 | 已结束（门店手动关闭） |
| 5 | 已取消 |

## 两阶段售后流程

券包退款分两个阶段，分别处理"活动过期"和"工具过期"两个节点的资金。

### 阶段一：活动过期售后（ACTIVITY_EXPIRED_AFTER_SALE）

```
CouponGroupFirstAfterSaleJob（每小时，cron：0 0 7-23 * * ?）
  → CouponGroupAfterSaleService.firstStageAfterSale()
    → 扫描领取期结束 1-24 小时的券包
    → 调营销系统查各工具的冻结/发放/使用数据
    → 计算 activityExpireAfterSaleAmt = 冻结金额 - 发放金额
    → 写 t_activity_tool_after_sale_record
    → 发 MQ（RED_PACKET_ACTIVITY_EXPIRE_REFUND_TOPIC）给交易系统退款
```

触发时机：券包领取期结束后（receiveEndTime + groupUseTime 已过），定时任务扫描处理

金额计算：活动过期阶段退的是"冻结但未发放"的部分

### 阶段二：工具过期售后（TOOL_EXPIRED_AFTER_SALE）

```
marketing-batch
  → ExpiredToolActivityJob（每分钟，:05秒）
    → 标记 tmFinished 到期的工具活动为 EXPIRED
    → 发 ToolActivityExpiredMsg

  → RefundAllToolsJob（每分钟，:06秒）
    → 扫描 toolRefundedFlag=0 且过期满 2h 的工具
    → 调 fundClient.refundByAllToolsExpired() 退营销资金
    → 发 ToolActivityExpireRefundMsg 到 MARKETING_TOOL_ACTIVITY_EXPIRE_REFUND_TOPIC

xsyx-million-coupon
  → RedPacketActivityExpireListener（消费 MQ，过滤 BWXD_QB）
  → ToolExpiredHandlerService.handlerToolExpired()
    → 走一阶段或二阶段售后（由 Apollo 配置控制）
    → 计算 toolExpireAfterSaleAmt = totalToolExpireAmt - activityExpireAfterSaleAmt
    → 写 t_activity_tool_after_sale_record
    → 发 MQ 给交易系统退款到门店账户
```

触发时机：工具活动过期后（依赖 marketing-batch 的定时任务）

## 关键表

| 表 | 数据库 | 用途 |
|---|--------|------|
| `t_coupon_group` | xsyx_million_coupon | 券包主表（状态、金额、时间） |
| `t_coupon_group_detail` | xsyx_million_coupon | 券包内券明细（面额、门槛、toolActivityId） |
| `t_activity_order` | xsyx_million_coupon | 活动订单表 |
| `t_activity_tool_after_sale_record` | xsyx_million_coupon | 两阶段售后记录 |
| `t_activity_expire_log` | xsyx_million_coupon | MQ 发送日志（sendState 0=成功 1=失败） |

### t_activity_tool_after_sale_record 核心字段

| 字段 | 说明 |
|------|------|
| toolActivityId | 营销工具活动 ID |
| marketActivityCode | 营销 activityCode |
| orderId | 交易订单编号 |
| businessType | 业务类型（BWXD_QB / BWXD_XDF 等）|
| totalToolAmt | 工具总金额（分）|
| activityExpireAfterSaleAmt | 活动过期售后金额（分）|
| activityExpireTime | 活动过期售后时间 |
| toolExpireAfterSaleAmt | 工具过期售后金额（分）|
| totalToolExpireAmt | 工具过期待售后总金额（分）|
| toolExpireTime | 工具过期售后时间 |

## 关键代码位置（marketing-batch）

| 功能 | 文件 |
|------|------|
| 活动过期标记 | `ExpiredToolActivityJob.java:19` → `ExpiredToolActivityServiceImpl.java:86` |
| 工具过期退款 | `RefundAllToolsJob.java:19` → `RefundAllToolsServiceImpl.java:122` (`refund`) |
| 活动级退款 | `RefundToolActivityJob.java:19` → `RefundToolActivityServiceImpl.java:76` |

## 关键代码位置（xsyx-million-coupon）

| 功能 | 文件 |
|------|------|
| 券包状态更新 | `CouponGroupLostEffectJob.java:22` |
| 支付超时处理 | `CouponGroupStatusJob.java:22` |
| 一阶段售后定时任务 | `CouponGroupFirstAfterSaleJob.java:17` |
| 一阶段售后逻辑 | `CouponGroupAfterSaleService.java:79` (`firstStageAfterSale`) |
| 过期消息 MQ 消费 | `RedPacketActivityExpireListener.java:36` |
| 过期处理核心 | `ToolExpiredHandlerService.java:45` (`handlerToolExpired`) |
| 过期 MQ 发送 | `RedPacketActivityExpireProducer.java:58` |
| 失败重试 | `RedPacketActivityExpireRefundFailJob.java:50` |

## 参考

- [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] — 锁券/核销/退券
- [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] — 门店发红包退款全链路