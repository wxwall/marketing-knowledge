---
title: 同品类满减促销择优规则
tags: [购物车, 算价, 促销, 满减, trace, bug]
created: 2026-06-15
updated: 2026-06-15
---

## 问题

当一个商品同时适用两个满减促销，系统可能返回优惠力度更小的券。

典型案例：农副农资（[49-2, 79-5]） vs 农资农副（[49-3, 79-5]），购物车金额 ≥49，预期返回 49-3，实际返回 49-2。

## 结论

**根因**：`AbstractPromotionSelectorPromotion.pickTicketAndItems()` 的排序依赖 `getMaxAmount()` 和 `limitValue()`，这两个方法取的是全阶梯的极值（最大面额 / 最高门槛），无法反映用户在**当前购物车金额下**能匹配到的最优阶梯。当两个工具的最高阶梯面额相同时，排序丧失区分度，降级到 `ticketId` 决胜。

## 涉及的关键代码

- `AbstractPromotionSelectorPromotion.java:71-85` — 同类型促销排序（getMaxAmount DESC → limitValue ASC → ticketId ASC）
- `FullReductionTicket.java:48-64` — 构造函数，maxAmount 取 orderStep 最后一个元素（最大面额阶梯）
- `FullReductionTicket.java:83-85` — limitValue()，取 orderStep 第一个元素的门槛
- `FullReductionAttribute.java:55-56` — orderStep 按 singleToolAmount ASC 排序

## 数据验证

两券在 `t_marketing_tool_custom_rule`（ruleCode=21）:

- 农副农资 (2026061400144042090): `[{"singleToolAmount":200,"useOrderAmountLimit":4900},{"singleToolAmount":500,"useOrderAmountLimit":7900}]`
- 农资农副 (2026061400144051975): `[{"singleToolAmount":300,"useOrderAmountLimit":4900},{"singleToolAmount":500,"useOrderAmountLimit":7900}]`

排序结果：
| 步骤 | 农副农资 | 农资农副 | 胜出 |
|------|---------|---------|------|
| getMaxAmount() | 500 | 500 | 平 |
| limitValue() | 4900 | 4900 | 平 |
| ticketId | 较小 | 较大 | 农副农资 |
