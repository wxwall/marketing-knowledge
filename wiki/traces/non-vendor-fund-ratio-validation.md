---
title: 非供应商出资比例校验规则
tags: [trace, validation, fund, bidding, megrez]
created: 2026-07-15
updated: 2026-07-15
sources: [C:\Users\pc\IdeaProjects\demo\marketing-bidding]
---

## 问题

提报平台配置出资时，报错"参数错误 非供应商出资比例不能小于1"，这个校验的原因是什么？

## 结论

**非供应商的出资方，出资比例必须 ≥ 1%。** 供应商（VENDOR）不受此限制，可以为 0。

## 排查路径

### 校验位置

`marketing-bidding` 系统 `MarketingFundManager.checkFundDetailParam()` 方法（`marketing-bidding-service-impl/.../manager/MarketingFundManager.java:304`），在保存出资明细时触发。

### 校验逻辑

遍历每一行出资明细，判断：如果出资方 key 不是 `VENDOR`（供应商），且出资比例（`fundValue`）小于 1，则抛出此异常。

### 出资方类型

`DefaultFundKeyEnum` 定义了六种出资方：

| 编码 | 名称 | 受此校验限制 |
|------|------|:---:|
| VENDOR | 供应商 | ❌ 不受限 |
| HEADQUARTERS | 总部 | ✅ ≥ 1% |
| PROVINCES | 省区 | ✅ ≥ 1% |
| VENDOR_BRAND_FEES | 供应商品牌费 | ✅ ≥ 1% |
| GYSZZF | 供应商赞助费 | ✅ ≥ 1% |
| BWXD | 百万兴店 | ✅ ≥ 1% |

### 业务含义

非供应商出资方（总部、省区、百万兴店等）如果参与出资，至少要承担 1%。不允许"列了出资方但填 0 或小数"。供应商可以为 0，因为存在"供应商不出资，全部由平台承担"的场景。

### 解决方式

- 把该出资方比例调到 ≥ 1%
- 或直接删掉这一行出资方（不参与就不填）