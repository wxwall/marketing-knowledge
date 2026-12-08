---
title: 个人中心券列表和券数量接口
tags: [trace, marketing-ticket-query, web-marketing-prod, ticket-query]
created: 2026-09-01
updated: 2026-09-01
sources: []
---

## 背景

个人中心（我的优惠券）有两个核心接口：**券列表**（展示用户持有的券）和**券数量**（展示各类券的数量，含可用/不可用等维度）。涉及两个项目：`marketing-ticket-query`（提供 Dubbo Facade）和 `web-marketing-prod`（提供 REST API 给前端）。

## 接口一：个人中心券列表

### 功能

查询用户个人中心的所有券，支持按使用状态筛选（未使用/已使用/已过期）、分页展示。返回每张券的面额、名称、适用商品、有效期等信息。

### REST API

| 环境 | 路径 | Controller | 说明 |
|------|------|-----------|------|
| 小程序/H5 | `POST /ticket/v2/queryMyTickets` | V2ToolTicketController:57 | V2 版本，按 queryType 分流 |
| 小程序/H5 | `POST /mktSaas/queryMyTickets` | SaasToolTicketController:152 | SaaS 入口，委托给 V2ToolTicketController |
| 旧版 | `GET /ticket/queryMyTickets` | ToolTicketController:109 | **已废弃**，不再返回正确结果 |

### 完整调用链

```
前端
  → POST /ticket/v2/queryMyTickets
    → V2ToolTicketController.queryMyTickets()
      → TicketQueryClient.queryUserAvailableTickets()  [web-marketing-prod]
        → ticketQueryAvailableFacade.queryUserAvailableTickets()
          → TicketQueryAvailableFacadeImpl.queryUserAvailableTickets()  [marketing-ticket-query]
            → ToolTicketQueryService.queryUserAvailableTickets()
              → ToolTicketQueryServiceImpl.queryUserAvailableTickets()
                → 按 queryType 获取策略: MyTicketStrategyService.getMyTicket()
                  → 13 种策略实现之一（ALL/SINGLE/MULTIPLE/HISTORY/X_COIN...）
```

### 关键设计

- **queryType 分流**：V2ToolTicketController 中，`UNUSED` 状态走 `queryUserAvailableTickets`（只返回可用券），其他状态走 `queryMyTicketsByDb`（查已用/过期券）
- **策略模式**：`ToolTicketListStrategy` 按 queryType 分发到 13 种策略实现，每种策略独立处理对应类型的券查询逻辑
- **通用校验底座**：`AbstractMyTicket.generateResultContext()` 统一处理：查询虚拟券+真实券 → 门店过滤 → 规则链校验（分出可用/不可用券）→ 屏蔽计划过滤

### 入参（UserTicketQuery）

包含 userId、storeId、queryStatus（查询状态）、queryType（券类型）、分页参数等。

### 出参（Page\<MyTicketResult\>）

每张券返回：ticketId、面额、使用门槛、适用商品范围、有效期、状态等。

## 接口二：券数量

### 功能

查询用户在个人中心展示的各种券的数量统计，包括可用券总数、单品券数量、多品券数量、兴币价值等。

### REST API

| 环境 | 路径 | Controller | 说明 |
|------|------|-----------|------|
| 小程序/H5 | `POST /ticket/v2/queryMyTicketsNum` | V2ToolTicketController:75 | V2 版本 |
| 小程序/H5 | `POST /mktSaas/queryMyTicketsNum` | SaasToolTicketController:157 | SaaS 入口，委托给 V2ToolTicketController |

### 完整调用链

```
前端
  → POST /ticket/v2/queryMyTicketsNum
    → V2ToolTicketController.queryTicketCount()
      → TicketQueryClient.queryAvailableTicketCount()  [web-marketing-prod]
        → ticketQueryAvailableFacade.queryAvailableTicketCount()
          → TicketQueryAvailableFacadeImpl.queryAvailableTicketCount()  [marketing-ticket-query]
            → AvailableTicketQueryService.queryAvailableTicketCount()
              → AvailableTicketQueryServiceImpl.queryAvailableTicketCount()
```

### 关键设计

`AvailableTicketQueryServiceImpl.queryAvailableTicketCount()` 的处理流程：

1. 查未领取的券（`ticketReceiveService.queryUnreceivedTicket`）
2. 获取活动与券的信息（`ticketQuerySupport.getVirtualAndTrueTicketActivityDTO`）
3. 门店多站点过滤（`storeActivitySupport.toolActivityStationInfo`）
4. 规则链校验（`RuleHandlerChain.getRuleResult`），分出可用/不可用券
5. 屏蔽计划过滤（`marketingShieldPlanSupport.getShieldPlanTicket`）
6. 统计数量：单品券 < 50 时还需调 `availableSkuSnService` 过滤不可用商品
7. 返回各类计数

