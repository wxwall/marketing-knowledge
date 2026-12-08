---
title: 下线到家商品线调用 — marketing-ticket-query
tags: [技术方案, marketing-ticket-query, 到家, 下线]
created: 2026-08-10
updated: 2026-08-10
sources: []
---

## 背景

`marketing-ticket-query` 中的 `ToHomeMallClient` 通过 Dubbo 调用 `ProductSelectFacade`（到家商品线接口），但到家业务已下线，该接口已不可用，导致 `ToHomeMallClient.java:83` 持续报 ERROR 日志。

## 影响范围

| 文件 | 到家调用 | 用途 |
|------|:-------:|:----:|
| `ToHomeMallClient.java` | `ProductSelectFacade` | 到家商品线 Dubbo 客户端 |
| `ToHomeSkuQuerySupport.java` | `screenHomeProductSimple` | 筛选可售 SKU，设置推荐商品图片 |
| `ToHomeGoodsRecommendCache.java` | `batchGetProductListForCoupon` | 查询推荐商品缓存 |
| `ToHomeGoodsRecommendStrategy.java` | 间接通过 Cache | 到家商品推荐策略 |

**被影响的调用方：**
- `XSYXAvailableSkuSnServiceImpl.java` — 外部 OSPI 接口，查询可用券 SKU
- `AllStrategyImpl.java` — "我的优惠券"列表页
- `ToHomeGoodsRecommendStrategy.java` — 活动商品推荐

## 修改方案（方案 A）

删除到家相关类，并在调用方中去掉到家逻辑：

| 操作 | 文件 |
|:----|:----|
| 删除 | `ToHomeMallClient.java` |
| 删除 | `ToHomeGoodsRecommendStrategy.java` |
| 删除 | `ToHomeGoodsRecommendCache.java` |
| 修改 | `ToHomeSkuQuerySupport.java` — 去掉到家调用，直接返回空集合 |
| 修改 | `XSYXAvailableSkuSnServiceImpl.java` — 去掉到家 SKU 筛选 |
| 修改 | `AllStrategyImpl.java` — 去掉到家 SKU 筛选 |

## 影响评估

- 用户无感知 — 到家业务已下线，用户不会再看到到家 SKU 的券
- 到店业务不受影响 — `SkuQuerySupport`、`XSYXAvailableSkuSnServiceImpl` 中的到店逻辑不变
- 无数据库变更
- 风险点：需确认 `XSYXAvailableSkuSnServiceImpl` 的 OSPI 调用方是否期望到家和到店 SKU 合并返回