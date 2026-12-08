---
title: 30C 多活动批量关联橱窗映射技术方案
tags: [synthesis, requirement, marketing-megrez, 30C, batch]
created: 2026-12-05
updated: 2026-12-05
sources: []
---

# 30C 多活动批量关联橱窗映射技术方案

## 背景

30C 多活动批量报名接口（multiActivityBindItem）上线后，所有活动只能共用一个橱窗 ID（itemScopeId），无法表达「每个活动关联自己对应的二级橱窗」；且一致性查询接口在结构一致时（consistent=true）不返回橱窗详情，前端拿不到各活动的橱窗 ID，无法渲染逐活动选择器。曾发生多活动报名传错橱窗 ID、商品集关联写到别的活动名下的事故（[[wiki/traces/bind-cross-activity-scope|bind-cross-activity-scope]]）。

本次迭代改造两个接口，形成完整链路：**前端调一致性接口判断结构一致并拿到各活动橱窗详情 → 运营逐活动挑选对应橱窗 → 调批量报名接口按映射逐活动报名**。

## 需求结论（grill 确认）

| 项 | 结论 |
|----|------|
| 接口 1 改动 | consistent=true 时也返回 activityScopes 详情；比较逻辑、DTO 不变 |
| 接口 2 改动 | 删除 itemScopeId，新增 activityScopeRelations 逐活动映射列表 |
| 映射元素 | {activityId, itemScopeId, itemScopeName}，ID 与 name 二选一 |
| 结构校验 | 严格一一对应：缺映射/重复/列表外 activityId/ID 与 name 同传或同缺 → 整请求参数错误 |
| name 解析 | 请求前置阶段批量解析成 ID；解析不到/同名不唯一 → 整请求参数错误 |
| 业务校验 | 不校验橱窗归属、层级、跨活动同名对应（与单活动 bindItem 信任模型一致） |
| 兜底语义 | 映射列表整体不传 → 各活动使用自己的一级橱窗（原语义保留） |
| 兼容性 | itemScopeId 硬删，前后端同版本上线，无过渡窗口 |
| 排序 | 接口 1 不排序（SQL 无 ORDER BY，顺序不保证），前端自行处理 |

## 接口 1：跨活动橱窗结构一致性查询（改造）

`POST /activity/manager/scope/consistent`（`POST /tjhl/activity/manager/scope/consistent` 同）

### 请求参数（不变）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，至少 2 个 |

### 响应参数（本次变更：无论一致与否都返回 activityScopes）

| 字段 | 类型 | 说明 |
|------|------|------|
| consistent | Boolean | 所有活动橱窗结构是否一致 |
| activityScopes | List\<ActivityScopeDetail\> | 各活动橱窗详情 |

**ActivityScopeDetail：**

| 字段 | 类型 | 说明 |
|------|------|------|
| activityId | Long | 提报活动 ID |
| scopes | List\<ScopeDetail\> | 该活动的橱窗列表 |

**ScopeDetail：**

| 字段 | 类型 | 说明 |
|------|------|------|
| scopeId | Long | 橱窗 ID |
| scopeName | String | 橱窗名称 |
| scopeLevel | Integer | 橱窗层级：1=一级，2=二级 |
| scopeType | String | 橱窗类型 |
| sortSeq | Integer | 排序号 |

### 示例

**结构一致（本次改造的核心场景）：**

```json
请求：{"activityIds": [1001, 1002]}

响应：
{
  "consistent": true,
  "activityScopes": [
    {
      "activityId": 1001,
      "scopes": [
        {"scopeId": 1, "scopeName": "零食", "scopeLevel": 1, "scopeType": "ACTIVITY", "sortSeq": 1},
        {"scopeId": 2, "scopeName": "膨化食品", "scopeLevel": 2, "scopeType": "NORMAL", "sortSeq": 2}
      ]
    },
    {
      "activityId": 1002,
      "scopes": [
        {"scopeId": 3, "scopeName": "零食", "scopeLevel": 1, "scopeType": "ACTIVITY", "sortSeq": 1},
        {"scopeId": 4, "scopeName": "膨化食品", "scopeLevel": 2, "scopeType": "NORMAL", "sortSeq": 2}
      ]
    }
  ]
}
```

同一个业务橱窗（如「膨化食品」）在不同活动下 scopeId 不同（1001 是 2，1002 是 4）——这正是需要逐活动映射的原因：前端用该详情渲染选择器，运营为每个活动选对应橱窗。

**结构不一致：** 响应结构同上，`consistent` 为 `false`，前端展示差异。

比较逻辑不变：按 `scopeName + scopeLevel` 签名比较，集合相等即一致；不排序，scopes 顺序不保证。

## 接口 2：多活动批量报名（改造）

`POST /activity/change/multiActivityBindItem`（`POST /tjhl/activity/change/multiActivityBindItem` 同）

### 请求参数

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，最多 20 个，重复自动去重 |
| bindSkuSns | Set\<String\> | 是 | 共用的商品 SKU 列表，最多 500 个 |
| activityScopeRelations | List\<ActivityScopeRelationDTO\> | 否 | 逐活动橱窗映射；不传则各活动使用自己的一级橱窗 |

**ActivityScopeRelationDTO：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityId | Long | 是 | 提报活动 ID |
| itemScopeId | Long | 与 itemScopeName 二选一 | 橱窗 ID，直接使用，不查库 |
| itemScopeName | String | 与 itemScopeId 二选一 | 橱窗名称，在该活动自己的橱窗中解析成 ID |

### 响应参数（不变）

