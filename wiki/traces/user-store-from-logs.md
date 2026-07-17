---
title: 从日志查询用户所属门店和运营区域
tags: [trace, store, user, area, operate-area, track, log, order-mq]
created: 2026-06-08
updated: 2026-06-08
sources: [C:\Users\pc\IdeaProjects\demo\marketing-venue]
---

## 背景

营销领域的数据库没有用户-门店映射表。当需要确定一个用户所属的门店和运营区域时，可以通过 Track 日志查询该用户在 marketing-venue 的请求记录，从订单 MQ 消息中提取门店信息。

## 适用场景

- 需要判断用户属于哪个运营区域（湘北/湘中/湘南/湖北/江西）
- 排查用户是否能参与某个区域性的营销活动（如天降好礼）
- 用户没有任何抽奖/领奖记录时，无法从业务表反推

## 查询步骤

### 第 1 步：确定查询条件

应用选择 **marketing-venue**，关键词填入用户 userId，时间范围覆盖目标日期。

**关键：不要只查 INFO 级别。日志可能出现在 WARN、ERROR 或 DEBUG 中。建议从 WARN 开始查，没结果再换其他级别。**

Track API 查询示例：
```bash
# 先查 WARN（业务异常大多在这里）
bash scripts/query.sh '{
  "applicationNames":["marketing-venue"],
  "level":"WARN",
  "currentDateTimeBegin":"2026-06-08 13:00:00",
  "currentDateTimeEnd":"2026-06-08 14:00:00",
  "message":"{userId}",
  "paging":{"pageNum":1,"pageSize":10}
}'
```

> 注意：应用名参数用 `["marketing-venue"]`，不加 `businessLine-95:` 前缀，否则会返回权限错误。

Track UI URL 参数：
```
应用: marketing-venue
级别: WARN（优先）→ INFO → ERROR
关键词: {userId}
```

### 第 2 步：查找订单 MQ 消息

搜索结果的 Context 列中，寻找以下类名的日志条目：

| 类名 | 说明 |
|------|------|
| `XdPointsOrderListener` | 兴店积分订单 MQ 消费 |
| `YqylSecondOrderNewListener` | 邀请有礼二单 MQ 消费 |
| `YqylV3InviteManager` | 邀请有礼邀请管理 |

这些类消费的订单 MQ 消息体中包含完整的订单 JSON，其中有门店和区域信息。

### 第 3 步：提取门店和区域信息

在订单 MQ 消息的 JSON 中，关注以下字段：

```json
{
  "storeId": 66880000057810,
  "storeName": "浏阳大鸡头村林建店",
  "storeNo": "50019815",
  "storeAddress": "湖南省长沙市浏阳市...",
  "saleRegionId": "101002",
  "areaId": 101,
  "areaName": "湖南区域"
}
```

### 运营区域编码对照

| saleRegionId | 运营区域 |
|-------------|---------|
| 101001 | 湘北 |
| 101002 | 湘中 |
| 101003 | 湘南 |
| 102（saleRegionCode） | 湖北 |
| 104（saleRegionCode） | 江西 |

## 替代方案：通过 1C API 查用户券领取情况

如果用户没有下单记录，无法从日志提取门店信息，但需要查该用户的**券领取情况**（领了什么券、券状态、所属活动等），可以通过营销中台 Boss API（1C-skill）查询。

### 查询维度

| 维度 | 说明 | 必填 |
|------|------|------|
| `phone` | 手机号 | 推荐 |
| `userId` | 用户系统 ID | 可选 |
| `ticketId` | 券工具编号 | 可选 |
| `activityId` | 营销活动 ID | 可选 |

### 调用方式

通过 1C-skill 执行查询，自动处理 Kylin SSO 认证：

```bash
# 准备查询参数
cat > "/tmp/1c-query.json" << 'ENDJSON'
{
  "current": 1,
  "size": 10,
  "userId": "568810001122396884"
}
ENDJSON

# 执行查询
bash "C:\Users\pc\.claude\skills\1c-skill\scripts\query.sh" "/tmp/1c-query.json"
```

### 返回数据示例

券的核心信息在 `data.records[].ticketResult` 中：

| 字段 | 说明 |
|------|------|
| ticketId | 券工具编号 |
| userId | 用户 ID |
| activityId | 营销活动 ID |
| toolName | 券名称 |
| amount | 券面值（分） |
| ticketStatus | 券状态中文描述 |
| businessStatus | UNUSED/USED/EXPIRED |
| tmActive | 生效时间 |
| tmExpire | 过期时间 |
| channelReceive | 领取渠道 |

金额字段均以**分**为单位，展示时除以 100 转为元。

## 注意事项

- 从日志查门店**依赖用户当天有订单产生**，且订单 MQ 被 marketing-venue 消费
- 如果用户当天没有下单，则日志中找不到订单 MQ 消息
- 订单 MQ 消息体较长（含完整商品明细），Track 页面可能截断显示，查看完整 JSON 需点击展开
- 日志方法只能查到该用户的本次下单门店，不保证是用户唯一绑定的门店
- 1C API 查询结果受登录用户的数据权限控制，分页默认 10 条/页

## 相关

- [[wiki/entities/marketing-venue]] — 营销会场
- [[wiki/traces/tjhl-full-flow]] — 天降好礼全链路
- [[wiki/concepts/营销玩法域]] — C端玩法交互
