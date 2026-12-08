---
title: 天降好礼（TJHL）活动实例创建时的人群时间判断
tags: [trace, tjhl, marketing-activity, crowd, validator, instance-save]
created: 2026-11-27
updated: 2026-11-27
sources: [C:\Users\pc\IdeaProjects\demo\marketing-activity]
---

## 背景

在 [[wiki/entities/marketing-activity|marketing-activity]] 中创建（保存）天降好礼（TJHL）玩法实例时，平台会对"人群 + 时间"做校验。问题聚焦：**创建实例时关于人群时间的判断逻辑是怎样的**。

代码标识：`CROWD_DATE_CONFIG`（节点属性，存"人群日期 + 奖品"配置）、`CROWD_SELECTION_V2` / `CROWD_EXCLUDE_V2`（准入/排除人群）。

## 结论速览

创建 TJHL 活动实例时，"人群时间"的判断分两层，且**创建与编辑存在一处差异**：

| 层 | 校验器 | 判断内容 | 何时执行 |
|----|--------|---------|---------|
| ① 通用人群有效期 | `CrowdDateRuleValidator` + `CrowdDateValidatorHandler` | 人群生效区间须覆盖 `[max(活动起, 现在), 活动止]`（活动已开始则只须覆盖"现在→活动止"） | 创建 & 编辑都执行 |
| ② 人群可用性 | 同上 handler 内部 | 人群 `isAvailable` 必须为 true | **仅编辑**执行，创建跳过 |
| ③ TJHL 日期配置 | `CrowdDateV2Validator` | `CROWD_DATE_CONFIG` 里每个日期必须落在活动期内 + 结构/概率合法 | 创建 & 编辑都执行 |

一句话：**创建时只判"人群有效期能不能盖住活动期"和"日期配置合不合法"，不判"人群是否已加载可用"；编辑时才会额外判人群可用性。**

## 触发链路

实例保存 → `InstanceServiceImpl.saveInstance()` / `editInstance()` → 校验器链（GlobalRuleValidator / PreRuleValidator）。

- 通用人群时间校验器：`CrowdDateRuleValidator`（extends `AbstractGlobalRuleValidator`）
- TJHL 日期配置校验器：`CrowdDateV2Validator`（`@Component("crowdDateV2Rule")`，extends `AbstractPreRuleValidator`）
- 实例节点后处理（非校验）：`TjhlNodeManager.afterCreateNodeInstance()` 只把奖品 refId 映射成 awardId 后回写 `CROWD_DATE_CONFIG`，**不做时间判断**

---

## 第一层：通用人群有效期 vs 活动时间（CrowdDateRuleValidator）

文件：`marketing-activity/.../flow/validator/save/CrowdDateRuleValidator.java`（`doValidate` 约 59 行起）

1. **活动时间的来源** — 取 base 节点的规则属性 `START_TIME` / `END_TIME`（`getBeginAndEndTime`）。若活动已开始（当前时间晚于 `startTime`），有效起点改用"当前时间"。
2. **汇总所有含人群的配置**（逐个来源收集 crowdId）：
   - 准入人群 `CROWD_SELECTION_V2`
   - 排除人群 `CROWD_EXCLUDE_V2`
   - 抽奖配置人群
   - 任务配置人群 `CROWD_TASK_CONFIG`
   - 任务 V2 配置人群 `CROWD_TASK_V2_CONFIG`
   - 邀请有礼配置人群
   - **天降好礼配置人群**（`getTjhlCrowdDateConfig`，即 `CROWD_DATE_CONFIG`）
3. **去规则中心批量查人群详情**（按 crowdId 集合）：
   - 一个都查不到 → "算法中所有人群规则都不存在"
   - 有部分查不到 → "人群:xxx 规则不存在"
4. **逐个人群做时间匹配**（`CrowdDateValidatorHandler.check`）：
   - 报错条件 = 「人群生效起 **晚于** 比较起点」**或**「人群生效止 **早于** 活动结束时间」
   - 不满足 → "人群：%s 和活动时间不匹配"
   - 人群对象为空 → "人群规则不存在"

> **⚠️ 高频误读（比较起点会随活动状态滚动）**
> 比较起点 **不是** 原始活动开始时间，而是 `max(活动开始时间, 当前时间)`（`CrowdDateRuleValidator.java:66`：若当前时间已晚于活动开始时间，则把比较起点替换为"当前时间"）。
> - 活动**未开始**：人群须覆盖**整段活动期**（人群起 ≤ 活动起 且 人群止 ≥ 活动止）。
> - 活动**已开始**：人群只须覆盖 **"现在 → 活动结束"**（人群起 ≤ **现在** 且 人群止 ≥ 活动止）。
>
> 因此"人群开始时间晚于活动开始时间但编辑仍保存成功"是**预期行为**——只要该人群开始时间不晚于当前时刻即通过。要真正被拦，需把人群开始时间设到**超过当前时刻**。
> 若活动**明确未开始**却仍通过，则说明该人群**未被收集进校验集合**：收集按固定配置槽位（准入/排除/抽奖/任务/任务V2/邀请有礼/天降好礼）进行，且 `getAllNodeByTypeWithNoHidden` 会跳过隐藏节点、未开启节点；天降好礼只读**第一个** `TJHL_CONFIG` 节点的 `CROWD_DATE_CONFIG`。

