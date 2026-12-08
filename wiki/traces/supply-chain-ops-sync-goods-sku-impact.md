---
title: 供应链运营同步到营销的 Topic 消费方及 goodsSku 影响分析
tags: [活动管理中心, MQ, 供应链, goodsSku, 下游影响]
created: 2026-11-16
updated: 2026-11-19
sources: []
---

## Topic

`SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`

## 消费方

**活动管理中心**（`marketing-activity-management`），`SupplyGoodsDataSyncListener`
- 消费组：`MARKETING_SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_ACT_MANAGE_GROUP`
- 源码：`marketing-management-service-impl/.../mq/listener/SupplyGoodsDataSyncListener.java:27`

## 消息结构

`OpsMsgDTO` → `OpsDataDTO`，只定义了三个字段：
- `activityId`（Long）— 活动ID
- `itemId`（Long）— 商品ID
- `reportSpuSn`（String）— 商品提报编号，用作回查键

## 处理流程

1. 反序列化消息，取 `data.reportSpuSn`
2. 用 `reportSpuSn` 调供应链系统 `queryProductReportDetail` 接口回查完整商品信息（`ProductReportBasicDto`）
3. 回查结果的 `goodsSku`（即 `ProductReportBasicDto.getGoodsSku()`）写入 `t_sync_goods_info.sku` 字段
4. 按 `skuSn` 判重，存在则更新，不存在则插入

## goodsSku 为空的影响

**原 MQ 消息里的 `goodsSku` 为空，对现有程序没有影响。**
- `OpsDataDTO` 没有定义 `goodsSku` 字段，消息中多余的 JSON 字段会被忽略
- 唯一被使用的字段是 `reportSpuSn`
- 真正落库的 `goodsSku` 来自供应链回查接口的返回

### 落库与传导链路

- **落库字段**：`t_sync_goods_info.sku`（注释"总部SKU"）
  - 供应链同步：`GoodsDataSyncManager.supplyGoodsInfo2Entity`（第 320 行）= `supplyGoodsInfo.getGoodsSku()`
  - 商品线初始化：`GoodsDataSyncManager.saleGoodsInfo2Entity`（第 459 行）= `saleGoodsParam.getGoodsSku()`
- **同步到 ES**：DB 实体经 `ActivityDataSyncMapStruct.convertGoodsToEsData` 转成 `SyncEsGoodsInfoIndex`，写入 ES 索引 `t_sync_goods_info`。故 DB 里 `sku` 为空会**传导到 ES 文档**。

### 整条链路（入口 → 消费，均在 marketing-activity-management 内）

**入口（REST / Dubbo）**
- 活动商品查询页：`ActivityItemController./queryActivityItemWidePage` → `ActivityItemService.queryActivityItemWidePage` → `ActivityItemManager.queryActivityItemWideList`（按 Apollo 开关切 **ES 路** 或 **DB 路**）
- 商品统合查询页：`ActivityGoodsFacadeImpl` → `ActivityGoodsService`（`SearchGoodsRequest`）→ `ExternalGoodsManager.pageQuery / queryList`
- 兴站商品取消：`ActivityItemController.xzItemCancelApply` → `ActivityItemServiceImpl`（写 `WarehouseCancelActivityGoodsInfo.sku`）
- 招商选品列表：`ActivityBiddingV2Manager.selectedItemList` → `GoodsDTO.sku`

**A. 作为"筛选条件"消费（按总部SKU过滤，均以入参是否非空守卫）**

| 环节 | 位置 | 条件 |
|------|------|------|
| ES 路 · 活动商品 | `GoodsEsManager.buildBoolQueryBuilder`（第 121 行） | 入参 goodsSku 非空时按 `sku` term 过滤 |
| DB 路 · 活动商品 | `ActivityItemQueryMapper.xml`（第 77 行，join `t_sync_goods_info t2`） | `t2.sku = #{goodsSku}` |
| DB · 仓库取消商品 | `WarehouseCancelActivityGoodsInfoMapper.xml`（第 47 行） | `t.sku = #{query.goodsSku}` |
| DB · 商品统合查询 | `SyncGoodsInfoMapper.xml` `page_query_where`（第 393 行 `sku =`；第 380 行 `skuSet in`） | `sku = #{baseQuery.sku}` |

**B. 作为"展示字段"消费（赋值 / 列 select，均 null 安全，不报错）**