| 字段 | 类型 | 说明 |
|------|------|------|
| activityResults | List | 每个活动一条 |
| — activityId | Long | 提报活动 ID |
| — activityError | String | 活动级错误（失效/已复审/可编辑时间已过/锁冲突等），有值时该活动未报名 |
| — failSkuSns | Set\<String\> | 提报规则校验失败、未报名的 SKU |
| — skuFailList | List | 逐 SKU 失败明细（skuSn + error） |
| — saleRegionCode / secondSaleRegionCode | Integer | 销售区域 |
| — activityDate | Date | 活动日期 |

### 示例

**按橱窗 ID 逐活动映射（推荐，前端从一致性接口详情中取得）：**

```json
{
  "activityIds": [1001, 1002],
  "bindSkuSns": ["SKU001", "SKU002"],
  "activityScopeRelations": [
    {"activityId": 1001, "itemScopeId": 2},
    {"activityId": 1002, "itemScopeId": 4}
  ]
}
```

**按橱窗名称逐活动映射（后续前端可能直接传名称的场景）：**

```json
{
  "activityIds": [1001, 1002],
  "bindSkuSns": ["SKU001", "SKU002"],
  "activityScopeRelations": [
    {"activityId": 1001, "itemScopeName": "膨化食品"},
    {"activityId": 1002, "itemScopeName": "膨化食品"}
  ]
}
```

**不传映射（原兜底语义，各活动用自己的一级橱窗）：**

```json
{"activityIds": [1001, 1002], "bindSkuSns": ["SKU001", "SKU002"]}
```

**响应示例（活动间相互隔离）：**

```json
{
  "activityResults": [
    {"activityId": 1001, "activityError": null, "failSkuSns": [], "skuFailList": [], "saleRegionCode": 430, "secondSaleRegionCode": 4301, "activityDate": "2026-12-12"},
    {"activityId": 1002, "activityError": "活动已内务复核，不允许该操作", "failSkuSns": ["SKU001", "SKU002"], "skuFailList": [{"skuSn": "SKU001", "error": ""}, {"skuSn": "SKU002", "error": ""}]}
  ]
}
```

## 校验规则与错误场景

映射相关的错误全部为**整请求参数错误**（所有活动不报名，打回重传）；活动级业务失败仍按活动隔离进 activityError。

| 错误提示 | 触发条件 |
|----------|----------|
| 橱窗映射的橱窗ID与橱窗名称必须二选一 | 同一条映射 ID、name 都传或都不传 |
| 橱窗映射的活动ID不能为空 | 映射条目 activityId 为空 |
| 橱窗映射的活动ID重复 | 同一 activityId 出现多条映射 |
| 橱窗映射必须与活动列表一一对应 | 传了映射但有活动缺映射，或映射含 activityIds 之外的活动 |
| 活动[X]不存在名为[Y]的橱窗 | name 解析：该活动橱窗中无此名称 |
| 活动[X]名为[Y]的橱窗不唯一, 请改用橱窗ID | name 解析：该活动内同名橱窗多条（一致性签名用 name+level，正说明同活动内 name 可能不唯一） |

## 处理流程

1. 基础参数校验：活动/SKU 非空、活动 ≤20、SKU ≤500、活动去重
2. 映射结构校验（checkActivityScopeRelations）：二选一、一一对应
3. 映射前置解析（resolveActivityScopeRelations）：ID 直接用；name 批量查一次全部相关活动橱窗、内存按 (activityId, name) 解析成 ID，失败/歧义整请求报错
4. 商品信息一次预加载（整个请求只查一次）
5. 逐活动（顺序执行、互不影响）：加活动锁 → 构建单活动请求（取该活动映射解析出的 scopeId；无映射为空，由 preParamHandler 兜底该活动一级橱窗）→ 校验 → 单活动事务报名 → 记录结果
6. 兴站商品异步补绑（零改动：本就按活动逐个传 resolved scope，失败由 InitXzItemMakeUpJob 兜底）

## 代码改动清单

| 文件 | 模块 | 操作 | 说明 |
|------|------|------|------|
| ActivityScopeRelationDTO.java | facade-api | 新增 | 映射元素 DTO |
| MultiActivityBindItemRequest.java | facade-api | 修改 | 删 itemScopeId，增 activityScopeRelations |
| SubmissionServiceImpl.java | service-impl | 修改 | 结构校验、name 前置解析、逐活动接线 |
| SubmissionQueryServiceImpl.java | service-impl | 修改 | 去掉 consistent 才填充详情的 guard |
| SubmissionActivityItemScopeManager.java | service-impl | 修改 | 增 queryItemScopeByActIds 批量查询委托 |

## 验证与上线

- 分支：`feature/multi-activity-scope-relation`（marketing-megrez，基于 master `c8ba4f685`）
- 编译：`mvn -P dev compile -o` 通过（root / facade-api / common / dal / integration / service-impl 全部 SUCCESS；`-P dev` 必需，默认 profile 本机不自动激活）
- 上线：前后端同版本发布，无过渡窗口；旧请求里的 itemScopeId 字段会被忽略，落到「各活动一级橱窗」兜底，前端需同步切换
- 联调要点：
  1. 一致性接口 true 分支返回详情且前端选择器正常渲染
  2. ID 与 name 两条映射路径各自报名成功，橱窗绑定正确
  3. 六个错误场景按上表提示整请求打回
  4. 不传映射回归原兜底（各活动一级橱窗）
  5. 单活动 bindItem、temporaryBindItem 行为不变

## 关联

- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 多活动批量报名原方案 + 接口 2 增量
- [[wiki/synthesis/scope-consistent-query|scope-consistent-query]] — 一致性查询原方案 + 接口 1 增量
- [[wiki/traces/bind-cross-activity-scope|bind-cross-activity-scope]] — 传错橱窗 ID 事故（本方案的动因之一）
- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
