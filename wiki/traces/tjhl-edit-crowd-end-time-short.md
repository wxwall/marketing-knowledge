---
title: TJHL 编辑实例报"人群和活动时间不匹配"（人群有效期止比活动止早1天）
tags: [trace, tjhl, marketing-activity, crowd, validator, incident, production]
created: 2026-11-27
updated: 2026-11-27
sources: [C:\Users\pc\IdeaProjects\demo\marketing-activity, marketing_intelligence.t_crowd]
---

## 现象

生产编辑**天降好礼（TJHL）**活动实例：
- 实例 id `355011`，templateId `409`，activityCode `260104951997`（天降好礼-标准版-特定人群湘北0104-1231-26年）
- 接口：`POST /activity/flow/instance/edit`（mk-boss）
- 返回：`failed` — "保存活动实例失败，参数校验未通过: **人群：365天没买过可口可乐的活跃用户 和活动时间不匹配**"

## 根因

校验（`CrowdDateRuleValidator` + `CrowdDateValidatorHandler.check`）要求：**人群有效期覆盖 `[max(活动起, 现在), 活动止]`**。本次活动**已开始**，比较起点滚到"现在"，但**终点是硬要求**：

| 项 | 值 | 说明 |
|---|---|---|
| 活动起（漂移后） | 2026-01-05 00:00:00 | `dynamicTime.startTime` 2026-01-04 20:00:00 **+1天归零**（`startTimeDynamic=true`） |
| 活动止（漂移后） | **2026-12-31 23:59:59** | `dynamicTime.endTime` 2026-12-31 22:59:59 **+1小时**（`endTimeDynamic=true`） |
| 人群 48200 有效期 | 起 2026-11-27 14:00:00 / **止 2026-12-30 23:59:59** | `t_crowd` |

人群止 `2026-12-30 23:59:59` **早于**活动止 `2026-12-31 23:59:59` 1 天 → `crowd.getEndAt().before(endTime)` 成立 → 报错。

> 关键易错点：活动止是**漂移后**的 `2026-12-31 23:59:59`（原始 22:59:59 再 +1 小时），不是 12-31 22:59:59。

## 证据（`marketing_intelligence.t_crowd`，实例 488，`@TableName t_crowd`，列为 camelCase）

对照组（同一批人群，仅 48200 失败）：

| crowdId | 名称 | startAt | endAt | 是否通过 |
|---|---|---|---|---|
| **48200** | 365天没买过可口可乐的活跃用户 | 2026-11-27 14:00:00 | **2026-12-30 23:59:59** | ❌ 早活动止 1 天 |
| 48201 | 365天买百事不买可口 | 2026-11-27 14:00:00 | 2026-12-31 23:59:59 | ✅（正好等于活动止） |
| 47860 | 流失4、5星用户 | 2025-12-30 10:00:00 | 2026-12-31 23:59:59 | ✅ |
| 47865 | 流失4、5星用户，订阅号版本 | 2026-01-14 18:00:00 | 2027-01-31 23:59:59 | ✅ |
| 47982 | 湘北4、5星流失… | 2026-03-31 11:00:00 | 2027-03-31 23:59:59 | ✅ |
| 47986 | 4月首次召回用户提频 | 2026-04-09 10:15:00 | 2027-04-30 23:59:59 | ✅ |
| 47997 | 首次召回失败用户召回+… | 2026-04-25 12:00:00 | 2027-04-30 23:59:59 | ✅ |
| 46970 | 天降必中人群 | 2024-11-30 00:00:00 | 2031-12-31 23:59:59 | ✅ |

同批次里的 48201（百事）把有效期止设成 `2026-12-31 23:59:59` 即通过；48200（可口可乐）设成 `2026-12-30 23:59:59` 即被拦——差异就是这 1 天。其余长期人群有效期止都在 2026-12-31 之后，故通过。

## 结论与修复

- 判定：**不是 bug，是人群有效期止（2026-12-30 23:59:59）未覆盖到活动止（2026-12-31 23:59:59）**。
- 修复二选一：
  1. 把人群 `48200` 有效期止调到 **≥ 2026-12-31 23:59:59**（与 48201 一致）——推荐；
  2. 或把活动结束时间设到 **≤ 2026-12-30 23:59:59**。

## 关键文件

| 文件 | 职责 |
|---|---|
| `marketing-activity/.../flow/validator/save/CrowdDateRuleValidator.java`（`doValidate`:59，`getTjhlCrowdDateConfig`:236） | 收集所有配置人群 + 取活动起止（含 `now` 归一） |
| `marketing-activity/.../flow/validator/handler/CrowdDateValidatorHandler.java`（`check`:74/78） | 人群有效期 vs 活动期匹配 |
| `marketing-activity/.../flow/converter/AbstractDynamicCopyConverter.java`（`convert`:26） | 动态时间漂移：起 +1天归零 / 止 +1小时 |
| `marketing-activity/.../flow/constant/StandardAttrConstants.java`（`CROWD_DATE_CONFIG`:776，`DYNAMIC_TIME`:653） | 常量定义 |

## 相关

- [[wiki/traces/tjhl-instance-crowd-time-check|TJHL 实例创建时人群时间判断（规则总览）]]
- [[wiki/traces/tjhl-full-flow|天降好礼全链路]]
