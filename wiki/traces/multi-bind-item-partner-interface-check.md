---
title: 30C 批量关联商品是否查询拍档接口
tags: [trace, marketing-megrez, 30C, batch, partner]
created: 2026-11-30
updated: 2026-11-30
sources: []
---

# 30C 批量关联商品是否查询拍档接口

## 问题

30C 批量关联商品（多活动批量报名 `multiActivityBindItem`）的链路中，是否会调用拍档接口（PartnerManager / PartnerClient）？

## 结论

**不会。** 批量报名主链路和单活动报名（`bindItem`）都不调用拍档接口。

## 排查过程

批量报名入口 `SubmissionServiceImpl.multiActivityBindItem`（SubmissionServiceImpl.java:436），链路为：

1. 商品预加载 `searchReportInfo` → GoodsSearchServiceImpl 内无任何拍档引用
2. 逐活动：加锁 → `preParamHandler`（SubmissionServiceImpl.java:555，只查一级橱窗 ID 补参，走 DB）→ `temporaryActivityCheck` / `bindItemRequestCheck`（SubmissionChecker 无拍档引用）→ `submissionSupport.bindItem`（报名落库核心，SubmissionSupport.java 内无任何拍档引用）
3. 兴站商品异步补绑 `XzItemBindAsyncHandler.bindAsync`（support/XzItemBindAsyncHandler.java，无拍档引用）

以上每一环均核实过源码，无 PartnerManager / PartnerClient 调用。

## 拍档接口实际被调用的场景

PartnerManager（marketing-megrez-service-impl .../manager/PartnerManager.java）共 3 个方法，调用方分布：

| 方法 | 场景 | 位置 |
|------|------|------|
| getOperateAreaIdByUserId | 创建/编辑提报活动时，灰度（operateAreaFilterGrayRelease）内的运营区域权限校验 | AbstractActivitySaveParamCheckStrategy.java:99 |
| queryPartnerUidByVendorCode | 供应商企微报名提醒，按供应商编码查拍档 UID 拼接收人 | SubmissionServiceImpl.java:1084 |
| getPartnerByUserId | 独立查询端点 getPartnerInfoByLoginUser（按登录用户查拍档信息） | ExternalBaseInfoServiceImpl.java:147 |

另有 ExternalBaseInfoServiceImpl.queryBuyer（搜索拍档/买手）直接走 PartnerClient.searchPartner，也是独立查询端点，不在报名链路。

即：拍档接口只出现在**活动保存（创建/编辑）的权限校验**、**企微提醒**、**独立查询端点**三个场景，与"关联商品（报名）"无关。

## 关联

- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 30C 多活动批量报名方案
- [[wiki/traces/submission-item-scope-storage|submission-item-scope-storage]] — 30C 拍档活动创建链路（创建时才有活动保存校验）
