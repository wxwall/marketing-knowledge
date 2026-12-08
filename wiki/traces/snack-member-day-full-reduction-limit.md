---
title: 零食会员日满减券限2张 — 退单后优惠不回来的原因
tags: [满减, 优惠券, 发放限额, trace, ticket]
created: 2026-10-15
updated: 2026-10-15
---

## 背景

用户 17573202190（湘中·荣盛大超市）当天连续下 3 笔旺仔复原乳（SKU 500829523）订单：

| 笔 | 时间 | 数量 | 原价 | 券减 | 实付 | 结果 |
|----|------|------|------|------|------|------|
| 1 | 09:43 | 23罐 | 103.5 | 15 | 88.5 | 取消退款 |
| 2 | 10:12 | 24罐 | 108 | 15 | 93 | 取消退款 |
| 3 | 13:55 | 24罐 | 108 | 0 | 108 | 未支付关闭 |

用户疑问：前 2 笔取消退款后，第 3 笔下单选券不再有 15 元优惠。

## 根因

**活动「满减促销湖南湘中零食会员日-1015」（activityId 2026101400155459574）配置了每用户限发 2 张券**，前 2 笔用满额度，且退单不退券。

关键配置（`t_marketing_tool_custom_rule`）:
- ruleCode=2：`userIssuedLimitAmount: 2`（用户发放上限）
- ruleCode=16：`fullReduction.userIssuedLimitAmount: 2`
- ruleCode=21：阶梯 满19.99减3 / 满49.99减7 / 满99.99减15
- ruleCode=14：当日 00:00~23:59 有效

## 验证链路

- 用户今日该活动券仅 2 张，均 USED，分别核销于第 1、2 笔订单（coupon_query，`certificateIdUse` 对应订单号）
- 两券 `ticketIsRefund: NO`，`refundAmount: null` → 退单只退现金，不退券
- 第 3 笔订单 `ticketAmt: 0`，`tickets: []` → 无券可用，恢复原价

## 结论

- 该行为符合活动规则，非故障：会员日优惠每用户当天限 2 次；退款退回实付金额，发放额度与已发券不回补。
- 若运营预期"退单后额度应回补/券应退回"，属产品规则调整，需改活动配置或退券策略（参考 [[marketing-tool-ticket]]：当前退券逻辑受益类型是 CouponTicketRefundDomain，该活动实际路径为下单即发券并核销，退券不重新发放）。

## 排查方法

1. `order_query` 查订单优惠明细（ticketAmt / tickets）
2. `coupon_query` 查用户券记录（ticketIsRefund / businessStatus）
3. `t_marketing_tool_custom_rule` 按 activityId 查发放/退款规则
4. `t_marketing_tool_activity` 确认活动主信息