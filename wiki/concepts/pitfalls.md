---
title: 踩坑记录
tags: [meta, pitfalls]
created: 2026-06-09
updated: 2026-06-09
---

# 踩坑记录

> 记录代码排查、技术方案中的判断失误和教训。每条按日期归档。

---

## [2026-06-09] 查字段来源：从入口读，别被方法名带偏

**场景**: 排查 `getSupportTemplateList` 接口返回的 `id` 来自哪个表。

**错误判断**: 说来自 `t_activity_template` — 因为方法名带 "template"、且有 `setId(bo.getId())` 覆盖操作。

**正确结论**: 来自 `t_activity_business_type` — 方法体第一行 SQL 查的就是这张表。

**教训**: 查字段来源**从入口读到出口**，三步走：

1. **先找第一手 SQL** — 进入方法先看第一个 `xxMapper.getList()` 查的是哪张表
2. **跟踪字段转换链** — entity → MapStruct → BeanUtils → 最终对象，关注每个 `setId` 调用
3. **区分来源和二次赋值** — 来源是首次出现的那张表，后续覆盖是二次赋值

**为什么当时会错**:
- 被方法名 `getSupport*Template*List` 带偏了预期
- 看到 `newBo.setId(bo.getId())`（bo来自 t_activity_template）就下结论，忽略了前面 `getList` 查的是另一张表
- CodeGraph 先返回了 `Template.java`，建立了错误心理模型

**对应 trace**: [[wiki/traces/template-support-list-id-source]]
