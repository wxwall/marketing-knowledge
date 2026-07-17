---
title: marketing-bidding — 招商计划管理平台
tags: [entity, system, marketing-bidding, fund, domain-recruitment]
created: 2026-05-18
updated: 2026-05-20
---

## 项目定位

**所属领域**: [[wiki/concepts/招商提报域|招商提报域]]

招商计划管理平台，核心实体 `BidInvite`（招商）= **一份营销计划**。负责营销计划的**创建 → 商品报名 → 审批 → 出资配置 → 上线执行**的全流程。

与 [[marketing-megrez]] 的关系：两者平级，megrez 是审批流驱动的活动提报，bidding 是有计划的营销工具创建。megrez 的提报活动可通过 `SUBMISSION_SYNC` 触发方式同步到 bidding 生成招商；megrez 也通过 `BiddingClient` (Dubbo) 调用 bidding 的出资接口。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-bidding`

---

## 核心流程

```
运营创建营销计划（BidInvite）
  ├── 选业务类型（SS/秒杀/平价菜场...）
  ├── 配优惠方式（单品促销/满减/会场领券...）
  ├── 定时间档期（多天 × 每日时段）
  ├── 设出资方（供应商/总部/平台...）
  ├── 配审核人（初审/复审/监察）
  └── 可关联活动标签
        ↓
供应商报名商品（BidInviteItem）
        ↓
初审 → 复审 → 通过/拒绝/监察拒绝
        ↓
商品按计划上线 → 优惠工具生效
```

## 业务主类型（Bidding 能创建的计划类型）

| 主类型 | 说明 | 子类型 |
|--------|------|--------|
| MARKETING_ACTIVITY | 营销活动 | SS/S/A/B 级活动、项目制活动、爆品日、秒杀日、省区活动 |
| MARKETING_CHANNEL | 营销频道 | 兴盛秒杀、平价菜场、特价专区、新品频道、省钱卡会员价、兴选好物、高低价 |
| MARKETING_TAG | 标签 | 促销标签 |
| ZB_YHYYZX | 总部用户运营中心 | 天降好礼 |
| ACTIVITY_MANAGE | 活动管理中心 | 兴站活动、兴店活动 |

## 优惠方式（ActInfoBizInstanceTypeEnum）

创建营销计划时可配置的优惠工具类型：

| 优惠类型 | 说明 | 级别 |
|---------|------|------|
| 会场领券 | 会场发券 | 活动级 |
| 满减促销 | 阶梯满减 | 活动级 |
| 特价N选1 | 特价多选一 | 活动级 |
| 超值换购 | 加价换购 | 活动级 |
| 单品促销 | 单个SKU立减 | 商品级 |
| 会员价 | 省钱卡会员专享价 | 商品级 |
| 商品标签 | 打促销标签 | 辅助 |
| 人群规则 | 定向人群 | 辅助 |

## 核心实体

### BidInvite（招商信息表）
`t_activity_bid_invite` — 营销计划主体，记录业务类型、时间、状态等。

### 子实体

| 实体 | 说明 |
|------|------|
| BidInviteItem | 报名商品明细（skuSn + vendorCode） |
| BidInviteActivityInformation | 活动档期信息（多天日程） |
| BidInviteAudit | 审核人配置 |
| BidInviteApprovalRecord | 审批记录 |
| BidInviteCommonRule | 通用规则 |
| BidInviteCommonSkuRule | 通用商品规则 |
| BidInviteWhiteSkuRule | 商品白名单规则 |
| BidInviteLowPriceSpecialRule | 低价特殊规则 |
| BidInviteCategory | 招商类目 |
| BidInviteUnit | 招商单位（区域单元） |
| BidInviteRegion | 招商区域 |
| BidInviteRelation | 招商关联关系 |
| BidInviteSubmission | 提报关联信息 |
| BidInvitePromotionSingle | 单品促销信息 |
| BidInviteActInfoBizInstance | 活动业务实例 |
| BidInviteActInfoBearerInfo | 出资方信息 |
| BidInviteMsgPush / BidInviteMsgPushItem | 消息推送 |
| BidInviteXzItemRelation | 兴站商品关联 |
| BidInviteWide | 招商宽表 |
| MarketingFundInfo / MarketingFundDetail | 营销资金（新版出资） |

## 招商状态机

```
WAIT（未开始） → ACTIVE（进行中） ↔ FROZEN（已暂停）
                → EXPIRED（已结束）
```

## 两种触发创建方式

| 触发类型 | 说明 |
|---------|------|
| CREATE | 运营直接创建营销计划（运营在后台新建） |
| SUBMISSION_SYNC | 提报同步触发（megrez 提报活动流转完成后同步过来） |

## 招商类型

| 类型 | 说明 |
|------|------|
| GOODS | 商品招商 — 面向供应商招商品 |
| SUBMISSION | 提报活动 — 与提报活动关联 |

---

## 核心 Controller 与 API

### BidInviteCreateFacade
- `create()` — 招商创建入口

### BidInviteFacade（查询）
- 分页查询招商列表、基本信息、档期信息、复审通过商品集

### BidInviteItemFacade（商品报名）
- `/bid` — 商品报名
- `/batchBid` — 批量报名
- `/renewBid` — 重新报名
- `/cancelApply` — 取消申请（UME 审批）
- `/approve/first|second|reject` — 初审/复审/拒绝
- `/inspect/reject` — 监察拒绝

### BidInviteSaveFacade
- `saveOrUpdate()` — 保存/更新招商信息

### BidInviteSubmissionFacade
- 提报活动同步相关

### MarketingFundFacade
- 出资信息保存/查询

### BidInviteBusinessTypeFacade
- 业务类型列表查询

### BidInviteMessageFacade
- 消息推送配置

## 出资体系

详见 [[wiki/synthesis/营销资金出资体系|营销资金出资体系]]。

出资模式：ALL_SAME / NOT_ALL_SAME / GOODS_RATE_BEARER
出资方：供应商、总部、省区、供应商品牌费、供应商赞助费、百万兴店（平台兜底）

## 架构特点

1. **策略模式**：按业务主类型（`BusinessMainTypeEnum`）分策略：MarketingActivityStrategy / MarketingChannelStrategy / MarketingTagStrategy / ZbYhyyzxStrategy / ActivityManageStrategy / OtherStrategy
2. **双出资体系**：新旧两套出资数据双写（老 `bearerList` + 新 `MarketingFundSaveRequest`）
3. **数据权限**：通过 `KylinManager` 控制区域 BOSS 的数据权限
4. **审核体系**：初审 + 复审 + 监察员三级审核
5. **消息推送**：招商提醒配置与推送（BidInviteMsgPush）
