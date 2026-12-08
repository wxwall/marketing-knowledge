---
title: 门店发红包售后单记录核查
tags: [redpacket, refund, trade, after-sale, trace]
created: 2026-10-08
updated: 2026-10-08
sources:
  - xsyx-million-coupon
  - marketing-tool (frxs_marketing_tool)
  - trade-sea
---

## 背景

门店"和美星城AD区果妈兴盛优选免费送货上门"（编码 430103105508，门店ID 66880002729361，老板邓钟 15974166763）有发红包线上问题，要求核查该门店发红包的售后单记录。

## 门店信息

| 项 | 值 |
|----|----|
| 门店ID | 66880002729361 |
| 门店编码 | 430103105508 |
| 门店名称 | 和美星城AD区果妈兴盛优选免费送货上门 |
| 门店区域 / 运营区域 | 湖南区域 / 湘中 |
| 门店电话 | 15974166763 |

## 核心结论

**门店发红包（BWXD 渠道）退款不走售后记录表 `t_activity_tool_after_sale_record`，查不到售后单是正常现象。**

- 售后记录表按该门店 toolActivityId 查询返回 0 条（非漏数据）
- 退款在 `t_activity_expire_log` + 交易系统原订单上直接处理，不生成独立售后单
- 与 [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] 结论一致

## 红包数据盘点（t_red_packet，instance 2419）

| 项 | 数量 | 说明 |
|----|:---:|----|
| 该门店红包总数 | 40 | 全部 redPacketStatus=1（已支付），总金额 251664 分 |
| 有退款记录（t_activity_expire_log 命中） | 31 | sendState=0 发送成功，覆盖 2025-12 ~ 2026-10 各月 |
| 无退款记录 | 9 | unreceivedAmount=0 且 unusedAmount=0，红包全部领完用光，无需退款 |

退款金额核对示例（10-01 两笔大额满减红包）：
- 红包 2105478091324825607 → refundNumber=12750 = 未领11750 + 未用1000
- 红包 2105477628328194074 → refundNumber=12000 = 未领10750 + 未用1250

## 发现的疑点（重点）

抽查 4 笔大额红包在交易系统（trade-sea）的实际状态：

| 订单号 | 红包金额 | 营销侧标记 | 交易侧子商品 | 结果 |
|--------|--------:|:-----:|------|------|
| 260901009101081339029479 | 175元 | toolRefundedFlag=2 | REFUND_TO_USER | 已退 |
| 260901009101081327450521 | 175元 | toolRefundedFlag=2 | REFUND_TO_USER | 已退 |
| 261001009101081358423073 | 165元 | toolRefundedFlag=2 | REFUND_TO_USER | 已退 |
| **261001009101081351290753** | **165元** | **toolRefundedFlag=2，expire_log 已发** | **INITIALIZED** | **未退款（卡住）** |

异常订单详情：
- 订单：261001009101081351290753
- 红包：2105478091324825607（满减，门槛 990 分，66 个，总 16500 分）
- 活动：2026100100153848466，10-01 创建，10-02 过期
- 退款：营销侧 10-05 12:02 expire_log 发送成功（refundNumber=12750），t_marketing_tool_activity toolRefundedFlag=2 返款成功
- 交易侧：订单仍 PAID，子商品 INITIALIZED，退款未落账

## 排查路径

1. 门店详解 → store_detail
2. 定位 t_red_packet 等表 → dms_table_lookup / dms_describe_table（instance 2419，xsyx_million_coupon）
3. 查红包 → t_red_packet 按 storeId FIND_IN_SET
4. 查售后/退款 → t_activity_tool_after_sale_record（空）、t_activity_expire_log（命中 31 条）
5. 查营销活动状态 → t_marketing_tool_activity（instance 162）toolRefundedFlag
6. 查交易侧 → order_query 订单详情（发现 1 笔 INITIALIZED）

## 交易侧说明（已知原因，无需跟进）

交易侧迟迟不给该订单退款，是**交易系统与银行系统轧差导致退款处理不了**的已知问题（2026-10-08 确认，门店侧已有人工小组跟进），并非百万红包侧/MQ 消费问题。因此这笔"营销侧已返款、交易侧未落地"的差异不需要继续追查。

## 涉及表

- `xsyx_million_coupon.t_red_packet`（instance 2419）
- `xsyx_million_coupon.t_activity_expire_log`（instance 2419）
- `xsyx_million_coupon.t_activity_tool_after_sale_record`（instance 2419）— BWXD 不走此表
- `frxs_marketing_tool.t_marketing_tool_activity`（instance 162）

## 参考

- [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] — 门店发红包退款链路
- [[wiki/entities/million-coupon-red-packet|million-coupon-red-packet]] — 门店红包实体