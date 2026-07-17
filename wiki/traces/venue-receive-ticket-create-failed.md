---
title: 会场领券招商创建工具失败（动态时段过期）
tags: [trace, marketing-bidding, marketing-activity, marketing-tool-activity, venue-receive-ticket, dynamic-time]
created: 2026-07-13
updated: 2026-07-13
sources:
  - C:\Users\pc\IdeaProjects\demo\marketing-bidding
  - C:\Users\pc\IdeaProjects\demo\marketing-activity
  - C:\Users\pc\IdeaProjects\demo\marketing-tool-activity
---

## 问题

招商 `code=202607110362`（平价菜场福利券，`MARKETING_CHANNEL` / `AFFORDABLE_GROCERY_STORE`）状态为 `ACTIVE`，商品已报名通过，但没有生成营销玩法 code 和工具券。

## 结论

工具创建时校验"发放时间区间"不通过，原因是：**已过期的动态时段被推到当前时间，导致开始时间 > 结束时间**。这不是"没生成"，而是"尝试生成但失败了"，定时任务每 20 分钟会重试。

## 全链路排查

### 1. 招商基本信息

数据库 `polarDB.marketing_bid_invite.t_activity_bid_invite`：

| 字段 | 值 |
|------|-----|
| `bidInviteCode` | 202607110362 |
| `bidInviteName` | 平价菜场福利券 |
| `businessMainType` | MARKETING_CHANNEL |
| `businessSubType` | AFFORDABLE_GROCERY_STORE（平价菜场）|
| `status` | ACTIVE |
| `createUserName` | 饶心仪 |
| `tmCreate` | 2026-07-11 10:15:16 |

### 2. 优惠方式配置

`t_bid_invite_act_info_biz_instance` 查得 `instanceType=VENUE_RECEIVE_TICKET`（会场领券）。

`instanceInfo` JSON 关键内容：
- 20 个连续档期（7/12 ~ 7/31），每天 20:00 动态开始
- 券配置：阶梯满减，满9.9-2、满19.9-3
- 每个档期内两个发券时段：**08:00-09:00** 和 **18:00-22:59**
- `activityStartType=DYNAMIC`（动态开始时间）

### 3. 商品报名

一条商品于 **2026-07-13 11:45:29** 报名通过（`status=PASSED`）。

### 4. 定时任务扫描

`ToolActivityCreateJob`（marketing-bidding 的 ElasticJob）扫描白名单商品，调用链路：

```
ToolActivityCreateJob.execute()
  → BiddingInstanceManager.executeCreateActivity()
    → BiddingInstanceManager.createActivityByItemId()
      → 检查 instanceId 是否为空 → 首次创建
      → BiddingInstanceClient.createActivity()
        → marketing-activity: BiddingInstanceFacadeImpl.createAndActive()
          → BiddingInstanceServiceImpl.createAndActive()
            → 创建工具 ID: 2026071300144673190
            → BidingToolActivityServiceImpl.createTool()
              → ToolActivityClient.executeRequest()  // 调用 tool-activity 建券
                → 失败！FE19851006329
```

### 5. 失败原因

**marketing-activity** 日志：

> 营销活动更新异常 发放时间区间配置错误，开始时间大于结束时间 #ErrorCode:FE19851006329

**marketing-tool-activity** 日志（WARN）：

> 工具活动2026071300144673190执行异常

创建工具的 `activityIssueRangeTimeLimitAmount` 入参中，第一个时段：

| 时段 | startTime | endTime |
|------|-----------|---------|
| 第1段 | **2026-07-13 13:01:13**（动态推后） | 2026-07-13 09:00:00 |
| 第2段 | 2026-07-13 18:00:00 | 2026-07-13 22:59:59 |

第1段原始配置是 `08:00-09:00`，但由于 `activityStartType=DYNAMIC`，开始时间被推到当前时刻（13:01），开始时间 > 结束时间，校验不通过。

### 6. 是否算 bug

系统在处理 DYNAMIC 动态开始时间时，将已过期时段的开始时间推到当前，但**没有检查推后后的开始时间是否已超过该时段的结束时间**，也没有自动跳过过期时段，而是直接抛错导致整个创建失败，连带第二个正常时段也被阻塞。

### 7. 工具创建后的追加逻辑

`BiddingInstanceManager.createActivityByItemId()` 以 `t_bid_invite_act_info_biz_instance.instanceId` 判断：
- **为空** → 首次创建新工具
- **不为空** → `fundsAdd()` + `itemAdd()` 追加商品到已有工具

## 修复建议

运营在 BOSS 后台删除已过期的时间段（如当前时间已过 08:00-09:00 则删掉该段），定时任务会自动重试创建。

## 涉及系统

| 系统 | 角色 |
|------|------|
| marketing-bidding | 招商计划管理，扫描商品创建工具 |
| marketing-activity | 玩法实例创建，编排建券 |
| marketing-tool-activity | 工具活动创建，含时间校验 |
| marketing-funds | 资金预算系统（`FE19851006329` 错误可能来自此） |
