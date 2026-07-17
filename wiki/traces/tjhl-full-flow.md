---
title: 天降好礼（TJHL）全链路系统流程
tags: [trace, tjhl, megrez, activity, venue, draw-engine, issue-award, tool-activity, funds]
created: 2026-05-20
updated: 2026-05-20
sources: [C:\Users\pc\IdeaProjects\demo\marketing-megrez, C:\Users\pc\IdeaProjects\demo\marketing-activity, C:\Users\pc\IdeaProjects\demo\marketing-venue, C:\Users\pc\IdeaProjects\demo\marketing-draw-engine, C:\Users\pc\IdeaProjects\demo\marketing-issue-award, C:\Users\pc\IdeaProjects\demo\marketing-tool-activity, C:\Users\pc\IdeaProjects\demo\marketing-funds, C:\Users\pc\IdeaProjects\demo\marketing-activity-management]
---

## 概述

天降好礼（TJHL）是兴盛优选营销体系中**跨域最多、链路最长**的活动玩法之一。从招商提报创建活动开始，到 C 端用户领取奖品，横跨 **8 个系统**。

代码标识：`TJHL`（`ActivityType.TJHL`，`DiscountTypeEnum.TJHL`）

创建渠道：`BIDDING`（招商渠道）

### 涉及系统一览

| 阶段 | 系统 | 领域 | 角色 |
|------|------|------|------|
| ① | [[wiki/entities/marketing-megrez|marketing-megrez]] | [[wiki/concepts/招商提报域|招商提报域]] | 招商创建提报活动 |
| ② | marketing-activity-management | [[wiki/concepts/招商提报域|招商提报域]] | 编排层（TJHL 占位未实现） |
| ③ | [[wiki/entities/marketing-activity|marketing-activity]] | [[wiki/concepts/营销玩法域|营销玩法域]] | 玩法实例创建/配置/事件 |
| ④ | [[wiki/entities/marketing-tool-activity|marketing-tool-activity]] | [[wiki/concepts/营销工具域|营销工具域]] | 优惠工具创建/激活/冻结 |
| ⑤ | [[wiki/entities/marketing-funds-facade-api|marketing-funds]] | [[wiki/concepts/招商提报域|招商提报域]] | 资金预算冻结/核销 |
| ⑥ | [[wiki/entities/marketing-venue|marketing-venue]] | [[wiki/concepts/营销玩法域|营销玩法域]] | C 端会场展示/领取/发奖 |
| ⑦ | [[wiki/entities/marketing-draw-engine|marketing-draw-engine]] | [[wiki/concepts/营销玩法域|营销玩法域]] | 抽奖引擎 |
| ⑧ | [[wiki/entities/marketing-issue-award|marketing-issue-award]] | [[wiki/concepts/营销玩法域|营销玩法域]] | 奖品发放 |

---

## 阶段一：招商提报创建（megrez）

### 识别方式

TJHL **没有独立的活动类型枚举**，而是复用标准活动类型（如 `DAN_PQ`），通过两个维度区分：

1. **URL 前缀 `/tjhl/`** — 所有 Controller 注册双路径：`/activity/change` 和 `/tjhl/activity/change`
2. **创建渠道 `createChannel = BIDDING`** — 在 `ActivityChangeController.temporarySubmit()` 中根据路径设置

```java
// ActivityChangeController.java:68
if (uri.startsWith("/tjhl")) {
    request.setCreateChannel(CreateChannelEnum.BIDDING.getValue());
}
```

### 创建流程

```
ActivityChangeController.temporarySubmit()
  → ActivityChangeController.temporarySubmitActivity()
    → SubmissionServiceImpl.temporarySubmitActivity()
      → SubmissionSupport.createActivity()  // 创建提报活动
      → 自动执行初审
      → 发送初审 MQ
```

### 审核流程

与标准提报活动相同：

```
创建（DRAFT）
  → 初审（WAIT_HA_CHECK → haFirstAudit）
  → 绑定商品（bindItem）
  → 复审（haSecondCheckPass）← 触发同步到 marketing-activity
  → 运营审批设计需求
  → 设计组长分派
  → 提交设计结果
  → 审核设计结果
  → CMS 搭建完成
  → 活动接收
```

