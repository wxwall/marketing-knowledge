---
title: 反查多活动共同报名商品方案
tags: [synthesis, requirement, marketing-megrez, query, intersection]
created: 2026-10-22
updated: 2026-10-22
sources: []
---

# 反查多活动共同报名商品方案

## 背景

运营在提报活动管理后台，需要选中多个活动后反查**在所有活动中都报名**的商品列表，用于了解哪些商品同时在多个活动中出现。

## 需求边界

| 项 | 结论 |
|----|------|
| 语义 | 交集（在所有选中活动中都报名的 SKU） |
| 活动数上限 | ≤ 20 |
| 无效活动 ID | 直接报参数错误 |
| 不校验活动状态 | 只要 ID 存在就查 |
| 已删除商品 | 排除（`sortSeq != -1`） |
| 分页 | 不分页 |
| 商品信息补全 | `searchReportInfo` 批量查名称和主图；查不到的 SKU 打 WARN 日志后忽略 |

## 返回字段

- `skuSn` — SKU 编码
- `skuName` — 商品销售名称
- `primaryImages` — 商品主图列表

新建轻量 Response DTO，不直接暴露 `GoodsSearchResult`。

## SQL 方案

```sql
SELECT skuSn
FROM t_submission_activity_item
WHERE submissionActivityId IN (?, ?, ?)
  AND sortSeq != -1
GROUP BY skuSn
HAVING COUNT(DISTINCT submissionActivityId) = ?
```

`t_submission_activity_item` 表已有 `ind_skuSn_submissionActivityId` 联合索引，20 个活动的 IN 查询 + GROUP BY 无性能问题。

## 处理流程

1. 校验所有 activityId 存在 → 不存在则返回参数错误
2. SQL 查交集获得 skuSn 列表
3. `searchReportInfo` 批量查商品名称和主图（不传 areaId）
4. 组装轻量 DTO 返回

## 接口定义

### 基本信息

| 项 | 值 |
|----|-----|
| URL | `POST /activity/query/commonBindedItems` |
| 别名 | `POST /tjhl/activity/query/commonBindedItems` |
| 所属 Controller | `ActivityChangeController` |
| 鉴权 | 复用 Kylin 登录态（继承 `KylinBaseRequest`） |

### Request

**Header**：`Content-Type: application/json`

**Body**：

```json
{
  "userId": "12345",
  "userName": "张三",
  "activityIds": [1001, 1002, 1003]
}
```

**字段说明**：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | String | 是 | 操作人ID（由 HTTP 切面从登录态写入） |
| userName | String | 是 | 操作人姓名 |
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，最多 20 个，重复 ID 自动去重 |

**约束**：
- `activityIds` 不能为空
- `activityIds.size()` ≤ 20
- 所有 ID 对应的 `t_submission_activity` 记录必须存在，否则返回参数错误

### Response

**一致时（有共同报名商品）：**

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "commonSkuSns": ["SKU001", "SKU002"],
    "goodsList": [
      {
        "skuSn": "SKU001",
        "skuName": "蒙牛纯牛奶250ml",
        "primaryImages": ["https://img.example.com/sku001.jpg"]
      },
      {
        "skuSn": "SKU002",
        "skuName": "伊利纯牛奶250ml",
        "primaryImages": ["https://img.example.com/sku002.jpg"]
      }
    ]
  }
}
```

**不一致时（无共同报名商品）：**

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "commonSkuSns": [],
    "goodsList": []
  }
}
```

**错误响应：**

```json
{
  "code": 347-000-001,
  "msg": "部分活动ID不存在"
}
```

**字段说明**：

| 字段 | 类型 | 说明 |
|------|------|------|
| commonSkuSns | List\<String\> | 在所有选中活动中都报名的 SKU 编码列表（交集） |
| goodsList | List\<Object\> | 商品信息列表，与 commonSkuSns 一一对应（查不到商品信息的 SKU 已过滤） |
| ∟ skuSn | String | SKU 编码 |
| ∟ skuName | String | 商品销售名称 |
| ∟ primaryImages | List\<String\> | 商品主图 URL 列表 |

### 处理流程

```
1. 参数校验 → activityIds 非空、≤ 20、去重
2. 活动存在性校验 → 调 submissionActivityMapper.selectByIds() 确认全部存在
3. SQL 查交集
   SELECT skuSn FROM t_submission_activity_item
   WHERE submissionActivityId IN (...) AND tagSyncStatus != -1 AND sortSeq != -1
   GROUP BY skuSn HAVING COUNT(DISTINCT submissionActivityId) = N
4. 查商品信息 → goodsSearchService.searchReportInfo(skuSnSet, null, null)
5. 组装结果 → 查不到的 SKU 打 WARN 日志后忽略
```

### 性能

| 项 | 说明 |
|----|------|
| DB 查询 | 1 次（`t_submission_activity_item`，走 `ind_skuSn_submissionActivityId` 索引） |
| 外部 RPC | 1 次批量商品查询（`searchReportInfo`，最多 500 SKU 一次） |
| 响应时间 | 20 个活动以内，预估 < 500ms |

### 错误码

| 错误码 | 说明 |
|--------|------|
| 347-000-001 (PARAM_ERROR) | 活动 ID 为空、超过 20 个、或部分 ID 不存在 |

## 关联

- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 同一 Controller 的多活动批量报名接口
