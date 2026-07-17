---
title: 招商系统列表数据权限过滤导致看不到自己创建的活动
tags: [trace, marketing-bidding, kylin, data-permission]
created: 2026-07-11
updated: 2026-07-11
sources: []
---

## 背景

饶心仪在招商系统（marketing-bidding）创建了一个活动"平价菜场福利券"（code: `202607110362`），但在招商列表页看不到它。

## 排查过程

### 1. 活动数据确认

在 `marketing_bid_invite.t_activity_bid_invite` 中找到该活动：

| 字段 | 值 |
|------|-----|
| id | 1078225 |
| bidInviteCode | 202607110362 |
| 名称 | 平价菜场福利券 |
| 创建人 | 饶心仪 (userId: 1444133537065668610) |
| 业务主类型 | MARKETING_CHANNEL |
| 业务子类型 | **AFFORDABLE_GROCERY_STORE**（平价菜场） |
| 状态 | ACTIVE |

### 2. 对比饶心仪今天创建的所有活动

数据库查询显示饶心仪今天创建了约 30+ 个活动，分为两类：

| businessSubType | 数量 | 能否在列表看到 |
|----------------|------|--------------|
| SUBMISSION（提报活动） | 30+ 条 | 能 |
| AFFORDABLE_GROCERY_STORE（平价菜场） | 2 条（含 202607110362） | **不能** |

### 3. 代码根因

`BidInviteServiceImpl.list()` 方法（`BidInviteServiceImpl.java:1305-1319`）中有数据权限过滤逻辑：

- 当 `entranceCode` 为空（即走普通招商列表查询）时，调用 `KylinManager.getKylinSubType()` 获取当前用户有权限的 `businessSubType` 列表
- SQL 查询加上 `businessSubType IN (...)` 过滤
- 如果用户没有某个子类型的权限，该子类型的活动不会出现在列表

而 `create()` 方法不做数据权限校验，只校验参数和保存，所以用户能创建但看不到。

### 4. 结论

饶心仪的 Kylin 数据权限中有 `SUBMISSION` 但没有 `AFFORDABLE_GROCERY_STORE`（平价菜场），导致列表查询时被过滤掉。

## 解决

联系平台管理员给饶心仪的账号添加 `AFFORDABLE_GROCERY_STORE` 的 Kylin 数据权限。