---
title: 门店发红包退单后不退券 — 红包显示已使用不退回
tags: [redpacket, refund, store-redpacket, trace, ticket]
created: 2026-11-04
updated: 2026-11-04
sources:
  - xsyx-million-coupon
  - marketing-tool (frxs_marketing_tool)
  - trade-sea
  - coupon_query
---

## 背景

门店"兴盛优选十里天池佳佳免费送货上门"（编码 430104112733）反馈：给顾客发了一个1.68元的满减红包，顾客已使用，但订单退款后红包仍显示"已使用"，无法再次使用。

## 排查信息

### 门店信息

| 项 | 值 |
|----|----|
| 门店ID | 66880002727320 |
| 门店编码 | 430104112733 |
| 门店名称 | 兴盛优选十里天池佳佳免费送货上门 |
| 门店区域 | 湖南区域 / 湘北 |
| 门店电话 | 18711088805 |

### 红包信息

| 项 | 值 |
|----|----|
| redPacketId | 2116900545783971917 |
| 红包类型 | 满减红包（redPacketType=2） |
| 面额 | 1.68元（168分） |
| 门槛 | 9.90元（990分） |
| 有效时长 | 24小时 |
| 失效时间 | 2026-11-02 22:30:10 |
| toolActivityId | 2026110100157880493 |
| 红包状态 | redPacketStatus=1（已支付） |
| 领取状态 | unreceivedAmount=0, unusedAmount=0（全部领取使用） |

### 营销工具活动

| 项 | 值 |
|----|----|
| activityId | 2026110100157880493 |
| toolType | COUPON |
| rightsSubType | MULTIPLE_COUPON（多品优惠券） |
| createToolChannel | BWXD（门店发红包） |
| activityStatus | EXPIRED（已过期） |
| toolRefundedFlag | 2（已返款成功） |

### 顾客券信息

| 项 | 值 |
|----|----|
| 顾客手机 | 18774901749 |
| 顾客微信昵称 | forever💕 |
| ticketId | 202611010033679907161759941 |
| 金额 | 168分 |
| 状态 | **已使用**（businessStatus=USED） |
| ticketIsRefund | **NO**（不退券） |
| 使用时间 | 2026-11-01 22:42:25 |
| 使用渠道 | WXAPP |
| 使用订单 | 261101001101099072962373 |

### 顾客使用订单

| 项 | 值 |
|----|----|
| 订单号 | 261101001101099072962373 |
| 商品 | 今知香 稻虾米 5kg/包（32.99元） |
| 用券 | 门店红包1.68元 + 限量促销3元 = 优惠4.68元 |
| 实付 | 28.31元 |
| 订单状态 | **PAID（已支付，未退款）** |
| 子商品状态 | INITIALIZED |

## 核心结论

### 订单尚未退款

交易系统显示该订单状态仍为 PAID，子商品状态 INITIALIZED，**并未发生退款**。红包显示"已使用"是因为顾客确实已在该订单上使用了红包。

### 即使退款也不退券

即使该订单后续退款，该红包券也不会退回给顾客，因为：

1. `ticketIsRefund: "NO"` — 券本身标记为不退券
2. 红包类券在退券领域走 `NonTicketRefundDomain`，`canBeRefund()` **永远返回 false**
3. 退款时只会退顾客的现金实付部分，已使用的券优惠不退回

详见 [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] 中关于 NonTicketRefundDomain 的说明。

## 涉及表

- `xsyx_million_coupon.t_red_packet`（instance 2419）— 红包主表
- `xsyx_million_coupon.t_red_packet_pick_up_record`（instance 2419）— 领取记录（按 redPacketId 查无数据）
- `frxs_marketing_tool.t_marketing_tool_activity`（instance 162）— 营销工具活动

## 参考

- [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] — 退券领域类型说明
- [[wiki/traces/snack-member-day-full-reduction-limit|snack-member-day-full-reduction-limit]] — 满减券退单后优惠不回来
- [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] — 门店发红包退款全链路（给门店的退款，非顾客端）
