---
title: 提报活动通知发布报错：引用不存在的 BaseResultMap
tags: [megrez, mybatis, 提报, 报错分析, 发布故障]
created: 2026-11-10
updated: 2026-11-10
sources:
  - marketing-megrez/marketing-megrez-dal/src/main/resources/mapper/megrez/SubmissionActivityMapper.xml
  - marketing-megrez/marketing-megrez-dal/src/main/java/com/frxs/marketing/megrez/mapper/SubmissionActivityMapper.java
  - marketing-megrez/marketing-megrez-service-impl/src/main/java/com/frxs/marketing/megrez/elasticjob/SubmissionNotifierJob.java
---

## 背景

[[wiki/synthesis/submission-notifier-schedule|提报活动企微通知人定时提醒]]功能（commit `39ca1fae4`，分支 `feature/submission-notifier-schedule`）发布测试环境后，ElasticJob 定时任务 SyncScopeItemJob 报错：`Result Maps collection does not contain value for com.frxs.marketing.megrez.mapper.SubmissionActivityMapper.BaseResultMap`。

## 现象与误导性

报错栈指向 SyncScopeItemJob → `syncScopeItem` → `getNeedSyncScopeActIds`，看似是橱窗同步功能的问题。实际上同步 Job 只是**受害者**：它是发布后最先触发 mapper 语句解析的调用方，真正坏的语句是通知功能新加的 `getByActivityDate`。

## 根因

新增查询 `getByActivityDate`（SubmissionActivityMapper.xml:628，通知 Job 按活动日期查活动用）写了 `resultMap="BaseResultMap"`，但该 XML 从未定义过任何 resultMap——文件里 40 多条既有语句全部是 resultType 风格；MyBatis-Plus 自动生成的 resultMap 也不叫这个名字。引用悬空。

**误导来源**：megrez 里不少 Mapper（TemporaryChangeMapper、SubmissionItemFailRuleMapper、ConfigAuditMapper 等 MBG 生成风格）确实引用 BaseResultMap，但它们都是在各自 XML 里先定义了同名 resultMap 才引用的。照搬引用名而没注意 SubmissionActivityMapper 是纯 resultType 风格，导致悬空。

## 报错机制（为什么启动没报、跑起来才炸）

1. MyBatis 解析 XML 语句时发现引用的 resultMap 不存在，**不会启动失败**，而是把这条语句挂起（incomplete statement），应用正常启动
2. 运行期首次解析 mapper 方法语句时（栈里是 `getNeedSyncScopeActIds` 的语句解析），MyBatis 重扫所有挂起语句，解析失败抛出 IllegalArgumentException
3. 挂起语句一直解析不成功，之后每次 mapper 语句解析都会重扫重抛

## 为什么没提前发现

- 编译打包不校验 mapper XML 的 resultMap 引用，构建能过
- 启动不报错（挂起机制），本地不起服务、不触发对应调用就无感知

## 影响面

**不只是报错的那个 Job**：挂起的坏语句会阻塞所有 mapper 方法的语句解析，测试环境 megrez 所有走数据库的接口和定时任务都会陆续报同样的错：

- 通知 Job 本身（每天 10:00 调 `getByActivityDate`，必炸）
- 创建/编辑活动等全部业务接口
- 其它定时任务（如 SyncScopeItemJob）

重启无效，必须改 XML 重新发布。

## 修复

SubmissionActivityMapper.xml:628 那条查询的 `resultMap="BaseResultMap"` 改为 resultType 指向 SubmissionActivity 实体（`com.frxs.marketing.megrez.entity.SubmissionActivity`），与同文件其它返回实体的查询（`queryList`、`getNeedAlarmActivity` 等）保持一致。SQL 本身无问题（`Base_Column_List` 片段存在，`tsa` 别名匹配）。一行属性改动，2026-11-10 已修改（未提交）。

## 验证方式

1. 重新打包发布测试环境
2. 调一次走 SubmissionActivityMapper 的接口（如活动列表查询）冒烟，确认不再报错
3. 次日 10:00 观察 SubmissionNotifierJob 执行日志

## 经验

- 新写 mapper XML 语句时，resultType/resultMap 用法要与**所在文件**的既有模式一致，不能照搬其它文件的模式
- mapper XML 引用错误不会在编译期和启动期暴露，发布后要第一时间做接口冒烟 + 盯定时任务日志
- 报错栈指向的调用方未必是肇事者：MyBatis 挂起语句的报错发生在"最先触发语句解析"的调用上

## 相关页面

- [[wiki/synthesis/submission-notifier-schedule|submission-notifier-schedule]] — 通知人需求方案
- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/traces/submission-item-scope-storage|submission-item-scope-storage]] — 报错栈中 syncScopeItem 的业务背景
