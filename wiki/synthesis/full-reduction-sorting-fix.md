---
title: 同类型满减排序修复方案 — getMaxAmount 区分度不足
tags: [synthesis, bug-fix, promotion, full-reduction]
created: 2026-06-15
updated: 2026-06-15
sources: [wiki/traces/full-reduction-competing-selection]
---

## 背景

`AbstractPromotionSelectorPromotion.pickTicketAndItems()` 对同类型促销排序时，使用 `getMaxAmount()` 和 `limitValue()` 作为排序键。但这两个方法取的是全阶梯的极值，当两个满减工具的最高阶梯面额相同时，排序丧失区分度，降级到 `ticketId` 决胜，可能导致优惠力度更小的券被选中。

**线上案例**：农副农资 [49-2, 79-5] vs 农资农副 [49-3, 79-5]，购物车 ≥49 元，预期选 49-3，实际选 49-2。

## 根因

`FullReductionTicket.getMaxAmount()` 返回 `orderStep.get(orderStep.size()-1)`，即全阶梯中面额最大的那个阶梯（79-5 = 500）。两个工具最高阶梯相同 → `getMaxAmount()` 都是 500 → 排序打平 → `ticketId` 决胜。

`getMaxAmount()` 在构造时就被确定，不感知当前购物车金额，无法反映用户实际能匹配到的阶梯。

## 修改方案

### 思路

不修改 `getMaxAmount()` 的语义（其他调用方依赖它判断"是否已达到最大面额"），在排序时引入感知当前订单金额的比较方法。

### 改动点

#### 1. AbstractPromotionTicket — 新增默认方法

**文件**: `domain/ticket/model/promotion/AbstractPromotionTicket.java`

在 `getMaxAmount()` 方法附近新增：

```java
/**
 * 获取当前订单金额下实际命中的阶梯面额
 * 默认取最大面额，子类可按阶梯匹配逻辑覆写
 */
public Long getActualApplicableAmount(long orderAmount) {
    return getMaxAmount();
}
```

#### 2. FullReductionTicket — 覆写，按订单金额匹配阶梯

**文件**: `domain/ticket/model/promotion/FullReductionTicket.java`

新增方法：

```java
@Override
public Long getActualApplicableAmount(long orderAmount) {
    Long applicableAmount = 0L;
    for (OrderStepAmount step : orderStep) {
        if (step.getUseOrderAmountLimit() <= orderAmount) {
            applicableAmount = step.getSingleToolAmount();
        } else {
            break;
        }
    }
    return applicableAmount;
}
```

说明：`orderStep` 已按 `singleToolAmount` ASC 排序。遍历到最后一个满足门槛的阶梯（后续阶梯门槛更高且不满足时 break），返回其面额。无满足门槛的阶梯返回 0。

#### 3. AbstractPromotionSelectorPromotion — 排序改用新方法

**文件**: `domain/session/manager/selector/promotion/AbstractPromotionSelectorPromotion.java`

方法 `pickTicketAndItems(Map<String, Item> unUsedItemMap)`，第 71-85 行。

**改前**:
```java
promotionTickets.sort(Comparator
        .comparing(AbstractPromotionTicket::getMaxAmount).reversed()
        .thenComparing(AbstractPromotionTicket::limitValue)
        .thenComparing(AbstractPromotionTicket::getTicketId));
```

**改后**:
```java
long orderAmount = unUsedItemMap.values().stream()
        .mapToLong(Item::getItemAmount).sum();
promotionTickets.sort(Comparator
        .comparing((AbstractPromotionTicket t) -> t.getActualApplicableAmount(orderAmount)).reversed()
        .thenComparing(AbstractPromotionTicket::limitValue)
        .thenComparing(AbstractPromotionTicket::getTicketId));
```

### 修复效果验证（以本案为例）

订单金额 = 49 元（4900 分）：

| 工具 | orderStep | 遍历过程 | getActualApplicableAmount(4900) |
|------|-----------|---------|------|
| 农副农资 | [49-2, 79-5] | 49-2 满足 → 200; 79-5 不满足 → break | **200** |
| 农资农副 | [49-3, 79-5] | 49-3 满足 → 300; 79-5 不满足 → break | **300** |

排序：300 > 200 → 农资农副（49-3）排前面 → 商品被 49-3 优先消耗 → 修复生效。

## 影响面评估

| 维度 | 评估 |
|------|------|
| 改动范围 | 3 个文件，均为 algorithm-sdk 模块 |
| 接口变更 | AbstractPromotionTicket 新增 public 方法，子类可选覆写，不破坏契约 |
| 既有逻辑 | getMaxAmount() 不变，TicketSnapShot / isInMaxAmount 等不受影响 |
| 排序风险 | 返回 0 时券排最后，不会误选 |
| 其他子类 | PromotionSingleTicket / PieceDiscountTicket 等使用默认实现（getMaxAmount），行为不变 |
| 算法层 | AbstractPromotionTicketSelector 不改，仅修 domain 层 |

## 测试建议

1. **单元测试** FullReductionTicket.getActualApplicableAmount()：覆盖单阶梯、多阶梯、金额不足（返回 0）、刚好满足、超过最高阶梯
2. **集成测试**：两券同商品不同阶梯，验证排序选面额更大的
3. **回归**：单券、多券跨类型递进叠加不受影响