### 复审同步

复审通过更新 `t_submission_activity` 表，然后发 MQ 同步到 marketing-activity（详见 [[wiki/traces/submission-sync-to-activity]]）。

---

## 阶段二：玩法实例创建（marketing-activity）

### MQ 消费

`SubmissionActivityChangeListener` 消费 `MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC`，按 `changeType` 分发：

```
syncSubmissionChange()
  → secondAuditChangSync()
    → 按活动类型分发（PROMOTION_SINGLE 等）
      → saveActivity()       // 1. 保存活动
        → 写入 t_activity_submission
        → 写入 t_activity_submission_ext
      → doCreateToolAndActivity()  // 2. 创建工具（调用 tool-activity）
      → doActiveActivity()         // 3. 激活活动
```

### 活动类型定义

在 marketing-activity 中，TJHL 定义为 `ActivityType.TJHL`，有对应的节点类型 `TJHL_CONFIG`：

- `t_activity_instance.activityType = TJHL`
- `t_activity_instance_node.nodeType = TJHL_CONFIG`
- 节点属性 `CROWD_DATE_CONFIG` 存储人群日期和奖品配置

### TJHL 专属组件

| 组件 | 文件 | 职责 |
|------|------|------|
| TjhlConfigComponent | `flow/component/config/TjhlConfigComponent.java` | TJHL 配置节点创建/编辑后处理 |
| TjhlNodeManager | `flow/manager/TjhlNodeManager.java` | 处理 `CROWD_DATE_CONFIG` 属性，维护奖品ID映射 |
| CrowdDateV2Validator | `flow/validator/save/CrowdDateV2Validator.java` | TJHL 人群日期抽奖配置校验 |
| TjhlTicketCountRuleValidator | `flow/validator/save/TjhlTicketCountRuleValidator.java` | 智能推荐券数量校验（单次下发、必中、分人群） |
| RiskCrowdRuleValidator | `flow/validator/run/RiskCrowdRuleValidator.java` | 活动类型为 TJHL 时触发风控校验 |

---

## 阶段三：优惠工具创建（marketing-tool-activity）

`doCreateToolAndActivity()` 通过活动管理中心或直接调用 [[marketing-tool-activity]] 创建优惠工具，走标准的 12 步创建流程：

1. 前置处理器链
2. 构建主实体 `t_marketing_tool_activity`
3. 16 个规则处理器 → `t_marketing_tool_custom_rule`
4. 构建承担方 → `t_marketing_tool_activity_bearer`
5. 构建二级渠道 → `t_marketing_tool_activity_channel`
6. 构建来源类型 → `t_marketing_tool_activity_source_type`
7. 构建扩展属性 → `t_marketing_tool_activity_ext`
8. 构建索引 → `t_marketing_tool_activity_index`
9. 构建出资业务方 → `t_marketing_tool_fund_business`
10. 就绪处理器链
11. 事务批量保存
12. 发送创建成功 MQ

### 工具激活

创建完成后异步激活工具，激活链路：

```
ToolServiceImpl.doCreateTool()
  → toolActivityManager.createTool()
  → toolActivityManager.asyncActivityTool()  // 异步激活
    → 触发 BudgetPlanFacade.activeBudgetPlan()
      → 资金预算冻结（见阶段四）
```

---

## 阶段四：资金预算冻结（marketing-funds）

工具激活时调用资金预算系统的 `BudgetPlanFacade.activeBudgetPlan()`：

```
activeBudgetPlan(BaseBudgetReq)
  → BudgetService.activePlan()
    → 查找预算计划（t_marketing_budget_plan）
    → 状态校验（REJECT 抛异常，ACTIVE 直接返回）
    → ActiveBudgetProcessor.execute()
      → fundClient.activityAccount(fundRequest)
        → 资金系统冻结
      → 保存流水 t_marketing_budget_journal
      → 更新计划状态
```

详见 [[wiki/traces/budget-activation-timeout]]。

---

## 阶段五：会场 C 端交互（marketing-venue）

这是 TJHL **最核心的业务阶段**，C 端用户的领取/发奖/推荐都在这里完成。

### Facade 接口

`TjhlFacade`（Dubbo 服务 v1.0.0）提供三个核心接口：

