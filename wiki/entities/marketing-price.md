---
title: marketing-price — 商品券后价展示
tags: [entity, system, marketing-tool, domain-tool]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/营销工具域|营销工具域]]

商品券后价查询，营销查询三驾马车之一（作者: Cukor，2023-07）。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-price`

## 三入口

| 方法 | 场景 | 差异 |
|------|------|------|
| queryProductPriceAfterCoupon | PRODUCT_ITEM（商卡） | 标准券后价 |
| queryCouponInProductPage | PRODUCT_PAGE（商详） | 增加弹框内容 |
| queryProductPriceWithShare | PRODUCT_PAGE_SHARE（分享） | userId=-1 未登录 |

## 核心调用链

```
checkParam → beforeHandle → getVirtualTicket（查工具活动）
→ toolActivityFilter（三层过滤链）
→ recommendService.recommendTicket（调用 RecommendEngine）
→ afterHandle（可用券过滤 + 券后价计算 + 展示券过滤 + 排序）
```

## 三层过滤链

| 层级 | 说明 |
|------|------|
| 工具活动过滤 | 按场景过滤不匹配的 ToolActivity |
| 可用券过滤 | 基础过滤 + 场景附加（弹框/分享） |
| 展示券过滤 | 新人券/特价N选1/标签等控制展示 |

## 券后价计算

每个 sku: 售价 - 总优惠金额（兜底: 券后价 ≤ 0 时返回原价）

## 与 [[marketing-ticket-query]] 的关系

`ProductPriceFacade` 本身不实现优惠计算，调用 `marketing-ticket-query` 的 **RecommendEngine** 完成推荐计算，再在自身层进行过滤和券后价计算。

## 营销查询三驾马车

| Facade | 场景 | 输出 |
|--------|------|------|
| [[marketing-ticket-query#PriceReductionCalculationFacade\|PriceReductionCalculationFacade]] | 购物车算价 | 订单最优组合 |
| [[marketing-ticket-query#TicketQueryAvailableFacade\|TicketQueryAvailableFacade]] | 个人中心 | 券列表+状态 |
| **ProductPriceFacade** | 商卡/商详/搜索 | 商品券后价 |
