---
title: million-coupon-red-packet（门店红包）
tags: [entity, red-packet, store, coupon, dubbo, rpc, million-store]
created: 2026-07-20
updated: 2026-07-21
sources: [xsyx-million-coupon/xsyx-million-coupon-api/src/main/java/com/xsyx/million/coupon/api/contract/service/RedPacketApiService.java]
---

## 概述

**所属领域**: 百万兴店 · 门店红包

门店红包服务（`xsyx-million-coupon`）提供给门店老板发红包拉新促活的能力。老板可以创建红包 → 支付 → 分享给用户领取。红包类型支持普通红包、拼手气红包、满减红包，领取对象可限定平台新用户、门店新用户、近30天未下单老客或指定用户。

所属项目：`xsyx-million-coupon`，多模块结构：

| 模块 | 职责 |
|------|------|
| `xsyx-million-coupon-api` | **对外暴露的 Dubbo RPC 接口 & DTO 定义** |
| `xsyx-million-coupon-service` | 核心业务逻辑层 |

## 接口方法一览

### 1. queryRedPacketPage — 分页查询红包记录

门店老板查看自己发过的红包列表。支持按时间范围、红包类型、状态筛选。

返回结果包含：红包金额（分→元）、门店名称列表、已领取/未领取/未使用金额、预计退回金额、领取人数、分享状态、有效期描述等。已结束且未同步营销平台数据的记录会自动从营销平台拉取补充。

### 2. queryRedPacketPickupRecord — 查询红包领取记录

查看某个红包被哪些用户领了。返回领取人列表（金额、领取时间、券状态），并调用会员服务补充用户头像、昵称、手机号。

### 3. saveRedPacket — 新增红包

门店老板创建一个新红包。核心流程：

1. 按用户加分布式锁防重复提交
2. 校验金额规则：拼手气红包总金额 1-200 元、满减红包门槛必须大于金额
3. 校验门店 ID 和有效使用时段
4. 查询用户当日发红包规则（次数上限、金额上限）
5. 调用交易线创建订单（订单类型 REDPACK，场景 STORE_REDPACK）
6. 校验订单金额与红包金额一致
7. 保存红包记录，初始状态为"待支付"

红包类型：
- **普通红包** — 每人固定金额，总金额 = 单价 × 数量
- **拼手气红包** — 总金额固定，每人随机金额
- **满减红包** — 需设置使用门槛（ticketAmount > redPacketAmount）

领取对象类型：
- 1 = 仅平台新用户
- 2 = 仅门店新用户
- 3 = 近30天未下单老客
- 4 = 指定用户

分享方式：
- `MANUAL_FORWARD` — 手动转发（默认）
- `ROBOT_AUTO_FORWARD` — 机器人自动分享

### 4. payRedPacket — 红包预支付（门店端）

创建红包后发起微信支付。按订单加分布式锁，查订单确认状态为"待支付"，调用支付平台发起微信预支付，返回支付参数给前端调起支付。

**支付渠道配置**：通过 Apollo 配置 `red.packet.pay.channel.map` 控制，格式为 JSON 对象 `{"渠道名":"商户号"}`，map 中只有一个 key-value。代码解析该 map 后，key 作为支付渠道（`payChannel`），value 作为渠道商户号（`channelMchId`）。默认值 `{"PAB":""}`（平安银行，无商户号）。切 YEEPAY 时在 Apollo 配 `{"YEEPAY":"KP20074536"}` 即可。

| 渠道 | `payChannel` | `channelMchId` |
|------|-------------|---------------|
| PAB（平安银行，默认） | `PAB` | 空 |
| YEEPAY（易宝支付） | `YEEPAY` | `KP20074536` |

涉及代码：`RedPacketComposeServiceImpl.buildDirectTransactionRequest()`。

### 5. payCoinBox — 兴币盒子预支付