| 接口 | 说明 | 适用版本 |
|------|------|---------|
| `receive()` | 用户自动领取 | 全版本 |
| `issue()` | 手动发放 | 运营后台触发 |
| `awardRecommend()` | 智能推荐奖品 | v3/v5 推荐版 |

### 领取流程（receive）

```
TjhlFacade.receive()
  → TjhlServiceImpl.receive()
    → 参数校验
    → 检查是否已投放（Redis: M:V:TJHL:AWARD）
    → 开关校验（Apollo: receiveSwitch）
    → 活动校验（活动关闭/门店异常）
    → 重复领取检查（Redis + 发放记录）
    → 人群匹配（TjhlCrowdManager）
    → 版本路由：
      ├── v3/v5 → TjhlRecommendService（智能推荐）
      ├── v6 → TjhlCrowdDateService（人群日期优化版）
      └── 老版本 → TjhlLotteryAlgorithmManager（按人群+日期抽奖）
    → TjhlIssueManager.issue() → 调用 marketing-issue-award 发奖
```

### 智能推荐流程（awardRecommend）

```
TjhlRecommendServiceImpl.awardRecommend()
  → 校验活动
  → 人群匹配
  → 智能推荐算法（按人群+历史行为）
  → Redis 缓存推荐结果（M:V:TJHL:RCD:AWARD）
  → 返回推荐奖品列表
```

### 人群日期发放（v6 版本）

```
TjhlCrowdDateServiceImpl.deliveryReceive()
  → 获取 TJHL_CONFIG 节点配置
  → 重复领取检查（Redis: M:V:TJHL:CD）
  → 人群匹配
  → 抽奖算法选奖品
  → 库存过滤
  → 发奖
```

### TJHL Redis 缓存键

| 键模式 | 用途 |
|--------|------|
| `M:V:TJHL:AWARD:{activity}:{crowd}:{user}` | 投放标识，防刷 |
| `M:V:TJHL:DELIVER:{activity}:{crowd}:{user}` | 发放标签 |
| `M:V:TJHL:QUOTA:{activity}` | 奖品库存额度 |
| `M:V:TJHL:RCD:AWARD:{activity}:{crowd}:{user}` | 推荐奖品缓存 |
| `M:V:TJHL:RCD:CALL:{activity}:{crowd}:{user}` | 推荐已调用标识 |
| `M:V:TJHL:CD:{activity}:{crowd}:{user}` | 人群日期已领取 |
| `M:V:TJHL:L:A:{activity}:{user}` | 领取分布式锁 |

### Apollo 动态配置

前缀 `com.frxs.marketing.venue.config.tjhl.`：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `receiveSwitch` | false | 领取总开关 |
| `addDynamicSwitch` | false | 动态时间开关 |
| `recommendVenueSwitch` | true | 会场投放开关 |
| `awardLock.quota` | 50 | 奖品加锁阈值 |

### 错误码

| 错误码 | 描述 | 说明 |
|--------|------|------|
| 800 | 活动参数异常 | TJHL_PARAM_ERROR |
| 801 | 活动开关关闭 | TJHL_APOLLO_ERROR |
| 802 | 门店状态不对 | TJHL_STORE_ERROR |
| 803 | 用户不在人群中 | TJHL_CROW_ID_ERROR |
| 804 | 该人群没找到奖品 | TJHL_CROW_AWARD_ERROR |
| 805 | 推荐异常 | TJHL_RECOMMEND_ERROR |
| 807 | 已参与过推荐 | TJHL_ACTIVITY_PARTICIPATED_ERROR |
| 808 | 系统繁忙 | TJHL_BUSY_ERROR |
| 809 | 领券失败 | TJHL_RECEIVE_ERROR |

---

## 阶段六：抽奖引擎（marketing-draw-engine）

`TjhlLotteryAlgorithmManager` 调用抽奖引擎的 `LotteryFacade.draw()`：

```java
// TjhlLotteryAlgorithmManager
draw() → MarketingDrawEngineClient.draw()
  → LotteryFacade.draw()
    → 活动准入检查（t_activity_base_info）
    → 抽奖算法（wrr / 按人群权重）
    → 记录抽奖结果（t_draw_lottery_record）
    → 兑奖
```

