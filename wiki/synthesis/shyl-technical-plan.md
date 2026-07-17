---
title: 收货有礼（SHYL）技术方案
tags: [synthesis, shyl, marketing-venue, marketing-activity]
created: 2026-06-12
updated: 2026-06-15
sources: [wiki/concepts/收货有礼]
---

## 1. 背景

"收货有礼"（SHYL）是一种后链路营销玩法，用户在确认收货后，根据商品 skuSn 上的新品标，向用户发放一张适用于该 skuSn 的同品券。

该玩法是 marketing-venue 体系下的第 43 个玩法模块，新建 `shyl` 领域模块，涉及营销活动配置、订单 MQ 消费、发券、前端弹窗展示等多个环节。

### 业务规则

| 规则项 | 说明 |
|--------|------|
| 触发时机 | 用户确认收货后触发 |
| 判断依据 | skuSn 上打有新品标（新品标识，交易 MQ 中携带） |
| 奖励内容 | 适用于该 skuSn 的同品券 |
| 发放限制 | 每个 user + skuSn 仅可发一次（不区分份数），以活动时间内最先下单的订单为准；若订单取消/售后则后续新下第一笔自动递补 |
| 活动时间 | 仅开售期间至活动结束时间期间参与的订单可获得奖励 |

---

## 2. 领域分析

### 涉及系统清单

| 系统 | 模块 | 职责 |
|------|------|------|
| marketing-activity | 营销活动引擎 | 管理 SHYL 类型活动模板和实例，存储活动配置（包括 skuSn 与 marketingToolId 映射） |
| marketing-venue | 会场玩法引擎 | SHYL 领域核心：MQ 消费、业务规则校验、发券编排、Dubbo 查询接口 |
| marketing-issued-ticket | 券发放落库 | 提供 IssuedTicketFacade 直发券，Redis + MySQL 双幂等 |
| marketing-tool-activity | 工具活动管理 | 管理同品券工具活动 |
| web-marketing-boss | Boss 运营后台 | SHYL 活动配置页面 |
| web-marketing-prod | C 端统一网关 | 前端 REST 接口网关，透传查询请求至 marketing-venue ShylFacade |
| 交易系统（外部） | 交易服务 | 提供支付成功 MQ（消息中携带 skuSn + 新品标）、确认收货事件、售后 MQ |

### 关键业务流程

```
1. 活动配置
   Boss后台 → 创建 SHYL 活动 → 配置 skuSn↔marketingToolId 映射
   → activityExt JSON 存储到活动实例

2. 支付 MQ 消费
   交易系统 → MQ(支付成功，携带 skuSn + 新品标) → marketing-venue/shyl
   → 过滤：活动有效性校验 + 子单已支付 + 新品标为 true + skuSn 在活动配置中
   → 按 (user_id, sku_sn, activity_code) 查 t_shyl_order_record
      ├─ 无记录 → INSERT
      ├─ 已支付/已确认收货 → 跳过（已存在首单）
      └─ 已售后 → UPDATE 覆盖为当前订单信息（递补）

3. 确认收货
   用户确认收货 / 交易系统 MQ → marketing-venue/shyl
   → 查询 t_shyl_order_record（user_id + skuSn）
   → 校验 order_status 为已支付（即为首单）
   → 按 quantity 循环调用 IssuedTicketFacade 逐张发券 → 全部成功则更新发放状态

4. 售后处理
   交易系统 → MQ(售后) → marketing-venue/shyl
   → order_status → 已售后；issue_status → 重置为待发放（释放 skuSn 名额，允许后续订单递补）

5. 前端展示
   个人中心/订单列表/订单详情 → 确认收货弹窗 → 奖励到账弹窗
```

---

## 3. 概念设计

### 活动配置模型

`ActivityType` 枚举已定义 `SHYL("SHYL", "收货有礼")`。活动实例通过 `activityExt` JSON 存储配置：

```json
{
  "shylConfig": [
    { "skuSn": "SKU123456", "marketingToolId": 10086, "quantity": 1 }
  ]
}
```

### 核心数据表：t_shyl_order_record

每个 `user_id + sku_sn + activity_code` 全局只有一条记录，后续订单通过更新覆盖。