用兴币（虚拟币）支付红包。与 payRedPacket 的区别：
- 支付方式为 `XinCoin` 而非微信支付
- 支付渠道走中信银行
- 需要验证支付密码
- 查订单时强制补全用户信息（含 storeId）

### 6. payRedPacketForApp — 红包预支付（APP端）

APP端的预支付，与门店端核心区别：
- 前端传 token，后端异步调用获取 openId（与查订单并行执行）
- 使用独立的 Redis key 做锁

### 7. cancelOrder — 取消订单

取消待支付的订单。按红包 ID 加锁，校验红包存在且状态为"待支付"，调用交易线关单，成功后更新红包状态。

### 8. shareRedPacket — 分享海报/提醒使用

门店老板生成分享海报或提醒用户使用：

- **海报类型**：调用导购服务生成海报图片，保存到红包记录，下次直接返回缓存
- **提醒使用类型**：查询营销平台获取未使用人数，拼接提醒文案，跳转到首页

### 9. wxShareRedPacket — 微信分享红包

生成微信小程序分享链接。从 Apollo 配置模板拼接小程序路径，调用导购服务生成短链，调用 portal 服务生成完整分享链接。支持通过开关控制是否生成自定义分享图片。

**自定义分享图片流程**：当开关开启时，调用 `buildShareImg` 获取领取记录中前 2 个用户的信息，传给 portal 拼图服务（Jigsaw）合成图片。用户头像从 memberClient 获取后，会先通过 HTTP HEAD 预检 OSS 图片是否存在，不存在的头像自动替换为兜底头像。HEAD 请求超时 200ms，跟随重定向，异常时熔断（使用原 URL 避免影响主流程）。

### 10. isStoreNewcomer — 判断是否是店铺新人

查 Redis Set 判断该用户是否在该门店下过单。没下过单记录 = 新人（返回 true），下过 = 不是新人（返回 false）。

数据来源：用户在门店首次下单时会写入 Redis Set `MILLION_USER_ORDER_RECORD_KEY + userId`。

### 11. queryShareableRedPacketsByRobot — 查询可机器人分享的红包

查询指定门店下可通过机器人自动分享的红包列表，返回分享图片、文案、小程序链接等信息。

### 12. queryStoreUsers — 查询门店用户列表

查询门店会员列表，支持搜索关键词、分页、按标签筛选。返回用户头像、昵称、手机号。数据来源：交易线会员查询接口。

### 13. queryStoreUsersSelected — 查询门店已选用户列表

查询创建红包时已选定的"指定用户"列表。从红包记录中取出已选用户 ID，调用会员服务查询用户信息。

## 核心业务流程

```
创建红包 → 待支付 → 支付 → 已支付 → 用户领取 → 使用/过期
                                    ↓
                                取消订单（仅待支付状态可取消）
```

## 设计要点

- **分布式锁**：saveRedPacket 按用户 ID 锁防止重复创建，payRedPacket 按订单 ID 锁防止重复支付，cancelOrder 按红包 ID 锁防止重复取消
- **金额单位**：数据库存储为分，对外返回转换为元（`AmountUtil.fenToYuan`）
- **Sentinel 限流**：核心接口（除 queryStoreUsers/queryStoreUsersSelected/wxShareRedPacket/queryShareableRedPacketsByRobot 外）均配置了 Sentinel 流量防护
- **异常处理**：统一走 `DefaultApiErrorHandler.catchException` 记录业务日志（LogSceneEnum.RED_PACKET）
- **Apollo 配置**：订单过期时间、分享文案模板、支付渠道、小程序页面路径、兜底头像 URL 等均通过 Apollo 动态配置
- **分享图片头像降级**：`queryRedPacketPickupRecord` 中从 memberClient 获取用户头像后，通过 HTTP HEAD 预检 OSS 图片是否存在。不存在或无头像时自动替换为 Apollo 配置的兜底头像（默认 `https://image.xsyxsc.com/user/newHeadImage/default.png`）