### 抽奖引擎核心表

| 表名 | 说明 |
|------|------|
| `t_activity_base_info` | 抽奖活动基础信息 |
| `t_activity_award_pool` | 奖池定义 |
| `t_activity_award` | 奖品定义（关联券工具） |
| `t_activity_algorithm` | 抽奖算法配置 |
| `t_activity_quota_rule` | 抽奖指标规则 |
| `t_draw_lottery_record` | 开奖记录 |
| `t_draw_participate_record` | 参与记录 |
| `t_claim_record` | 兑奖记录 |
| `t_award_issue_record` | 奖品发放记录 |
| `t_activity_lottery_record` | 营销活动抽奖记录 |

---

## 阶段七：奖品发放（marketing-issue-award）

`TjhlIssueManager` 调用 `ReliableClaimV1Facade.reliableClaim()` 完成奖品发放：

```java
TjhlIssueManager.issue()
  → ReliableClaimV1Facade.reliableClaim()
    → 同步模式：扣库存 → 发放 → 记录 → 失败回滚
    → 异步模式：校验 → 幂等 → 保存请求 → 线程池异步处理
```

### 发奖相关表

| 表名 | 说明 |
|------|------|
| `t_activity_award` | 活动奖品定义 |
| `t_award_issue_record` | 奖品发放记录 |
| `t_issue_success_record` | 发放成功记录（ES 也有一份） |
| `t_issue_fail_record` | 发放失败记录（可重试） |
| `t_delay_issue_record` | 延迟发放记录 |
| `t_original_request` | 原始请求记录（幂等） |

---

## activity-management 编排层

在 `marketing-activity-management` 中，TJHL 枚举已定义但业务逻辑尚未实现：

- `DiscountTypeEnum.TJHL("TJHL", "天降好礼")` — 归类为 `venueDiscount()`（会场优惠）
- `ActiveDiscountDispatch` 和 `ActiveDiscountInvalidDispatch` 中 `venueDiscount()` 分支为**空实现**

说明 TJHL 的工具激活/失效不走 activity-management 编排层，而是由 marketing-activity 直接驱动。

---

## 完整数据流图

```
megrez（招商提报）
  │ 创建提报活动（createChannel=BIDDING）
  │ 初审 → 绑定商品 → 复审
  │ t_submission_activity.secondCheckFlag = 1
  │
  ├─ MQ ──────────────────────────────────┐
  │ MARKETING_SUBMISSION_ACTIVITY_CHANGE   │
  │                                        ▼
  │                          marketing-activity（玩法系统）
  │                            │ 创建玩法实例
  │                            │ t_activity_instance
  │                            │ t_activity_submission
  │                            │ t_activity_instance_node（TJHL_CONFIG）
  │                            │
  │                            ├──→ marketing-tool-activity（工具活动）
  │                            │      │ t_marketing_tool_activity
  │                            │      │ t_marketing_tool_custom_rule
  │                            │      │ t_marketing_tool_activity_bearer
  │                            │      │
  │                            │      └──→ marketing-funds（资金预算）
  │                            │             │ t_marketing_budget_plan
  │                            │             │ t_marketing_budget
  │                            │             │ t_marketing_budget_journal
  │                            │
  │                            └── 配置 TJHL_CONFIG 节点（人群/日期/奖品）
  │
  ▼
marketing-venue（会场 - C端）
  │ TjhlFacade
  │  ├─ receive()  — 用户领取
  │  ├─ issue()    — 手动发放
  │  └─ awardRecommend() — 智能推荐
  │
  ├──→ marketing-draw-engine（抽奖）
  │      │ t_activity_base_info
  │      │ t_activity_award_pool
  │      │ t_activity_award
  │      │ t_draw_lottery_record
  │
  └──→ marketing-issue-award（发奖）
         │ t_activity_award
         │ t_award_issue_record
         │ t_issue_success_record
         │ t_issue_fail_record
         │ t_original_request
```

---

## 全量表清单

### megrez（提报系统）

