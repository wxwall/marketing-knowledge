---
title: t_sync_activity_item_info 主表数据滚动归档机制（history 表）
tags: [trace, activity-management, archive, history-table, online-troubleshooting]
created: 2026-07-31
updated: 2026-07-31
sources:
  - marketing-activity-management/marketing-management-dal/src/main/java/com/frxs/marketing/management/mapper/SyncActivityItemInfoMapper.java
  - 线上库: marketing_activity_manage (polarDB 488)
---

## 问题

提报活动 `260607155270`（威露士专场）在 `t_sync_activity_item_info` 查不到，但在 `t_sync_activity_item_info_history` 能查到，为什么？

## 结论

**滚动归档机制**：主表只保留活动日期较新的数据（归档边界约 2026-06-29），旧数据由数据库层定时任务整体搬入 history 表。记录 activityDate=2026-06-07 早于边界，故只在 history 表。

## 证据（2026-07-31 线上实测）

| 表 | 活动日期范围 | 数据量 |
|---|---|---|
| 主表 t_sync_activity_item_info | 2026-06-29 ~ 08-26（三渠道 MIN 全为 06-29） | ~66.7 万 |
| t_sync_activity_item_info_history | 2026-02-01 ~ 06-29 22:59:59 | ~293.5 万 |

- 三渠道（SUBMISSION/BID_INVITE/ACTIVITY_MANAGE）MIN(activityDate) 一致 = 06-29，为统一归档边界
- 两表 activityDate 无缝衔接、无重叠无缺口
- 归档时记录状态正常（SECOND_AUDITED/PASS），megrez 侧活动/商品完好（sortSeq=1 未删）——排除业务删除
- 归档实现不在营销代码仓库：营销代码无任何读写 history 表的逻辑，属数据库层定时任务（DBA 维护）
- history 表与主表结构一致、无归档时间字段 = 整条搬移痕迹

## 排查方法（可复用）

1. 定位表：`marketing_activity_manage` 库（polarDB 488），dms_table_lookup 查不到该库，需 information_schema 按表名搜
2. 主表按 activityCode 查不到时，查 history 表（同结构同字段）
3. 判断归档边界：`SELECT MIN(activityDate), MAX(activityDate) FROM 主表 WHERE activityChannel='SUBMISSION'`
4. 排除业务删除：查 megrez 侧 t_submission_activity（活动状态）、t_submission_activity_item（商品 sortSeq/tagSyncStatus）、t_submission_activity_item_history（删除痕迹）
5. 验证状态正常（SECOND_AUDITED/PASS）即可判定非异常删除

## 相关页面

- [[wiki/traces/activity-item-wide-page-query]] — 主表查询接口（queryActivityItemWidePage）
- [[wiki/traces/submission-to-activity-management-sync]] — 数据同步链路（写主表）
