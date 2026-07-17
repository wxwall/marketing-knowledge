---
title: 提报系统导出活动接口实现
tags: [trace, megrez, export, submission]
created: 2026-07-08
updated: 2026-07-08
sources: [marketing-megrez, web-marketing-boss]
---

## 概述

提报系统的活动导出功能在运营后台（web-marketing-boss）提供，支持**同步导出**和**异步导出**两种模式，数据查询走 marketing-activity 的 Dubbo 服务。

## 接口说明

运营后台提供 3 个导出相关接口，均在 `MegrezSubmissionExportController`（web-marketing-boss 的 submission 包）：

| 接口 | 方法 | 说明 |
|------|------|------|
| `/submission/activity/export` | 同步导出 | 查询后直接返回 Excel 文件 |
| `/submission/activity/asyncExport` | 异步导出 | 发 MQ 后立即返回，文件在报表中心生成 |
| `/submission/activity/asyncExportList` | 异步导出列表 | 查询异步导出任务进度 |

## 同步导出流程

### 入口
`MegrezSubmissionExportController.export()` 接收 `ActivitySubmissionPageRequest`

### 数据查询
1. 设置当前用户信息（baseUid/baseUsername）到请求中
2. 通过 Dubbo 调用 `SubmissionActivityFacade.baseQueryAllToBoss()`，**超时 30s，不重试**
3. 服务端 `SubmissionActivityServiceImpl.baseQueryAllToBoss()` 将 pageSize 强制设为 Apollo 配置的 `exportQuantityLimit`，随后调用核心查询方法 `queryActivitySubmissionPageList()`

### 核心查询 queryActivitySubmissionPageList
1. **查询提报表** — `t_submission_activity` 按条件分页，支持活动类型、状态、时间等过滤
2. **查扩展表** — 根据 ID 批量查 `t_submission_activity_ext`，获取 JSON 大字段（activityExt）
3. **批量加载关联数据**：
   - 玩法实例（Instance）：通过 activityCode 查 `t_instance` 主表
   - 工具活动（ToolActivity）：通过 activityExt 中解析的 toolActivityId 批量查
   - 运营区域：通过 secondSaleRegionCode 查运营区域名称
   - 出资信息：通过 submissionId 查招商出资描述
4. **组装结果**：每个活动 DTO 补充出资比例/商品数量/活动展示名称/工具见客名称/运营区域名/品类信息/商品规则组/标签/利益点等字段

### 生成 Excel
使用 EasyExcel 写 4 个 Sheet：

- **Sheet 0 "活动信息"** — 过滤掉"真心实意"（ZXSY）类型的活动，通过 `exportToBossSheet1()` 转换
- **Sheet 1 "商品信息"** — 通过 `goodsSearchService` 查每个活动的关联商品 SKU 信息
- **Sheet 2 "供应商出资信息"** — 仅导出出资模式为"不同供应商不同比例"（NOT_ALL_SAME）的活动
- **Sheet 3 "真心实意活动"** — 仅含 ZXSY 类型的活动，额外查扩展 JSON 获取商品名称和限制区域

Excel 文件名格式：`营销平台2H{yyyyMMdd-HHmmSS}.xlsx`

## 异步导出流程

### 触发
`MegrezSubmissionExportController.asyncExport()` 同样接收 `ActivitySubmissionPageRequest`
- 将请求参数转为 `ActSubmissionPageRequest`，设置 exportType = `EXPORT_2H`
- 调用 megrez 侧的 `sendExportMsg()` 发送到 MQ，由 megrez 的消费者异步生成文件
- 前端跳转到"报表中心"查看下载进度

### 进度查询
`POST /submission/activity/asyncExportList` — 查 `t_submission_async_export` 表，按 exportType 和创建人（createUserId）过滤，按创建时间倒序

## 关键配置

- `exportQuantityLimit` — Apollo 配置，控制导出数据量上限（同步和异步均受此限制），在导出时强制替换掉前端传入的 pageSize