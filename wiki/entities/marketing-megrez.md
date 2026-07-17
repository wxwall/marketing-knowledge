---
title: marketing-megrez — 招商提报系统
tags: [entity, system, marketing-megrez, domain-recruitment]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: [[wiki/concepts/招商提报域|招商提报域]]

招商提报系统，负责活动的 **招商创建 → 审核 → 商品关联 → 设计 → 搭建完成** 的完整业务流程。

与 [[marketing-tool-activity]] 的关系：招商提报活动最终通过 MQ 同步给营销工具活动，形成从提报到建券的完整链路。

与 [[marketing-bidding]] 的关系：两者平级，分工不同。megrez 专注"活动提报流程"（审批流驱动），bidding 专注"招商计划管理"（计划驱动）。megrez 的提报活动可通过 `SUBMISSION_SYNC` 同步到 bidding 生成招商计划；megrez 也通过 BiddingClient Dubbo 调用 bidding 的出资接口。

## 模块结构

```
marketing-megrez-app/          Controller层
marketing-megrez-common/       领域对象/枚举
marketing-megrez-dal/          Entity + Mapper（MyBatis-Plus）
marketing-megrez-service-impl/ 核心业务
marketing-megrez-facade-api/   对外API
marketing-megrez-integration/  外部集成
marketing-megrez-facade-impl/  Facade实现
```

## 核心实体

### 聚合根: SubmissionActivity（提报活动主体）
属性含活动类型、销售区域、业务状态、复审标记、出资方式等。

### 子实体
| 实体 | 说明 |
|------|------|
| SubmissionActivityExt | 扩展属性（JSON 大字段） |
| SubmissionActivityItem | 商品关联（skuSn+vendorCode） |
| SubmissionActivityHandler | 处理人快照 |
| SubmissionActivityItemScope | 商品橱窗 |
| SubmissionActivityGroupRelation | 聚合活动-子活动关联 |
| TemporaryChange / Detail | 临时变更 |
| MarketingFund / Detail | 出资信息 |

## 活动类型体系

| 编码 | 说明 | 分类 |
|------|------|------|
| DAN_PQ | 立减（单品券） | 单品 |
| DAN_CX | 限量促销（单品促销） | 单品 |
| DUO_PQ | 日常满减活动 | 多品 |
| DP_MJQ | 多品满减券 | 多品 |
| JH | 聚合活动 | 聚合 |
| CG | 常规活动 | 常规 |

## 业务状态机

完整的审批流转: DRAFT → WAIT_HA_CHECK → WAIT_SUBMIT_RD → WAIT_DL_DISTRIBUTION → WAIT_DR_DESIGN → WAIT_DL_CHECK → WAIT_AO_CHECK → WAIT_CMS_FINISH → FINISHED

每个状态定义 `getBeforeStatus()` 前置状态列表控制流转合法性。

## 核心业务流程

- **创建**: 策略模式按活动类型校验参数 → 插入主体/扩展/橱窗/出资/操作记录
- **审核**: 内务初审 → 内务复核（绑定橱窗）→ 设计流程 → CMS 完成
- **商品绑定**: 校验活动状态/时间 → 查询商品 → 规则校验（负毛利/黑名单）→ 写入
- **临时变更**: 过编辑时间后通过 UME 审批流程变更商品
- **失效**: 3.8 版本后只有全部子活动失效才失效聚合活动

## 复审同步到 marketing-activity

复审通过（second audit）是触发提报活动同步到 [[marketing-activity]] 的关键节点。

### 复审更新字段

更新 `t_submission_activity` 表的三个字段：

| 字段 | 设值 | 说明 |
|------|------|------|
| `secondCheckFlag` | `1`（PASS） | 复审确认状态 |
| `secondCheckUserId` | 复审人ID | 复审人 |
| `secondCheckUserName` | 复审人姓名 | 复审人 |

代码入口：`SubmissionServiceImpl.haSecondCheckPass()` → `SubmissionSupport.haSecondCheck()`（MyBatis-Plus `BaseMapper.update()`）

### 同步链路

复审完成后，通过两条路径同步到 marketing-activity：

**主流：MQ 异步**

```
复审通过
  → SubmissionServiceImpl.haSecondCheckPass()
    → SubmissionBroadcastMng.sendChangeMq()
    → MQ: MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC
    → marketing-activity: SubmissionActivityChangeListener
      → SubmissionActivityServiceImpl.syncSubmissionChange()
        → changeType = SECOND_CHECK → secondAuditChangSync()
        → 按活动类型分发（PROMOTION_SINGLE / DAN_PQ / DAN_CX / DAN_SJYH）
```

marketing-activity 消费 MQ 后依次执行：
1. `saveActivity()` → `instanceService.saveInstance()` — 创建玩法实例
2. `doCreateToolAndActivity()` — 创建工具活动
3. `doActiveActivity()` — 激活活动（触发资金预算冻结）

**旁路：兴站四要素走 activity-management**

```
FourFactorSupport.batchCreateXzSingleActivity()
  → xzActivityClient.create()
  → marketing-activity-management: ActivityFacade.create()
    → 统一编排层处理 → 工具创建 → 异步激活
```

**Direct RPC（定义了但未使用）**

`ActivityClient.syncSubmission()` 调用了 `SubmissionActivityFacade.syncSubmission()`，但代码中未被任何调用方引用。

## 兴站商品体系

- **五要素商品**: 主站直接映射到兴站同编码商品
- **四要素商品**: 同 SPU 不同 SKU，需按比例缩放优惠金额，独立出资处理
- **FourFactorSupport**: 提供兴站四要素单品活动全生命周期管理

## 出资体系

出资信息在提报阶段由用户填写（FundDTO），通过 `MarketingFundManager.saveSubmissionFund()` 保存到招商出资服务。

### 出资模式

| 模式 | 说明 |
|------|------|
| ALL_SAME | 所有供应商承担相同比例 |
| NOT_ALL_SAME | 不同供应商不同比例 |
| GOODS_RATE_BEARER | 按 SKU 维度出资 |

### 出资方键值（DefaultFundKeyEnum）

VENDOR（供应商）、HEADQUARTERS（总部）、PROVINCES（省区）、VENDOR_BRAND_FEES（供应商品牌费）、GYSZZF（供应商赞助费）、BWXD（百万兴店）

### 出资方式判定

`MarketingFundUtils.getFundKey()`:
- ALL_SAME 模式下一方比例 100% → 该方单独出资
- 否则 → MIXTURE（混合出资）
- NOT_ALL_SAME 和 GOODS_RATE_BEARER 始终 → MIXTURE

### 兴站商品特殊处理

供应商出资不足 100% 时，差额由平台（BWXD）补足。

详见 [[wiki/synthesis/营销资金出资体系|营销资金出资体系]]。

## 架构特点

1. 扩展字段 JSON 化（activityExt 大字段）
2. 状态机驱动（BusinessStatusEnum + 前置状态校验）
3. 双状态标记（businessStatus + secondCheckFlag）
4. 临时变更机制（UME 审批流程）
5. 兴站商品补偿机制
