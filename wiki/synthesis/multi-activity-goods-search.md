---
title: 多活动商品池批量搜索方案
tags: [synthesis, requirement, marketing-megrez, goods-search, batch, pagination]
created: 2026-10-26
updated: 2026-10-26
sources: []
---

# 多活动商品池批量搜索方案

## 背景

运营在选品时，需要一次选择多个提报活动，查看**所有活动共同的商品池**（宽松交集），再在这些商品中选品报名。

现有 `/goods/search` 接口只支持单个 `submissionId`，商品池按该活动的区域+日期过滤。多活动时需要前端循环调用，且无法横向对比。

## 需求边界（Grill 确认）

| 项 | 结论 |
|----|------|
| 语义 | 宽松交集 — 同区域下跨日期的商品池共享，不区分已报名/未报名 |
| 区域约束 | 所有活动必须属于同一个 `saleRegion`，入参时校验 |
| 日期处理 | 取所有活动的日期范围 `[最早日期-1天, 最晚日期]`，传入 `tmDisplayStart`/`tmDisplayEnd` |
| 规则校验 | 不在搜索接口做（报名时由 `multiActivityBindItem` 逐活动校验） |
| 分页 | 不受影响，`queryGoodsPageData` 一次查询，原生 SQL 分页 |
| 活动类型 | 不限制，任何类型的提报活动均可 |

## 接口定义

### 线上商品搜索

`POST /goods/search/multiActivity`（`/tjhl/goods/search/multiActivity`）

### 线下商品搜索

`POST /goods/search/offline/multiActivity`（`/tjhl/goods/search/offline/multiActivity`）

### 基本信息

| 项 | 值 |
|----|-----|
| 所属 Controller | `GoodsSearchController` |
| 鉴权 | 复用 Kylin 登录态 |

### Request（线上）

```json
{
  "userId": "12345",
  "userName": "张三",
  "activityIds": [1001, 1002, 1003],
  "skuName": "",
  "vendorCode": "",
  "dataStatusList": ["EDITING", "CHECK"],
  "pageNumber": 1,
  "pageSize": 50
}
```

### Request（线下）

```json
{
  "activityIds": [1001, 1002, 1003],
  "skuName": "",
  "goodsSku": "",
  "vendorCode": "",
  "categoryList": [],
  "pageSize": 50,
  "pageNumber": 1
}
```

### 通用字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，2~20 个，重复 ID 自动去重；所有活动必须同区域 |
| skuName | String | 否 | 商品名称模糊搜索 |
| vendorCode | String | 否 | 供应商编码过滤 |
| pageNumber | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页条数，默认 20 |

其余搜索条件（categoryList、brandIds、dataStatusList 等）复用原单活动搜索的字段。

### Response

复用 `PageData<GoodsSearchResult>`，与单活动搜索完全一致。

### 处理流程

```
线上：
1. 参数校验 → activityIds 非空、2~20、去重
2. 活动存在性校验
3. 区域一致性校验 → 所有活动的 saleRegion 相同
4. 计算日期窗口 → [最早活动日期-1天, 最晚活动日期]
5. onlineGoodsSearchRequestConvert → 一次 queryGoodsPageData

线下：
1-3. 同上
4. 计算会计日窗口 → getAccountingDate(最早日期)，扩展到最晚日期
5. offlineGoodsSearchRequestConvert（排除 V3 版本）→ 一次 queryGoodsPageData
```

### 性能

| 项 | 说明 |
|----|------|
| DB 查询 | 1 次统合商品查询（线上/线下各自一次） |
| 响应时间 | 20 个活动以内，预估 < 500ms |

### 错误码

| 错误码 | 说明 |
|--------|------|
| 347-000-001 (PARAM_ERROR) | 活动 ID 为 null、不足 2 个、超过 20 个、部分 ID 不存在、或区域不一致 |

## 关联

- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 同属批量化需求
- [[wiki/synthesis/common-binded-items-query|common-binded-items-query]] — 另一方向的多活动查询（已报名商品交集）

## 代码改动清单

| 文件 | 操作 | 说明 |
|------|------|------|
| `MultiActivityGoodsSearchRequest.java` | 新增 | 线上搜索入参 DTO |
| `MultiActivityGoodsSearchOfflineRequest.java` | 新增 | 线下搜索入参 DTO |
| `GoodsSearchService.java` | 新增方法 | `searchOnlineMultiActivity` + `searchOfflineMultiActivity` |
| `GoodsSearchServiceImpl.java` | 新增方法 | 多活动校验 + 日期计算 + 一次统合查询 |
| `GoodsSearchController.java` | 新增端点 | `POST /goods/search/multiActivity` 和 `/goods/search/offline/multiActivity` |
