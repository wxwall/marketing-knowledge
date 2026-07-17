---
title: marketing-venue — 营销会场（C 端玩法展示与交互）
tags: [entity, system, marketing-venue, c-end, plays, domain-play]
created: 2026-05-18
updated: 2026-05-18
sources: []
---

## 项目定位

**所属领域**: [[wiki/concepts/营销玩法域|营销玩法域]]

**C 端玩法交互与展示服务**，承接 [[marketing-activity]] 的玩法实例，面向用户端/门店端提供玩法落地页、抽奖、分享助力、奖励领取等能力。

**源码位置**: `C:\Users\pc\IdeaProjects\demo\marketing-venue`

## 玩法清单

共 42 个玩法模块，按最后编辑时间倒序排列：

| 模块 | 中文名 | Facade | 最后修改 | 作者 | 最后提交信息 |
|------|--------|--------|---------|------|------------|
| zxsy | 真心实意 | ZxsyCustomerFacade | **2025-05-29** | wangmiansen | 新增接口查询真心实意每个月的奖励金额 |
| xbxdf | 下单返 | OrderRebateFacade | **2025-05-05** | yangzhilong | 去掉对event服务的topic的依赖 |
| cms | CMS内容 | CmsFacade | **2026-04-16** | wuxiaowei | add pdlq version 2.37.4 |
| tjhl | 天降好礼 | TjhlFacade | **2026-04-10** | wuxiaowei | add pdlq version 2.37.4 |
| newuser | 新人三连 | NewUserThreeFacade | 2025-01-20 | yangzhilong | 增加日志 |
| turntableH5 | 大转盘H5 | TurntableH5Facade | 2025-01-11 | yangzhilong | 优化h5抽奖谢谢惠顾的判断逻辑 |
| sign | 签到 | LuckySignFacade | 2025-01-10 | yangzhilong | 签到任务增加对未配置的兼容性处理 |
| platform | Leo活动支持 | LeoActivitySupportFacade | 2024-12-20 | 琉璃塔 | Merge branch feature/xdfx_241129 |
| xdfx | 下单分享 | XdfxFacade | 2024-12-18 | yangzhilong | 增加日志 |
| xkspcx | 星空促销? | XkspcxFacade | 2024-11-20 | yangzhilong | 用户端券后价也采用分享价 |
| yqyl | 邀请有礼 | YqylFacade / V3 | 2024-11-19 | yangzhilong | 优化日志 |
| surprise | 天降神券 | SurpriseFacade | 2024-10-17 | yangzhilong | 兴客商品支持广告投放 |
| xdPoints | 兴豆积分 | StorePointsFacade | 2024-09-10 | 琉璃塔 | Merge branch feature/add_msg_storeId |
| xdfqb | 下单福气包 | XdfqbFacade | 2024-08-28 | yangzhilong | 增加平台新客&流水客的判断 |
| xdxdf | 兴店下单返(29min) | StoreXdfFacade | 2024-08-20 | yangzhilong | 增加29分钟是否领取限制的接口 |
| newyear | 新年活动 | NewYearTurntableUserFacade | 2024-08-08 | wuxiaowei | add feature/dzp_skuSn |
| exchange | 兑换 | CrowdExchangeFacade | 2024-06-19 | yangzhilong | 提交新的排序规则 |
| mcj | 买彩金/福利金 | McjFacade | 2024-03-13 | yangzhilong | 买菜金适配门店标签 |
| hammer | 砸金蛋 | HammerFacade | 2023-12-09 | yangzhilong | 砸金蛋兑换请求传入门店id |
| zxsyplat | 真心实意平台 | ZxsyPlatCustomerFacade | 2023-12-07 | wuxiaowei | fix zxsy_fix_galaxy |
| discount | 优惠中心 | DiscountCenterFacade | 2023-11-15 | yangzhilong | 增加降级开关 |
| cashsign | 现金签到 | CashSignFacade | 2023-11-04 | liujiaping | 修复风控参数 |
| xsxj | 限时领现金 | XsxjFacade | 2023-11-04 | liujiaping | 修复风控参数 |
| mrhb | 每日红包 | MrhbFacade / H5 | 2023-10-20 | yangzhilong | 提交粗版 |
| xdcj | 下单抽奖 | — | 2023-10-04 | yangzhilong | 去掉抽奖链里是否是动态日的参数 |
| ysf | 云闪付 | CloudFlashPayFacade | 2023-09-23 | liuruiming | 奖品名称 |
| ccb | 建行生活 | CCBankFacade | — | — | 建行活动查询/兑换 |
| card | 卡活动 | CardVenueFacade | 2023-09-01 | liuruiming | Merge branch feature/new_user_v5 |
| global | 全局活动 | GlobalActivityFacade | 2023-08-28 | liuruiming | 恢复旧版首页弹窗的接口 |
| actcenter | 活动中心 | ActCenterFacade | 2023-07-03 | fulong | some |
| redpacketrain | 红包雨 | RedPacketRainFacade | 2023-06-28 | yangzhilong | 会场限量支持查询活动总指标 |
| superhotitem | 超值抢 | SuperHotItem*Facade | 2023-05-04 | wuxiaowei | fix payment rule |
| redpackage | 红包 | RedPackageFacade | 2023-04-21 | yangzhilong | 砸金蛋的兑换和人群兑换传入运营区域id |
| xman | 小蛮/交叉? | XmanFacade | 2023-04-11 | liujiaping | 调整 |
| wyjh | 我要进货 | WyjhFacade | 2023-03-11 | lipan | // |
| xdhb | 心动红包 | XdhbFacade | 2023-03-11 | lipan | // |
| appfirstorder | 首单 | AppFirstOrderFacade | 2023-01-13 | wuxiaowei | fix TicketDate |
| puzzle | 虎卡拼图 | NewYearPuzzleFacade | 2023-01-09 | wuxiaowei | fix mrhb dynamicTime |
| storeTglq | 门店推广领券 | StoreTglqFacade | 2022-12-16 | liujiaping | 新增B端活动查询 |
| lantern | 元宵活动 | LanternUserFacade | 2022-12-16 | liujiaping | 新增B端活动查询 |
| hfcz | 话费充值 | HfczFacade | 2022-10-26 | wangmiansen | fix: 话费充值 - 调活动执行 try catch |
| repurchase | 复购券 | RepurchaseTicketFacade | 2022-09-16 | 田亮 | 定义统一字段 |
| turntable | 大转盘 | TurntableFacade | 2022-09-16 | 田亮 | 定义统一字段 |
| exterior | 外部营销 | ExteriorMarketingActivityFacade | 2022-08-12 | yangzhilong | 优化命名 |

