---
title: 提报活动多活动批量报名接口方案
tags: [synthesis, requirement, marketing-megrez, 30C, batch, performance]
created: 2026-10-20
updated: 2026-12-04
sources: []
---

# 提报活动多活动批量报名接口方案

## 背景

30C 需求：在提报活动现有「报名」能力基础上，增加**多活动批量报名**。

现有报名入口是 `POST /activity/change/bindItem`（同时暴露 `/tjhl/activity/change/bindItem`）：一次只能操作**一个提报活动**，请求携带活动 ID、橱窗 ID 和一批 SKU。前端若要给多个活动报同一批商品，只能循环调用，每次都要重复查活动、查商品、走提报规则校验、写库并创建兴站单品活动，活动数一多接口耗时线性增长。

本方案新增一个独立接口，不改动现有 `bindItem` 的行为。相关背景见 [[wiki/entities/marketing-megrez|marketing-megrez]]。

## 需求边界（已确认）

| 项 | 结论 |
|----|------|
| SKU 与活动关系 | 所有活动共用同一批 SKU |
| 报名类型 | 仅普通报名（bindItem），不含临时变更报名 |
| 橱窗 | 支持逐活动指定映射（2026-12-04 起，见下方增量章节）；不传映射列表则各活动使用自己的一级橱窗（沿用现有逻辑） |
| 数量上限 | 活动 ≤ 20，SKU ≤ 500 |
| 错误处理 | 活动之间相互隔离；单活动内提报规则失败按 SKU 返回 |

## 接口定义

`POST /activity/change/multiActivityBindItem`（`/tjhl/activity/change/multiActivityBindItem` 同）

### 请求参数

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，最多 20 个，重复 ID 自动去重 |
| bindSkuSns | Set\<String\> | 是 | 共用的商品 SKU 列表，最多 500 个 |
| itemScopeId | Long | 否 | （2026-12-04 起删除，由 activityScopeRelations 取代，见下方增量章节） |
| userId / userName | String | 是 | 操作人，由现有 HTTP 切面从登录态写入 |

### 响应参数

| 字段 | 类型 | 说明 |
|------|------|------|
| activityResults | List | 每个活动一条 |
| — activityId | Long | 提报活动 ID |
| — activityError | String | 活动级错误（活动失效、已复审、可编辑时间已过、锁冲突等）。有值时该活动未报名 |
| — failSkuSns | Set\<String\> | 提报规则校验失败、未报名的 SKU；为空表示全部通过 |
| — saleRegionCode | Integer | 销售区域 |
| — secondSaleRegionCode | Integer | 二级区域 |
| — activityDate | Date | 活动日期 |

## 处理流程

1. **参数校验**：活动 ID、SKU 非空；活动数 ≤ 20、SKU 数 ≤ 500；活动 ID 去重。
2. **开启请求级本地缓存**：`BindItemLocalCache.open()`，只在当前线程生效，请求结束在 `finally` 中关闭。未开启时所有外部调用走原逻辑。
3. **商品信息一次性预加载**：`searchReportInfo` 查询全部 SKU。当前实现中商品信息与活动区域、活动日期无关，整个请求只查一次。
4. **逐活动处理**（顺序执行，互不影响）：
   1. 按活动 ID 获取分布式锁，锁 key 与现有 `bindItem` 完全一致；加锁失败只记录该活动错误，继续下一个。
   2. 补齐橱窗：未指定时查询该活动的一级橱窗。
   3. 校验：临时变更拦截、活动存在性/失效状态、已复审状态、可编辑时间。
   4. 单活动事务内完成：商品查询结果取独立副本 → 单品促销售价校验 → 联合出资供应商校验 → 提报规则校验（失败 SKU 从本活动商品列表移除）→ **主商品**落库、橱窗绑定、失败规则状态更新、操作记录。兴站商品不在主事务内绑定。
   5. 记录该活动结果：活动级错误或规则失败 SKU 集合。
   6. 释放锁。
5. **异步补绑兴站商品**：主事务成功后，把活动提交到本地线程池，异步计算并写入兴站五要素/四要素商品；异步任务获取与单活动相同的活动锁。失败只记录日志，由每 10 分钟运行的 `InitXzItemMakeUpJob` 兜底补偿。
6. **不创建兴站单品活动**：正常报名会拒绝已复审活动，而兴站单品活动只在活动复审通过后创建；因此本流程中的报名成功活动一定不满足创建条件，无需调用兴站创建逻辑（现有单活动接口内的创建步骤在此场景同样是空操作）。
7. **关闭缓存并返回**：按活动汇总。

## 性能设计

