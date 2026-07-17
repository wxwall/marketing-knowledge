---
title: 退券 vs 锁券对比
tags: [comparison, ticket, refund]
created: 2026-05-18
updated: 2026-05-18
---

| 维度 | 锁券 | 退券 |
|------|------|------|
| 入口 | TicketOperatingFacade#lock（同步 RPC） | MQ 消费（异步） |
| 状态变化 | UNUSED → USING | USED 不变，记录退券信息 |
| 数据操作 | UPDATE businessStatus | INSERT 流水 + UPDATE 退券字段 + 发新券 |
| 资金处理 | 预占 | 增资回补 |
| 幂等 | Redis + DB 乐观锁 | 流水表查重 + requestId 幂等 |
| 新券 | 不产生 | 重新发放一张 |

参见 [[marketing-tool-ticket]] 详细分析。
