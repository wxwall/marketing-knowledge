---
title: web-marketing-boss — 营销运营后台
tags: [entity, system, marketing-tool]
created: 2026-05-18
updated: 2026-05-18
---

## 项目定位

**所属领域**: 跨域（营销工具域 / 营销玩法域 / 招商提报域）

运营后台（Boss端）的 REST API 入口层，不包含业务逻辑。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\web-marketing-boss`

## 职责

1. 接收前端 HTTP 请求，解析参数
2. 通过 Dubbo 调用下游项目
3. 返回统一格式 BossResult

## 调用关系

```
运营前端 (Vue) → HTTP → web-marketing-boss (Controller)
                              │ Dubbo
                              ↓
                    marketing-activity         → 活动实例 CRUD/审批/流程编排
                    marketing-tool-activity    → 工具创建/激活/冻结/失效
                    marketing-tool-ticket      → 券冻结
                    marketing-ticket-query     → 券查询/发放流水
```

## Controller 域

| 域 | 基路径 | 说明 |
|----|--------|------|
| 活动管理 | /marketing/activity/ | 创建/激活/冻结/查询/导出 |
| 批量发券 | /marketing/batch/ | 上传/发放/回盘/删除 |
| 电子券管理 | /marketing/ticket/ | 冻结/解冻/流水/导出 |
| 配置管理 | /marketing/toolActivity/config | 创建/激活/过期配置 |
| 基础数据 | /marketing/ | 区域/字典/标签/人群/规则组等 |
| 资金 | /marketing/ | 预算/出资/购物卡 |
| 招选搭投 | /marketing/ | MegrezSubmissionController |

## 下游依赖

通过 Integration Client 调用: `ActivityInstanceClient`(→ [`marketing-activity`](marketing-activity) `ActivityBossFlowInstanceFacade`), `ToolActivityClient`, `ToolTicketClient`, `MarketingShieldPlanClient`, `RuleCenterClient` 等。
