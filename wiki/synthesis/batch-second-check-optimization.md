---
title: 优化批量复审需求
tags: [synthesis, megrez, performance, batch, second-check]
created: 2026-10-07
updated: 2026-10-07
sources: []
---

## 1. 背景与问题

提报系统（marketing-megrez）的内务复核通过操作，在运营多选活动后是**批量提交**的。入口为：

- `POST /activity/change/haSecondCheckPass`（`ActivityChangeController`）
- 请求体：`{"activityIds":[10572,10573,...]}`

**线上问题**：当一次批量复审的活动数量超过 **20 个**时，接口响应超时（网关/上游超时），运营批量复审无法使用。目前只能拆小批多次操作，效率低。

## 2. 现状根因

### 2.1 主链路：单事务内串行循环

`SubmissionServiceImpl.haSecondCheckPass()` 全流程在一个 `transactionTemplate` 大事务内，并持有 `SECOND_CHECK_LOCK_KEY` 分布式锁整段执行：

```
复审通过（isBatch 锁）
├─ 1. secondCheckRequestCheck       校验层
│    └─ 对每个活动 for 循环 getExtByActivityId()   ← N 次 DB 查询
├─ 2. 事务内：
│    ├─ haSecondCheck              批量 UPDATE 复审标记（1 次，快）
│    ├─ bindItem2Window            橱窗绑定（批量查询 + 分片 50，中）
│    ├─ batchCreateXzSingleActivity 兴站单品活动创建  ← 逐活动多次外部 RPC
│    └─ createSkuSnTag             商品标签创建        ← 逐活动同步 Dubbo RPC
└─ 3. sendChangeMq                 异步 MQ（事务外，快）
```

### 2.2 热点一：`createSkuSnTag` 逐活动同步建标签

`SubmissionSupport.createSkuSnTag()` 对每个**多品**活动（DUO_PQ/DUO_CX/DP_MJQ 等）逐一执行：

- 若活动未打标签（tagCode 为空），调用 `tagManager.createTag()` → `TagClient` → Dubbo 调营销智能 `MktTagFacade.createTag`，**单次超时 15000ms、retries=0**；
- 循环内每次都 `updateExtById` + `updateTagCodeById` 两次 DB 写。

> N 个多品活动 = N 次同步串行 Dubbo（每笔最多 15s）+ 2N 次 DB 写，全部卡在主事务里。

### 2.3 热点二：`batchCreateXzSingleActivity` 逐活动多次外部 RPC

`FourFactorSupport.batchCreateXzSingleActivity()` 对每个活动 for 循环 `createXzSingleActivity()`，单活动内串行多次外部/DB 调用：

- `selectById` 一次 DB 查询；
- `queryFundInfoResultMap`（出资信息 RPC）；
- `queryActivityProductInfoMap`、`getXzSkuSnMapByMainSkuSn`、`getXzFourFactorSkuSnMapByMainSkuSn` 等多轮百万/external RPC；
- 另有 2 条 select 查询 + 关联关系写入。

> 单活动即数次串行外部 RPC；20+ 活动整体幅度 = 单活动耗时 × 活动数。

### 2.4 热点三：整段外部调用被"大事务 + 长持锁"包裹

两个热点循环都运行在同一个 `transactionTemplate` 里，外部 RPC 期间数据库连接、`SECOND_CHECK_LOCK_KEY` 分布式锁一直被占用。任何单次 RPC 抖动都会被活动数放大，且期间其他复审请求全部被锁阻塞。

## 3. 优化目标（验收标准）

- 批量 **100 个活动**复审通过，接口响应时间 **< 5s**（不再超时）；
- 复审状态（`secondCheckFlag=PASS`）**实时生效**，与现状一致；
- 商品标签、兴站单品活动为**最终一致**（异步补做），失败可查询、可重试；
- 不改动前端调用方式与请求/响应协议。

## 4. 优化方案

### 4.1 方案一：事务瘦身 + 重活异步化（推荐）

