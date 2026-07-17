---
title: getSupportTemplateList 接口 id 字段来源
tags: [marketing-activity, query, template, trace]
created: 2026-06-09
updated: 2026-06-09
sources: []
---

## 接口信息

`POST /activity/flow/template/getSupportTemplateList` — 查询支持的活动模板列表，用于活动创建入口。

## id 字段来源

返回结果中的 `id` 字段来自 **`t_activity_business_type`** 表。

### 调用链路

```
FlowController.getSupportTemplateList()
  → ActivityTemplateNodeClient.getActivityTemplateSwitchList()
    → TemplateServiceImpl.getActivityTemplateSwitchList()
      → activityBusinessTypeMapper.getList(req)
        → SELECT * FROM t_activity_business_type WHERE ...
```

### 关键代码

`TemplateServiceImpl.java:315` — 先查询业务类型表：

```java
List<ActivityBusinessType> list = activityBusinessTypeMapper.getList(req);
```

`TemplateServiceImpl.java:323` — MapStruct 将 `ActivityBusinessType` 转为 `ActivityTemplateSwitchResult`，此时 `id` 已来自 `t_activity_business_type`：

```java
List<ActivityTemplateSwitchResult> switchResultList =
    ActivityTemplateSwitchResultMapStruct.INSTANCE.converts(list);
```

后续虽然有 `ActivityTemplate`（t_activity_template）的补充查询和字段覆盖，但返回结果 `id` 的原始来源是 `t_activity_business_type.id`。

### 表信息

| 属性 | 值 |
|------|-----|
| 表名 | `t_activity_business_type` |
| 数据库 | `frxs_marketing_node` |
| 实体 | `ActivityBusinessType`（marketing-activity-dal） |
| 主键 | `id`，自增 |
| 用途 | 活动类型维护表 |

### 涉及文件

- `web-marketing-boss/.../controller/flow/FlowController.java:178`
- `marketing-activity/.../service/impl/TemplateServiceImpl.java:303-383`
- `marketing-activity/.../dal/entity/ActivityBusinessType.java` — `@TableName("t_activity_business_type")`
- `marketing-activity/.../dal/mapper/ActivityBusinessTypeMapper.java`

## 相关踩坑

[[wiki/concepts/pitfalls|踩坑记录]] `[2026-06-09] 查字段来源` — 被方法名带偏、聚焦覆盖逻辑而非源头的完整复盘。
