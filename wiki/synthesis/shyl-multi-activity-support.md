---
title: 收货有礼（SHYL）多活动支持技术方案
tags: [synthesis, shyl, marketing-venue, marketing-activity]
created: 2026-08-19
updated: 2026-08-19
sources: [wiki/synthesis/shyl-technical-plan, wiki/concepts/收货有礼]
---

## 背景

收货有礼（SHYL）需要支持每天创建多个活动，且同一商品可能同时在多个活动中生效。需求核心规则：

1. 用户支付时，如果一个 skuSn 命中多个同时生效的 SHYL 活动，**只取活动实例创建时间最晚的那个**发券
2. 不同活动的时间段不重叠时，用户可以在不同活动中分别参与（不受"每个 skuSn 仅发一次"的限制）
3. MQ 不携带 activity_code，支付消费时需动态匹配活动

## 改动确认

### 表结构：不变

`t_shyl_order_record` 的唯一键 `uk_user_sku_activity (user_id, sku_sn, activity_code)` 已经支持不同 activity_code 独立记录，无需改表。

### 业务规则变更

| 规则 | 旧 | 新 |
|------|----|----|
| 发券限制 | 每个 user + skuSn 仅可发一次 | 每个 user + skuSn + activity_code 仅可发一次 |
| 活动匹配 | 固定 activity_code | 按支付时间动态匹配生效活动，取创建时间最晚的 |
| 递补逻辑 | 同活动内递补 | 不同活动递补走独立记录（互不干扰） |

### 支付 MQ 消费者：活动匹配逻辑修改

当前逻辑（固定 activity_code）→ 改为：

```
支付 MQ 到达
  → 获取 skuSn + 支付时间（从 MQ 取，而非 now()）
  → 查所有 SHYL 活动，过滤出：
      - skuSn 在活动配置中
      - 支付时间 ∈ [tmStart, tmFinished]
  → 如果命中多个 → 按活动实例创建时间（tmCreate）倒序取第一个
  → 如果命中 0 个 → 跳过（不入库，不发券）
  → 如果命中 1 个 → 走现有逻辑
```

### 确认收货 MQ 消费者：不受影响

确认收货通过 subOrderId 查 `t_shyl_order_record`，记录中已快照 activity_code 和 marketing_tool_id，发券时使用快照数据，不依赖实时活动配置。

### 售后 MQ 消费者：不受影响

售后按 subOrderId 更新记录状态，重置为待发放，不涉及活动匹配逻辑。

## 影响评估

| 影响范围 | 变更内容 | 风险 |
|----------|----------|------|
| marketing-venue ShylPaySuccessConsumer | 活动匹配逻辑改为动态查活动 + 按创建时间排序 | 低 |
| marketing-venue ShylActivityManager | 新增按时间+skuSn 查生效活动的方法 | 低 |
| 业务规则 | 发券限制改为按 activity_code 独立计数 | 低 |

**风险点：**
- 支付时间应以 MQ 中的支付时间为准，不能用 `now()`，否则 MQ 延迟可能导致跨天匹配到错误活动
- 每天预期只有 1-2 个 SHYL 活动，性能无瓶颈