---
title: marketing-venue lantern 模块删除影响分析
tags: [synthesis, technical-analysis, marketing-venue, lantern, deletion]
created: 2026-06-02
updated: 2026-06-02
sources: [marketing-venue]
---

## 背景

营销会场 `marketing-venue` 项目的 `lantern`（元宵活动）模块超过 3.5 年未维护（最后修改 2022-12-16），决定删除该模块以减少维护负担。

## 影响范围

### 删除内容（全在 marketing-venue 内）

| 模块 | 路径 | 说明 |
|------|------|------|
| Service | `service/lantern/` 整个包 | LanternService + Impl、LanternConfig、7 个 Manager、1 个 ElasticJob、DTO、缓存 Key |
| Facade API | `facade-api/.../LanternUserFacade.java` | Dubbo 门面接口（8 个方法：查活动/抽小奖/抽大奖/支付弹窗/分享任务/落地页/短链/中奖记录） |
| Facade Impl | `facade-impl/.../LanternUserFacadeImpl.java` | 门面实现 |
| Integration | `integration/intelligence/LanternFacadeClient.java` | 对 marketing-intelligence 的 Dubbo 调用 |

### 需协同修改

**marketing-venue 内**：
- `GlobalActivityServiceImpl` — 持有 `lanternService` 字段，在「下单完成」回调中调用支付弹窗判断，需删除
- `NewUserActivityNodeManager` — 未使用的 `LanternPrefixKey` import，清理
- `ZxsyRedissonManager` — 未使用的 `LanternPrefixKey` import，清理

**其他项目**：
- `web-marketing-prod` 的 `LanternClient` — 通过 Dubbo 调用 `LanternUserFacade`（落地页/抽奖/中奖记录），需删除

### 不受影响

- `marketing-intelligence` 中的 `lantern` 模块（用户分档/兴币预算策略） — 独立运行，无影响
- `marketing-draw-engine` 中的抽奖算法类 — 它们只依赖 marketing-intelligence，无影响

## 风险点

1. **Dubbo 契约** — `LanternUserFacade` 已发布，需确认除 web-marketing-prod 外无其他消费者
2. **Apollo 配置** — `LanternConfig` 引用的配置键（`lanternScenesActivityType`、`ruleImgUrl` 等）需清理
3. **业务复原性** — 元宵活动如需恢复，需重新开发

## 变更详情

| 分支 | 涵盖修改 |
|------|---------|
| `del_lantern` | 删除 4 个包 + 清理 3 处引用 + 清理 Apollo 配置 |
