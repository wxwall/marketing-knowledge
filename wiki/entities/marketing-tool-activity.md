---
title: marketing-tool-activity — 营销工具活动管理
tags: [entity, system, marketing-tool, domain-tool]
created: 2026-05-18
updated: 2026-05-18
sources: [raw/karpathy-llm-wiki.md]
---

## 项目定位

**所属领域**: [[wiki/concepts/营销工具域|营销工具域]]

营销工具活动的底层支撑项目，负责工具在 **创建、激活、冻结、解冻、失效** 全生命周期的管理。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-tool-activity`

## 核心架构

### 入口演化

旧入口 `ToolActivityBaseFacade` 通过 `operationType` 字符串分发 → 新入口 `ToolActivityPlatformFacade` 用显式方法名（create/active/freeze/unfreeze/invalidate）。

### 策略工厂分发

```
ToolActivityPlatformFacadeImpl
  → ToolActivityBaseServiceImpl.create()
    → Redis分布式锁
    → requestCode 幂等
    → ToolActivityStrategyFactory.getStrategy(request).execute(request)
```

### 双状态模型

| 字段 | 枚举 | 说明 |
|------|------|------|
| activityStatus | WAIT/ACTIVE/EXPIRED | 活动生命周期 |
| businessStatus | NORMAL/FROZEN/ANOMALOUS | 业务状态 |

## 创建流程（12步）

1. doBeforeCreateHandle — 前置处理器链
2. buildToolActivity — 构建主实体
3. buildToolActivityRule — 16个规则处理器 → List\<ToolCustomRule\>
4. buildToolActivityBearer — 成本承担方
5. buildSecondaryChannels — 二级渠道
6. buildSourceType — 来源类型
7. buildToolActivityExt — 3个扩展构建器
8. buildToolActivityIndex — 2个索引构建器
9. buildMarketingToolFundBusiness — 出资业务方
10. doReadyCreateHandle — 就绪处理器链
11. 事务批量保存
12. 发送创建成功 MQ

## 激活流程（active）

激活入口为 `ToolActivityPlatformFacadeImpl.active()`，通过策略工厂分发到 `ToolActivityActiveStrategy.execute()`：

```
active(ToolActivityOperateRequest)
  → execute(ToolActivityActiveRequest)
    → 幂等校验（已激活直接返回）
    → 数据检查（来源类型/标签/状态）
    → 事务内：
      → toolActivitySupport.active() — 更新 DB 状态 + 写操作流水
      → 父类逻辑处理链
      → 激活后置处理链（ActiveHandlerFactory）
      → 删除缓存 + 统计指标初始化 + 索引维护
    → 事务后：
      → doNotify() — 发送状态变更 MQ
```

### 激活 MQ 消息

- **Topic**: `MARKETING_TOOL_ACTIVITY_STATUS_MSG_TOPIC`
- **消息体**: `ToolActivityStatusMsg`（含 activityId + eventType=ACTIVE）
- **消费端**: `ToolActivityStatusMsgListener`（同 topic 消费），消费后执行：
  1. `bindToolActivityRuleGroupRelation()` — 绑定规则组关系
  2. `removeAllCache()` — 删除自动领券/券后价/商品展示缓存
  3. `sendRiskMQ()` — 转发风控 MQ
  4. `updateFrozenQty()` — 修改预冻结库存（单品促销）
  5. `writerCache()` — 写入缓存

### 与创建流程的 MQ 区别

创建流程在第 12 步发的是**创建成功 MQ**，激活发的则是**状态变更 MQ**，两者 topic 不同、用途不同。

## 16个规则处理器

最核心的为 **R12UseScopeBuildHandler**（适用范围），通过 `Rule12ScopeStrategyFactory` 按 ScopeEnum 分发。

规则组策略（RuleGroupStrategy）管理: SKU、品牌、SPU、门店、门店分组、供应商、橱窗、门店SKU数量。

## 数据实体

| 实体 | 表名 | 说明 |
|------|------|------|
| ToolActivity | t_marketing_tool_activity | 活动主表 |
| ToolCustomRule | t_marketing_tool_custom_rule | 规则 KV |
| ToolActivityIndex | t_marketing_tool_activity_index | 索引 KV |
| ToolActivityExt | t_marketing_tool_activity_ext | 扩展属性 KV |
| ToolActivityBearer | t_marketing_tool_activity_bearer | 承担方出资权重 |

## 架构特点

- SPI 链式处理（Spring 注入 List\<Handler\>）
- 策略模式（规则/索引/扩展均通过工厂分发）
- 双状态控制（比单一状态机更灵活）
- MQ 异步解耦
- 幂等设计（requestCode + 状态前置检查）
- KV 存储模式（schema-less 适应不同工具类型）
