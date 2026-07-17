---
title: 门店发红包退款流程全链路追踪
tags: [redpacket, refund, marketing-batch, trade]
created: 2026-06-26
updated: 2026-06-26
sources:
  - xsyx-million-coupon
  - marketing-batch
  - trade-sea
---

## 背景

门店"东城惠民驿站"咨询两笔门店发红包订单未退回，查询不到售后单号。

- 门店编码: 429005103516
- 门店名称: 东城惠民驿站

## 订单信息

| 订单号 | 金额 | 红包ID | 营销工具活动ID | 状态 |
|-------|:---:|:------:|:------------:|:----:|
| 260624009102085989834004 | 5元 (500分) | 2069578952422744119 | 2026062400144277635 | 已退款 |
| 260624009102085967525549 | 25元 (2500分) | 2069674024413708338 | 2026062400144278130 | 待退款 |

## 系统链路（3个系统）

```
门店支付 → xsyx-million-coupon（百万红包）
         → t_marketing_tool_activity（营销工具活动）
         → marketing-batch（批处理过期+退款）
         → xsyx-million-coupon（监听MQ处理售后）
         → 交易系统（实际退款到门店）
```

## 关键发现

### 1. t_red_packet.scanned 字段含义

`scanned=0` 表示领取记录**尚未从营销平台ES同步**，对应的 `unreceivedAmount` 和 `unusedAmount` 为0是数据库默认值，不代表真实数据。同步由 `RedPacketPickUpRecordJob`（ElasticJob）在活动过期6-7天后触发。

详见: [[wiki/entities/marketing-issued-ticket|marketing-issued-ticket]]

### 2. 退款触发时序

`RefundAllToolsJob`（cron: `6 0/1 * * * ?`，每分钟第6秒）扫描条件：

- `activityStatus = 'EXPIRED'`
- `toolParentType = 'FUND'`
- `activityRefundedFlag = 2`
- `toolRefundedFlag = 0`
- `primaryChannel = 'XSYX'`
- `tmFinished < now - expiredActivityMinSec`
- `tmAllToolsExqired < now - expiredActivityMinSec`
- `tmDebited IS NOT NULL`

**关键参数**：`expiredActivityMinSec` 在生产环境 Apollo 配置为 `-120`（2小时），非代码默认值 `-40`。即活动必须过期满2小时才会被退款批处理扫到。

### 3. 退款链路（3步）

1. **marketing-batch** `RefundAllToolsJob` → `fundClient.refundByAllToolsExpired()`（退营销资金） → 更新 `toolRefundedFlag=2` → 发 `ToolActivityExpireRefundMsg` 到 `MARKETING_TOOL_ACTIVITY_EXPIRE_REFUND_TOPIC`
2. **xsyx-million-coupon** `RedPacketActivityExpireListener` → `ToolExpiredHandlerService` → BWXD 渠道走 `directToolExpiredAfterSales()` 路径（不写 `t_activity_tool_after_sale_record`） → 写 `t_activity_expire_log` → 发 `ActivityExpireMessage` 给交易系统
3. **交易系统** 收到 MQ 后退款到门店账户，订单子商品状态变为 `REFUND_TO_USER`

### 4. BWXD 不走 t_activity_tool_after_sale_record

`createToolChannel=BWXD`（门店发红包）在 `ToolExpiredHandlerService` 中 `enable2PhasedAfterSales()` 返回 `false`，走 `directToolExpiredAfterSales()` 路径，直接发MQ给交易系统退款，**不写入** `t_activity_tool_after_sale_record` 表。因此门店"查不到售后单号"是正常现象——退款直接在原订单上处理，不生成独立售后单。

### 5. 两笔处理时间线

| 时间 | 事件 |
|:---|:---|
| 06-24 08:30 / 14:48 | 门店支付，活动创建 |
| 06-24 14:30 / 15:48 | tmFinished 到达 |
| 06-25 14:30:58 / 15:48:44 | tmAllToolsExqired 到达 |
| +2h 即 16:31 / ~17:48 | RefundAllToolsJob 处理退款 |
| 06-25 16:31 | 第1笔（5元）退款成功，子商品 REFUND_TO_USER |
| 06-25 ~17:48 | 第2笔（25元）预计退款 |

## 涉及表

- `xsyx_million_coupon.t_red_packet`（instance 2419）— 红包主表
- `xsyx_million_coupon.t_red_packet_pick_up_record`（instance 2419）— 领取记录
- `xsyx_million_coupon.t_activity_expire_log`（instance 2419）— MQ发送日志
- `xsyx_million_coupon.t_activity_tool_after_sale_record`（instance 2419）— 售后记录（BWXD不走此表）
- `frxs_marketing_tool.t_marketing_tool_activity`（instance 162）— 营销工具活动
- `frxs_marketing_tool.t_marketing_tool_activity_stats`（instance 162）— 统计表

## 参考

- [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] — 锁券/核销/退券
- [[wiki/entities/marketing-tool-activity|marketing-tool-activity]] — 营销工具活动生命周期
- [[wiki/traces/tjhl-full-flow|tjhl-full-flow]] — 跨系统全链路追踪方法论