| 环节 | 位置 |
|------|------|
| ES 路 · 活动商品列表 | `ActivityItemManager.conventionalAssignment`（第 473 行）`resultDto.setSku(...)` |
| DB 路 · 活动商品列表 | `ActivityItemQueryMapper.xml`（第 114 行 select `t2.sku`） |
| 兴站取消落库 | `ActivityItemServiceImpl`（第 283 行 `record.setSku(syncGoodsInfo.getSku())`） |
| 招商选品列表 | `ActivityBiddingV2Manager`（第 98 行 `result.setSku(goodsDTO.getSku())`） |
| 商品统合列表 | `ExternalGoodsManager` 经 `GoodsDataSyncMapStruct.entity2DTO` → `GoodsDTO.sku` |
| 基础查询列 | `SyncGoodsInfoMapper.xml` `Base_Column_List`（含 `sku`，供 pageQuery/queryList/selectBySkuSn/selectBySkuSns/queryByIds） |

### 空值影响（整条链路）

- **全链路无一处对 `sku` 解引用**（`getSku().` 全模块零命中）→ **不会 NPE / 不报错**。
- **A 类（筛选）**：库值空时按"总部SKU"搜索**匹配不到、该商品被漏掉**（ES 与 DB 两路表现一致）。
- **B 类（展示）**：列表 / 详情里"总部SKU"字段**显示为空**。
- **写路径连带**：兴站取消会把空 `sku` 落进 `t_warehouse_cancel_activity_goods_info.sku`，之后按 goodsSku 查"仓库取消商品"列表同样漏查。
- **无跨系统影响**：`t_sync_goods_info` 全仓库仅在 marketing-activity-management 内被引用。

### 结论

**若 `t_sync_goods_info.sku` 为空（源头是供应链回查接口返回的 goodsSku 为空，与 MQ 消息无关）：**

- **不会报错、不影响入库**：同步判重/更新用的是 `skuSn`（`GoodsDataSyncManager.saveGoodsData` 第 607 行、`selectBySkuSn`），与 `sku` 无关；所有 `sku` 查询的过滤条件判断用的是**入参** goodsSku（`StringUtils.isNotBlank` 守卫），不是库里的值，故无 NPE。商品照常入库、同步逻辑不受影响。
- **影响一 · 筛选漏查**：运营在运营后台**按"总部SKU"搜索**活动商品 / 仓库取消商品时，`sku` 为空的商品**匹配不到、从结果中被漏掉**（表现为"搜不到该商品"）。
- **影响二 · 展示为空**：活动商品列表/详情里"总部SKU"字段**显示为空**（不报错）。
- **影响范围**：仅限 marketing-activity-management 自身的运营商品查询（经 web-marketing-boss 后台），不外溢到其它系统；`t_sync_goods_info` 是本系统自有的商品同步表，该 topic 也只有本系统消费。

### 线上数据核实（2026-11-19）

- 表所在：实例 **488（polarDB）**，库 **`marketing_activity_manage`**（同库另有 `t_sync_goods_info_history`）。
- 全表 **383,061** 行：`sku` 为 **NULL = 1 条**，为空串 `''` = **0 条**（即"基本不为空，但非绝对"）。
- 唯一 NULL 行：id `142928`，skuSn `032894381`，名称"测试组合商品"，`version=V2`（**线下录入**链路，非供应链提报 V3），`activityProductStatus=UP`，创建 2024-01-31。
- 列定义 `sku varchar(64) DEFAULT NULL`（**可空，非 NOT NULL**），写入侧 `setSku(getGoodsSku())` 无兜底 → "永不为空"既无 DB 约束也无代码保证。

### 外部引用安全性

所有对 `sku` 的引用都是**空安全**的，故即使为空也不会抛异常：

- 过滤类：ES（`GoodsEsManager.buildBoolQueryBuilder:121`）与两处 SQL（`ActivityItemQueryMapper.xml:77`、`WarehouseCancelActivityGoodsInfoMapper.xml:47`）拼条件前都先判断**入参** goodsSku 是否非空——库里值为空只是"匹配不到"，不影响程序。
- 展示类：`ActivityItemManager.conventionalAssignment:473` 是 setter 赋值、SQL 是列 select——null 安全，不解引用。

因此结论修正为：**不是"字段永不为空所以没问题"，而是"数据基本不为空 + 引用方式本身空安全"两层都成立，所以没问题**；即便出现空值，最坏只是该商品按总部SKU搜不到、列表该列显示为空。
