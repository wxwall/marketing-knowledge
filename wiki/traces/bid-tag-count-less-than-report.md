---
title: 招商工具标签商品数少于报名数（平价菜场福利券 202609119033，11-27/11-28 档期）
tags: [trace, marketing-bidding, tag, item-tag, marketing-tag, 平价菜场, 分布式锁]
created: 2026-11-27
updated: 2026-12-07
sources:
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/service/impl/BidInviteItemTagServiceImpl.java
  - marketing-bidding/marketing-bidding-service-impl/src/main/java/com/frxs/marketing/bidding/strategy/impl/approval/SecondApprovalEventStrategy.java
  - marketing-bidding/marketing-bidding-elasticjob/…/ManualCompensationJob.java
  - marketing-activity-management/marketing-management-service-impl/src/main/java/com/frxs/marketing/management/service/impl/tag/MktTagServiceImpl.java
  - 线上库: marketing_bid_invite / marketing_tag (polarDB 488), frxs_marketing_tool (162)
  - Track 日志: businessLine-95:marketing-bidding, businessLine-95:marketing-activity-management (2026-11-23)
---

## 问题

招商 code **202609119033**（"平价菜场福利券"，湖南区域 / 湘中 101002，创建人 饶心仪）是**每天一个档期的长线招商**（共 ~106 个档期）。运营反馈：**营销工具里的"商品标签"商品数明显少于招商报名商品数**，且多个档期复现：

- **11-27 档期**（`actInfoId=1584231`，工具 `2026112300160719699`「湘中平价菜场福利券1127」）：报名 ~436，标签一度只有 **251**。
- **11-28 档期**（`actInfoId=1584232`，工具 `2026112300160719698`「湘中平价菜场福利券1128」）：报名去重 **435**，标签 **428**。

## 结论

工具里的"商品标签"（= 工具的适用范围）不是"报名即全量"，而是**在商品"复审通过"时逐个把 SKU 追加进标签**（一次通过、一步到位）。**2026-11-23 下午一次性大批量复审通过**（多个档期、每档期约 200 个商品）时，**营销标签服务侧的"加明细"请求大量失败**，导致部分档期的工具标签少加了商品。

标签服务侧失败原因（Track 实测）：
1. **加明细时"获取标签级分布式锁"超时**——`MktTagServiceImpl.updateTagRuleDetail` 的 failCallback 记 `执行编辑标签规则操作, 获取分布式锁异常`（11-23 14:00~15:00 该 app 命中 **196** 条 ERROR）。批量复审并发争抢"每个 tagCode 一把锁"，大量请求拿不到锁被拒。
2. 个别是**标签规则处于"停用且发布成功"状态→不允许编辑**（`MktTagServiceImpl` checkUpdateCondition，错误码 FE015510151001）。

失败即"少加"，而系统**没有自动补标**（自动补偿仅在 SKU 后续收到商品同步消息时重跑；手动补偿任务只处理 Apollo 显式列出的 itemId，需人工触发），所以缺失商品**不会被系统自动补齐**，只能靠**人工手动补偿**补入。

## ⚠️ 重要校正（推翻初版结论）

初版曾判为"商品在复审通过时'还没同步到商品线'（isEffectiveGoods=false）导致跳过"。**该结论不成立**，证据：
- **同一商品、同一时刻，在不同档期的标签里结果不同**：`skuSn=038272845` 在 11-28 档期标签 `T2026112359435` 于 **11-23 14:13:36** 就加成功；而在 11-27 档期标签 `T2026112359443` 直到 **11-27 10:41:33** 才补进去。
- 缺失商品**可被补上**（11-27 档期标签本会话由 **251 → 434**，但**该变化是用户手动补偿补入的，并非系统自动补标**），说明并非商品侧永久不可用；同时印证**系统不会自动补标，缺标需人工介入**。
- 因此失败点在**标签服务（加明细）侧**（锁/规则状态），不在"商品线"。

（"还没同步到商品线"的 WARN 确有零星出现，但属个别/次要因素，非主因。）

## 数据核实（2026-11-27 实测；其中 11-27 档期标签数含人工手动补偿后的值）

| 档期 | 工具(activityId) | 标签(tagCode) | 标签有效明细 | 报名(PASSED) 行数 / 去重 | 未进标签(去重) |
|---|---|---|---|---|---|
| 11-27 (1584231) | 2026112300160719699 | T2026112359443 | **434**（初为 251，由**人工手动补偿**补至 434） | 442 / 438 | 4 |
| 11-28 (1584232) | 2026112300160719698 | T2026112359435 | **428** | **813 / 435** | 7 |

- 招商主表：`bidInviteId=1096641`，类型 `MARKETING_CHANNEL / AFFORDABLE_GROCERY_STORE`（平价菜场）。
- 标签由招商侧写入：每档期一张，`t_bid_invite_act_info_biz_instance.instanceType=ITEM_TAG`，`instanceId=tagCode`；标签自身名形如 `湖南区域 + 招商code + 3位随机数`。
- 标签明细落 `marketing_tag.t_marketing_tag_rule_detail`（`originalValue`=skuSn，`isValid=1，isDelete=0`）。