| 表名 | 说明 |
|------|------|
| `t_submission_activity` | 提报活动主表（secondCheckFlag, businessStatus 等） |
| `t_submission_activity_ext` | 扩展属性 JSON |
| `t_submission_activity_item` | 商品关联 |
| `t_submission_activity_handler` | 处理人快照 |
| `t_submission_activity_item_scope` | 商品橱窗 |
| `t_marketing_fund` | 出资信息 |
| `t_marketing_fund_detail` | 出资明细 |

### marketing-activity（玩法系统）

| 表名 | 说明 |
|------|------|
| `t_activity_submission` | 提报活动同步记录 |
| `t_activity_submission_ext` | 同步扩展信息 |
| `t_activity_instance` | 玩法实例主表 |
| `t_activity_instance_node` | 实例节点（含 TJHL_CONFIG） |
| `t_activity_instance_node_attr` | 节点属性（含 CROWD_DATE_CONFIG） |
| `t_activity_instance_node_rule` | 节点规则 |
| `t_activity_template` | 玩法模板 |
| `t_activity_template_node` | 模板节点 |
| `t_activity_resource` | 活动资源 |
| `t_activity_operation_log` | 操作日志 |

### marketing-tool-activity（工具活动）

| 表名 | 说明 |
|------|------|
| `t_marketing_tool_activity` | 工具活动主表 |
| `t_marketing_tool_custom_rule` | 规则 KV（16 种规则） |
| `t_marketing_tool_activity_bearer` | 承担方出资权重 |
| `t_marketing_tool_activity_channel` | 二级渠道 |
| `t_marketing_tool_activity_index` | 索引 KV |
| `t_marketing_tool_activity_ext` | 扩展属性 KV |
| `t_marketing_tool_activity_source_type` | 来源类型 |
| `t_marketing_tool_fund_business` | 出资业务方 |
| `t_marketing_tool_activity_skusn_rel` | SKU 关联 |
| `t_marketing_tool_activity_operation_journal` | 操作流水 |

### marketing-funds（资金预算）

| 表名 | 说明 |
|------|------|
| `t_marketing_budget_plan` | 预算计划 |
| `t_marketing_budget` | 预算 |
| `t_marketing_budget_journal` | 预算流水 |
| `t_marketing_budget_rate` | 出资方比例配置 |
| `t_marketing_budget_bear_config` | 承担方配置 |
| `t_marketing_budget_index` | 预算索引 |
| `t_marketing_budget_org` | 预算组织 |
| `t_marketing_budget_approval_journal` | 审核流水 |
| `t_marketing_budget_tool_request_note` | 工具申请单 |
| `t_marketing_budget_user_apply` | 预算申请人 |
| `t_marketing_budget_user_approval` | 预算审核人 |
| `t_marketing_account_bill` | 账户账单 |
| `t_marketing_account_refund_stats` | 退款统计 |

### marketing-draw-engine（抽奖引擎）

| 表名 | 说明 |
|------|------|
| `t_activity_base_info` | 抽奖活动基础信息 |
| `t_activity_award_pool` | 奖池 |
| `t_activity_award` | 奖品 |
| `t_activity_algorithm` | 算法配置 |
| `t_activity_quota_rule` | 指标规则 |
| `t_draw_lottery_record` | 开奖记录 |
| `t_draw_participate_record` | 参与记录 |
| `t_claim_record` | 兑奖记录 |
| `t_award_issue_record` | 发放记录（draw-engine 也有） |
| `t_activity_lottery_record` | 抽奖记录 |

### marketing-issue-award（奖品发放）

| 表名 | 说明 |
|------|------|
| `t_activity_award` | 活动奖品定义 |
| `t_award_issue_record` | 奖品发放记录 |
| `t_issue_success_record` | 发放成功记录 |
| `t_issue_fail_record` | 发放失败记录 |
| `t_delay_issue_record` | 延迟发放记录 |
| `t_original_request` | 原始请求（幂等） |
| `t_issue_award_template` | 发放模板 |
| `t_task_info` | 任务信息 |

### marketing-venue（会场 - 无专用 TJHL 表）

marketing-venue 的 TJHL 模块**没有专用数据库表**，所有数据通过以下方式管理：
- Redis 缓存（防刷/配额/推荐结果）
- Apollo 配置中心（动态开关）
- ES 索引（发放记录查询）
- Dubbo 调用下游系统持久化
