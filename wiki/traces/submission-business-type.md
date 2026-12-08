---
title: 提报/招商业务类型（BusinessMainType/BusinessSubType）— CHANNEL_OTHER 含义
tags: [trace, bidding, submission, enum, business-type]
created: 2026-07-31
updated: 2026-07-31
sources:
  - marketing-bidding/marketing-bidding-facade-api/src/main/java/com/frxs/marketing/bidding/api/enums/BusinessMainTypeEnum.java
  - marketing-bidding/marketing-bidding-facade-api/src/main/java/com/frxs/marketing/bidding/api/enums/BusinessSubTypeEnum.java
---

## 问题

运营后台看到"提报类型：CHANNEL_OTHER"，是什么含义？

## 结论

`CHANNEL_OTHER` = **「营销频道」（MARKETING_CHANNEL）大类下的「其它」子类型**，是招商系统（marketing-bidding）的业务分类枚举值，表示该计划属于营销频道业务但不匹配任何已定义的具体频道子类，归为兜底"其它"。

## 业务主类型 BusinessMainTypeEnum（6 大类）

| 值 | 含义 |
|---|---|
| MARKETING_ACTIVITY | 营销活动 |
| MARKETING_CHANNEL | 营销频道 |
| MARKETING_TAG | 标签 |
| ZB_YHYYZX | 总部用户运营中心 |
| ACTIVITY_MANAGE | 活动管理中心 |
| OTHER | 其它 |

## 业务子类型 BusinessSubTypeEnum（27 子类，节选）

- 渠道类（归属 MARKETING_CHANNEL）：XXHW、CHANNEL_OTHER（其它）、HIGH_LOW_PRICE（高低价）、PROMOTION_TAG（促销标）、XS_FLUSH_SALE、AFFORDABLE_GROCERY_STORE（平价生鲜）、DISCOUNTED_ZONE（特价专区）、NEW_PRODUCT_CHANNEL（新品频道）、CARD_MEMBERSHIP_PRICE（会员价）
- 其他类：SUBMISSION（提报活动）、ACTIVITY_OTHER（活动其它）、PROJECT_SYSTEM、POPULAR_PRODUCT_DAY（爆品日）、FLASH_SALE_DAY（闪购日）、TJHL（天降好礼）、XZ_ACTIVITY、XD_ACTIVITY、SS/S/A/B 等

`CHANNEL_OTHER` 声明：`CHANNEL_OTHER(BusinessMainTypeEnum.MARKETING_CHANNEL, "CHANNEL_OTHER", "其它")` — BusinessSubTypeEnum.java:36

## 使用位置

- `t_activity_bid_invite` 表字段 `businessMainType + businessSubType`，招商信息列表 / 招商进度分页查询按此过滤（plantUML 文档确认）
- 商品报名查询结果转换枚举值（BidInviteItemQueryResult）
- 工具创建时以子类型 desc 作为工具名（BidInviteToolServiceImpl）
- 招商详情按 `SUBMISSION` 子类型区分提报来源逻辑（BidInviteServiceImpl.handleSetToolAndActInfo）

## 相关页面

- [[wiki/traces/submission-create-flow]] — 提报系统创建活动全流程（提报同步到招商 SUBMISSION_SYNC）
- [[wiki/entities/marketing-bidding]] — 招商系统
- [[wiki/concepts/招商提报域]] — 招商提报域整体介绍
