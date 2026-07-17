---
title: 查券 NPE 技术方案 — buildToolTicketDetailResults 空指针分析
tags: [synthesis, technical-analysis, npe, ticket-query, es]
created: 2026-05-25
updated: 2026-05-25
sources: [marketing-ticket-query]
---

## 背景

生产环境查券接口报 `FE21651005008` 错误，根因是 `buildToolTicketDetailResults` 方法中 for-each 循环入参为 null 导致 NPE。

## 堆栈定位

NPE 发生在 `ToolTicketQueryServiceImpl.buildToolTicketDetailResults:258`，由 `queryToolTicketByEs:230` 传入 null 触发。

## 调用链路

```
TicketQueryFacadeImpl.queryToolTicketByEs()
  → ToolTicketQueryServiceImpl.queryToolTicketByEs()
    → toolTicketEsQuerySupport.queryTicketsByEs(esQuery, activityMap)  # ES 查询
    → buildToolTicketDetailResults(pageList.getList())                  # 传入可能为 null 的 list
```

## 根因分析（两处问题）

### 问题一：ES 查询层 NPE（根源）

`ToolTicketEsQuerySupport.queryTicketsByEs` 中，`activityMap.get(toolActivityId)` 返回 null（活动不存在、缓存未命中、数据不一致），随后 `activityDTO.getTmStart()` 抛 NPE。该异常被外层 catch 吞掉，返回空的 `new PageList<>()`。

### 问题二：结果构建层 NPE（表象）

`PageList.getList()` 可能返回 null，导致 `buildToolTicketDetailResults(null)` 的增强 for 循环抛 NPE，暴露给调用方。

### 触发场景

调用方传入一个不存在的工具活动 ID 来查券。常见于：
- 工具活动已失效/删除但调用方缓存了旧 ID
- ES 中券数据引用了已不存在的活动
- 并发场景下活动刚创建但缓存尚未就绪

## 修改方案

### 修改一（根因修复）

`ToolTicketEsQuerySupport.java:106` — 获取 `activityDTO` 后做 null 判断，活动不存在时提前返回空结果，避免 NPE 传播到 ES 查询层。

### 修改二（防御性修复）

`ToolTicketQueryServiceImpl.java:256` — `buildToolTicketDetailResults` 入口处增加 `esTicketDTOList` 的 null 判断，为空时直接返回空列表。

### 两处都要修的原因

只改问题一则 `PageList.getList()` 仍可能返回 null（取决于框架实现），不够稳健；只改问题二则 ES 查询层的 NPE 仍会打日志，掩盖"活动不存在"的真实原因。

## 实施状态

| 状态 | 内容 |
|------|------|
| ✅ 已实施 | 方案一 + 方案二 均已在分支 `fix/ticket-query-npe-20260525` 上完成 |
| 改了什么 | 2 个文件，共 +7 行（ToolTicketEsQuerySupport.java +4, ToolTicketQueryServiceImpl.java +3） |
| 分支基线 | pjyl2.0 → fix/ticket-query-npe-20260525 |

## 影响评估

| 维度 | 评估 |
|------|------|
| 调用方 | 修复前：上游收到 MarketingException 报错；修复后：返回空记录（total=0），对 C 端更友好 |
| 返回语义 | 活动不存在时返回空页，符合正常业务预期 |
| 性能 | 无影响，只是提前 return |
| 风险 | 低。纯新增防御性判断，不修改既有逻辑 |