### 11-28 档期另一个独立异常：报名重复记录

`actInfoId=1584232` 报名表 **813 行 ↔ 435 个商品**（同一商品 2~3 条**完全相同**的记录，连 inviteeId/tmCreate 都一致）。来源是 **2026-11-27 上午 09:59–10:55 的批量报名重复插入**（每分钟 ~7 个不同 SKU、每个插 3 遍）。11-27 档期无此现象（442↔438）。
→ 若"报名商品数"是按**条数**展示，会显得比标签多很多，但差额主要来自这批重复记录，而非标签漏加。

## 业务链路（补充）

- 商品**复审通过**时（`SecondApprovalEventStrategy.process`）触发 `BidInviteItemTagServiceImpl.auditPassHandler`：懒创建/复用该档期标签 → 调营销标签服务 `updateTagRuleDetail(ADD)` 追加 SKU。
- 加明细失败分支：标签服务 `updateTagRuleDetail` 获取分布式锁失败 / `checkUpdateCondition` 拒绝（规则停用+发布成功）→ 抛异常；招商侧 catch 记「商品标签-审核通过处理异常」。
- 补偿：`ItemTagSyncStrategy`（收到商品同步消息时按 skuSn 重跑）+ `ManualCompensationJob`（仅处理 Apollo 配置的 itemId）——都**不是**面向"某批次失败"的批量对账补标。

## 失败时的日志落点（2026-12-07 源码确认）

失败**大部分有日志**，但有一个盲区：

**有日志的失败（ERROR，Track 可搜）：**

| 位置 | 日志 | 内容含 skuSn？ |
|---|---|---|
| 标签服务 `MktTagServiceImpl.updateTagRuleDetail` failCallback（MktTagServiceImpl.java:374） | ERROR「执行编辑标签规则操作, 获取分布式锁异常, tagCode: xxx」 | 否，只含 tagCode；靠同 traceId 的入口 INFO（:357 含完整请求 JSON）或招商侧日志定位 |
| 标签服务 `checkUpdateCondition`（:694） | 规则停用+发布成功等场景抛异常回传，本身不打日志 | — |
| 招商侧 `TagClient.updateTagRuleDetail`（TagClient.java:60） | ERROR「调用营销智能-修改标签明细失败，request=..., result=...」 | **是**（request 含 tagCode + originalValues=skuSn + 失败原因），定位"哪个商品失败"最直接 |
| 招商侧 `BidInviteItemTagServiceImpl.auditPassHandler` catch（BidInviteItemTagServiceImpl.java:141） | ERROR「商品标签-审核通过处理异常」+ 堆栈 | 堆栈含异常信息 |
| 跳过路径（BidInviteItemTagServiceImpl.java:124） | WARN「商品标签-审核通过处理跳过,skuSn还没同步到商品线，bidInviteItem={完整记录}」 | 是 |
| 招商侧 itemId 锁冲突（:135） | ERROR「商品标签-审核通过处理,锁冲突。lockKey=xxx」 | 锁 key 含 itemId |

**盲区（无日志无埋点）：** 标签服务"正常返回但打标成功集合为空"（如商品侧打标接口对该 SKU 返回失败但 FacadeResult 本身 success）——招商侧 `tagDetailChange`（:382）拿到空集合返回 false，`auditPassHandler` 只置 isSuccess=false，**不打任何日志**。此类静默少加只能靠"标签明细 ↔ 报名"对账发现。

**实操：** 排查某档期缺标，Track 搜 marketing-bidding 应用 + message「商品标签-审核通过处理异常」或「调用营销智能-修改标签明细失败」，可直接拿到失败 SKU 清单；标签服务侧搜「获取分布式锁异常」看锁冲突规模。

## 影响与建议

- 影响：加标签失败的 SKU **不在工具标签内 → 不受该工具优惠影响**；运营表现为"报名了、但工具标签里没有这个商品"。
- 短期：对缺失商品跑一次批量补标（可借现成的补偿入口/复跑复审）。
- 根治：
  1. **批量复审对标签服务限流/串行化**，避免"每标签一把锁"被打爆；
  2. 加明细改为**幂等 + 可靠重试**；规则处于"停用+发布成功"时应给出明确跳过原因而非整体失败；
  3. **工具生效前做一次标签↔报名全量对账补标**（最终一致）；
  4. 排查 11-27 批量报名**重复插入**（同 SKU 多行）的成因（疑与招商商品报名批量化改造相关）。

## 相关页面

- [[wiki/entities/marketing-bidding]] — 招商系统
- [[wiki/entities/marketing-activity-management]] — MktTagFacade（营销标签生命周期）
- [[wiki/traces/bid-instance-play-vs-tool]] — 招商档期 → 营销工具/玩法的生成判别
- [[wiki/traces/bid-tag-count-less-than-report]] — 本页（11-27/11-28 档期）
