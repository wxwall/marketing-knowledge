---
title: 招商实例：有玩法活动 vs 只有营销工具的判别
tags: [trace, bidding, marketing-activity, instance, play-activity]
created: 2026-10-10
updated: 2026-10-10
sources: []
---

## 问题

招商（bidding）创建过程中，有一种是"有玩法活动的招商实例"，一种是"只有营销工具的招商实例"。这个区别由哪段代码决定？

## 结论

**判别点不在招商侧，而在营销侧 `marketing-activity` 的 `BiddingInstanceServiceImpl.createAndActive()`**：

处理招商档期落地时，**总是先创建营销工具**（`createTool`），随后按活动类型取创建策略——**只有取到策略才创建玩法活动实例并激活；取不到就只留下工具**。`strategy == null` 即"只有营销工具的招商实例"。

### 具体规则（`getBusinessType`）

决定"要不要建玩法实例"只看该档期的 `instanceInfo` 里有没有 **会场领券（`VENUE_RECEIVE_TICKET`）** 实例，且 `venueType` 必须是 **大促限时限量（`DCXSXL`）**：

| 档期优惠方式配置 | getBusinessType 返回 | 是否建玩法活动实例 |
|------|------|------|
| 无 `VENUE_RECEIVE_TICKET` | null | 只建工具 |
| 有 `VENUE_RECEIVE_TICKET`，venueType ≠ DCXSXL | null | 只建工具 |
| 有 `VENUE_RECEIVE_TICKET`，venueType = DCXSXL | XSXL | 建玩法实例并激活 |

策略工厂按 `type + "-CREATER"` 查 Spring Bean（如 `XSXL-CREATER` → `XsxlInstanceCreater`），查不到即 null。

### 数据来源

判断读取的是招商档期存的**优惠方式实例 JSON** —— `t_bid_invite_act_info_biz_instance.instanceInfo`（每档期一条，`instanceType` 用 `ActInfoBizInstanceTypeEnum`）。注意：**`instanceType` 记的是优惠方式（会场领券/满减/单品促销/会员价/超值换购…），不是"有没有玩法"的直接标记**；玩法与否由"是否会场领券 + 大促限时限量"推导。

## 与 activityTag 的区别（易混淆）

- `BidInviteActivityInformation.activityTag`（活动标识）：记录"这个招商关联了哪个活动/玩法"（提报活动 code / 大促活动），非空即"活动型招商"，是**标识关联**维度。
- `createAndActive` 的取策略判断：决定**是否真的生成玩法活动实例**（`ActivityInstance`，营销玩法系统实体），是**落地产物**维度。

两者维度不同，别混用。`activityTag` 非空 ≠ 一定会建玩法实例；最终是否建由其优惠配置（会场领券+DCXSXL）决定。

## 关键代码定位

- `marketing-activity/.../service/biding/impl/BiddingInstanceServiceImpl.java::createAndActive` — createTool → getBusinessType → 有策略才 createInstance + activeInstance
- `BiddingInstanceServiceImpl.getBusinessType` — VENUE_RECEIVE_TICKET + DCXSXL → XSXL，否则 null
- `marketing-activity/.../service/biding/factory/BiddingInstanceStrategyFactory::getStrategy` — type + "-CREATER" 查策略 Bean
- `marketing-activity/.../service/biding/strategy/instance/` — 各玩法创建策略（如 `XsxlInstanceCreater` → `AbstractInstanceCreater`，内部 `instanceService.saveInstance` 落玩法实例）
- `marketing-bidding` 侧 `BidInviteActivityInformation.activityTag` — 活动关联标识（另一维度）
- 优惠方式枚举：`ActInfoBizInstanceTypeEnum`（marketing-bidding facade-api）