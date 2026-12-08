---
title: xsyx.retry.server.host 配置用途（venue / task）
tags: [trace, retry, xsyx-retry, marketing-venue, marketing-task, 配置]
created: 2026-11-26
updated: 2026-11-26
sources:
  - marketing-venue/marketing-venue-facade-impl/src/main/java/com/frxs/marketing/venue/Application.java
  - marketing-venue/marketing-venue-service-impl/src/main/java/com/frxs/marketing/venue/service/yqyl/manager/v3/YqylV3DrawManager.java
  - marketing-task/marketing-task-facade-impl/src/main/java/com/frxs/marketing/task/MarketingTaskApplication.java
  - marketing-task/marketing-task-service-impl/src/main/java/com/frxs/marketing/task/service/trigger/impl/FinishedGradeServiceImpl.java
  - marketing-task/marketing-task-service-impl/src/main/java/com/frxs/marketing/task/constants/RetrySceneConstant.java
  - m2: com/xsyxsc/xsyx-retry-client-core/1.0.0-RELEASE（XRetryProperties / RetryEndPoint / RetryAspect）
  - m2: com/xsyxsc/xsyx-retry-client-starter/1.0.0-RELEASE（XRetryClientAutoConfiguration / EnableXRetry）
---

## 结论

`xsyx.retry.server.host` 是 **xsyx-retry 分布式重试框架的客户端配置，指定「重试服务端」的地址**。marketing-venue 与 marketing-task 都通过 `@EnableXRetry` 接入该框架，**两应用都会读它**（在 Apollo 里配置）。不配则走默认 `127.0.0.1`，远程重试到不了真正的服务端。

## 框架构成

- 依赖：`com.xsyxsc:xsyx-retry-client-starter:1.0.0-RELEASE`（venue、task 的 pom 均引入）。
- 客户端入口：`@EnableXRetry(group=…)`
  - venue：`@EnableXRetry(group = "marketing-venue")`（`Application.java`）
  - task：`@EnableXRetry(group = RetrySceneConstant.GROUP)`，`GROUP = "marketing-task"`（`MarketingTaskApplication.java` / `RetrySceneConstant.java`）
- 配置类：`XRetryProperties`，`@ConfigurationProperties(prefix = "xsyx-retry")`，字段 `group` + `server`（内嵌 `ServerConfig{ host, port }`，host 默认 `127.0.0.1`）。
  - **对应配置键：`xsyx-retry.server.host` / `xsyx-retry.server.port` / `xsyx-retry.group`**。
  - 注：jar 里前缀常量是 `xsyx-retry`（连字符）；提法里的 `xsyx.retry.server.host`（点）若不是实际命中的键，需以 Apollo 实际配置为准（严谨 relaxed binding 下点/连字符在 prefix 段不等价）。

## 这个 host 具体怎么用

标了 `@Retryable(retryStrategy = RetryType.ONLY_REMOTE, scene = "…")` 的方法：
1. 方法抛异常后，客户端**不本地重试**，把这次调用**上报（dispatch）到 `server.host`**；
2. 服务端持久化后按场景策略**回调（callback）客户端重放**方法；
3. 客户端还会从服务端**同步场景配置版本（sync version）**。

客户端与服务端交互的端点（`RetryEndPoint`）：`/dispatch/v1`、`/callback/v1`、`/sync/version/v1`。

- `RetryType` 三值：`ONLY_LOCAL`（只本地重试）、`ONLY_REMOTE`（只远程重试）、`LOCAL_REMOTE`（先本地再远程）。
- `group`：在服务端按应用隔离重试配置；`scene`：方法级重试场景名。

## 两应用的实际使用点（`com.xsyx.retry.client.@Retryable`）

| 应用 | 位置 | 场景 |
|------|------|------|
| marketing-venue | `YqylV3DrawManager.draw()` | `@Retryable(scene="YQYL3.0_Chain_Draw", retryStrategy=ONLY_REMOTE)` —— 元气有礼 3.0 链式抽奖 |
| marketing-task | `FinishedGradeServiceImpl.notify()` | `@Retryable(scene="marketing-task-awardTrigger", retryStrategy=ONLY_REMOTE)` —— 达成等级奖励发放 |
| marketing-task | `RetryDemoClient` | `demo02` / `demo03`（框架自带示例） |

## 易混点：task 里还有另一套重试（与本配置无关）

marketing-task 同时用了 `com.frxs.marketing.common.asyncretryable.@AsyncRetryable`（营销自研的本地异步重试，如 `ForecastGradeProducer`、`ReachGradeProducer`、`ChanceAwardTrigger` 等）。**这套不走重试服务端，与 `xsyx.retry.server.host` 无关。** 只有 `com.xsyx.retry.client` 的 `@Retryable` + `@EnableXRetry` 这套才依赖该 host。

## 定位方法

配置字面量不在任何营销仓源码里（属框架 + Apollo）。定位靠反编译本地 m2 的 `xsyx-retry-*` jar：`XRetryProperties` 的 `@ConfigurationProperties` 前缀 + `ServerConfig.host` 推出键名；`RetryEndPoint` 给出客户端调服务端的接口路径。

## 相关页面

- [[wiki/entities/marketing-venue]] — 营销会场（C 端玩法）
- [[wiki/entities/marketing-megrez]] — 招商提报系统（同类 megrez 域）
