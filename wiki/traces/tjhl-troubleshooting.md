---
title: 天降好礼（TJHL）日志排查方法
tags: [trace, tjhl, track, log, troubleshooting, marketing-venue]
created: 2026-06-08
updated: 2026-06-08
sources: [C:\Users\pc\IdeaProjects\demo\marketing-venue]
---

## 背景

排查 TJHL 问题时，Track 日志是最直接的切入点。marketing-venue 的 TJHL 模块会输出多个级别的业务日志，掌握正确的查询方法可以快速定位问题。

## 核心原则：查日志要覆盖所有级别

**不要只查 ERROR 或 INFO。TJHL 的大量业务异常以 WARN 级别记录。**

| 级别 | TJHL 日志内容 | 说明 |
|------|-------------|------|
| WARN | `【天降好礼】用户：{userId},在活动：{activityId}无配置奖品` | 活动没有为此用户配置奖品 |
| WARN | `【天降好礼领奖】活动关闭` | 活动已关闭，无法领取 |
| WARN | `【天降好礼领奖】门店异常` | 用户门店不符合活动条件 |
| INFO | `【天降好礼】执行手动领取:activityCode:{code},userId:{userId},storeId:{storeId}` | 正常的领取请求入口 |
| INFO | `【天降好礼领奖】执行手动领取:result:{...}` | 领取结果 |
| ERROR | `【天降好礼】参数异常` | 请求参数格式错误 |

## 查询方法

### 通过 Track API 查询（推荐）

```bash
# 查 WARN 级别 — TJHL 业务异常大多在这里
bash scripts/query.sh '{
  "applicationNames":["marketing-venue"],
  "level":"WARN",
  "currentDateTimeBegin":"2026-06-08 13:00:00",
  "currentDateTimeEnd":"2026-06-08 14:00:00",
  "message":"{userId}",
  "paging":{"pageNum":1,"pageSize":10}
}'
```

### 通过 Track UI 查询

URL 参数设置：
- 应用: `marketing-venue`
- 级别: **先查 WARN**，查不到再试 INFO 和 ERROR
- 关键词: 用户 userId 或活动 ID
- 时间: 覆盖活动运行期到当前

### 通用排查步骤

1. **确定用户 userId** — 通过手机号从 1C 接口或业务库获取
2. **搜索 WARN 级别** — 带上 userId 关键词，覆盖最近 4 小时
3. **如果 WARN 没结果，试 INFO** — 看是否有领取请求进入
4. **如果没有命中任何日志** — 用户可能没有触发该应用的业务逻辑
5. **如果命中"无配置奖品"** — 说明活动奖品配置有问题，需要检查 marketing-activity 的 TJHL_CONFIG 节点配置

### 注意点

- Track API 的应用名参数直接用 `["marketing-venue"]`，不要加 `businessLine-95:` 前缀，否则会返回"没有权限查询此应用的日志"
- userId 在日志中的格式是 **纯数字**（如 `568810000613275789`），出现在 `【天降好礼】用户：{userId}...` 中
- 日志保留约 4 天，超过的可能查不到
- 每次查询时间范围限制 1 小时内，跨多时间窗口需分段查询

## 常见问题模式

| 日志内容 | 含义 | 处理方向 |
|---------|------|---------|
| `无配置奖品` | 用户命中的活动没有配置奖品 | 检查活动奖池/人群配置 |
| `活动关闭` | 活动已关闭或不在有效期内 | 检查 activity 活动状态 |
| `门店异常` | 用户门店不符合活动区域要求 | 检查活动运营区域范围 |
| `参数异常` | 请求参数有误 | 检查调用方传参 |
| 无任何日志 | 用户没有触发该逻辑 | 用户可能未参与，或走的是其他渠道 |

## 相关

- [[wiki/traces/tjhl-full-flow]] — 天降好礼全链路系统流程
- [[wiki/traces/user-store-from-logs]] — 从日志查询用户所属门店
