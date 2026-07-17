---
title: draw-id-generation — 抽兑奖 drawId 生成机制
tags: [trace, draw-engine, drawId, id-generation]
created: 2026-05-25
updated: 2026-05-25
sources: []
---

## 问题

抽兑奖系统（[[wiki/entities/marketing-draw-engine|marketing-draw-engine]]）的 `drawId`（抽奖活动ID）是在哪里、怎样生成的？

## 结论

`drawId` 就是 `t_activity_base_info` 表的 `activityId`，由 **MySQL 自增主键**（`AUTO_INCREMENT`）生成。

## 生成链路

B端调用 `LotteryFacade.saveDraw()` / `saveDrawV2()` → `DrawActivityServiceImpl.save()` / `saveV2()` → `ActivityBaseInfoServiceImpl.save()` → `mapper.insert()` 写入 `t_activity_base_info` 表 → MyBatis-Plus 回写自增 ID。

### 关键位置

- **实体定义** — `ActivityBaseInfo.java:30`，标注 `@TableId(type = IdType.AUTO)`，主键由 DB 自增
- **写入** — `ActivityBaseInfoServiceImpl.java:56`，`mapper.insert(activityBase)` 后通过 `activityBase.getActivityId()` 获取自增 ID
- **返回** — `DrawActivityServiceImpl.saveV2.java:251` 和 `DrawActivityServiceImpl.save():489`，将 activityId 作为方法返回值

调用方在创建抽奖活动时拿到这个返回值，后续 `draw()` / `claim()` 接口入参中的 `drawId` 即此值。

### 完整调用栈

- `LotteryFacadeImpl.saveDrawV2():85` → `drawActivityService.saveV2()`
- `DrawActivityServiceImpl.saveV2():221` → `activityBaseInfoService.save(activityBaseInfo)`
- `ActivityBaseInfoServiceImpl.save():51` → `mapper.insert(activityBase)` → `activityBaseInfo.setActivityId(activityBase.getActivityId())`
- `saveV2()` 的 `return activityId` 即 drawId

## 涉及源码路径

- `marketing-draw-facade-impl/.../LotteryFacadeImpl.java` — B端入口
- `marketing-draw-service-impl/.../draw/impl/DrawActivityServiceImpl.java` — save/saveV2 业务逻辑
- `marketing-draw-service-impl/.../draw/baseinfo/ActivityBaseInfoServiceImpl.java` — 实际 DB 写入
- `marketing-draw-dal/.../entity/ActivityBaseInfo.java` — 实体，标注 IdType.AUTO

## 关联页面

- [[wiki/entities/marketing-draw-engine|marketing-draw-engine]] — 所属实体页