### 入参（TicketCountQuery）

包含 userId、storeId、渠道信息等。

### 出参（TicketCount）

| 字段 | 说明 |
|------|------|
| availableCount | 可用券总数（multipleCount + singleCount） |
| singleCount | 单品券数量 |
| multipleCount | 多品券数量（= globalCount） |
| globalCount | 全局券数量 |
| xCoinValue | 兴币价值 |
| expireSoonCoin | 即将过期的兴币 |
| hasNewSingle | 单品券列表是否有新券到账 |
| hasNewPending | 未生效券列表是否有新券到账 |
| hasNewAny | 是否有新券到账（总标识） |

### 出参（Page\<MyTicketResult\> 新增字段）

| 字段 | 说明 |
|------|------|
| isNew | 是否为新到账的券 |

## 两个接口的共同点

- **同一个 Facade**：两个接口都在 `TicketQueryAvailableFacade` 中定义
- **同一个 Dubbo 服务**：`TicketQueryAvailableFacadeImpl`（version=1.0.0）
- **同一个 Client**：`TicketQueryClient` 封装了 `ticketQueryAvailableFacade` 的 Dubbo 调用
- **相同的校验流程**：都经过规则链校验、门店过滤、屏蔽计划过滤
- **相同的 Controller 层**：`V2ToolTicketController` 同时提供列表和数量两个接口，`SaasToolTicketController` 做 SaaS 层委托

## 新券到账标识需求

### 业务逻辑

**券数量接口**新增 3 个字段：`hasNewSingle`（单品券有新券）、`hasNewPending`（未生效券有新券）、`hasNewAny`（总标识=前两者至少一个为 true）。

**券列表接口**新增 `isNew` 字段，标识每张券是否为新到账。

核心规则：
- 用户首次查询券列表（第 1 页）时，所有券标记为 `isNew=true`，同时设置 Redis 消费标识
- 第 2 页及以后不再显示新券标识
- 券数量接口读 Redis 消费标识，未被消费时根据内部券数据判断是否有新券

### 设计

**Redis Key**（两个独立 key）：

- `newcoupon:consumed:single:{userId}` — 单品券列表消费标识（7 天 TTL）
- `newcoupon:consumed:pending:{userId}` — 待生效券列表消费标识（7 天 TTL）

- **数量接口**（`AvailableTicketQueryServiceImpl.queryAvailableTicketCount`）：只读 Redis，不消费。分别检查两个 key：
  - `single` key 未被消费且用户有单品券 → `hasNewSingle=true`
  - `pending` key 未被消费且有待生效券 → `hasNewPending=true`
  - `hasNewAny = hasNewSingle || hasNewPending`
- **列表接口**（`ToolTicketQueryServiceImpl.queryUserAvailableTickets`）：第 1 页调用时，**同时消费两个 key**（`SET` 7 天 TTL），标记所有券为 `isNew=true`

### 判断逻辑

- **单品券**：`MyAvailableTicketResultContext.hasSingleCoupons()` — 检查 `singleTicketsMap` 和 `unavailableSingle` 是否有数据
- **待生效券**：`MyAvailableTicketResultContext.hasPendingEffectCoupons()` — 过滤 `unavailableSingle` 中 `ticketStatus == NOT_ACTIVE` 的券
- **总标识**：`hasNewAny = hasNewSingle || hasNewPending`

### 修改文件

| 项目 | 文件 | 修改内容 |
|------|------|---------|
| marketing-ticket-query-facade-api | `TicketCount.java` | 新增 `hasNewSingle`、`hasNewPending`、`hasNewAny` 字段 |
| marketing-ticket-query-facade-api | `MyTicketResult.java` | 新增 `isNew` 字段 |
| marketing-ticket-query-service-impl | `MyAvailableTicketResultContext.java` | 新增 `hasSingleCoupons()`、`hasPendingEffectCoupons()` 方法 |
| marketing-ticket-query-service-impl | `AvailableTicketQueryServiceImpl.java` | 新增 Redis 消费标识检查逻辑 |
| marketing-ticket-query-service-impl | `ToolTicketQueryServiceImpl.java` | 新增 Redis 消费标识检查+设置逻辑 |

### 翻页处理

- 第 1 页返回时，**一次性消费**全部新券标识（设置 Redis 消费标识）
- 第 2 页及以后，Redis 消费标识已存在，所有券 `isNew=false`
- 如果用户只看了第 1 页就退出，第 2 页的券也不再显示新券标识