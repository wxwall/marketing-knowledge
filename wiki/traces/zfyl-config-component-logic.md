---
title: ZFYLConfigComponent 处理逻辑
tags: [marketing-activity, flow, component, zfyl, trace]
created: 2026-08-31
updated: 2026-08-31
sources:
  - C:\Users\pc\IdeaProjects\demo\marketing-activity\marketing-activity-service-impl\src\main\java\com\frxs\marketing\activity\flow\component\config\ZFYLConfigComponent.java
---

## 概述

`ZFYLConfigComponent` 是 `marketing-activity` 系统中流程引擎配置节点组件之一，对应节点类型为 `NodeTypeEnum.ZFYL_CONFIG`（Spring Bean 名称：`ZFYL_CONFIG`），负责在**支付有礼**活动节点实例创建及编辑时对配置参数进行业务校验。

## 组件定位与继承关系

- **父类**：继承自 `AbstractConfigNodeComponent<Void, Void>`
- **节点类型**：`NodeTypeEnum.ZFYL_CONFIG`
- **主要触发点**：
  - 节点实例创建后置钩子：`afterCreateNodeInstance`（`ZFYLConfigComponent.java:50`）
  - 节点实例编辑后置钩子：`afterEditNodeInstance`（`ZFYLConfigComponent.java:57`）

## 核心处理逻辑（三大校验）

当创建或编辑支付有礼配置节点时，组件解析节点属性参数 `ZFYL_AWARD`（JSON 数组格式），依次执行以下三项校验：

### 1. SKU 唯一性校验（`checkDuplicateSkuSn`）
- **位置**：`ZFYLConfigComponent.java:63-87`
- **逻辑**：
  - 解析 `ZFYL_AWARD` 数组中的每项奖品配置，提取 `skuSn`。
  - 使用 Set 集合判断是否存在重复的 `skuSn`。
  - 若存在重复 SKU，抛出 `INSTANCE_SAVE_CHECK_ERROR` 业务异常，提示“支付有礼活动配置中存在重复的商品编码”。

### 2. SKU 存在性与有效性校验（`checkSkuSnExistence`）
- **位置**：`ZFYLConfigComponent.java:89-113`
- **逻辑**：
  - 提取所有非空 `skuSn` 列表。
  - 远程调用商品促销服务客户端 `promotionClient.queryActivityProductBasicInfo(skuSnList)` 批量查询商品基础信息。
  - 过滤出未在促销中心查询到的无效 SKU，若存在则抛出 `INSTANCE_SAVE_CHECK_ERROR` 业务异常，提示“商品编码不存在”。

### 3. 营销工具存在性与单品券类型校验（`validateToolActivityConfig`）
- **位置**：`ZFYLConfigComponent.java:115-157`
- **逻辑**：
  - 从奖品配置中提取所有 `toolActivityId`（营销工具活动ID）。
  - 调用营销工具服务客户端 `toolActivityClient.queryActivityMapByDB(toolIds)` 批量查询工具活动详情。
  - 逐条校验：
    1. 工具活动是否存在：若未查到对应营销工具，记录错误“营销工具ID xxx 不存在”。
    2. 工具券类型是否为单品券（`isSingleProductTool`，`ZFYLConfigComponent.java:159-165`）：校验权益子类型 `rightsSubType` 是否在以下范围内：
       - `SINGLE_PRICE`（单品特价）
       - `SINGLE_COUPON`（单品券）
       - `SINGLE_DISCOUNT`（单品折扣）
       - `PROMOTION_SINGLE`（单品促销）
    若不属于上述单品券类型，记录错误“营销工具 xxx 不是单品券”。
  - 若存在任何校验不通过项，抛出 `INSTANCE_SAVE_CHECK_ERROR` 业务异常汇总提示。

## 关键依赖与文件

- `marketing-activity/.../flow/component/config/ZFYLConfigComponent.java`
- 依赖客户端：
  - `ToolActivityClient`（营销工具 Dubbo 客户端）
  - `PromotionClient`（商品促销查询 Dubbo 客户端）