| live | 直播 | LiveActivityFacade | — | — | 直播间开奖/查询/领奖 |

---

## 按业务分类

### 抽奖/游戏类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| turntable | 大转盘抽奖，查次数→抽奖→查奖品→中奖列表 | 2022-09-16 |
| turntableH5 | H5版大转盘，优化了"谢谢惠顾"判断 | 2025-01-11 |
| redpacketrain | 红包雨，短链→查活动→抽奖→中奖记录 | 2023-06-28 |
| hammer | 砸金蛋，查活动→广播→记录→分享→开奖 | 2023-12-09 |
| mcj | 买菜金/福利金，助力→弹窗→抽奖 | 2024-03-13 |
| puzzle | 虎卡拼图，收集拼图得奖励 | 2023-01-09 |

### 分享助力类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| zxsy | 真心实意，门店分享→用户踩链→开红包，核心门店拉新玩法 | 2025-05-29 |
| yqyl | 邀请有礼，首页→明细→首单回调→海报→二维码→踩链→发奖 | 2024-11-19 |
| mrhb | 每日红包，助力→弹窗→抽奖 | 2023-10-20 |
| xdhb | 心动红包，落地页→踩链→抽奖→分享 | 2023-03-11 |
| xdfx | 下单分享，下单后分享→助力得奖励 | 2024-12-18 |
| xsxj | 限时领现金，落地页→分享→领取→助力→海报→弹幕 | 2023-11-04 |
| xman | 小蛮? 助力/浏览/抽奖/任务 | 2023-04-11 |

### 天降/惊喜类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| tjhl | 天降好礼，智能推荐奖品（自动领取/手动领取），支持配置 | 2026-04-10 |
| surprise | 天降神券，抽奖/领取/大转盘，随机送券 | 2024-10-17 |
| xkspcx | 星空促销? 门店/用户落地页→海报→分享→短链，支持私域广告 | 2024-11-20 |

