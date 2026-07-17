---
title: marketing-ticket-query — 查券/算价
tags: [entity, system, marketing-tool, domain-tool]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/营销工具域|营销工具域]]

查券和算价的统一项目，包含两个核心 Facade + 算法 SDK。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-ticket-query`

## 两大核心 Facade

### 1. PriceReductionCalculationFacade（购物车算价）

提供购物车优惠计算能力（作者: 夏政鑫，2023-10）。

两个入口:
- `priceReductionCalculate()` → CalculationResult（购物车/购物袋）
- `cashRegisterCalculate()` → RecommendResult（收银机）

**调用链**:
```
校验 → 自动领券 → 获取促销 → 获取用户券
→ 构建 TicketRecommendSession → 优惠计算 → 结果组装
```

**核心领域模型**:
- `TicketRecommendSession` — 会话上下文，充血对象
- `Order` — 订单实体，按类型隔离存储各优惠结果
- `TicketSnapShot` — 阶梯券使用状态快照

### 2. TicketQueryAvailableFacade（我的券）

面向个人中心/我的优惠券场景（作者: laochen，2020-04）。

**策略分发**: 按 queryType 分发到 13 种策略实现（ALL/SINGLE/MULTIPLE/HISTORY/X_COIN...）

**通用校验底座** `AbstractMyTicket` 的 `generateResultContext()`:
1. 查询虚拟券+真实券
2. 门店过滤
3. 规则链校验（分出可用/不可用券）
4. 屏蔽计划过滤

## 算法 SDK（algorithm-sdk）

位于 `marketing-ticket-query-algorithm-sdk`，包基路径 `com.frxs.marketing.ticket.query.domain`。

### 优惠类型隔离

不同类型使用独立 Map 存放，互不干扰，实现跨类型递进叠加：
- promotions（促销）、coupons（优惠券）、conditionalGifts（满赠）
- foodCash（买菜金）、giftCards（购物卡）、xCoins（兴币）

### 防资损校验（check）
1. 单个商品实付不能为负
2. 订单实付不能为负
3. 优惠总额不能超过商品总额+赠品总额

## 与 [[marketing-issued-ticket]] 的关系

同一项目的两个面向：query 负责查和算，issued-ticket 负责写和落。