| 项 | 现有方式（前端循环 N 次） | 新接口 |
|----|--------------------------|--------|
| 商品信息查询 | N 次 | **1 次** |
| 活动/扩展信息查询 | 约 4N 次 | 约 4N 次（DB，按活动） |
| 规则引擎本地计算 | N 次 | N 次（10k 次 SKU 规则计算，CPU 为主） |
| 规则引擎外部查询（促销/黑名单/品牌白名单） | N × 2~3 次 | 请求内按相同入参缓存，通常 **1~3 次** |
| 兴站商品绑定（映射 + 商品查询） | 同步 N × 6~7 次 RPC | **异步**，不占响应时间；兴站商品查询按并集批量 |
| 兴站单品活动创建 | N × 6~7 次外部 RPC（实际为空操作） | **0 次** |
| 分布式锁 | 每活动 1 把 | 每活动 1 把，活动间不互相阻塞 |
| 事务 | 每活动 1 个 | 每活动 1 个 |

关键点：

- **商品信息整个请求只查一次**：`GoodsSearchServiceImpl.searchReportInfo` 实际只按 SKU 查询，区域和日期未参与查询；每个活动使用独立副本，避免规则校验移除失败 SKU 时互相影响。
- **外部查询请求级缓存**：`BindItemLocalCache` 基于 ThreadLocal，只在多活动入口开启。缓存促销 SKU 信息、黑名单规则引擎结果、品牌白名单校验结果，key 由排序后的入参构成。未开启缓存时（现有单活动链路）直接执行原逻辑，零影响。
- **兴站商品异步补绑**：主流程只绑定用户选中的商品，兴站商品由本地线程池异步补绑；线程池失败只记日志，由现有 `InitXzItemMakeUpJob`（每 10 分钟）兜底。
- **兴站商品查询批量化**：`getXzItemInfos` 原来对每个主站 SKU 调一次 `querySegment`（单活动最多 500 次外部调用），已改为收集兴站 SKU 并集、按 500 分片批量查询；该优化对现有单活动链路同样生效。
- **锁与事务按活动隔离**：单个活动被锁、校验失败或落库失败，不影响其他活动，符合前端按活动展示失败原因的要求。
- **顺序执行，不并行**：避免事务上下文、登录态和连接池的额外复杂度。

## 代码改动清单

| 文件 | 操作 | 说明 |
|------|------|------|
| `MultiActivityBindItemRequest.java` | 新增 | 多活动报名入参 |
| `MultiActivityBindItemResult.java` | 新增 | 按活动分组的结果 |
| `MultiActivityBindActivityResult.java` | 新增 | 单活动结果（错误 + 规则失败 SKU + 活动信息） |
| `BindItemLocalCache.java` | 新增 | 请求级本地缓存（ThreadLocal，仅多活动入口开启） |
| `XzItemBindAsyncHandler.java` | 新增 | 兴站商品异步补绑线程池（失败由补偿 Job 兜底） |
| `PromotionClient.java` | 修改 | 促销 SKU 信息查询接入本地缓存 |
| `ProductBannedMarketClient.java` | 修改 | 黑名单规则引擎批量查询接入本地缓存 |
| `ActivityManagementClient.java` | 修改 | 品牌白名单校验接入本地缓存 |
| `SubmissionService.java` | 新增方法 | `multiActivityBindItem` |
| `SubmissionServiceImpl.java` | 新增方法 | 缓存开关、预加载、逐活动锁/校验/事务、提交异步兴站补绑 |
| `ActivityChangeController.java` | 新增端点 | `POST /activity/change/multiActivityBindItem` |
| `SubmissionSupport.java` | 新增重载/方法 | `bindItem(request, goodList, makeUpXzItem)`；`makeUpXzItems` 异步补绑；兴站商品并集批量查询 |

## 风险与边界

| 风险 | 级别 | 说明 | 处理 |
|------|------|------|------|
| 活动级校验失败阻断该活动 | 中 | 活动失效、已复审、可编辑时间已过等错误无法归到单个 SKU | 返回 `activityError`，其他活动继续 |
| 部分 SKU 查不到商品 | 低 | 沿用现有单活动逻辑：查到的商品正常报名，未查到的商品不报名，也不在失败集合中体现 | 与现有行为一致；如需明确返回，可在后续迭代补充「未查询到商品」集合 |
| 规则引擎 CPU 耗时 | 中 | 20 活动 × 500 SKU 会产生 1 万次规则计算，外部查询已缓存，但本地计算仍在同步链路 | 已加耗时日志；上线前压测 20×500，必要时再按规则配置复用整份校验结果 |
| 兴站商品异步延迟 | 中 | 主流程返回时兴站商品尚未写入，通常秒级完成；若运营立即提交复审，存在极小时间窗 | 本地线程池立即处理 + `InitXzItemMakeUpJob` 每 10 分钟兜底；异常只记日志 |
| 异步任务丢失 | 低 | 本地线程池在进程重启/宕机时可能丢失未执行任务 | 依赖现有 10 分钟补偿 Job，最终一致 |
| 异步与补偿并发 | 低 | 异步任务与补偿 Job 同时处理同一活动时，理论上可能重复计算兴站商品 | 异步任务持活动锁；`bindItem` 按扩展信息去重；补偿 Job 为既有链路，未改动 |
| 本地缓存一致性 | 低 | 缓存为单次请求内快照，外部数据在请求期间变化不会反映 | 仅在一个请求内复用，请求结束即清理；不跨请求 |
| 单活动事务时间偏长 | 低 | 单活动一次插入 500 条商品 | 与现有单活动报名上限一致 |
| 兴站创建时机 | 低 | 新接口不创建兴站单品活动 | 已核实正常报名会拒绝已复审活动，单活动接口内的创建实际不会执行；兴站活动仍由复审通过后的流程创建 |

