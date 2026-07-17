---
title: activityTypeDesc 字段来源
tags: [marketing-activity, query, instance, trace]
created: 2026-06-11
updated: 2026-06-11
sources: []
---

## 接口信息

`POST /mktBossSass/activity/flow/instance/list` — BOSS 端分页查询活动实例列表。

## activityTypeDesc 字段来源

**不来自任何数据库表**，来自 Java 枚举 `ActivityType` 的硬编码中文描述。

数据库 `TActivityInstance` 表只存了 `activity_type` 字段（英文代码，如 `"B_TO_C_NEW_USER"`、`"ZXSY"`），`activityTypeDesc` 是查询后在 `InstanceServiceImpl.pageListByCondition()` 中通过枚举转换补充的。

### 调用链路

```
MarketingActivityController.getList()
  → ActivityInstanceClient.list()
    → activityBossFlowInstanceFacade.list()  [Dubbo RPC]
      → InstanceServiceImpl.pageListByCondition()
        → activityInstanceMapper.pageQuery()  — 查 TActivityInstance 表，只返回 activityType 代码
        → InstanceMapStruct.INSTANCE.converts()  — ActivityInstance → InstanceResult
        → getTypeByValue(activityType)  — 查 ActivityType 枚举
        → bo.setActivityTypeDesc(activityTypeEnum.getDesc())  — 赋中文描述
```

### 关键代码

`InstanceServiceImpl.java:437` `pageListByCondition()` — 遍历结果列表，用 `activityType` 代码查 `ActivityType` 枚举，取 `getDesc()` 赋给 `activityTypeDesc`。

`ActivityType.java` 枚举定义（`marketing-activity-facade-api/.../api/enums/ActivityType.java`），每个常量含 `value`（代码）和 `desc`（中文描述），如 `B_TO_C_NEW_USER("B_TO_C_NEW_USER", "门店拉新")`。

### 枚举示例

| activityType 代码 | activityTypeDesc 描述 |
|---|---|
| B_TO_C_NEW_USER | 门店拉新 |
| ZXSY | 真心实意 |
| FPD | 全场优惠(手动领取) |
| MPD | 专场优惠(手动领取) |
| FPD_AUTO | 全场优惠(自动领取) |
| MPD_AUTO | 专场优惠（自动领取） |
