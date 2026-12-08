---
title: queryActivityItemWidePage 接口数据来源（活动商品宽表查询）
tags: [trace, activity-management, query, table-source, es-db]
created: 2026-07-31
updated: 2026-07-31
sources:
  - marketing-activity-management/marketing-management-facade-impl/src/main/java/com/frxs/marketing/management/controller/ActivityItemController.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/service/impl/ActivityItemServiceImpl.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/manager/ActivityItemManager.java
  - marketing-activity-management/marketing-management-dal/src/main/resources/mapper/ActivityItemQueryMapper.xml
---

## 问题

`queryActivityItemWidePage`（活动管理中心按条件分页查询活动商品）查的是哪张表？

## 结论

主表 `t_sync_activity_item_info`（同步活动商品信息，left join `t_sync_goods_info` 按 skuSn 关联），另补两张数据表。默认走 DB，Apollo 开关开启且用户在白名单时走 ES。

## 调用链

- `ActivityItemController.java:58` — POST /queryActivityItemWidePage
- `ActivityItemServiceImpl.queryActivityItemWidePage:99` — 先 `operateAreaControl()`（经营区域数据权限校验，失败返回空页）
- `ActivityItemServiceImpl.queryItemPage:165` — 设置排除状态 + 注入经营区域数据权限 → 委托 Manager
- `ActivityItemManager.queryActivityItemWideList:203` — ES/DB 分流：
  - Apollo `enableEsQuery=true` 且用户命中 `queryEsUserIds` 白名单 → `queryActivityItemWideListEs`（ES 索引，有商品搜索条件走 processHaseGoodsSearchParam，否则 processNoGoodsSearchParam）
  - 否则 → `queryActivityItemWideListDb`（DB）

## DB 通道表结构（ActivityItemQueryMapper.xml）

| 用途 | 表 | 说明 |
|---|---|---|
| 主查询（分页+count） | `t_sync_activity_item_info` t1 left join `t_sync_goods_info` t2 | 按 t1.skuSn=t2.skuSn，order by tmItemCreate desc |
| 往期 BI 数据 | `t_submission_skuSn_bi_write` | 取每个 SKU 最近 3 天（dt 倒序 limit 3），价格字段拼接历史趋势 |
| 履约成本 | `t_submission_sku_sn_fulfillment_cost`（新表 `_dms`） | 查询日期=昨天 |

## 关键设计点

- `t_sync_activity_item_info` 是活动管理中心从三个渠道同步过来的统一商品宽表：SUBMISSION（提报）/ BID_INVITE（招商）/ ACTIVITY_MANAGE（活动管理），失效商品时按 activityChannel 回源对应系统（ActivityItemManager.invalidActivityItem:122）
- 默认排除活动状态 FAILURE/EXPIRED、商品状态 FAILURE
- 活动类型翻译：非提报渠道走 `BusinessSubTypeEnum.getDesc()`（ActivityItemManager.getActivityTypeDesc:225），与 [[wiki/traces/submission-business-type]] 的枚举体系同源
- `onlyMeCreate=true` 时仅看自己创建（活动创建人=当前用户）

## 相关页面

- [[wiki/traces/submission-business-type]] — 业务类型枚举（CHANNEL_OTHER 等）
- [[wiki/entities/marketing-activity-management]] — 活动管理中心