- **主事务只保留快路径**：`haSecondCheck`（批量状态更新）、`bindItem2Window`（橱窗绑定，已分片）、`addRecord`；
- **`createSkuSnTag` 移出事务**，异步执行（MQ 或独立线程池）；标签创建本身是独立重活，和复审状态解耦；
- **`batchCreateXzSingleActivity` 移出事务**，异步执行，按 activityId 限定并发度，避免打爆下游（营销智能、million external）；
- 异步任务落地为可重试的任务记录（失败留痕、支持补偿/重跑），与复审结果最终对齐；
- 校验层 `secondCheckRequestCheck` 的 for 循环 `getExtByActivityId` 改为批量 `getSubmissionExtByIds` 一次查询。

### 4.2 方案二：兴站合并读取 + 标签后置异步（推荐）

放弃"事务内并行"（子线程不继承 Spring 事务、兴站共享 `transactionTemplate` 可变传播级别并发不安全、锁/连接仍长占，复杂度高收益有限）。改为**同步重构为主、仅一处单条 RPC 异步化**，零并发代码、事务边界不变。

**兴站：合并循环外的批量读取（纯同步重构，消除 N×多次 RPC）**

`FourFactorSupport.createXzSingleActivity()` 循环内把关在单活动上的批量接口，合并到循环外各查一次：

| 当前循环内调用（单活动） | 合并方式 |
|------|------|
| `submissionActivityMapper.selectById(activityId)` | 循环外 `selectBatchIds` 一次性查 + Map 索引 |
| `queryFundInfoResultMap(Lists.newArrayList(activity.getId()))` | 改为一次 `queryFundInfoResultMap(全部活动ID)`，按活动 ID 索引（入参本就是 `List<Long>`） |
| `queryActivityProductInfoMap(mainSkuSns)` | 合并为一次传全部活动的 `mainSkuSn` 集合（入参 `Set<String>` 支持批量） |
| `getXzSkuSnMapByMainSkuSn` / `getXzFourFactorSkuSnMapByMainSkuSn` | 按 `secondSaleRegionCode` 分组，每组查一次（入参 `Set + operateAreaId` 支持批量） |

循环内仅剩本地计算 + `directCreateXzSingleActivity`（本身 `REQUIRES_NEW` 独立事务、失败 try-catch 隔离）。外部 RPC 次数由"活动数 × 多次"降为**常数次**，同步语义、主事务边界不变，可直接见效。

**标签：单条 RPC 移至同步链路后异步**

`createTag` 是唯一单条外部 RPC（方案三已证无法批量），保留同步则随活动数线性放大。事务提交后将 `createSkuSnTag` 交给现成线程池/MQ 异步执行，失败写任务表兜底重试；标签为纯增量副作用，延迟秒级对运营无感知。

**评估**：改动集中在 `SubmissionServiceImpl.haSecondCheckPass`、`FourFactorSupport`、`SubmissionSupport`，无并行代码、无子线程事务、不动 `transactionTemplate`，比原"事务内并行"简单一个量级。同步部分保持现有语义，仅标签一处处理方式调整，**相比方案一（全量异步 + 最终一致治理）更轻，可先上**；若后续超大批量归档仍吃力，再升级为方案一。

### 4.2.1 实施状态（2026-10-07）

已在 marketing-megrez 仓库分支 `feature/batch-second-check-optimization` 落地：

1. `FourFactorSupport.batchCreateXzSingleActivity` 预取式重写：出资/主站商品按活动维度各一次、兴站五要素/四要素/白名单仓按省区维度各一次，外部 RPC 由 6N 次降为常数次；新增私有 `doCreateXzSingleActivity`；`queryAndBuildCreateXzSingleActivityDTO` 拆 7 参/8 参重载。原单活动入口 `createXzSingleActivity` 保持不动。
2. `SubmissionServiceImpl.haSecondCheckPass`：`createSkuSnTag` 移出主事务、在事务提交后同步执行（外部 RPC 不再占用 DB 连接、单个标签失败不再回滚已提交的复审结果）。`@DistributedLock` 仍覆盖整个方法（含 createTag RPC 时长），标签异步化（线程池/MQ）留待后续。