---

## 第二层：创建 vs 编辑的"可用性"差异

文件：`marketing-activity/.../flow/validator/handler/CrowdDateValidatorHandler.java`（`check` 约 74 行）

- handler 第 4 个布尔入参 `isCreate` 实际传入的是 `InstanceSaveRequest.isSave()`：
  - 新建保存：`isSave()` 默认 true（字段 `save` 默认 true）
  - 编辑：`InstanceServiceImpl.editInstance()` 会先 `setSave(false)`
- 规则（注释原文："编辑才校验，创建不校验"）：
  - **编辑**时：若人群 `isAvailable = false` → "人群：%s 数据暂未加载完毕，请稍等5分钟"
  - **创建**时：**跳过**该可用性判断
- 设计意图：新建活动时人群数据可能尚未在规则中心加载完成，所以创建阶段不卡可用性，只卡"有效期覆盖"。

> 注意：时间匹配（覆盖）判断在创建与编辑**都会**执行；只有"可用性"判断是编辑专属。

---

## 第三层：TJHL 人群日期配置校验（CrowdDateV2Validator）

文件：`marketing-activity/.../flow/validator/save/CrowdDateV2Validator.java`（`verifyWithValue` / `validate` / `checkItem`）

针对 TJHL 专属 `CROWD_DATE_CONFIG`（按日期 key 组织的"人群—奖品—概率"配置）：

1. **入参必须是 3 元组**：`[CROWD_DATE_CONFIG 串, 活动起, 活动止]`；为空或 size≠3 → WARN 返回校验失败。活动起止按 `yyyy-MM-dd HH:mm:ss` 解析。
2. `CROWD_DATE_CONFIG` 解析为空 → 抛 "人群日期配置不能为空"。
3. **逐条日期配置校验**：
   - 空对象 → "人群日期存在空对象"
   - 日期 key 为空 → "人群日期存在空的日期配置"
   - value 为空 → "人群日期存在空的日期具体配置"
   - **日期 key 必须为 `yyyyMMdd`**；且**必须落在 [活动起, 活动止] 内**，否则 → "日期xxxx不在活动时间范围内"；格式错误 → "人群日期格式必须为yyyyMMdd"
4. **每个日期下的详细配置**（`checkItem`）：
   - 人群数据为空 → "xxxx人群数据为空"
   - 奖品数据为空 → "xxxx奖品数据为空"
   - 概率数据为空 → "xxxx概率数据为空"
   - 人群优先级 `index` 必须 ≥ 1，否则 → "xxxx人群优先级有非法值：n"
   - **每个人群必须配置概率值 `quotaValue`，且值只能是 0 或 100**，否则 → "xxxx人群:xxx 存在不为0或100的数据"

---

## 关键文件与行号

| 文件 | 职责 |
|------|------|
| `marketing-activity/.../flow/validator/save/CrowdDateRuleValidator.java`（`doValidate`:59） | 通用人群有效期 vs 活动时间校验 |
| `marketing-activity/.../flow/validator/handler/CrowdDateValidatorHandler.java`（`check`:74） | 时间匹配 + 创建/编辑可用性差异 |
| `marketing-activity/.../flow/validator/save/CrowdDateV2Validator.java`（`verifyWithValue`:40 / `validate`:80 / `checkItem`:115） | TJHL 人群日期配置校验 |
| `marketing-activity/.../flow/manager/TjhlNodeManager.java`（`afterCreateNodeInstance`:44） | 创建实例时处理 `CROWD_DATE_CONFIG`（awardId 映射，非时间判断） |
| `marketing-activity/.../flow/service/impl/InstanceServiceImpl.java`（`setSave:547`） | 编辑动作标记，决定是否走可用性校验 |
| `marketing-activity/.../api/request/flow/boss/instance/InstanceSaveRequest.java`（`save:71`） | `save` 字段默认 true（创建），编辑时置 false |

## 相关

- [[wiki/traces/tjhl-full-flow|天降好礼全链路]]
- [[wiki/entities/marketing-activity|marketing-activity]]
- [[wiki/traces/tjhl-troubleshooting|TJHL 日志排查方法]]
