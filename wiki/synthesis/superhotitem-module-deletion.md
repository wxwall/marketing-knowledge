---
title: marketing-venue superhotitem 模块删除影响分析
tags: [synthesis, technical-analysis, marketing-venue, superhotitem, deletion]
created: 2026-06-02
updated: 2026-06-02
sources: [marketing-venue]
---

## 背景

营销会场 `marketing-venue` 项目的 `service.superhotitem`（超级爆品活动）模块已无业务需求，决定删除该模块。

## 影响范围

### 删除内容（全在 marketing-venue 内）

| 模块 | 路径 | 说明 |
|------|------|------|
| Service | `service/superhotitem/` 整个包 ~74 个文件 | 4 个 Service 接口 + 4 个 Impl、19 个 Manager、1 个 Config、3 个 Constant、3 个 Enum、10+ DTO、2 个 MQ Listener + 1 个 Producer、1 个 ElasticJob、1 个 Cache、1 个 MapStruct |

### 需同步删除

**marketing-venue 内**：
- `facade-impl/.../SuperHotItemCustomerFacadeImpl.java` — 注入 CustomerService
- `facade-impl/.../SuperHotItemCustomerFacadeImplV3.java` — 同上
- `facade-impl/.../SuperHotItemStoreFacadeImpl.java` — 注入 StoreService
- `facade-impl/.../SuperHotItemStoreFacadeImplV3.java` — 同上
- 3 个测试文件

**其他项目**：
- `web-marketing-prod` 的 `SuperHotItemClient.java` — 通过 Dubbo 调用 `SuperHotItemCustomerFacade` + `SuperHotItemStoreFacade`
- `web-marketing-prod` 的 `SuperHotItemClientV3.java` — 通过 Dubbo 调用 `SuperHotItemCustomerFacadeV3` + `SuperHotItemStoreFacadeV3`
- `web-marketing-prod` 的 `SuperHotItemCustomController.java` — 对外 HTTP 入口
- `web-marketing-prod` 的 `SuperHotItemStoreController.java` — 对外 HTTP 入口

### 也一并删除

- `facade-api/.../facade/` 下的 4 个 Dubbo 接口
- `facade-api/.../request/superhotItem/` 6 个 Request DTO
- `facade-api/.../result/superhotitem/` 11 个 Result DTO

### 引用关系

所有引用关系均在同一仓库内，无外部系统直接调用。无 XML/Spring 配置引用该包。

## 风险点与应对

1. **编译失败** — facade-impl 4 个 FacadeImpl 必须同步删除，否则编译不过
2. **运行时崩溃** — web-marketing-prod 的 Controller 仍在暴露 HTTP API，删除前需确认无流量或同步删除 Dubbo 消费者端
3. **Apollo 残留** — `SuperHotItemConfig` 读 5 个 `config.shg.*` 配置项，删除后需清理
4. **ElasticJob 残留** — `SupperHotItemConsumeRiskExceptionJob` 需在运维平台解除注册
5. **代码可恢复性** — 超级爆品活动如需恢复，需从 git 历史找回
6. **其他模块引用** — 发现 6 个其他模块引用了 superhotitem 的类或常量，已一并清理：xdhb（常量替换）、zxsyplat（MapStruct 方法删除）、yqyl（方法删除+import清理）、actcenter（import清理）、AppFirstOrderFacadeImpl（import清理）

## 变更步骤

| 步骤 | 内容 | 项目 |
|------|------|------|
| 1 | 删除 `service/superhotitem/` 整个包 | marketing-venue |
| 2 | 删除 facade-api 的 superhotItem/superhotitem 包（4接口 + 6 Request + 11 Result） | marketing-venue |
| 3 | 删除 facade-impl 4 个 FacadeImpl + 3 个测试 | marketing-venue |
| 4 | 删除 web-marketing-prod 的 Client 和 Controller 共 4 个文件 | web-marketing-prod |
| 5 | 清理 Apollo `config.shg.*` 配置项 | 运维 |
| 6 | 解除 ElasticJob 注册 | 运维 |
