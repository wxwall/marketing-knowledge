---
title: 线上/线下商品定义与兴站跟随逻辑
tags: [trace, definition, online, offline, xz, submission, item-type]
created: 2026-06-08
updated: 2026-06-08
sources: [C:\Users\pc\IdeaProjects\demo\marketing-megrez]
---

## 背景

排查提报活动时涉及"线下商品"的定义，以及兴站商品自动跟随主站商品报名的逻辑。本文记录系统中"线上/线下"商品的定义方式和兴站跟随的触发条件。

## 一、系统定义

### 1. 商品类型枚举

**`SubmissionItemTypeEnum`**（`marketing-megrez-facade-api`）:

```java
MAIN("MAIN", "主站商品"),   // 线上商品（默认）
XZ("XZ", "兴站商品"),       // 线下商品（兴盛门店渠道）
```

**`BidInviteItemTypeEnum`**（`marketing-bidding-facade-api`）:

```java
MAIN("MAIN", "主站商品"),   // 线上
XZ("XZ", "兴站商品"),       // 线下
```

**`SalesChannelEnum`**（`xsyx-million-query`）:

```java
ONLINE("ONLINE", "仅线上"),
OFFLINE("OFFLINE", "仅线下"),
ALL("ALL", "全渠道"),
```

### 2. 存储字段

- **表**: `frxs_marketing_megrez.t_submission_activity_item`
- **字段**: `itemType`（varchar）
- **值分布**: `XZ`（109552 条）、NULL / ''（主站商品，默认值）、`MAIN`（0 条）

**结论**: 系统中"线下商品"= 兴站商品 = `itemType='XZ'`，"线上商品"= 主站商品 = `itemType=NULL`。

### 3. 数据来源

在 `SubmissionActivityItemManager.batchAdd()` 中，`itemType` 从前端传入的 `ItemInfo.itemType` 写入 `SubmissionActivityItem`，不做二次加工。

---

## 二、兴站商品自动跟随主站商品报名

### 入口调用点

| 触发操作 | 位置 | 说明 |
|---------|------|------|
| 手动绑商品 | `SubmissionServiceImpl.bindItem()` | 复审后报名绑商品 |
| 导入绑商品 | `SubmissionSupport.bindItemByImport()` | Excel 导入绑商品 |
| 供应商撤销取消 | `SubmissionServiceImpl.vendorRenewApply()` | 供应商重新报名 |
| MQ 补偿 | `XzItemMakeUpImpl.itemOperateHandler()` | 兴站商品数据变更时 |

### 主流程：`createXzSingleActivity()`

在 `FourFactorSupport.java:387`，触发条件（需**全部**满足）：

```
1. 复审通过             → secondCheckFlag == PASS
2. 单品活动             → isDanPingActivity == true（DAN_PQ / DAN_CX）
3. 排除首件优惠         → activityType != DAN_SJYH
4. 区域灰度已开放       → grayReleaseManager.xzItemBindRegionGrayRelease(saleRegion)
```

其中 `isDanPingActivity()` 在 `FourFactorSupport.java:778`：

```java
// 首件优惠不在此判断，由调用方排除
DAN_PQ（单品立减）
|| DAN_CX（限量促销）
|| DAN_SJYH（首件优惠，但在入口层被排除）
```

**商品级别条件**（`checkNeedXzItem()`，`MillionExternalManager.java:358`）：

| 场景 | 结果 |
|------|------|
| 活动类型为 CG | 默认参与（return true） |
| 供应商有出资 | 参与 |
| 供应商无出资 + 豁免开关开 | 看 productType 是否在白名单 |
| 供应商无出资 + 豁免开关关 | 不参与 |

通过后，对每个符合条件的主站 SKU：
1. 查**兴站五要素** SKU 映射
2. 查**兴站四要素** SKU 映射
3. 查**白名单仓**五要素/四要素 SKU 映射
4. 过滤已存在的活动 SKU 和已关联的兴站 SKU
5. 通过 `activity-management` 编排层创建兴站单品活动并写入 `submission_xz_item_relation` 关联表

### 补偿机制：`XzItemMakeUpImpl`

当兴站商品信息变更时，通过 MQ 触发 `itemOperateHandler()`（`XzItemMakeUpImpl.java:108`）：

- 调用 `millionExternalClient.queryActivityProductInfoMap()` 查兴站商品信息
- 调用 `getMainFourFactorItemByXzSkuSn()` 找到对应的主站商品
- 找到主站商品参与的所有提报活动
- 检查：灰度区域匹配、运营区域匹配、活动时间未过、SKU 未重复添加
- 通过后调用 `fourFactorSupport.createXzSingleActivity()` 补创建

**补偿机制不判断活动类型**，因此 CG 活动也可通过此路径补建兴站活动。

---

## 三、实例验证

### 活动 `260608152098`（鲜粽抢先享）

- 类型：CG（常规活动），非单品活动
- `isDanPingActivity()` → false
- 不满足 `createXzSingleActivity` 入口条件，不会自动走兴站跟随
- 13 个 SKU 均为 `itemType=NULL`（线上商品）
- 已创建 12 个营销工具，全部 ACTIVATED

### 活动 `260605143855`

- 类型：CG（常规活动）
- 无搜推词 → `businessStatus=WAIT_CREATE`，卡在等待创建
- 详见 [[wiki/traces/cg-wait-create-instance]]

## 相关

- [[wiki/traces/cg-wait-create]] — CG 常规活动 WAIT_CREATE 状态分析
- [[wiki/traces/submission-to-tool-mapping]] — 提报活动→工具 ID 映射查询
- [[wiki/entities/marketing-megrez]] — 提报系统
