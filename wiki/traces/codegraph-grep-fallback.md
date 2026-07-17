---
title: CodeGraph 搜索盲区：字符串字面量需用 Grep 兜底
tags: [方法论, CodeGraph, 搜索]
created: 2026-06-11
updated: 2026-06-11
sources: []
---

## 背景

查询 `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC` 哪个应用消费了。CodeGraph 全量搜索未命中，后通过 Grep 在 `marketing-activity-management` 模块找到。

## 根因

CodeGraph 只索引**符号**（类名、方法名、字段名、变量名），不索引**字符串字面量**。而 MQ topic 通常以注解字符串形式出现：

```java
@MqConsumer(topic = "SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC", ...)
```

此 topic 不是常量字段（如 `static final String TOPIC = "..."`），无法被 CodeGraph 收录为符号。

## 规则修正

[[CLAUDE.md|CLAUDE.md]] 中 Type 1 Query 规则第 3 条已更新：

> 优先用 CodeGraph 查代码。但 CodeGraph 不索引字符串字面量（如 MQ topic、配置值），此类目标或 CodeGraph 查不到时，兜底用 Grep 全文搜索。

## 教训

- 搜索注解字符串、配置值、topic 名等字面量时，直接上 Grep，不要死磕 CodeGraph
- CodeGraph 搜无结果不等于代码里不存在，需判断搜索目标的性质
