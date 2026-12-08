---
title: marketing-tool-activity 满赠活动是否判定赠品库存
tags: [trace, marketing-tool-activity, 满赠, 赠品, 库存, gift]
created: 2026-11-24
updated: 2026-11-24
sources:
  - marketing-tool-activity/marketing-tool-activity-service-impl/src/main/java/com/frxs/marketing/tool/activity/service/handler/group/tool/rule/create/builder/GiftTicketDomainBuilder.java
  - marketing-tool-activity/marketing-tool-activity-service-impl/src/main/java/com/frxs/marketing/tool/activity/service/handler/group/tool/rule/create/builder/RewardGiftTicketDomainBuilder.java
  - marketing-tool-activity/marketing-tool-activity-service-impl/src/main/java/com/frxs/marketing/tool/activity/service/impl/PromotionExchangeServiceImpl.java
  - marketing-tool-activity/marketing-tool-activity-integration/src/main/java/com/frxs/marketing/tool/activity/integration/promotion/dto/CommonSkuSnDTO.java
---

## 问题

`marketing-tool-activity` 中满赠活动会不会判定赠品库存？

## 结论

**不会。** 满赠活动在创建与校验环节**不查询、不校验赠品库存**（既不查可用库存，也不在库存不足时报错）。赠品只做"基础信息 + 配置合法性"处理，库存能力（预冻结库存）**用在别的工具类型上，不包括满赠**。

## 满赠类型

- **到店满赠**：`RightsSubTypeEnum.GIFT`（GiftConverter / GiftTicketDomainBuilder）
- **进货宝满赠**：`RightsSubTypeEnum.REWARD_GIFT`（RewardGiftTicketDomainBuilder）

## 创建/校验里都查了什么（均无库存）

**到店满赠** `GiftTicketDomainBuilder.build`：
- 校验：优惠条件非空、赠品描述非空、赠品列表非空、≤6 个、赠品 skuSn 不重复、每个赠品 skuSn/售价/赠送份数必填、赠送份数 ≥1
- 取数：`productQueryService.getProductsBySkuSns(giftSkuSns)` 拿赠品基础信息（`CommonSkuSnDTO`：名称、售价、`limitQty`(限购)、运营区域等）
- **没有任何库存查询/校验**

**进货宝满赠** `RewardGiftTicketDomainBuilder.build`：
- 校验：优惠条件非空、主商品(selectGoodsIdList)非空、优惠阶梯(discountLadders)非空
- **无库存校验**

**冲突检查** `PromotionExchangeServiceImpl.checkGift`（"检查满赠活动"）：只判断同区域同时段是否**已有到店满赠活动**（返回重复 skuSn + activityIds），是**重复/冲突校验**，不是库存。

**赠品信息载体** `CommonSkuSnDTO` 全字段无库存（有 `limitQty`/`userLimitQty`=限购数量、`activityProductStatus`=上下架，均非库存）。

## 库存能力用在哪（对照，均非满赠）

`StockClient`（预冻结库存 / 限购）在这些地方被调用：
- 单品促销 `PromotionSingle`（预冻结库存 reqDTO 取 `promotionSingleDTO.getStockLimit()` 与 `getSkusn()`）——`ToolActivityConfigCreateHandler` / `ToolActivityConfigUpdateFrozenQtyHandler` / `ToolActivityConfigUpdateStatusHandler` / `PromotionSingleInitializer`
- 套餐 `SetMealTicketDomainBuilder` / `ToolActivitySetMealServiceImpl`
- 积分换购 `PointExchangeShoppingActiveHandler`

→ 预冻结库存的入库对象是"单品促销的主商品"，**没有满赠赠品**。

## 说明

- 满赠活动自身的"库存"字段（`totalNumber` / `frozenNumber`，即活动总份数/冻结份数）是**活动配置的总量**，不是对赠品实时库存的判定。
- 赠品的实际库存约束（到店领取/交易侧扣减）不在营销工具活动系统内。

## 相关页面

- [[wiki/entities/marketing-tool-activity]] — 营销工具活动管理
- [[wiki/concepts/营销工具域]] — 营销工具域
