---
title: 提报系统创建活动全流程
tags: [trace, megrez, submission, activity-creation, approval-flow]
created: 2026-07-19
updated: 2026-07-19
sources:
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/service/impl/SubmissionExternalServiceImpl.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/service/impl/SubmissionServiceImpl.java
---

## 概述

提报系统创建活动是"创建即审批"的一键流程，横跨 4 个系统。运营在后台创建提报活动后，megrez 内部一气呵成完成创建 → 初审 → 绑商品 → 复审，复审通过后通过 MQ 异步通知下游建券和激活。

---

## 完整链路图

```
运营后台（web-marketing-boss）
  │ POST 创建提报活动
  ▼
marketing-megrez（提报系统）
  │ processCreateNew() — 5 步一气呵成
  │
  ├─ 1. generateCode()        预生成活动编码
  ├─ 2. processActivityName() 生成活动名（Redis 自增）
  ├─ 3. createActivity()      写入提报活动主体+扩展+橱窗
  ├─ 4. firstAudit()          初审通过
  ├─ 5. bindItem()            绑定商品 SKU
  └─ 6. secondAudit()         复审通过 → 触发同步
        │
        ▼ 两条路径
   ┌────────────────────────────────────────────┐
   │ 主流：MQ 异步                              │
   │ sendChangeMq()                             │
   │ → Topic: MARKETING_SUBMISSION_ACTIVITY_    │
   │           CHANGE_TOPIC                     │
   │ → marketing-activity 消费                  │
   │   1. saveActivity() — 创建玩法实例         │
   │   2. doCreateToolAndActivity() — 建券      │
   │   3. doActiveActivity() — 激活→冻结资金    │
   ├────────────────────────────────────────────┤
   │ 旁路：兴站四要素                           │
   │ FourFactorSupport.batchCreateXzSingleActivity│
   │ → activity-management: ActivityFacade.create│
   │ → 统一编排层处理                           │
   └────────────────────────────────────────────┘
```

---

## megrez 内部 5 步详解

### 0. generateCode() — 预生成活动编码

调用 `toolActivityClient.getActivityCode(new Date())` 从 [[marketing-tool-activity]] 获取一个唯一活动编码，用于后续提报活动的标识。

### 1. processActivityName() — 生成活动名

使用 Redis 自增原子计数器：
- key 格式：`M:M:E:A:{activityType}:{yyMMdd}:{skuSn}`
- 活动名追加 `_自增序号`
- 过期时间 30 天

```java
RAtomicLong atomicLong = redissonClient.getAtomicLong(autoKey);
long next = atomicLong.incrementAndGet();
request.setActivityName(request.getActivityName() + "_" + next);
```

### 2. createActivity() — 创建提报活动

`submissionService.submitNormalActivity()` 按活动类型策略分发，写入：
- `t_submission_activity` — 活动主体（含业务状态、活动类型、适用范围等）
- `t_submission_activity_ext` — 扩展属性（JSON 大字段）
- `t_submission_activity_item_scope` — 商品橱窗
- 操作记录

支持的活动类型：`DAN_PQ`（立减）、`DAN_CX`（限量促销）、`DUO_PQ`（日常满减）、`DP_MJQ`（多品满减券）、`JH`（聚合活动）、`CG`（常规活动）

### 3. firstAudit() — 初审通过

触发状态流转：`DRAFT → WAIT_HA_CHECK → WAIT_SUBMIT_RD`，更新处理人快照。

### 4. bindItem() — 绑定商品

将 SKU 关联到活动，校验活动状态/时间 → 查询商品 → 规则校验（负毛利/黑名单）→ 写入 `t_submission_activity_item`。

### 5. secondAudit() — 复审通过

**这是触发同步到下游的关键节点。** 更新 `t_submission_activity` 三个字段：
- `secondCheckFlag = 1`（PASS）
- `secondCheckUserId` = 复审人ID
- `secondCheckUserName` = 复审人姓名

---

## 复审后同步

### 主流：MQ 异步

`SubmissionBroadcastMng.sendChangeMq()` 发送 MQ 消息，marketing-activity 的 `SubmissionActivityChangeListener` 消费后依次执行：

1. **saveActivity()** → 在玩法域创建活动实例
2. **doCreateToolAndActivity()** → 调用工具域创建券模板（工具活动）
3. **doActiveActivity()** → 激活工具活动 → 触发资金预算冻结

### 旁路：兴站四要素

兴站四要素商品不走 MQ，直接调用 activity-management 的编排层统一处理。

### 未使用的 Direct RPC

`ActivityClient.syncSubmission()` 定义了 Dubbo 接口但未被任何调用方引用。

---

## 活动类型 → 建券映射

| 提报类型 | 说明 | 建券结果 |
|---------|------|---------|
| DAN_PQ | 立减 | 单品促销券 |
| DAN_CX | 限量促销 | 限量促销工具 |
| DUO_PQ | 日常满减 | 满减券 |
| DP_MJQ | 多品满减券 | 多品满减券 |
| JH | 聚合活动 | 各子活动各自建券 |
| CG | 常规活动 | 按配置创建玩法实例 |

---

## 涉及系统

| 系统 | 领域 | 角色 |
|------|------|------|
| [[wiki/entities/marketing-megrez]] | 招商提报域 | 提报活动审批流，5 步一气呵成 |
| [[wiki/entities/marketing-activity]] | 营销玩法域 | 消费 MQ 创建玩法实例 + 建券 + 激活 |
| [[wiki/entities/marketing-activity-management]] | 招商提报域 | 活动编排层（兴站旁路） |
| [[wiki/entities/marketing-tool-activity]] | 营销工具域 | 工具活动创建（券模板） |
| [[wiki/entities/marketing-funds-facade-api]] | 招商提报域 | 资金预算冻结 |

## 相关页面

- [[wiki/traces/submission-sync-to-activity]] — 提报复审同步到营销活动（复审触发的同步细节）
- [[wiki/traces/cg-wait-create]] — CG 常规活动 WAIT_CREATE 状态分析
- [[wiki/concepts/招商提报域]] — 招商提报域整体介绍