**验证（2026-10-08）**：已发布测试环境，批量复审效果良好（>20 活动不再超时，耗时日志"【提报平台】内务复核通过耗时"可见数量与耗时）。本机未能编译验证（m2 缺 SNAPSHOT jar、nexus 不可达、根 pom 既有配置问题），上线前需在 CI 编译，并回归**单个复审（N=1）** 与 **临时变更回调路径**（`TemporaryChangeManager`、`SubmissionExternalServiceImpl` 复用同一 `haSecondCheckPass`）。

### 4.3 方案三：下游提供批量能力（核实后不可行）

经核实 `MktTagFacade`（megrez `TagClient` 依赖的 `com.frxs.marketing.management.api.facade.MktTagFacade`）创建类方法仅两个，均为**单条粒度**：

- `createTag(TagCreateRequest)` — 创建单个营销标签
- `createTagWithRequestId(TagIdempotentCreateRequest)` — 幂等创建单个标签

全代码库不存在 `createTagList` / `batchCreateTag` / `batchAddTag` 等批量方法（营销智能侧的 `MktTagFacade` 结构相同且无幂等创建）。且本场景为"每个活动一个不同名称的标签"，跨活动天然需逐活动创建，单条请求内即使支持多 SKU 也只算一个标签。**结论**：方案三依赖下游新增批量 Facade（跨系统改造，营销智能/activity-management 配合），成本高，不作为本需求路径；如未来做平台级标签改造可另行评估。

## 5. 效果预估

以 50 个多品活动为例：

| 环节 | 当前 | 方案一 |
|------|------|--------|
| 建标签同步 Dubbo 次数 | 50（串行，每笔 ≤15s） | 0（事务外异步） |
| 兴站创建外部 RPC | 50×(多次)，同步串行 | 异步、按活动并行 |
| 主事务内外部调用 | 全部 | 无外部调用 |
| 接口响应 | 超时（>20 个） | 秒级 |

## 6. 影响范围

| 系统 | 影响 |
|------|------|
| marketing-megrez | `SubmissionServiceImpl.haSecondCheckPass`、`SubmissionSupport.createSkuSnTag`、`FourFactorSupport.batchCreateXzSingleActivity`、`SubmissionChecker.secondCheckRequestCheck`；新增异步执行与重试链路 |
| 营销智能（标签） | 无协议变更；变为异步调用 |
| million external / 兴站 | 无协议变更；并发需限流保护 |
| 前端 | 无变更 |

## 7. 风险与注意事项

1. **最终一致窗口**：异步化后"复审通过"与"标签/兴站创建完成"存在时间差；运营需要在复审已打标、但异步子任务未完成时，页面/查询能区分"进行中"，避免重复操作误判。
2. **兴站四要素依赖复审状态**：异步任务执行时要按当时明细判断目标活动是否需要创建，读取复审标记/状态的快照需在异步执行时重新校验，避免并发状态漂移。
3. **分布式锁 **：锁范围保持在主事务（状态更新），异步任务不进锁、不重复持锁；避免锁内做外部 RPC。
4. **线程/并发保护**：异步按活动并发需限流与线程池隔离，防止打爆下游（营销智能单次 Dubbo 超时 15s 不变）。
5. **失败重试与幂等**：异步子任务失败需记录并支持重试；重复执行需幂等（标签已存在则跳过、兴站关联已存在则跳过）。
6. **回滚**：接口协议不变，仅内部逻辑重组 + 新增异步链路，可按发布开关灰度、随时回退。

## 8. 测试要点

- [ ] 批量 20 / 50 / 100 个活动复审通过的响应时间（预期 < 5s）
- [ ] 复审通过后，商品标签最终创建成功（含已存在标签跳过逻辑）
- [ ] 兴站四要素单品活动最终创建成功（数量/关联校验）
- [ ] 异步子任务失败时留痕、可重试；重试幂等不产生重复标签/关联
- [ ] 部分活动状态异常时不阻塞其他活动
- [ ] 并发复审不同活动集时不互相阻塞（锁范围验证）
- [ ] 下游（营销智能、million external）在并发下的稳定性（限流生效）