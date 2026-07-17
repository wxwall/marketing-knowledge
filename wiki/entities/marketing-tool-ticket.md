---
title: marketing-tool-ticket — 锁券/核销/退券
tags: [entity, system, marketing-tool, domain-tool]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/营销工具域|营销工具域]]

锁券/核销的逆操作——退券。不是"恢复原券"，而是:
1. 原券不变（保持 USED），只记录退金额/次数/时间
2. 发放新券（调用 [[marketing-issued-ticket]]）
3. 资金增资回补活动预算
4. MQ 通知售后结果

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-tool-ticket`

## 架构

```
售后系统 → RocketMQ(AFTERSALE_REFUND_TICKET_TOPIC) → TicketAfterSaleListener
  → AfterSaleRefundTicketServiceImpl.refundTicket()
    → buildTicketRefundDomain()（3种领域类型）
    → canBeRefund()（领域层校验）
    → refundVerify()（全局校验）
    → doRefund()（流水+原券更新+增资+缓存）
    → issueTicket()（发新券）
    → notifyAfterSale()（通知售后）
```

## 两层独立校验

| | canBeRefund() | refundVerify() |
|---|---|---|
| 层面 | 领域层（多态） | 全局层（统一） |
| 检查对象 | 券本身 | 活动状态/时间/退券次数 |
| 失败类型 | BUSINESS | DATA |

## 三种 TicketRefundDomain

| 类型 | canBeRefund 逻辑 | 适用工具 |
|------|-----------------|---------|
| CouponTicketRefundDomain | 最后一个子单 && 当前时间 < tmExpire | 优惠券/满减/折扣 |
| XCoinTicketRefundDomain | 金额 > 0（无时间校验） | 兴币 |
| NonTicketRefundDomain | 永远返回 false | 红包/兑换码/定价券 |

## 核心操作（TicketRefundSupport.execute）

1. INSERT 退券流水
2. UPDATE 原券（乐观锁: refundFlag, refundAmount, tmRefund）
3. doActivityCapitalIncrease() — 资金增资
4. Redis 回滚已使用指标

## 关键设计细节

### 订单状态与退券无关

营销退券**不检查订单的售后状态**，只关心是否收到 MQ 消息。判断退券资格的三道关均不涉及订单状态：

| 校验 | 检查内容 | 来源 |
|------|---------|------|
| 幂等检测 | 流水表：该券的该售后单是否已处理 | 营销流水表 |
| canBeRefund() | 券本身能否退（过期时间/金额/券类型） | 领域层 |
| refundVerify() | 活动状态/时间/退券次数/金额上限 | 全局层 |

"订单已售后"这个信息在**售后系统发消息之前就已经决定了**——售后系统不会对已售后的订单重复发 MQ。

### 退券失败分类

| 分类 | 枚举 | 触发阶段 | 说明 |
|------|------|---------|------|
| 业务异常 | BUSINESS | canBeRefund() | 券类型不支持退券（红包/兑换码/定价券） |
| 数据异常 | DATA | refundVerify() | 校验不通过（活动已过期、超退券次数等） |
| 系统异常 | SYSTEM | MQ/发券 | RPC 超时等，进入 MQ 重试 |

### 幂等场景

售后系统因 MQ 重试或系统重推导致重复消息时，营销通过**流水表查重**拦截，不会重复退券。

## 退券 vs 锁券

| 维度 | 锁券 | 退券 |
|------|------|------|
| 入口 | 同步 RPC | MQ 异步 |
| 状态变化 | UNUSED → USING | USED 不变 |
| 资金处理 | 预占 | 增资回补 |
