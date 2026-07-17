---
title: async-award-guarantee — 奖品异步发放的可靠保证机制
tags: [trace, issue-award, reliability, async, MQ, idempotent]
created: 2026-05-25
updated: 2026-05-25
sources: []
---

## 问题

营销活动奖品发放（[[wiki/entities/marketing-issue-award|marketing-issue-award]]）的异步模式（`syncIssue=false`）如何保证"保存一定成功"？

## 结论

异步发放通过 **三层保证体系** 实现：

| 层级 | 时机 | 保证机制 | 失败后果 |
|------|------|---------|---------|
| 1️⃣ DB 保存（同步） | 返回前 | `requestId+channel` 唯一键 | 返回错误，上游重试 |
| 2️⃣ 线程池 + MQ（异步） | 返回后 | Redis 锁防并发 + MQ 持久化重试 | MQ 重试 / 扫表补偿 |
| 3️⃣ 状态标记 | 异步处理后 | `INIT → PROCESSED` | 可扫表补偿 |

## 流程概要

入口 `ReliableClaimV1FacadeImpl.reliableClaim()` 调用 `SynchronousCallRequestProcess.process()`，后者在 `doProcess()` 中根据 `awardInfo.syncIssue` 路由：`true` 走同步（`doSycnProcess`），`false` 走父类 `AbstractAutoSaveRequestProcess.doProcess()` 的异步兜底。

同步流程：参数校验 → 扣库存（Lua）→ `ReliableIssueManage.issue()` 策略发放 → 成功记录/失败回滚。

异步流程（核心兜底，定义在 `AbstractAutoSaveRequestProcess.java:77`）：参数校验 → Redis 幂等 → **先写 DB**（`saveRequestRecord`）→ 再提交线程池（`timeProcess`）→ 返回"保存成功"。

关键设计：`saveRequestRecord` 在 `timeProcess` 之前调用。DB 写入成功即返回，异步任务即使失败原始请求也不丢。

## 三层保证详解

### 第一层：DB 唯一键幂等防重

`AbstractAutoSaveRequestProcess.java:115` — `saveRequestRecord()` 构建 `OriginalRequest`（含 `shardingKey = subjectId % 8`、`requestId`、`channel`、`requestStatus=INIT`），写入 DB。`requestId + channel` 联合唯一键是防重最后一道防线——`DuplicateKeyException` 被捕获后返回幂等成功，不会重复发奖。DB 异常则返回失败，上游重试。

### 第二层：线程池 + MQ 异步处理

`AbstractAutoSaveRequestProcess.java:107` — `timeProcess()` 通过 `customThreadPool.getExecutor().submit()` 提交 `TimeClaimManage.timeProcess()` 到线程池。

`TimeClaimManage.java:49` — 先 Redis 锁（key=`RELIABLE_ORIGINAL_REQUEST_LOCK:{requestId}`）防并发，再查 `OriginalRequest` 状态，已 `PROCESSED` 则跳过，否则按模板配置的 `claimType` 获取 `ITimeProcess` 处理器执行。

`AbstractTimeProcess.java:28` — 模板方法三段式：`preProcess` 扣库存（Lua 脚本）→ `doProcess` 子类实现 → `postProcess` 成功更新状态/失败回滚库存。

`TimeInstantProcess.java`（`@Component("TIME_INSTANT")`）— `doProcess` 调用 `FissionManage.fission()`，经过 `fissionProcess` 裂变拆成多个奖品，通过 `MessageQueueManage.sendMessage()` 批量发 MQ。MQ 持久化 + 重试保证最终送达。

### 第三层：补偿机制

`postProcess` 成功后 `update requestStatus = PROCESSED`。若线程池或 MQ 极端故障，`original_request` 表中 `INIT` 状态的记录可通过定时任务或人工补偿重发。

## 涉及源码路径

- `marketing-issue-award-facade-impl/.../ReliableClaimV1FacadeImpl.java` — Dubbo 入口
- `marketing-issue-award-service-impl/.../autosave/SynchronousCallRequestProcess.java` — 同步/异步路由
- `marketing-issue-award-service-impl/.../autosave/AbstractAutoSaveRequestProcess.java` — 异步核心：先存再异步
- `marketing-issue-award-service-impl/.../time/TimeClaimManage.java` — Redis 锁 + 异步执行
- `marketing-issue-award-service-impl/.../time/AbstractTimeProcess.java` — 模板方法：pre→do→post
- `marketing-issue-award-service-impl/.../time/TimeInstantProcess.java` — 直接发放
- `marketing-issue-award-service-impl/.../fission/FissionManage.java` — 裂变 + MQ
- `marketing-issue-award-service-impl/.../queue/MessageQueueManage.java` — MQ 发送

## 关联页面

- [[wiki/entities/marketing-issue-award|marketing-issue-award]] — 所属实体页
- [[wiki/entities/marketing-draw-engine|marketing-draw-engine]] — 上游调用方
- [[wiki/concepts/营销玩法域|营销玩法域]] — 所属领域
