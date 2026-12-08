---
title: 跨活动橱窗结构一致性查询接口
tags: [synthesis, requirement, marketing-megrez, 30C, query]
created: 2026-10-22
updated: 2026-12-04
sources: []
---

# 跨活动橱窗结构一致性查询接口

## 背景

B 端运营在操作提报活动时，需要快速判断多个活动的「商品集」（橱窗结构）是否一致。例如批量设置活动时，如果几个活动的橱窗结构相同，就可以一起处理；如果不同，需要分别查看差异。

现有系统已有单活动橱窗查询能力（`queryItemScopeByActIds`），但没有跨活动比较的聚合接口。本需求新增一个只读查询接口，给定多个活动 ID，返回所有活动的橱窗结构是否一致，以及每个活动的橱窗详情。

## 需求边界（经过 grill 确认）

| 项 | 结论 |
|----|------|
| 入参 | 活动 ID 列表（`List<Long>`），至少 2 个 |
| 比较对象 | 提报活动的橱窗（itemScope）列表，不是 SKU |
| 比较粒度 | `scopeName + scopeLevel`，不比较 sortSeq 和 scopeType |
| 排序 | 集合相等即可，不要求橱窗顺序一致 |
| 一致时返回 | `consistent: true` + activityScopes 详情（2026-12-04 变更，原为不带详情） |
| 不一致时返回 | `{consistent: false}` + 每个活动的完整橱窗列表 |
| 比较方式 | 服务端一次性查全部橱窗，在内存计算；无锁、无事务 |

## 接口定义

`POST /activity/manager/scope/consistent`（`/tjhl/activity/manager/scope/consistent` 同）

### 请求参数

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| activityIds | List\<Long\> | 是 | 提报活动 ID 列表，至少 2 个 |

### 响应参数

**一致时：**

| 字段 | 类型 | 说明 |
|------|------|------|
| consistent | Boolean | 固定为 `true` |

**不一致时：**

| 字段 | 类型 | 说明 |
|------|------|------|
| consistent | Boolean | 固定为 `false` |
| activityScopes | List\<ActivityScopeDetail\> | 每个活动的橱窗详情 |

**ActivityScopeDetail 结构：**

| 字段 | 类型 | 说明 |
|------|------|------|
| activityId | Long | 提报活动 ID |
| scopes | List\<ScopeDetail\> | 该活动的橱窗列表 |

**ScopeDetail 结构：**

| 字段 | 类型 | 说明 |
|------|------|------|
| scopeId | Long | 橱窗 ID |
| scopeName | String | 橱窗名称 |
| scopeLevel | Integer | 橱窗层级：1=一级，2=二级 |
| scopeType | String | 橱窗类型 |
| sortSeq | Integer | 排序号 |

### 示例

**一致：**
```json
POST /activity/manager/scope/consistent
{"activityIds": [1001, 1002]}

→ {"consistent": true}
```

**不一致：**
```json
POST /activity/manager/scope/consistent
{"activityIds": [1001, 1002]}

→ {
  "consistent": false,
  "activityScopes": [
    {
      "activityId": 1001,
      "scopes": [
        {"scopeId": 1, "scopeName": "零食", "scopeLevel": 1, "scopeType": "ACTIVITY", "sortSeq": 1},
        {"scopeId": 2, "scopeName": "饮品", "scopeLevel": 2, "scopeType": "NORMAL", "sortSeq": 2}
      ]
    },
    {
      "activityId": 1002,
      "scopes": [
        {"scopeId": 3, "scopeName": "零食", "scopeLevel": 1, "scopeType": "ACTIVITY", "sortSeq": 1},
        {"scopeId": 4, "scopeName": "饮料", "scopeLevel": 2, "scopeType": "NORMAL", "sortSeq": 2}
      ]
    }
  ]
}
```

## 处理逻辑

1. 参数校验：activityIds 非空且至少 2 个
2. 调用 `SubmissionActivityItemScopeMapper.queryItemScopeByActIds` 一次查出所有活动的橱窗
3. 按 `submissionActivityId` 分组
4. 对每个活动，提取特征元组 `(scopeName, scopeLevel)`，排序后写入 `TreeSet<String>` 作为该活动的签名
5. 如果所有活动签名的去重集合大小 == 1 → 一致；否则不一致
6. 不一致时，根据之前的分组数据构建每个活动的完整橱窗详情列表

## 性能

| 项 | 说明 |
|----|------|
| 查询次数 | 1 次 DB（`t_submission_activity_item_scope`） |
| 计算 | 在内存中完成签名提取与集合比较 |
| 数据量 | 20 个活动 × 平均 5 个橱窗 = 100 行，微秒级 |
| 锁/事务 | 无（只读接口） |

## 代码改动

| 文件 | 操作 | 说明 |
|------|------|------|
| `ScopeConsistentRequest.java` | 新增 | 请求 DTO（仅 activityIds 字段） |
| `ScopeConsistentResult.java` | 新增 | 响应 DTO（consistent + 不一致时的详情列表） |
| `ActivityScopeDetail.java` | 新增 | 活动橱窗详情 DTO（含内部静态类 ScopeDetail） |
| `SubmissionQueryService.java` | 新增方法 | `checkScopeConsistent` |
| `SubmissionQueryServiceImpl.java` | 新增方法 | 批量查橱窗 + 分组 + 签名计算 + 结果组装 |
| `SubmissionQueryController.java` | 新增端点 | `POST /activity/manager/scope/consistent` |

## 设计决策记录

| 决策 | 选项 | 结论 | 理由 |
|------|------|------|------|
| 入参 | activityCode vs activityId | **activityId** | 现有批量查询直接基于 ID，无需 code→ID 转换 |
| 商品集定义 | skuSn vs itemScope | **itemScope（橱窗）** | 业务说的"商品集"实际指橱窗结构，不是单个 SKU |
| 比较维度 | scopeName 还是加上 scopeLevel | **scopeName + scopeLevel** | 同一名字不同层级是两个不同的橱窗 |
| 排序要求 | 集合相等 vs 顺序一致 | **集合相等** | sortSeq 可能被动态调整，不是橱窗固有属性 |
| true 时是否返回详情 | 返回 vs 不返回 | **返回**（2026-12-04 变更） | 前端需在结构一致时展示各活动橱窗详情，供运营逐活动选择后调用 [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] 逐活动映射报名 |

## 2026-12-04 增量：true 时也返回 activityScopes

30C 逐活动映射橱窗需求要求前端在「结构一致」时也能拿到各活动橱窗详情（scopeId 等），供运营为每个活动挑选对应橱窗，再调用 multiActivityBindItem 按映射报名。原设计 true 分支不返回详情，本次变更为始终返回。

| 项 | 结论 |
|----|------|
| 改动点 | 实现层去掉「consistent 才填充 activityScopes」的 guard（详情数据本来已算出）；DTO 无变化 |
| 返回结构 | 与 false 分支完全一致（activityId + scopes 五字段） |
| 排序 | 不排序（SQL 无 ORDER BY，顺序不保证），前端自行处理 |
| 比较逻辑 | 不变（scopeName + scopeLevel 签名，至少 2 个活动） |
| 兼容性 | 仅新增字段填充，旧调用方无感 |

## 关联

- [[wiki/synthesis/multi-activity-scope-relation|multi-activity-scope-relation]] — 本次迭代整体技术方案（true 返回详情，含接口示例）
- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 30C 多活动批量报名（同属 30C 需求）