### 新客类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| newuser | 新人三连，现金红包任务→开奖→权益选择→固定页→落地页→商品券 | 2025-01-20 |
| appfirstorder | 首单，能否参与→参加活动(V2)→心愿卡兑换心愿券 | 2023-01-13 |

### 签到类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| sign / LuckySign | 幸运签到，活动信息→签到→分享→连续抽奖→邀请码→任务→评价任务 | 2025-01-10 |
| cashsign | 现金签到，活动信息→签到→定时任务领取→抽奖→任务列表 | 2023-11-04 |

### 下单返/返利类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| xbxdf | 下单返（返利），订单支付监听→返利发放→权益收回→补偿任务 | 2025-05-05 |
| storeXdf / xdxdf | 兴店下单返，下单发券→弹窗→券包展示，含29分钟达 | 2024-08-20 |
| xdfqb | 下单福气包，分享卡片→二维码→短链→踩链领奖→券包使用查询 | 2024-08-28 |
| xdcj | 下单抽奖，下单后获得抽奖机会 | 2023-10-04 |
| repurchase | 复购券，复购送券 | 2022-09-16 |

### 门店工具类
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| wyjh | 我要进货，查活动→领券→商品组套餐查询 | 2023-03-11 |
| superhotitem | 超值抢，限时抢购（C端/门店端/V3版） | 2023-05-04 |
| storeTglq | 门店推广领券 | 2022-12-16 |
| storePoints | 门店积分 | — |
| storeRecharge | 门店充值 | — |
| storeTicket | 门店券 | — |

### 外部/支付合作
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| ysf / CloudFlashPay | 云闪付，查活动→兑换奖品 | 2023-09-23 |
| hfcz | 话费充值，充值抽奖 | 2022-10-26 |

### 节日活动
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| lantern | 元宵活动，查活动→抽小奖→抽大奖→支付弹窗→分享任务→中奖记录 | 2022-12-16 |
| newyear | 新年活动（新年转盘） | 2024-08-08 |

### 平台/通用
| 模块 | 说明 | 最近编辑 |
|------|------|---------|
| cms | CMS内容管理，管理后台内容展示 | 2026-04-16 |
| platform | Leo活动支持/平台活动 | 2024-12-20 |
| global | 全局活动，全局通用的活动配置 | 2023-08-28 |
| exchange | 兑换/人群兑换 | 2024-06-19 |
| discount | 优惠中心 | 2023-11-15 |
| card | 卡活动 | 2023-09-01 |
| actcenter | 活动中心 | 2023-07-03 |
| redpackage | 红包 | 2023-04-21 |
| exterior | 外部营销活动 | 2022-08-12 |

---

## 架构特点

- 每个玩法独立 service 包，通过 Facade 接口对外暴露 Dubbo 服务
- 共用组件：common/cache、common/manager（AbstractActivityNodeManager、AbstractDrawEngineManager、AbstractIssuedAwardManager 等）
- MQ 消费者分散在各玩法模块中（如 xbxdf 的 RebatePaySuccessListener）
- 集成层 marketing-venue-integration 统一管理外部 Dubbo 调用

## 上下游依赖关系

```
上游调用方               marketing-venue                 下游依赖
                            │
                  ┌─────────┼─────────┐
                  │         │         │
             （被调用方？）  Dubbo 调用   │
                  │         │         │
                  │  marketing-activity    marketing-draw-engine
                  │  (ActivityFlowFacade)  (LotteryFacade / AwardFacade)
                  │         │         │
                  │         │   marketing-issue-award
                  │         │   (ReliableClaimV1Facade / ActivityAwardFacade)
                  │         │
                  │    Dubbo 被调用
                  │    （play Facade 被谁调用的未确认）
```

### 调用（下游）

- [[marketing-activity]] — 通过 `ActivityFlowFacade` 查询玩法实例、接收用户事件
- [[marketing-draw-engine]] — 通过 `LotteryFacade` / `ChanceFacade` / `AwardFacade` 执行抽奖和查机会
- [[marketing-issue-award]] — 通过 `ReliableClaimV1Facade` / `ReliableClaimFacade` / `ActivityAwardFacade` / `AwardIssueRecordFacade` 发放奖品和查询记录
