---
title: 兴站 getStoreSkuSnMapByGoodsSkus 接口使用情况
tags: [trace, marketing-bidding, marketing-megrez, million, dubbo, xingzhan]
created: 2026-12-07
updated: 2026-12-07
sources: []
---

# 兴站 getStoreSkuSnMapByGoodsSkus 接口使用情况

## 问题

兴站 RPC 接口 `com.xsyx.million.external.api.facade.marketing.MarketingActivityFacade#getStoreSkuSnMapByGoodsSkus`（实现类 `com.xsyx.million.facade.external.impl.marketing.MarketingActivityFacadeImpl`，功能为"通过 skuSn 获取兴站 skuSn"：入参主站 skuSn 列表，返回主站 skuSn → 兴站 skuSn 列表的映射）有哪些地方在用？

## 结论

**本机 demo 工作区（营销线 40+ 仓库）内已无实际调用。** 全量 git grep（含 XML 等所有文件类型）后，引用该 Facade 的只有 marketing-bidding 和 marketing-megrez 两个仓库，各自封装了一个 @Deprecated 方法，且**两个封装方法在各自仓库内都没有任何调用方——均为死代码**。

## 排查过程

1. CodeGraph 索引内搜不到 `com.xsyx.million` 包的类；本机虽有 xsyx-million-basic / coupon / data / query / web 五个仓库，但都没有 MarketingActivityFacade，provider（兴站侧服务）源码不在本机。
2. 对 demo 下全部仓库做 git grep（所有文件类型）：接口 FQCN `com.xsyx.million.external.api.facade.marketing` 和方法名 `getStoreSkuSnMapByGoodsSkus` 的引用只出现在下表两处。

## 引用点

| 模块 | 封装方法 | 位置 | 状态 |
|------|---------|------|------|
| marketing-bidding | MillionExternalClient#getStoreSkuSnMapByGoodsSkus（@Deprecated） | marketing-bidding-integration，integration/product/MillionExternalClient.java:48 | 仓库内无调用方，死代码 |
| marketing-megrez | MillionExternalClient#querySimilarMillionProducts 的 List 参数重载（@Deprecated，内部调本接口） | marketing-megrez-integration，product/MillionExternalClient.java:51 | 仓库内无调用方，死代码 |

两处均为 @DubboReference(version=1.0.0, timeout=2000, retries=0) 直连，失败抛 RPC 空结果异常。调用日志关键字「调用兴站商品查询接口」。

## 实际在用的链路（不走本接口）

两个模块的 MillionExternalManager 中"主站 skuSn → 兴站 skuSn"相关方法（getXzSkuSnByMainSkuSn / getXzSkuSnMapByMainSkuSn / getXzItemMapByMainSkuSn，及 megrez 的 getAllXzItemMapByMainSkuSn），底层走的是商品基础侧接口 `ActivityProductFacade#querySimilarMillionProducts`（item-sale-query 服务，五要素/四要素版本），与本接口无关：

- bidding：MillionExternalManager.java:204（getXzItemByMainSkuSn，marketing-bidding-service-impl）
- megrez：MillionExternalManager.java:219（getXzItemByMainSkuSn，marketing-megrez-service-impl）

## 影响评估与盲区

- 若要下线/改造 provider 端该接口：营销侧（bidding、megrez）已无实际调用，删掉两个 @Deprecated 死方法即可清干净。
- **范围限制**：以上结论只覆盖本机 demo 工作区（营销线 40+ 仓库）。兴站 provider 自身、交易/商品等其他团队的仓库不在本机，外部是否仍有消费方需向兴站对接人确认（代码注释中的对接人：周政、邹东坡），不能据此断言"全公司无人调用"。
