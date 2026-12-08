---
title: 门店发红包退款进度与售后单排查（荣湖城燕子 / 水岸天际红姐）
tags: [redpacket, refund, store-redpacket, after-sale, trace, timing]
created: 2026-12-03
updated: 2026-12-03
sources:
  - xsyx-million-coupon
  - marketing-tool (frxs_marketing_tool)
  - trade-sea
---

## 背景

两个门店先后咨询"门店发红包的钱为什么没退 / 售后单"：

- **2026-12-02**：荣湖城燕子免费送货上门（编码 430621105063，门店ID 66880002741781，老板闫燕 18890428228，岳阳湘北）— 问门店发红包为什么没有退
- **2026-12-03**：水岸天际红姐免费送货上门（编码 430111110479，门店ID 66880002744333，老板李红 19873064216，长沙湘中）— 问红包 2127685388230770695 的售后单

## 排查方法：三步定位退款卡在哪个环节

1. **营销活动表** `t_marketing_tool_activity.toolRefundedFlag` — 0=未发起，2=营销侧已返款
2. **退款消息日志** `t_activity_expire_log` — 有记录且 sendState=0 表示退款消息已成功发给交易系统
3. **交易订单子商品状态** — REFUND_TO_USER=已退款到账；INITIALIZED=交易侧未落地

### 时序规则（两案例 7 个红包实测验证）

```
券到期（tmAllToolsExqired）→ +2小时 营销侧发起退款（写 expire_log + toolRefundedFlag=2）
                           → +约1天 交易侧落地（子商品 REFUND_TO_USER，钱退回老板微信）
```

实测样本：券到期 11-29 21:35 → 消息 11-29 23:36 → 交易落地次日 23:05；券到期 12-01 21:20/21:25 → 消息 12-01 23:21/23:26 → 交易落地 12-02 22:50；券到期 12-02 18:55/19:01 → 消息 12-02 20:55/21:02（分秒不差 +2 小时）。

**关键点**：门店发红包的退款等的是"券到期"（tmAllToolsExqired = 领取截止 + 可用天数），不是"领取截止"（tmFinished）。老板在领取截止后看不到钱是正常的，券可能还有 1~3 天可用期。

## 售后单结论

**门店发红包（BWXD 渠道）没有售后单，查无记录是正常现象。**

- 售后记录表 `t_activity_tool_after_sale_record` 的 businessType 只有 BWXD_QB（券包）、BWXD_XDF（下单返）两种，门店发红包不写此表
- 退款直接在原交易订单上处理：写 `t_activity_expire_log` + 发 MQ 给交易系统，不生成独立售后单号
- 与 [[wiki/traces/store-redpacket-after-sale-record-review|store-redpacket-after-sale-record-review]] 结论一致（第二次验证）

## 案例 1：荣湖城燕子（12-02 16:42 首查，12-03 18:13 复核）

老板闫燕 11-23 至 11-30 共 7 个满减红包（BWXD 渠道）：

| 红包 | 金额 | 应退 | 12-02 状态 | 12-03 复核 |
|------|-----:|-----:|-----------|-----------|
| 11-23 21:27（2124857432835932224） | 20.16 元 | 无需退 | 交易订单 CLOSED/未支付 | — |
| 11-23 21:35（2124859401357013078） | 15.12 元 | 15.12 元（无人领取） | 已到账（REFUND_TO_USER） | ✓ |
| 11-23 21:36（2124859521842585680） | 15.12 元 | 5.04 元（未使用） | 已到账（REFUND_TO_USER） | ✓ |
| 11-25 21:20（2125580408229245013） | 18.48 元 | 6.72 元 | 消息 12-01 23:21 已发，交易侧 INITIALIZED | **12-02 22:50 已到账** ✓ |
| 11-29 21:25（2127031204955336718） | 13.44 元 | 8.40 元 | 消息 12-01 23:26 已发，交易侧 INITIALIZED | **已到账（REFUND_TO_USER）** ✓ |
| 11-30 18:54（2127355661842427944） | 58.28 元 | 58.28 元（31 张全未领取） | 券 12-02 18:55 才到期，未到退款时间 | **消息 12-02 20:55 已发**（refundNumber=5828 全额） |
| 11-30 19:00（2127357177928134697） | 89.28 元 | 66.24 元（17 张未领 + 6 张未用） | 券 12-02 19:01 才到期，未到退款时间 | **消息 12-02 21:02 已发**（refundNumber=6624） |

### 核心结论

**钱没有丢，全部在正常退款流程内**：12-02 查询时"没退"是因为 11-30 两个大红包的券当天 18:55/19:01 才到期（退款任务当晚才发起），11-25/11-29 两笔在交易侧在途。12-03 复核确认全部按预期推进。

### 细节发现

- **redPacketStatus=3 + toolActivityId 为空 + 交易订单 CLOSED/NOT_PAY = 未支付关闭**。该红包从未扣款，无需退款（20.16 元那笔）
- **activityRefundedAmount = 领取截止时未领取部分**（4 例验证：全未领=全额、全已领=0）；**expire_log 的 refundNumber = 未领 + 未用**（最终退给门店的总钱数）
- **t_red_packet 的未领/未用金额在 ES 同步前是默认值 0**（scanned=0；活动过期 6-7 天后由领取记录同步任务才回填），判断真实领取情况要看 activityRefundedAmount / refundNumber，不能看红包表的 0
- 11-30 的 58.28 元红包 31 张全部无人领取（老板发了没人抢），到期后全额退

## 案例 2：水岸天际红姐（12-03 18:13 核查）

红包 2127685388230770695（活动 2026120100161121127，16.80 元 10 张满减，订单 261201009101074792072850）：

- 售后记录表查无数据 — 正常（见上文售后单结论）
- 券 12-03 16:48:16 到期（tmAllToolsExqired），核查时 18:13，退款任务即将于约 18:48 发起 — toolRefundedFlag=0 / expire_log 无记录属正常时序
- 10 张中 1 张未领取（activityRefundedAmount=168，活动级返款已完成），已领 9 张中未使用部分今晚结算一并退
- 交易侧子商品 INITIALIZED，预计 12-03 晚营销侧发起后，12-04 前后退款到李红微信
- 该门店另有 12-02 发的红包 2128072033274732557（活动 2026120200161157536，16.80 元），券 12-03 18:21 到期，退款同样 12-03 晚发起

## 排查路径

1. 手机号 → user_query / store_detail 定位门店
2. 红包表 t_red_packet 按 storeId 查红包 → 拿 toolActivityId、orderId
3. 营销活动表查 toolRefundedFlag / activityRefundedAmount / tmAllToolsExqired
4. expire_log 查退款消息是否已发
5. order_query 查交易侧子商品状态

## 涉及表

- `xsyx_million_coupon.t_red_packet`（instance 2419）— 红包主表
- `xsyx_million_coupon.t_activity_expire_log`（instance 2419）— 退款消息日志
- `xsyx_million_coupon.t_activity_tool_after_sale_record`（instance 2419）— 门店发红包不走此表
- `frxs_marketing_tool.t_marketing_tool_activity`（instance 162）— 营销工具活动

## 参考

- [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] — 退款全链路（3 系统）
- [[wiki/traces/store-redpacket-after-sale-record-review|store-redpacket-after-sale-record-review]] — 售后单核查（首次验证 BWXD 无售后单）
- [[wiki/traces/store-redpacket-not-return-after-refund|store-redpacket-not-return-after-refund]] — 顾客侧不退券（区别于本页的门店侧返款）
- [[wiki/entities/million-coupon-red-packet|million-coupon-red-packet]] — 门店红包实体