| 字段                | 类型           | 说明                       |
| ----------------- | ------------ | ------------------------ |
| id                | bigint       | 主键                       |
| order_id          | varchar(64)  | 当前生效的订单号                 |
| sub_order_id      | varchar(64)  | 当前生效的子单 ID               |
| user_id           | varchar(64)  | 用户 ID                    |
| store_id          | bigint       | 门店 ID                    |
| sku_sn            | varchar(64)  | 商品编码                     |
| is_new_product    | tinyint      | 是否新品标：1-是，0-否（来自 MQ）     |
| activity_code     | varchar(64)  | 活动编码                     |
| marketing_tool_id | bigint       | 同品券营销工具 ID               |
| order_status      | tinyint      | 子单状态：0-已支付，1-已确认收货，2-已售后 |
| issue_status      | tinyint      | 发券状态：0-待发放，1-已发放，2-发放失败  |
| issued_count      | tinyint      | 已成功发放张数（记录中间进度）         |

```sql
CREATE TABLE `t_shyl_order_record` (
  `id`                bigint       NOT NULL AUTO_INCREMENT  COMMENT '主键',
  `order_id`          varchar(64)  NOT NULL DEFAULT ''      COMMENT '当前生效的订单号',
  `sub_order_id`      varchar(64)  NOT NULL DEFAULT ''      COMMENT '当前生效的子单 ID',
  `user_id`           varchar(64)  NOT NULL DEFAULT ''      COMMENT '用户 ID',
  `store_id`          bigint       NOT NULL DEFAULT 0       COMMENT '门店 ID',
  `sku_sn`            varchar(64)  NOT NULL DEFAULT ''      COMMENT '商品编码',
  `is_new_product`    tinyint      NOT NULL DEFAULT 0       COMMENT '是否新品标：1-是 0-否',
  `activity_code`     varchar(64)  NOT NULL DEFAULT ''      COMMENT '活动编码',
  `marketing_tool_id` bigint       NOT NULL DEFAULT 0       COMMENT '同品券营销工具 ID',
  `order_status`      tinyint      NOT NULL DEFAULT 0       COMMENT '子单状态：0-已支付 1-已确认收货 2-已售后',
  `issue_status`      tinyint      NOT NULL DEFAULT 0       COMMENT '发券状态：0-待发放 1-已发放 2-发放失败',
  `issued_count`      tinyint      NOT NULL DEFAULT 0       COMMENT '已成功发放张数',
  `create_time`       datetime     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time`       datetime     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '修改时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_user_sku_activity` (`user_id`, `sku_sn`, `activity_code`),
  KEY `idx_sub_order_id` (`sub_order_id`),
  KEY `idx_order_id` (`order_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='收货有礼订单记录表';
```

唯一约束：`uk_user_sku_activity` — `(user_id, sku_sn, activity_code)`

辅助索引：
| 索引名 | 字段 | 说明 |
|--------|------|------|
| `idx_sub_order_id` | `sub_order_id` | MQ 消费者按子单 ID 查记录 |
| `idx_order_id` | `order_id` | 接口按订单号查记录 |

### 记录管理逻辑

- **无记录** → INSERT 新记录
- **已有记录且 order_status = 已支付/已确认收货** → 跳过（同用户同 skuSn 已有首单）
- **已有记录且 order_status = 已售后** → UPDATE 覆盖为当前订单信息（递补为新首单）

---

## 4. 技术设计

### marketing-venue shyl 领域分包

```
marketing-venue-service-impl
  └── service/shyl/
        ├── ShylService.java                    -- 领域服务接口
        ├── impl/ShylServiceImpl.java           -- 领域服务实现
        ├── manager/
        │   ├── ShylOrderManager.java           -- 订单记录管理（按唯一键 INSERT/UPDATE）
        │   ├── ShylActivityManager.java        -- 活动管理（activityExt 解析）
        │   ├── ShylIssueManager.java           -- 发券管理（调用 IssuedTicketFacade）
        │   ├── ShylCacheManager.java           -- 缓存管理（复用 MktRedisLocker 加锁）
        │   └── ShylConfig.java                 -- Apollo 配置
        ├── dto/                                -- DTO 定义
        └── mq/
            ├── ShylPaySuccessConsumer.java     -- 支付成功 MQ 消费者
            ├── ShylConfirmReceiveConsumer.java -- 确认收货 MQ 消费者
            └── ShylAfterSalesConsumer.java     -- 售后 MQ 消费者

marketing-venue-facade-api
  └── api/facade/ShylFacade.java               -- Dubbo 接口

marketing-venue-facade-impl
  └── api/facade/impl/ShylFacadeImpl.java       -- Facade 实现

marketing-venue-dal
  └── entity/ShylOrderRecord.java
  └── mapper/ShylOrderRecordMapper.java
```

### 数据存储实现

`ShylOrderRecordMapper` 提供按唯一键的 `insertOrUpdate` 方法：

```sql
INSERT INTO t_shyl_order_record (order_id, sub_order_id, user_id, store_id, sku_sn,
    is_new_product, activity_code, marketing_tool_id, order_status, issue_status)
VALUES (#{orderId}, #{subOrderId}, #{userId}, #{storeId}, #{skuSn},
    #{isNewProduct}, #{activityCode}, #{marketingToolId}, 0, 0)
ON DUPLICATE KEY UPDATE
    order_id       = VALUES(order_id),
    sub_order_id   = VALUES(sub_order_id),
    store_id       = VALUES(store_id),
    is_new_product = VALUES(is_new_product),
    marketing_tool_id = VALUES(marketing_tool_id),
    order_status   = CASE WHEN order_status = 2 THEN 0 ELSE order_status END,
    issue_status   = CASE WHEN order_status = 2 THEN 0 ELSE issue_status END
```

`ShylOrderManager` 封装三种状态的记录管理逻辑：

| 场景 | Mapper 操作 | 说明 |
|------|------------|------|
| 无记录 | `insertOrUpdate` → INSERT | 新首单落库 |
| 已有且已支付/已确认收货 | 不操作 | 已存在首单，跳过 |
| 已有且已售后 | `insertOrUpdate` → UPDATE 覆盖 | 递补为新首单 |
| 确认收货 | `updateOrderStatus` → 已确认收货 | 更新 confirm_time |
| 发券成功 | `incrIssuedCount` → issued_count+1 | 逐张累加 |
| 发券完成 | `updateIssueStatus` | issued_count==quantity→已发放；否则→发放失败 |
| 售后 | `updateToAfterSales` | order_status=2, issue_status=0 |

### 接口设计

两个查询接口的调用链路均为：

```
前端 → web-marketing-prod (REST) → marketing-venue (Dubbo ShylFacade)
```

web-marketing-prod 提供 REST 接口给前端调用，内部通过 Dubbo 透传至 marketing-venue 的 ShylFacade。

#### 接口1：按订单列表查询首笔订单奖品关系

查询每笔订单中所有子单是首笔订单的奖品关系，供前端弹窗展示。

**前端调用：** `web-marketing-prod` REST — `POST /api/marketing/shyl/queryFirstOrderCoupon`

**内部 Dubbo：** `ShylFacade#queryFirstOrderCoupon`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orders | `List<OrderReq>` | 是 | 订单列表，每项包含订单号和子单列表 |

`OrderReq` 结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| orderId | String | 订单号 |
| subOrders | `List<SubOrderReq>` | 该订单下的子单列表 |

`SubOrderReq` 结构：

| 字段     | 类型   | 说明    |
| ------- | ------ | ----- |
| subOrderId | String | 子单 ID |

> **说明：** `userId` 由 web-marketing-prod 从用户认证上下文中提取，传入接口参数用于透传鉴权。查询时以 `sub_order_id` 为条件批量检索 `t_shyl_order_record` 表，不再使用 `skuSn`。

**响应参数：** `List<OrderCouponResult>`

| 字段 | 类型 | 说明 |
|------|------|------|
| orderId | String | 订单号 |
| totalAmount | Long | 该订单总金额（分） |
| subOrders | `List<SubOrderResult>` | 该订单下的子单列表 |

`SubOrderResult` 结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| subOrderId | String | 子单 ID |
| coupons | `List<CouponResult>` | 该子单的奖品列表 |

`CouponResult` 结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| marketingToolId | Long | 同品券营销工具 ID |
| denomination | Long | 满减面额（分） |
| quantity | Integer | 张数 |
| totalAmount | Long | 该子单总金额（分） |
| receivable | Boolean | 是否可领取 |
| activityCode | String | 活动编码 |

**时序图：**

```mermaid
sequenceDiagram
    participant F as 前端
    participant W as web-marketing-prod
    participant SF as ShylFacade
    participant SS as ShylService
    participant OM as ShylOrderManager
    participant DB as t_shyl_order_record
    participant TA as marketing-tool-activity

    F->>W: POST /api/marketing/shyl/queryFirstOrderCoupon
    W->>SF: queryFirstOrderCoupon (Dubbo)
    SF->>SS: queryFirstOrderCoupon
    SS->>OM: batchQueryBySubOrders(subOrderIds)
    OM->>DB: SELECT * WHERE sub_order_id IN (...)
    DB-->>OM: List<ShylOrderRecord>
    OM-->>SS: orderRecords
    SS->>TA: 查询营销工具面额( marketingToolId )
    TA-->>SS: denomination
    SS-->>SF: List<OrderCouponResult>
    SF-->>W: Dubbo 响应
    W-->>F: JSON 响应
```

#### 接口2：查询领取完成后的奖品列表

用户确认收货后查询已发放的奖品信息，供奖励到账弹窗展示。

**前端调用：** `web-marketing-prod` REST — `POST /api/marketing/shyl/queryCouponList`

**内部 Dubbo：** `ShylFacade#queryCouponList`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | String | 是 | 订单 ID |
| marketingToolIds | `List<Long>` | 是 | 营销工具 ID 列表 |
| userId | String | 是 | 用户 ID |

**响应参数：**

| 字段 | 类型 | 说明 |
|------|------|------|
| totalAmount | Long | 总金额（分） |
| couponList | `List<CouponInfo>` | 券列表 |

`CouponInfo` 结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| denomination | Long | 满减面额（分） |
| skuSn | String | 商品编码 |
| productName | String | 商品名称 |
| productImage | String | 商品图片 URL |
| quantity | Integer | 张数 |
| marketingToolId | Long | 营销工具 ID |

**时序图：**

```mermaid
sequenceDiagram
    participant F as 前端
    participant W as web-marketing-prod
    participant SF as ShylFacade
    participant SS as ShylService
    participant OM as ShylOrderManager
    participant DB as t_shyl_order_record
    participant TQ as marketing-ticket-query

    F->>W: POST /api/marketing/shyl/queryCouponList
    W->>SF: queryCouponList (Dubbo)
    SF->>SS: queryCouponList
    SS->>OM: queryByOrderAndTool(orderId, marketingToolIds)
    OM->>DB: SELECT * WHERE order_id + marketing_tool_id IN (...)
    DB-->>OM: List<ShylOrderRecord>
    OM-->>SS: orderRecords
    SS->>TQ: 查询券详情( userId, marketingToolIds )
    TQ-->>SS: 面额、商品名称、商品图片
    SS-->>SF: totalAmount + List<CouponInfo>
    SF-->>W: Dubbo 响应
    W-->>F: JSON 响应
```

### MQ 消费设计

| MQ   | Topic                                       | Consumer Group                           | 逻辑                                                              |
| ---- | ------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| 支付成功 | `PAYMENT_ORDER_PAID_SYNC_TOPIC`（现有）               | `MARKETING_VENUE_SHYL_PAY_GROUP`         | 过滤（活动有效性校验 + 已支付 + 新品标 + 在配置中）→按唯一键 INSERT/UPDATE/SKIP |
| 确认收货 | `TRADE_MARKETING_FINISHED_ORDER_TOPIC`（已确认） | `MARKETING_VENUE_SHYL_CONFIRM_GROUP`     | 查记录→校验活动有效性+已支付→调用 IssuedTicketFacade 发券→更新状态          |
| 售后   | `REFUND_MARKETING_AFTERSALE_DECR_AWARD_SYNC_TOPIC`（现有） | `REFUND_MARKETING_AFTERSALE_DECR_AWARD_SYNC_SHYL_GROUP` | 查订单记录→更新订单状态→重置发券状态（允许递补） |

### MQ 消息格式

**确认收货 MQ（`TRADE_MARKETING_FINISHED_ORDER_TOPIC`）：**

```json
{
    "order": {
        "orderId": "231127001101025100833501",
        "orderStatus": "SHUTDOWN",
        "userName": "17373763438",
        "userId": 568810000010492200
    },
    "orderItemList": [
        {
            "subOrderId": "23112700210102510001095201",
            "qty": 1,
            "skuSn": "000536617",
            "eSkuSn": "00202311251016477460430817"
        }
    ],
    "receiptAddressList": []
}
```

| 字段 | 路径 | 说明 |
|------|------|------|
| orderId | `order.orderId` | 订单号 |
| orderStatus | `order.orderStatus` | `SHUTDOWN` 为确认收货状态 |
| userId | `order.userId` | 用户 ID |
| subOrderId | `orderItemList[].subOrderId` | 子单 ID |
| skuSn | `orderItemList[].skuSn` | 商品编码 |

**支付成功 MQ（`PAYMENT_ORDER_PAID_SYNC_TOPIC`）：** 携带 skuSn + 新品标(isNewProduct)，格式待补充。

**售后 MQ（`REFUND_MARKETING_AFTERSALE_DECR_AWARD_SYNC_TOPIC`）：** 子单级别的售后消息，携带 subOrderId、orderId、userId、afterSaleBizId 等字段，各模块按需反序列化。

| 字段 | 说明 |
|------|------|
| subOrderId | 子单 ID（SHYL 用于匹配 sub_order_id） |
| orderId | 订单号 |
| userId | 用户 ID |
| afterSaleBizId | 售后业务单号 |
| refundCashAmt | 退款金额 |
| tmAfterSale | 售后时间 |

**支付成功 MQ 时序：**

```mermaid
sequenceDiagram
    participant TX as 交易系统
    participant PC as ShylPaySuccessConsumer
    participant SS as ShylService
    participant AM as ShylActivityManager
    participant MA as marketing-activity
    participant OM as ShylOrderManager
    participant DB as t_shyl_order_record
    participant MRL as MktRedisLocker

    TX->>PC: MQ(支付成功, skuSn, 新品标)
    PC->>SS: processPaySuccess(orderDTO)
    SS->>AM: validateActivity(activityCode, storeId)
    AM->>MA: 查询活动信息(activityCode)
    MA-->>AM: 活动状态、时间范围、区域
    AM-->>SS: 有效性结果
    Note over SS: 过滤：活动有效 + 已支付 + 新品标=true + skuSn在配置中
    SS->>AM: getShylConfig(activityCode)
    AM-->>SS: shylConfig[skuSn→marketingToolId]
    SS->>MRL: lockBlock(key, waitTime, leaseTime, success, fail)
    Note over SS,MRL: 获取锁成功
    SS->>OM: insertOrUpdate(userId, skuSn, activityCode)
    OM->>DB: INSERT ... ON DUPLICATE KEY UPDATE
    DB-->>OM: 影响行数
    OM-->>SS: 成功/跳过
    Note over SS,MRL: 回调返回，锁自动释放
    SS-->>PC: 完成
```

**确认收货 MQ 时序：**

```mermaid
sequenceDiagram
    participant TX as 交易系统
    participant CC as ShylConfirmReceiveConsumer
    participant SS as ShylService
    participant AM as ShylActivityManager
    participant MA as marketing-activity
    participant OM as ShylOrderManager
    participant DB as t_shyl_order_record
    participant MRL as MktRedisLocker
    participant IM as ShylIssueManager
    participant ITF as IssuedTicketFacade

    TX->>CC: MQ(确认收货, subOrderId)
    CC->>SS: processConfirmReceive(subOrderId)
    SS->>OM: queryBySubOrder(subOrderId)
    OM->>DB: SELECT ... WHERE sub_order_id = ?
    DB-->>OM: ShylOrderRecord
    OM-->>SS: orderRecord
    SS->>AM: validateActivity(activityCode, storeId)
    AM->>MA: 查询活动信息(activityCode)
    MA-->>AM: 活动状态、时间范围、区域
    AM-->>SS: 有效性结果
    Note over SS: 校验：活动有效 + order_status=0(已支付)
    SS->>MRL: lockBlock(key, waitTime, leaseTime, success, fail)
    Note over SS,MRL: 获取锁成功
    loop 按 quantity 逐张发券
        SS->>IM: issueOne(orderRecord, seq)
        IM->>ITF: internalIssuedTicket(requestId_seq, userId, toolId, ...)
        ITF-->>IM: 发券结果
        alt 成功
            IM-->>SS: 成功
            SS->>OM: incrIssuedCount(subOrderId)
            OM->>DB: UPDATE issued_count += 1
            DB-->>OM: OK
        else 失败
            IM-->>SS: 失败
            Note over SS: 跳过，继续发下一张
        end
    end
    alt issued_count == quantity
        SS->>OM: updateIssueStatus(subOrderId, 已发放)
        OM->>DB: UPDATE issue_status=1
        DB-->>OM: OK
    else issued_count < quantity
        SS->>OM: updateIssueStatus(subOrderId, 发放失败)
        OM->>DB: UPDATE issue_status=2
        DB-->>OM: OK
    end
    Note over SS,MRL: 回调返回，锁自动释放
    SS-->>CC: 完成
```

**售后 MQ 时序：**

```mermaid
sequenceDiagram
    participant TX as 交易系统
    participant AC as ShylAfterSalesConsumer
    participant SS as ShylService
    participant OM as ShylOrderManager
    participant DB as t_shyl_order_record

    TX->>AC: MQ(售后, subOrderId, orderId, userId)
    AC->>SS: processAfterSales(subOrderId)
    SS->>OM: queryBySubOrder(subOrderId)
    OM->>DB: SELECT ... WHERE sub_order_id = ?
    DB-->>OM: ShylOrderRecord
    OM-->>SS: orderRecord
    SS->>OM: updateToAfterSales(subOrderId)
    OM->>DB: UPDATE order_status=2, issue_status=0
    DB-->>OM: OK
    SS-->>AC: 完成
```

### 发券幂等

通过 marketing-venue-integration 引入 marketing-issued-ticket 的 Dubbo 客户端，调用 `IssuedTicketFacade#internalIssuedTicket` 直发券。`internalIssuedTicket` 单次调用仅发一张，当活动配置 `quantity > 1` 时需循环调用，每次传入不同幂等键：

```
requestId = "{userId}_{subOrderId}_{activityCode}_{seq}"
```

每成功一张，`issued_count + 1`（逐张更新记录中间进度）。循环结束后：
- `issued_count == quantity` → `issue_status=1`
- `issued_count < quantity` → `issue_status=2`

补偿时全量重试 quantity 次，已成功部分被 `requestId` 幂等跳过，未成功部分补发。本地表 `uk_user_sku_activity` 唯一约束兜底防重。接口签名及分组待集成时确认。

> **注意：** 需确认 `internalIssuedTicket` 对已幂等的 `requestId` 返回成功而非异常，否则补偿会中断。

### 并发控制

双重保障：

1. **Redis 分布式锁**：key `shyl:lock:{activityCode}:{userId}:{skuSn}`，复用 `MktRedisLocker.lockBlock()` 加锁，确保支付 MQ 并发占坑互斥
2. **MySQL 唯一约束**：`uk_user_sku_activity` 兜底防重

### 配置快照

支付成功 MQ 消费时，从活动配置中读取 `marketingToolId` + `quantity` 写入 `t_shyl_order_record`，作为快照锁定。确认收货发券时使用快照数据，不依赖实时活动配置。即使支付到收货期间活动配置发生变更，也不影响已支付订单的奖励。

### 活动提前终止策略

如果活动被提前终止，**已支付但未确认收货的订单**仍然可以获得同品券。策略依据：
- 支付时已将活动配置快照写入 `t_shyl_order_record`
- 确认收货发券时使用快照数据，不依赖实时活动配置
- 确认收货 MQ 消费时对活动的校验仅检查活动是否存在、状态是否有效，不做活动时间范围拦截（以支付时的快照为准）

---

## 5. 影响评估

| 影响范围 | 变更内容 | 风险 |
|----------|----------|------|
| marketing-activity | 已有 SHYL 枚举；需新建活动模板 | 低 |
| marketing-venue | 新增 shyl 领域模块（消费者/服务/Facade） | 中 |
| marketing-venue-dal | 新增 t_shyl_order_record 表（唯一键：user_id+sku_sn+activity_code） | 低 |
| marketing-venue-integration | 新增 marketing-issued-ticket 的 Dubbo 客户端引用 | 低 |
| web-marketing-boss | 新增 SHYL 活动配置页面 | 中 |
| C 端（前端） | 新增弹窗和活动信息展示 | 中 |

**待确认项：**
- （无）

---

## 6. 实施计划

**Phase 1 - 基础设施（Day 1-4）**
- 活动模板创建、数据表创建（含唯一约束）、缓存设计
- Manager 组件开发

**Phase 2 - 核心逻辑（Day 5-9）**
- Service 核心逻辑 + 3 个 MQ 消费者
- Facade 接口 + 实现（含 IssuedTicketFacade 集成）

**Phase 3 - 前端与配置（Day 10-15）**
- Boss 配置页面、前端弹窗 + 页面展示

**Phase 4 - 测试与上线（Day 16-18）**
- 联调 + 灰度验证 + 全量上线
- 预估总工时约 25 人日

**上线检查清单：**
- [ ] Apollo 开关 `shyl.receive.switch`（默认关闭）
- [ ] SHYL 活动模板已创建审批
- [ ] t_shyl_order_record 表已建（uk_user_sku_activity 唯一约束）
- [ ] 确认收货 MQ topic 已确认
- [ ] IssuedTicketFacade 集成联调通过
- [ ] 售后递补逻辑已验证（售后→清理→后续订单自动递补）
