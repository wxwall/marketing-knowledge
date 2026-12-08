---
title: 招商商品报名批量化改造
tags: [synthesis, requirement, marketing-bidding, batch]
created: 2026-09-28
updated: 2026-09-28
sources: []
---

# 招商商品报名批量化改造

## 背景

招商系统（marketing-bidding）现有商品报名相关接口存在以下限制：

1. **查询接口单 SKU 限制**：`searchBidDateList` 每次只能查一个 SKU 的可报名档期，前端批量选品时需要循环调用
2. **批量报名接口共享档期**：`batchBid` 虽支持多个 SKU 同时报名，但所有 SKU 必须报名相同的档期集（`actInfoIds`），无法满足"不同 SKU 报不同档期"的业务场景

本次改造新增两个接口，不修改现有接口实现。

---

## 需求 1：多 SKU 活动日期查询

### 接口定义

```
POST /bidding/bid/invite/searchBidDateListV2
```

### 请求参数

```json
{
  "bidInviteId": 38746,
  "skuSns": ["000712120", "000712121"],
  "saleRegionCode": 101,
  "updateWaistSeal": false
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| bidInviteId | Long | 是 | 招商 ID |
| skuSns | List\<String\> | 是 | SKU 编码列表，上限 100 个，超限抛参数异常 |
| saleRegionCode | Integer | 否 | 销售区域编码，用于校验可编辑性 |
| updateWaistSeal | boolean | 否 | 腰封模式标记，为 true 时只返回已选档期 |

### 响应参数

```json
{
  "code": 200,
  "msg": "success",
  "data": [
    {"skuSn": "000712120", "bidDate": "2026-10-01", "actInfoId": 763566, "selected": true, "canEdit": true},
    {"skuSn": "000712120", "bidDate": "2026-10-02", "actInfoId": 763567, "selected": false, "canEdit": true},
    {"skuSn": "000712121", "bidDate": "2026-10-01", "actInfoId": 763566, "selected": false, "canEdit": true}
  ]
}
```

平铺列表，每条记录为 SKU+档期组合，同一 SKU 的档期连续排列。各字段含义与现有 `BidDateResult` 一致。

### 处理逻辑

1. 校验 `skuSns` 不超过 100 个
2. 查该招商下所有可报名档期（`selectListByLatest`，当前时间往后 15 天）
3. 批量查所有 SKU 在各档期的报名记录（`queryExistsBySkuSn` 需要改造为批量查询）
4. 对每个 SKU 走现有 `searchBidDateList` 档期匹配逻辑，组装结果
5. 按 `bidDate` 排序后返回

### 新增/修改文件

| 文件 | 操作 | 说明 |
|------|------|------|
| `BidDateListV2Request.java` | 新增 | 多 SKU 查询入参 |
| `BidDateListV2Result.java` | 新增 | 多 SKU 查询结果（在 BidDateResult 基础上加 skuSn） |
| `BidInviteItemFacade.java` | 新增方法 | V2 查询接口定义 |
| `BidInviteItemService.java` | 新增方法 | 服务接口 |
| `BidInviteItemServiceImpl.java` | 新增方法 | 实现逻辑 |
| `BidInviteItemController.java` | 新增方法 | Controller 端点 |
| `BidInviteItemManager.java` | 修改 | `queryExistsBySkuSn` 改为支持批量查询 |

---

## 需求 2：按 SKU 独立指定档期报名

### 接口定义

```
POST /bidding/bid/invite/batchBidV2
```

### 请求参数

```json
{
  "bidInviteId": 38746,
  "saleRegionCode": 101,
  "excludeBusinessType": "SUBMISSION",
  "skuBidItems": [
    {"skuSn": "000712120", "actInfoIds": [763566, 763567]},
    {"skuSn": "000712121", "actInfoIds": [763566]}
  ]
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| bidInviteId | Long | 是 | 招商 ID |
| saleRegionCode | Integer | 否 | 销售区域编码 |
| inviteeType | String | 否 | 被邀请人类型 |
| skuBidItems | List\<SkuBidItem\> | 是 | 各 SKU 的报名档期列表 |

**SkuBidItem 结构：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| skuSn | String | 是 | SKU 编码 |
| actInfoIds | Set\<Long\> | 是 | 该 SKU 要报名的档期 ID 列表 |

### 响应参数

```json
{
  "code": 200,
  "msg": "success",
  "data": {
    "skuResults": [
      {
        "skuSn": "000712120",
        "addErrors": {},
        "deleteErrors": {},
        "rebidErrors": {}
      },
      {
        "skuSn": "000712121",
        "addErrors": {"763566": "该商品不满足品类要求"},
        "deleteErrors": {},
        "rebidErrors": {}
      }
    ]
  }
}
```

按 SKU 分组返回每个 SKU 在各操作（新增/取消/重新报名）中的执行结果。`errors` 为 Map，key 为 `actInfoId`，value 为错误信息。空 Map 表示全部成功。

### 处理逻辑

1. 校验入参：`bidInviteId` 必填，`skuBidItems` 非空
2. 查招商信息（`checkContext.setBidInvite`），查所有档期数据
3. **逐 SKU 独立处理**：
   - 查该 SKU 在目标档期中的已有报名记录
   - 参照现有 `batchBid` 的三步逻辑计算：**新增**（add）、**取消报名**（delete）、**重新报名**（rebid）
   - 对每个档期走完整 `bidCheck` 校验链（招商校验 → 档期校验 → 改价校验 → 商品校验 → 品类校验 → 工具参数校验 → 规则校验 → 标签校验）
   - 校验通过后，执行报名/取消/重新报名持久化
4. **错误隔离**：单个 SKU 的某个档期报名失败，不影响其他 SKU 和其他档期
5. 事件广播：所有 SKU 处理完成后，统一发送审批事件消息

### 与现有 batchBid 的差异

| 维度 | 现有 batchBid | 新 batchBidV2 |
|------|---------------|---------------|
| skuSns 与 actInfoIds 关系 | 一对多（所有 SKU 共享一组档期） | 多对多（每个 SKU 各自定义档期） |
| 处理单元 | 按 actInfoId 循环 | 按 {skuSn, actInfoId} 双层循环 |
| 返回结果 | 按 actInfoId 分组 | 按 skuSn 分组 |
| 校验 | 单次查询后统一校验 | 每 SKU 独立走完整校验链 |

### 新增/修改文件

| 文件 | 操作 | 说明 |
|------|------|------|
| `SkuBidItem.java` | 新增 | SKU 报名档期对 DTO |
| `BatchBidV2Request.java` | 新增 | V2 批量报名入参（含 List\<SkuBidItem\>） |
| `BatchBidV2Result.java` | 新增 | V2 批量报名结果（按 SKU 分组） |
| `BidInviteItemService.java` | 新增方法 | 服务接口 |
| `BidInviteItemServiceImpl.java` | 新增方法 | 核心实现（逐 SKU 独立处理） |
| `BidInviteItemController.java` | 新增方法 | Controller 端点 |

---

## 影响评估

### 影响面

| 维度 | 评估 |
|------|------|
| 现有接口 | 不改动，向前兼容 |
| 前端 | 新接口需要前端对接，旧接口保留不变 |
| 校验逻辑 | 复用现有 `bidCheck` 校验链，无新增依赖 |
| 审批事件 | 复用现有审批事件广播机制 |

### 风险

| 风险     | 级别  | 说明                             |
| ------ | --- | ------------------------------ |
| 批量查询性能 | 低   | skuSns 上限 100，批量查 DB 一次完成，不走循环 |
| 批量报名性能 | 低   | 逐 SKU 独立处理，单次调用包含的 SKU 数由前端控制  |
| 数据一致性  | 低   | 错误隔离，各 SKU 独立事务，失败不影响已成功的      |