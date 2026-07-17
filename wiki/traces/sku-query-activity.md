---
title: 按SKU查询活动接口实现
tags: [megrez, sku-query, B端]
created: 2026-05-28
updated: 2026-05-28
sources: []
---

## 背景

B端需要按SKU编码查询活动信息，支持多SKU、分页、日期/区域/活动类型筛选。返回27个字段，覆盖活动信息、出资信息、商品信息、券工具、人群规则、橱窗信息等。需求对标30C导出Sheet2的字段集。

## 数据源（共6个）

响应结果需要从6个独立数据源组装：

| # | 数据源 | 内容 | 查询方式 |
|---|--------|------|----------|
| 1 | `t_submission_activity_item` + `t_submission_activity` JOIN | 活动主数据 + SKU关联 | MyBatis 分页 JOIN（`querySkuActivityPage`） |
| 2 | `t_submission_activity_ext` JSON | 活动时间、券信息、人群规则、门店标签 | 批量 `getSubmissionExtByIds` → `ActivityExtUtils.getActivityExt` 反序列化 |
| 3 | `GoodsSearchManager.querySegmentWithBi` | 商品运营信息（品类、名称、限购、门店组） | 批量 SKU 查询 |
| 4 | `ItemScopeQuerySupport.querySubmissionItemScopeRelation`（scope表） | 二级橱窗名称 | 按 submissionId + skuSn 分组批量查 |
| 5 | `MarketingFundManager`（bidding 出资服务） | 出资信息（三种模式：ALL_SAME / NOT_ALL_SAME / GOODS_RATE_BEARER） | 按 submissionId 批量查询出资结果 |
| 6 | `BusinessStatusEnum` | 活动状态中文描述 | 代码内枚举，不依赖字典表 |

## 关键文件

- `marketing-megrez-facade-api/.../request/submission/SkuActivityQueryRequest.java` — 请求 DTO（skuSns Set、activityDateStart/End、areaId、activityType、pageNumber/pageSize）
- `marketing-megrez-facade-api/.../result/submission/SkuActivityQueryResult.java` — 响应 DTO，27个字段
- `marketing-megrez-dal/.../dto/SkuActivityPageDTO.java` — 中间 DTO，承载 JOIN 结果
- `marketing-megrez-dal/.../mapper/SubmissionActivityItemMapper.java` — 新增 `querySkuActivityPage` + `querySkuActivityPageCount`
- `marketing-megrez-dal/.../mapper/megrez/SubmissionActivityItemMapper.xml` — SQL：两表 JOIN，过滤 tagSyncStatus!=-1、businessStatus 排除 DRAFT/PRECREATE/FAILURE，按 activityDate 倒序
- `marketing-megrez-service-impl/.../service/impl/SkuActivityQueryService.java` — 编排 10 步流程
- `marketing-megrez-app/.../controller/submission/SubmissionQueryController.java` — 端点 `GET /activity/manager/sku/query`

## 业务规则

### 日期筛选
`activityDateStart` 和 `activityDateEnd` 筛选的是 `t_submission_activity` 表的 `activityDate` 字段，即活动日期（格式 yyyy-MM-dd），非活动开始/结束时间。

### 活动状态过滤
排除 `DRAFT`、`PRECREATE`、`FAILURE` 三种状态，仅返回有效活动。`tagSyncStatus != -1`。

### 出资信息解析
三种出资模式各有不同解析逻辑：
- `ALL_SAME` / `GOODS_RATE_BEARER` — 直接 `FundUtils.simpleResolve` 拼接出资描述
- `NOT_ALL_SAME` — 需要供应商维度匹配，通过 `vendorCode` 找对应出资方

### 活动状态中文名
使用 `BusinessStatusEnum.getDesc(businessStatusCode)` 从代码枚举获取中文名，不依赖 `PR_ACTIVITY_BUSINESS_STATUS` 字典表（测试环境可能未配置该字典数据）。

## 踩坑记录

### secondSaleRegionName 不是数据库字段
`t_submission_activity` 表只有 `secondSaleRegionCode`（Integer），没有 `secondSaleRegionName`。需要通过 `SecondSaleRegionManager.getOperateAreaIdMap(Set<Integer>)` 批量解析 code → name。

**修复**：移除 SQL 中的 `t2.secondSaleRegionName`，改为 Java 层通过 Manager 查询后设值。

### skuSn 未映射到结果
`SkuActivityPageDTO` 中 `skuSn` 字段在 MyBatis 自动映射中正确查询，但 `buildResult()` 中未调用 `r.setSkuSn(item.getSkuSn())`，导致响应中 `skuSn` 始终为 null。

### SubmissionActivityExtMapper 预存编译错误
`marketing-megrez-dal/src/main/java/.../mapper/SubmissionActivityExtMapper.java:70` 存在拼写错误 `List<SubmissionActivityEgetListByActivityIds`（漏了 `>` 和方法名前缀 `get`），编译不通过。修复为 `List<SubmissionActivityExt> getListByActivityIds`。