## 验收标准

1. **功能**：3 个活动 × 100 个 SKU 一次提交，主商品报名成功，商品与橱窗关系正确；兴站商品在秒级内异步补齐。
2. **错误隔离**：一个活动已失效/已复审，其余活动正常报名；规则校验失败的 SKU 只出现在对应活动的 `failSkuSns` 中。
3. **橱窗**：传 `itemScopeId` 时所有活动使用该橱窗绑定；不传时各活动使用自己的一级橱窗；兴站商品绑定到同一橱窗。
4. **锁冲突**：手工占用某个活动的锁，该活动返回锁冲突错误，其他活动不受影响。
5. **边界**：活动数 > 20 或 SKU 数 > 500 时直接返回参数错误。
6. **缓存**：同一请求内，促销 SKU 查询、黑名单规则、品牌白名单校验对相同入参只调用一次（可通过日志/调用计数验证）；单活动报名链路无缓存行为变化。
7. **异步补偿**：模拟异步任务失败，确认 `InitXzItemMakeUpJob` 在下一个周期补齐兴站商品。
8. **性能**：20 活动 × 500 SKU 同步响应时间满足网关超时要求；日志中可见总耗时。
9. **回归**：现有 `POST /activity/change/bindItem`、`temporaryBindItem` 行为不变（包括兴站商品同步补绑）。

## 实现状态

- 分支：`feature/multi-activity-bind-item`（marketing-megrez）
- 已通过 Maven 编译（facade-api / common / dal / integration / service-impl / facade-impl / app 全部 SUCCESS）
- 待办：联调前端按活动展示结果；测试环境压测 20×500 规模；验证缓存命中与异步补偿

## 2026-12-04 增量：逐活动映射橱窗（activityScopeRelations）

多活动共用一个 `itemScopeId` 无法表达「每个活动关联自己对应的二级橱窗」。前端先调 [[wiki/synthesis/scope-consistent-query|scope-consistent-query]] 判断结构一致并拿到各活动橱窗详情，运营逐活动选择后，本接口按映射逐活动报名。相关事故：[[wiki/traces/bind-cross-activity-scope|bind-cross-activity-scope]]（多活动报名传错橱窗 ID，商品集关联写到别的活动名下）。

### 入参变更

| 字段 | 变更 |
|------|------|
| activityIds / bindSkuSns | 不变（≤20 / ≤500） |
| itemScopeId | **删除**（前后端同版本上线，无过渡窗口） |
| activityScopeRelations | **新增**：List，元素 {activityId, itemScopeId, itemScopeName} |

### 每条映射：itemScopeId 与 itemScopeName 二选一

| 场景 | 行为 |
|------|------|
| 传 ID | 直接用，不查库（信任模型与现有单活动 bindItem 一致） |
| 传 name | 请求前置阶段批量解析：一次查出全部活动橱窗，内存按 (activityId, itemScopeName) 解析成 scopeId，解析后与 ID 路径逻辑一致 |
| name 解析不到 / 同名多条歧义 | 整请求参数错误，所有活动不报名 |
| ID、name 都传或都不传 | 整请求参数错误（调用方保证二选一，边界防御校验兜住前端偏差） |

### 结构校验（严格一一对应）

- 映射列表整体不传 → 全部活动兜底各活动自己的一级橱窗（原语义保留）
- 列表传了 → 必须与 activityIds 完全一一对应：每活动恰好一条、无重复 activityId、无列表外 activityId，违反 → 整请求参数错误
- 不允许「部分映射 + 部分兜底」的混合调用
- **不做业务校验**：不校验橱窗归属、不强制层级、不校验跨活动同名对应——与现有单活动 bindItem 信任模型一致（consistent 接口的签名用 name+level，正说明同活动内 name 可能不唯一）

### 实现影响

- name 解析在逐活动循环之前完成（批量 1 次查询），循环内（锁 → 校验 → 事务 → 兴站异步）零改动
- 兴站异步补绑零改动：successActivityScopeMap 本就按活动逐个传 resolved scope
- 响应 DTO、校验器、锁与事务模型均不变

## 关联

- [[wiki/synthesis/multi-activity-scope-relation|multi-activity-scope-relation]] — 本次迭代整体技术方案（逐活动映射橱窗，含接口示例）
- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/synthesis/batch-second-check-optimization|batch-second-check-optimization]] — 同类批量接口超时治理经验（兴站批量创建复用其成果）
- [[wiki/traces/submission-activity-receive|submission-activity-receive]] — 30C 提报活动接收接口