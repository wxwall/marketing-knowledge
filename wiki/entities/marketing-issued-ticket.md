---
title: marketing-issued-ticket — 电子券发放落库
tags: [entity, system, marketing-tool, domain-tool]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/营销工具域|营销工具域]]

将 MQ 消息中的发放指令转换为真实的电子券记录写入 DB，同时承接 C 端领券、立省发券等场景。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-issued-ticket`

**数据库**: `frxs_marketing_tool_{0-7}`，8 个物理库，分 4 组接入 DMS

| DMS 分组 | 实例 ID | 物理库 |
|---------|---------|--------|
| coupon-0-1 | 162 | `frxs_marketing_tool_0`, `frxs_marketing_tool_1` |
| coupon-2-3 | 149 | `frxs_marketing_tool_2`, `frxs_marketing_tool_3` |
| coupon-4-5 | 148 | `frxs_marketing_tool_4`, `frxs_marketing_tool_5` |
| coupon-6-7 | 147 | `frxs_marketing_tool_6`, `frxs_marketing_tool_7` |

### 券表分片算法

券实例（`t_marketing_tool_ticket_{N}`）分片由 `ComplexTicketTableShardingAlgorithm` 和 `ComplexTicketDatabaseShardingAlgorithm` 控制，分片键为 `ticketId`：

**表分片（128 张）**：
```
shardingKeyValue = ticketId.substring(11, 17)   // 取第 11-16 位
tableIndex       = shardingKeyValue.substring(3, 6)  // 取后 3 位
tableSuffix      = tableIndex % 128
```

**库分片（8 个库）**：
```
shardingKeyValue = ticketId.substring(11, 17)   // 取第 11-16 位
dbIndex          = shardingKeyValue.substring(0, 3)  // 取前 3 位
dbSuffix         = dbIndex % 8
```

例如 ticketId `202606060020168117093282861`：
- `substring(11,17)` = `016811` → 表: `811 % 128 = 43` → `t_marketing_tool_ticket_43`
- 库: `016 % 8 = 0` → `frxs_marketing_tool_0`

### 已验证实例

| ticketId | substring(11,17) | 库 key | 库 | 表 key | 表 | 实际位置 |
|---------|-----------------|--------|----|--------|----|---------|
| 202606060029999857093403882 | 999985 | 999 % 8 = 7 | frxs_marketing_tool_7 | 985 % 128 = 89 | t_marketing_tool_ticket_89 | ✓ 匹配 |
| 202606060029998187093262650 | 999818 | 999 % 8 = 7 | frxs_marketing_tool_7 | 818 % 128 = 50 | t_marketing_tool_ticket_50 | ✓ 匹配 |

> **注意**: 分片键取自 `ticketId[11:17]`（10 位时间戳后的 6 位），不是从末尾取。手动计算时务必用代码或用纸笔标好位置，**不要心算字符偏移**，容易数错导致查不到数据。

## 链路位置

```
marketing-tool-activity → RocketMQ → marketing-issued-ticket（落库）
                                     ↑
                              C端领券 →┘
```

## 核心入口

1. **MQ 消费**（批量发放）: `BatchIssueTicketMessageListener` — 单条消费，失败 MQ 重试（最多16次）
2. **C 端领券**: `receiveTicket()` — 用户点击"领券"
3. **立省发券**: `issuedTicketInstantDiscountDetail()` — 锁券场景

## 核心流程：issuedTicket()

```
issuedTicket(journal)
  ├─ 参数校验
  ├─ 幂等检测（Redis redis requestId→ticketId）
  ├─ 查询活动、构建上下文
  ├─ doIssue() → issueToolTicket()
  │    ├─ 幂等检测（再次）
  │    ├─ toolIssuedJournalHandler → 补全流水
  │    ├─ toolTicketHandler → 构建 ToolTicket + 校验
  │    │    ├─ createTicket() Builder 构建券实体
  │    │    ├─ setAmountAndLimit() 面额处理（含随机面额）
  │    │    └─ validateParam() 校验活动状态/时间/限额
  │    └─ saveTicketWithCatch()
  │         ├─ Redisson 分布式锁
  │         └─ 事务: INSERT ToolTicket + UPDATE 流水 + Redis 缓存
  └─ 异常处理 → recordFailResult()
```

## 核心实体

### ToolTicket（t_marketing_tool_ticket）
PK: ticketId。含面额、门槛、生效/过期时间、双状态（status+businessStatus）、出资方、分区键、乐观锁。

### ToolIssuedJournal（t_marketing_tool_issued_journal）
PK: journalId。requestId 为幂等键，记录发放流水状态（WAIT/RUNNING/SUCCESS/FAIL）。

## 幂等设计

1. Redis 前置检测：requestId → ticketId
2. MySQL ON DUPLICATE KEY：`version=version+1`

## 发放校验

- 活动状态（ACTIVE）、业务状态（NORMAL）
- 发放时间范围、券生命周期（tmActive < tmExpire）
- 面额上限、每人限领（RULE2）、每活动限领（RULE3）
