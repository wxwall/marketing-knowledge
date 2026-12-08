---
## [2026-12-03] query | 30C 活动 261204442332 中 skuSn 038273477 无关联商品集

根因：**多活动批量报名传错橱窗 ID**。12-01 17:51:31 运营一次 multiActivityBindItem 把 26 个 SKU（含 038273477）批量报入双12系列 10 个活动，请求携带的 itemScopeId=580747 是 **12-12 档期活动 261212442252 的"肉禽"橱窗**，不是 12-04 档期活动（261204442332）自己的。报名记录正常落库，橱窗关系却写到 12-12 活动橱窗名下 → 本活动中该 SKU 查不到商品集。代码缺陷：buildSingleBindItemRequest 把同一 itemScopeId 复制给每个活动（SubmissionServiceImpl.java:545），bindItemRequestCheck 只校验橱窗 ID 非空不校验归属（SubmissionChecker.java:221）。系统性证据：当天 5 笔问题报名（潘龙杰/王雨婷/杨静）及 12-03 徐知的报名传的全是 12-12 活动的橱窗（580747/580750/580751/580754/580770/580771）。影响面：双12系列 10 个活动共约 1100+ SKU 无橱窗关联（12-08/09/11 全军覆没各 158 个）。修复：12-03 18:21 起饶心仪批量失效+按本活动橱窗重报，038273477 已于 18:22:42 重新报入"肉禽"（580572，NORMAL）恢复；本活动尚余 48 个待重报。建议后端补橱窗归属校验 + 排查 B 端多活动报名的橱窗选择逻辑。

**新增**: wiki/traces/bind-cross-activity-scope.md
**更新**: index.md — Traces 节新增链接

---
## [2026-12-03] query | 门店发红包退款进度与售后单排查（荣湖城燕子 430621105063 / 水岸天际红姐 430111110479）

两门店先后咨询门店发红包未退/售后单。**售后单结论**：BWXD 门店发红包不走 `t_activity_tool_after_sale_record`（businessType 仅 BWXD_QB/BWXD_XDF），查无售后单正常，退款直接在原订单处理（第二次验证）。**时序规则（7 红包实测）**：券到期（tmAllToolsExqired）→ **+2 小时**营销侧发起（expire_log + toolRefundedFlag=2）→ **+约 1 天**交易侧落地 REFUND_TO_USER；退款等的是"券到期"而非"领取截止"。**三步定位**：toolRefundedFlag → expire_log → 交易子商品状态。荣湖城案例（12-02 查、12-03 复核）：7 个红包全部在流程内——11-23 两笔已退、11-25/11-29 复核确认落地、11-30 两笔（58.28 全未领全额退 + 66.24）12-02 晚按 +2h 精准发起、20.16 元那笔交易订单 CLOSED 未支付无需退款（redPacketStatus=3 + toolActivityId 空 = 未支付关闭）。水岸天际案例：红包 2127685388230770695 券 12-03 16:48 到期，退款当晚 ~18:48 发起，1 张未领（1.68 元）+ 未用部分，预计 12-04 到账。**注意**：t_red_packet 未领/未用金额在 ES 同步前（活动过期 6-7 天后）是默认值 0，真实领取情况看 activityRefundedAmount（=领取截止时未领部分）/refundNumber（=未领+未用）。

**新增**: wiki/traces/store-redpacket-refund-progress-check.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-28] query | t_sku_lowest_price_daily 是定时任务跑的吗（多久跑一次）

用户问 marketing-price 的 `t_sku_lowest_price_daily` 是否定时任务生成、频率多少。结论：**不是定时任务，是消息驱动**。写入唯一入口 = 消费 RocketMQ 主题 `PORTAL_PRODUCT_INFO_ETL`（`ProductInfoListener` → `LowestProductPriceServiceImpl.recordDiscountPrice` → `SkuLowestPriceSupport`）。每条商品消息针对该 SKU 重算券后价，按 `skuSn+dt+saleAreaId` 写当天记录：无则 insert（daily + journal 流水），有则比最低价更新（更低才改 lowest*，last*/availableTicket 随最新刷新、version+1）；`dt` 取计算当时业务日。故刷新节奏=消息频率，无固定周期；同一天内反复刷新。旁证：全模块 `recordDiscountPrice` 仅 `ProductInfoListener` 调用，Dubbo Facade 只暴露查询不暴露写入，且无 `@Scheduled`/ElasticJob/xxl/quartz 命中。上游生产端（商品门户 ETL）不在本仓库，marketing-price 及 demo 下 portal-common/promotion-datasyn/batch/task 均未找到该 topic 生产者 → 固定周期需查上游系统调度。

**新增**: wiki/traces/sku-lowest-price-daily-write-mechanism.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-27] query | TJHL 编辑实例报"人群和活动时间不匹配"（生产实例 355011）

生产编辑天降好礼实例 355011（activityCode 260104951997，模板 409）报 failed："人群：365天没买过可口可乐的活跃用户 和活动时间不匹配"。根因：人群有效期止 `2026-12-30 23:59:59`（`marketing_intelligence.t_crowd` id=48200）**比活动止早 1 天**。活动止经**动态时间漂移**（`dynamicTime.endTime` 2026-12-31 22:59:59 **+1 小时**）后为 `2026-12-31 23:59:59`；校验要求人群覆盖 `[max(活动起,现在), 活动止]`（活动已开始→起点取现在；终点硬要求）。对照：同批 48201（百事）有效期止 2026-12-31 23:59:59 → 通过；47860=12-31、47865/47982/47986/47997=2027、46970=2031 均通过。修复：把人群 48200 有效期止调到 ≥ 2026-12-31 23:59:59，或把活动止设到 ≤ 2026-12-30 23:59:59。

**新增**: wiki/traces/tjhl-edit-crowd-end-time-short.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-27] fix | 校正：人群时间校验的比较起点是 max(活动起, 现在),非原始活动起

用户反馈:测试环境编辑时,设"人群开始时间晚于活动开始时间"仍保存成功。校正上一条 trace 的口径——比较起点**不是**原始活动开始时间,而是 `max(活动开始时间, 当前时间)`(`CrowdDateRuleValidator.java:66` 把 startTime 替换为 now)。故**活动已开始**时,人群只须覆盖"现在→活动止",人群起只要 ≤ 现在即通过(预期行为);活动**未开始**时人群须覆盖整段活动期。若活动明确未开始仍通过,则为该人群未进校验集合(收集仅覆盖固定槽位;`getAllNodeByTypeWithNoHidden` 跳过隐藏/未开启节点;天降好礼只读第一个 TJHL_CONFIG 节点的 CROWD_DATE_CONFIG)。

**更新**: wiki/traces/tjhl-instance-crowd-time-check.md — 校正比较起点口径 + 补"高频误读"说明

---
## [2026-11-27] query | 天降好礼活动实例创建时的人群时间判断

查"marketing-activity 创建 TJHL 活动实例时人群时间如何判断"。结论：分两层，且创建/编辑有差异。**①通用人群有效期**（`CrowdDateRuleValidator`+`CrowdDateValidatorHandler`）：汇总准入/排除/抽奖/任务/任务V2/邀请有礼/TJHL 各类人群，去规则中心查详情后逐个判断——要求**人群生效期完全覆盖活动起止时间**（人群起 ≤ 活动起 且 人群止 ≥ 活动止），否则"人群和活动时间不匹配"；活动已开始时起点取当前时间。**②可用性差异**：handler 第4参 isCreate 即 `InstanceSaveRequest.isSave()`（新建默认 true、编辑 `editInstance()` 置 false），"编辑才校验、创建不校验"——编辑时人群 `isAvailable=false` 报"数据暂未加载完毕"，创建跳过。**③TJHL 日期配置校验**（`CrowdDateV2Validator`）：`CROWD_DATE_CONFIG` 入参须 3 元组，每个日期 key 须 `yyyyMMdd` 且**落在活动期内**，人群/奖品/概率不可空、优先级≥1、概率值只能是 0 或 100。`TjhlNodeManager.afterCreateNodeInstance` 只做 awardId 映射，非时间判断。

**新增**: wiki/traces/tjhl-instance-crowd-time-check.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-27] fix | 结论校正：251→434 系人工手动补标，非系统自动补

用户指出：11-27 档期标签由 251 涨到 434 **是其本人手动补进去的**，不是系统自动补齐。据此修正：**系统无自动补标能力**——加明细失败后不会自动重试，缺标只能靠人工手动补偿（Apollo 配置 itemId + 手动补偿任务）。已据此改 `wiki/traces/bid-tag-count-less-than-report.md`（去掉"系统在实时补标/数据在变"的表述）。其余结论（11-23 批量复审打爆标签服务分布式锁导致加明细失败）不变。

**更新**: wiki/traces/bid-tag-count-less-than-report.md — 校正"补标"表述

---
## [2026-11-27] query | 招商工具标签商品数少于报名数（续：11-28 档期 + 结论校正）

补查 11-28 档期（actInfoId 1584232，工具 2026112300160719698「湘中平价菜场福利券1128」）：标签 T2026112359435=428，报名去重 435 → 未进标签 7 个（同 11-27 档期机制）。**结论校正**：初版判"商品未同步到商品线"不成立——同一 skuSn(038272845) 在相邻档期 11-23 同一时刻加成功、在 11-27 档期直到 11-27 10:41 才补上，且缺失商品随后被补齐。真因是 **11-23 大批量复审通过打爆营销标签服务**：Track（marketing-activity-management）实测 11-23 14:00-15:00 有 196 条 `执行编辑标签规则操作, 获取分布式锁异常`（每 tagCode 一把锁被并发争抢超时），个别为"标签规则停用+发布成功不允许编辑"。失败即少加、无强一致自动补标。另发现 11-28 档期独立异常：报名表 813 行/435 商品（同 SKU 2~3 条完全重复），来自 11-27 上午 09:59-10:55 批量报名重复插入。观测到 11-27 档期标签由 251 补至 434——**系用户手动补偿补入，非系统自动**（说明系统不会自动补标，缺标需人工介入）。

**更新**: wiki/traces/bid-tag-count-less-than-report.md（重写结论+补 11-28 数据）
**更新**: index.md — 该 trace 摘要行

---
## [2026-11-27] query | 招商工具标签商品数少于报名数（平价菜场福利券 202609119033）

排查"招商 code 202609119033 某档期报名 436 商品、生成的营销工具 2026112300160719699「湘中平价菜场福利券1127」里商品标签只有 251 个"。结论：**报名 ≠ 进标签**。工具里的商品标签是在商品**复审通过那一刻逐个把 SKU 追加进去**的，追加前要求该 SKU 已在**商品线（促销活动商品库）**；不在则被跳过（招商侧 WARN「还没同步到商品线」）或抛异常（标签侧「商品标签-审核通过处理异常」），且**无可靠自动补偿**（自动补偿仅靠后续商品同步消息，手动补偿只处理 Apollo 显式配置的 itemId）。线上核实：档期 1584231（11-26~11-27）PASSED 报名 436，标签 tagCode T2026112359443 有效明细 251，差集 185 个均为 11-23 复审/更新（那时商品未进商品线）；同日 14:10~14:40 有 ~99 条 ERROR + WARN 实证；11-25 22:53 那批（商品已在商品线）成功批量进标签 ~203。建议短期对缺失商品核商品线状态后用补偿补标，长期做"最终一致+自动补标/生效前全量对账"。

**新增**: wiki/traces/bid-tag-count-less-than-report.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-26] query | xsyx.retry.server.host 配置用途（venue / task）

查 `xsyx.retry.server.host` 干啥用。结论：**xsyx-retry 分布式重试框架的客户端配置——重试服务端地址**；marketing-venue 与 marketing-task 都用 `@EnableXRetry` 接入该框架（group 分别 "marketing-venue" / "marketing-task"），故都读它。配置类 `XRetryProperties`(`@ConfigurationProperties(prefix="xsyx-retry")`，字段 group + server.host/port，host 默认 127.0.0.1) → 键 `xsyx-retry.server.host`（jar 里前缀是连字符）。用法：`@Retryable(retryStrategy=ONLY_REMOTE)` 的方法失败时不上本地重试，dispatch 到该 host 的服务端，服务端持久化后 callback 客户端重放（端点 /dispatch/v1、/callback/v1、/sync/version/v1）。实际使用点：venue `YqylV3DrawManager.draw`(YQYL3.0_Chain_Draw)、task `FinishedGradeServiceImpl.notify`(awardTrigger)、task `RetryDemoClient`。注意：task 另有自研 `@AsyncRetryable`(marketing-common) 与本配置无关。定位方法：反编译本地 m2 的 xsyx-retry-* jar。

**新增**: wiki/traces/xsyx-retry-server-host.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-25] impl | 提报系统"修改通知人"接口实现（megrez）

在 `marketing-megrez` 仓基于 `origin/master`(c8ba4f685) 拉出分支 **feature/submission-notifier-modify-interface** 并实现"修改通知人"接口。端点 `POST /activity/change/modifyNotifier`（同 `/tjhl/...`）。新增请求 DTO `NotifierModifyRequest`(submissionActivityId + notifierList)。链路：Controller → SubmissionServiceImpl(事务) → SubmissionChecker.modifyNotifierCheck(非空+活动存在/失效校验) → SubmissionSupport.modifyNotifier(读旧 ext→反序列化 ActivityExt→setNotifierList→`updateExtBySubmissionId` 仅更新 activityExt 列→addRecord)。新增操作场景枚举 `OperateSceneStatusEnum.UPDATE_NOTIFIER`。改动 6 文件 + 新增 1 文件。未 commit；未编译（Qoder 加密，需 IDE 内编译）。验证：git diff 干净、import 齐备、磁盘文件仍为 TSD 加密（编辑往返安全）。

**更新**: wiki/traces/submission-notifier-modify-interface.md — 追加"实现"小节

---
## [2026-11-25] query | 提报系统"修改通知人"接口入参分析

确认 30C 新增"修改通知人"接口需要哪些入参。结论：入参 = **活动标识 + 通知人列表**。通知人存于扩展表 `t_submission_activity_ext.activityExt`(JSON) 的 `notifierList`，元素 `NotifierInfo` 仅 `userId`+`userName` 两字段（userId 是 Kylin 用户 ID）。提出方设想的"活动+人名+userId"方向正确，但三处需调整：①通知人应是**列表**（覆盖式），不是单个；②活动标识建议传 `submissionActivityId`(Long)，扩展表按其关联，若只有 `activityCode` 需反查 ID；③**操作人不需前端传**，由 Kylin 登录态切面注入。实现要点：改通知人必须"读旧 ext→反序列化→set notifierList→序列化→按活动ID更新"，**禁止整段覆盖**（否则品牌白名单/人群规则等 ext 字段被冲掉，样板见 `SubmissionSupport.updatePrecreateActivity`）。该改动不影响下游（只影响 `SubmissionNotifierJob` 次日提醒），是否限状态/校验操作人为产品决策。

**新增**: wiki/traces/submission-notifier-modify-interface.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-24] query | 满赠活动是否判定赠品库存

结论：**不判定**。到店满赠(`GiftTicketDomainBuilder`)只校验优惠条件/赠品描述/赠品列表(≤6、不重复、skuSn/售价/赠送份数必填且≥1)，再用 `productQueryService.getProductsBySkuSns` 取赠品基础信息（CommonSkuSnDTO 无库存字段）；进货宝满赠(`RewardGiftTicketDomainBuilder`)只校验优惠条件/主商品/优惠阶梯。`checkGift` 是重复/冲突校验（同区域同时段已有满赠）。预冻结库存(StockClient)只用于单品促销/套餐/积分换购（reqDTO 取 promotionSingle 的 stockLimit/skusn），不含满赠赠品。

**新增**: wiki/traces/gift-activity-stock-check.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] query | t_sync_goods_info 售卖/展示时间字段来源

确认表里 `tmBuyStart/End`、`tmDisplayStart/End` 来源。结论：**非本系统产生，是回查源系统档期后镜像落库**。两条路径：①供应链(V3) `supplyGoodsInfo2Entity:317` 取 `supplyGoodsInfo.getScheduleInfo()`（ProductReportScheduleDto）的 tmBuy/tmDisplay 时间（`:384-389`），数据来自 `queryProductReportDetail`→`productReportQueryFacade`（供应链提报商品）；②商品线 `saleGoodsInfo2Entity:456` 取 `saleGoodsParam` 的 tmBuy/tmDisplay（`:479-482`），数据来自 `queryActivityProductDetailByEskuSns`→`itemSaleQueryFacade`（商品线 Redis）。时间值是消息到达时按 key 回查源系统的快照，非消息体携带。价格变更 topic 不碰时间。

**新增**: wiki/traces/goods-sale-time-field-source.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] trace | 038273254 改售卖时间未同步 — 未收到变更消息

运营在其他系统改 038273254 售卖时间后我方未同步。查：`t_sync_goods_info` 该行 `tmSmp=2026-11-18 16:50:01`（今天没动过）。Track 逐小时排查（10:00~14:30），按 skuSn `038273254` 只命中 18 条 `queryGoodsPageData` 搜索日志（10:17/10:31/10:36-10:38），按 spuSn `20261117110374101259613` 的 INFO/WARN/ERROR 全为 0，`待入库数据 038273254`=0，活动平台「商品变更」路径=0，megrez 同 skuSn/spuSn 也=0。同期 activity-management「待入库数据」日志每半小时数百~数千（消费者健康）。判定链路：收到消息必打入口 INFO(jsonMsg 含 spuSn)、写库必打「待入库数据」(含 skuSn)、丢弃必打 WARN(含 spuSn)——三类全无 → **消息没到活动管理中心**，非处理异常。原因指向源端未发/发到未订阅 topic。建议找改动系统确认发布 topic，并在 RocketMQ 查该 spuSn 消息。

**新增**: wiki/traces/goods-sale-time-change-not-received-38273254.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] trace | 售卖时间变更是否同步到 t_sync_goods_info

确认改售卖时间会不会同步。结论：消费端被动同步——写 `t_sync_goods_info` 的商品消息只有三条：①`SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC`（供应链提报变更，`syncSupplyGoodsData` 回查后写 tmBuy/tmDisplay 时间）②`MARKETING_ACTIVITY_PLATFORM_ITEM_OPERATE_TOPIC`（活动平台商品变更，`GoodsDataSyncImpl`→`syncSaleGoodsData`，同样带时间；DELETE_SKUSN 除外）③`ITEM_PRICE_CHANGE_TOPIC`（只改价格字段，**不带时间**）。时间值来自用 reportSpuSn/externalSkuSn 回查源系统的快照，消息一到即为最新。触发条件在源系统（供应链/商品平台），不在本仓库。`updateBySkuSnSelective` 含时间列（非空才更新），写库方法本身不打日志。

**新增**: wiki/traces/goods-sale-time-sync.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] trace | t_sync_goods_info 同步链路的日志埋点

确认写 `t_sync_goods_info` 时是否打日志。结论：消费/服务层会打，真正写库的 `saveGoodsData`（GoodsDataSyncManager.java:606，insert/update）**不打**。供应链同步路径：监听器 `SupplyGoodsDataSyncListener.onMessage:35` INFO 打原始 MQ 报文(jsonMsg)，`syncSupplyGoodsData:125` INFO 打「待入库数据，参数打印，syncGoodsInfo=…」（含 skuSn）；商品线路径 `syncSaleGoodsData:214` 同样打「待入库数据」；价格变更 `syncGoodsPriceChange` 只打 skuSn 不存在/重试(INFO)。丢弃路径为 WARN（:113/:119/:202），锁冲突 WARN，异常 ERROR。追同步轨迹按 `待入库数据` INFO 筛即可。

**新增**: wiki/traces/goods-sync-logging.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] trace | 招商选品 searchOnlineGoods 返回空 — skuSet 用错列 + 展示时间不匹配（038273254）

承接上一 trace，用户给 `POST /bidding/bid/invite/searchOnlineGoods` 的 curl（skuSet=["038273254"]，tmDisplay 11-23，bidInviteId 1107484）。链路：bidding `BidInviteItemServiceImpl.searchOnlineGoods` → `ExternalGoodsManager.queryScheduleItem`（含招商区域、includeVersion=V3）→ `GoodsClient` → 活动管理中心 `ActivityGoodsServiceImpl.queryGoodsPageData` → `SyncGoodsInfoMapper.xml` 作用 `t_sync_goods_info`。两处硬性不匹配：①`skuSet` 映射到 `sku`（总部SKU）列，而 038273254 是 skuSn（总部SKU=500942770），`sku='038273254'`=0、`skuSn='038273254'`=1；按 skuSn 搜应传 `skuSns`。②展示时间用"重叠"过滤，窗口 11-23，该商品展示期 11-20 不重叠（038273176 的 11-25 也不重叠）→ 被过滤。品类/区域/dataStatus/version 均满足，非数据权限。**修正**：改传 `skuSns` 或总部SKU，并把展示时间窗覆盖商品展示期。

**新增**: wiki/traces/search-online-goods-empty-38273254.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-23] trace | 按 SKU 查招商活动信息返回空 — 038273254 无报名记录（非数据权限）

饶心仪在「30G」搜商品，`038273254` 查不到（`038273176` 能查到），疑数据权限。查 Track 日志（traceId 6b03a1cd…，10:15:41）走 `BidInviteItemServiceImpl.queryItemActivityInfo`，入参 skuSns=[038273254,038273176]。看代码：该查询 SQL（`BidInviteItemMapper.xml:754`）**无任何数据权限过滤**，只过滤 `status='PASSED'` + `scheduleStartTime` 在区间内 + skuSn 命中；日志只打印入参和耗时、不打印结果。查线上库：`038273254` 在 `t_activity_bid_invite_item` 主表+history 均为 0 条（不限状态/日期）→ 从未报名任何招商活动；对照 `038273176` 有 14 条 PASSED，挂在她自建的两个新品频道活动「一口尝鲜」(202610128915)、「宝藏新品福利券」(202610223071)。**结论：不是数据权限，是 038273254 根本没进过招商报名。** 两商品都在 goods 同步表(V3)但提报表也无记录，038273176 的报名来自新品频道招商。

**新增**: wiki/traces/bid-item-activity-not-returned-38273254.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-20] fix | 超值换购修改优惠金额：收紧为仅生效中商品可改

按评审意见收紧状态规则：原实现允许 `FROZEN` 商品直接改金额（改完仍冻结、无声生效），语义不清且偏离需求。改为仅 `ACTIVE` 可改（内部冻结→改→解冻）；`FROZEN` 报错"请先解冻后再修改优惠金额"；`ANOMALOUS`/状态异常报错。改动 `MarketingGoodsServiceImpl#doUpdateTicketAmt`。

**更新**: wiki/synthesis/promotion-exchange-update-ticket-amt.md — 状态规则改为"仅生效中商品可改"

---

## [2026-11-19] trace | goodsSku 为空的下游影响（补充分析）

在上一 trace 基础上补查 `t_sync_goods_info.sku`（总部SKU，来源供应链回查 `getGoodsSku()`）的下游消费链路。落库后经 `ActivityDataSyncMapStruct.convertGoodsToEsData` 同步进 ES 索引 `t_sync_goods_info`。下游消费者：ES 商品筛选（`GoodsEsManager.buildBoolQueryBuilder:121`）、DB 活动商品查询（`ActivityItemQueryMapper.xml:77`）、仓库取消商品查询（`WarehouseCancelActivityGoodsInfoMapper.xml:47`）、列表展示字段（`ActivityItemManager.conventionalAssignment:473`）。**结论**：sku 为空不会报错、不影响入库（判重/更新走 skuSn，查询过滤条件判断的是入参而非库值）；仅导致①运营按"总部SKU"搜索时漏查该商品，②列表"总部SKU"列显示为空。影响不外溢到其它系统。

**更新**: wiki/traces/supply-chain-ops-sync-goods-sku-impact.md — 扩充"goodsSku 为空的影响"为下游链路+消费者表+结论
**更新**: index.md — 该 trace 描述补充下游影响

**线上核实（同 2026-11-19）**: 表在实例 488/polarDB 库 `marketing_activity_manage`。全表 383,061 行，`sku` NULL 仅 1 条、空串 0 条；唯一 NULL 为 id 142928「测试组合商品」`version=V2`（线下录入，非供应链 V3）。列 `sku` 可空非 NOT NULL、写入无兜底。结论修正：不是"永不为空"，而是"数据基本不为空 + 引用方式空安全"两层成立。

**整条链路（同 2026-11-19）**: 补查 sku 的全部引用——入口 4 个（活动商品查询页/商品统合查询页/兴站取消/招商选品列表），消费分两类：筛选类 4 处（ES `GoodsEsManager:121`、活动商品 `ActivityItemQueryMapper.xml:77`、仓库取消 `WarehouseCancelActivityGoodsInfoMapper.xml:47`、商品统合 `SyncGoodsInfoMapper.xml:393/380`，均以入参非空守卫）；展示类 6 处（`ActivityItemManager:473`、`ActivityItemQueryMapper.xml:114`、`ActivityItemServiceImpl:283`、`ActivityBiddingV2Manager:98`、`ExternalGoodsManager`→GoodsDTO、`Base_Column_List`）。全链路无 `getSku().` 解引用 → 不报错；空值只导致"按总部SKU搜不到 + 列表该列显示空"。`t_sync_goods_info` 全仓库仅本模块引用，无跨系统影响。

---

## [2026-11-19] implementation | 超值换购修改优惠金额接口落地

在 marketing-tool-activity + web-marketing-boss 两仓库同名分支 `feature/promotion-exchange-update-ticket-amt`（基于 origin/master）实现 `POST /marketing/toolActivity/promotionExchange/exchangeGoods/updateTicketAmt`，金额单位**元**。共 7 个文件：
- facade-api：新增 `MarketingGoodsUpdateTicketAmtRequest`（BigDecimal 元，`@DecimalMin 0.01` + `@Digits` 两位小数）；`MarketingGoodsFacade#updateTicketAmt`
- facade-impl：代理
- service 接口 + impl：核心逻辑（TValidation → 元转分 → 金额下限/上限校验 → 活动未开始校验 → 同锁 → 冻结/改DB/解冻），复用私有 `updateStatusFrozen`/`updateStatusUnfrozen`；仅 `ACTIVE` 可改，冻结/失效均报错
- dal：`ToolActivitySkuSnRelMapper#updateTicketAmt` + XML（驼峰列 `ticketAmt`/`toolActivityId`/`skuSn`）
- boss：`ToolActivityMarketingGoodsClient#updateTicketAmt` + Controller 接口

**注意**：本机 mvn 编译被既有根 pom 问题（flatten 插件 `${marketing-domain.version}` 未解析）阻塞，未编译验证，需 CI 编译；boss 依赖 `marketing-tool-activity.api.version` 当前 2.40.2-SNAPSHOT，需升级到含新接口的 facade-api 版本。

**更新**: wiki/synthesis/promotion-exchange-update-ticket-amt.md — 补实现要点、驼峰列名、发版依赖

**注意**: marketing-tool-activity 原 `shield_plan` 分支上的 `active.puml` 未提交改动已 stash（`stash@{0}`，message: active.puml WIP before promo-exchange-update-ticket-amt），需回到原分支后 `git stash pop` 恢复。

---

## [2026-11-17] technical-review | 超值换购活动未开始时修改优惠金额接口方案

Grill 确认方案：新增 `POST /marketing/toolActivity/promotionExchange/exchangeGoods/updateTicketAmt`，单商品 JSON 请求，1 步原子操作（内部冻结→改 ticketAmt→解冻）。复用现有 `updateStatus` 的缓存刷新机制，不新增缓存方法。活动时间校验由 `ToolActivityDTO.tmStart` 兜底。金额约束 ≥ 0.01 元。

**新增**: wiki/synthesis/promotion-exchange-update-ticket-amt.md — 完整技术方案（背景/接口设计/处理流程/改动清单/缓存一致性/影响评估）
**更新**: index.md — Synthesis 节新增链接

**调整（2026-11-19）**: 接口金额单位由分改为**元**（入参 `BigDecimal`，≥ 0.01、最多两位小数，`@DecimalMin`+`@Digits` 校验），内部经 `MoneyUtil.convertFromYuan()` 转分落库，DB 列 `ticket_amt` 仍以分存储。

---

## [2026-11-16] trace | SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC 消费方及 goodsSku 影响分析

查 topic `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC` 的消费方。结论：活动管理中心（`marketing-activity-management`）的 `SupplyGoodsDataSyncListener` 消费。消息结构 `OpsDataDTO` 只有 activityId/itemId/reportSpuSn 三个字段，无 `goodsSku`。处理流程只取 `reportSpuSn` 回查供应链系统取完整数据。**原 MQ 消息中的 goodsSku 为空无影响**——多余字段被忽略，真正落库的 goodsSku 来自供应链回查结果。

**新增**: wiki/traces/supply-chain-ops-sync-goods-sku-impact.md
**更新**: index.md — Traces 节新增链接

---
## [2026-11-10] technical-review | 提报活动通知发布报错：引用不存在的 BaseResultMap

通知人功能（commit `39ca1fae4`）发测试环境后 SyncScopeItemJob 报 `Result Maps collection does not contain value for SubmissionActivityMapper.BaseResultMap`。根因：新增的 `getByActivityDate`（SubmissionActivityMapper.xml:628）引用 `BaseResultMap`，但该 XML 是纯 resultType 风格、从未定义 resultMap（megrez 其它能引用 BaseResultMap 的 Mapper 都是先在各自 XML 里定义过）。MyBatis 对引用悬空的语句**挂起不报启动错**，运行期首次 mapper 语句解析时重扫挂起语句才抛异常——报错栈指向的同步 Job 是受害者不是肇事者。

影响面：挂起语句阻塞所有 mapper 语句解析，测试环境 megrez 全部 DB 访问陆续报同样错误（含通知 Job 自身 10 点必炸），重启无效。

修复：resultMap 改 resultType 指向 SubmissionActivity 实体，一行属性改动，已在工作区修改（未提交）。需重新打包发布后调活动列表接口冒烟验证。

**新增**: wiki/synthesis/submission-notifier-resultmap-error.md — 报错分析页
**更新**: index.md — Synthesis 节新增链接

---

## [2026-11-06] trace | 超值换购商品清单存储与缓存机制 — SKU 038070589 在工具内但 FROZEN

查工具 `2026110600158540120`「湘中超值换购1111」是否含 SKU 038070589：**在**（零食乳饮 Tab，sort=2，金额 1 元，库存 1000），但 **status=FROZEN**（14:29 加入，14:49 冻结；同 Tab 038263275 于 14:48:59 新入，疑似运营换品）。工具共 6 商品 4 Tab，11-11 当天场，非提报创建。

存储与缓存结论：商品清单在 `t_marketing_tool_activity_skusn_rel`（券库 162 按工具尾数分片），Redis key `MARKETING:GOODS:DETAIL:TOOL:{activityId}:{skuSn}` **无 TTL**，读路径 **无 DB 兜底**（缓存缺失=不生效）；服务层**无改金额接口**，改库存/排序只补丁缓存不回源。改金额安全路径 = 冻结态 SQL 改 DB（status='FROZEN' 守卫）→ 后台解冻重建缓存；禁止 ACTIVE 态直改、禁止 SQL 解冻。

**新增**: wiki/traces/promotion-exchange-goods-storage-cache.md
**更新**: index.md — Traces 节新增链接

---

## [2026-11-05] trace | SKU 在价格服务中的优惠/券使用查询

查询 SKU `038180284` 在 marketing-price 中的单品促销优惠。涉及三个数据源：`marketing_price`(polarDB 488) 的 `t_sku_lowest_price_daily/journal` 查到 `availableTicket` 含 ticketId、usedAmt、ticketType；`frxs_marketing_tool`(162) 的 `t_marketing_tool_activity` 查到 rightsType=PROMOTION；`t_marketing_tool_custom_rule` 确认无 crowdRule。代码分析确认分享场景（PRODUCT_PAGE_SHARE）的 ProductItemShareFilter 只移除有 crowdRule 的促销活动，该券不被过滤。

**新增**: wiki/traces/sku-price-service-coupon-query.md — 完整查询方法、过滤链分析、排查思路
**更新**: index.md — Traces 节新增链接

---

## [2026-11-05] docs | 补充定时通知接口文档到 wiki

在 [[wiki/synthesis/submission-notifier-schedule]] 中补充接口文档章节：
- NotifierInfo DTO、ActivityInfoRequest/ActivityExt 新增 notifierList 字段
- REST API：POST /save、/submit、/temporarySubmit 入参扩展
- REST API：GET detail 出参含 notifierList
- Dubbo Facade：SubmissionExternalFacade.create() 外部创建入口
- SubmissionNotifierJob ElasticJob 配置和执行逻辑
- MQ 消息体格式、消息模板
- 数据流全貌图

---

## [2026-11-04] implementation | 提报活动通知人企微提醒功能

在 marketing-megrez 分支 `feature/submission-notifier-schedule` 实现通知人定时提醒功能：
- **NotifierInfo DTO** — userId + userName，选人组件解析为 Kylin UID
- **ActivityExt/ActivityInfoRequest** — 新增 notifierList 字段，存入 `t_submission_activity_ext.activityExt` JSON
- **SubmissionNotifierProducer** — 发 MQ 到 `MARKETING_NOTIFICATION_MSG_TOPIC`，复用 marketing-batch 企微通道
- **SubmissionNotifierJob** — ElasticJob，cron `0 0 10 * * ?`，查明天活动+有通知人→逐人发 MQ
- **兜底逻辑** — 提交时若>10:00且活动日期=明天，立即发送（不依赖定时任务）
- 通知人列表在 JSON 字段存储，零新表零新 Mapper

**新增 4 个文件，修改 4 个文件**。commit `39ca1fae4`

---

## [2026-11-04] trace | 门店发红包退单后不退券 — 红包显示已使用不退回

门店"兴盛优选十里天池佳佳免费送货上门"（430104112733）反馈：给顾客发了一个1.68元满减红包，顾客已使用，但订单退款后红包仍显示"已使用"。排查结论：

1. **订单尚未退款** — 顾客大米订单（261101001101099072962373）交易状态仍为 PAID/INITIALIZED，并未发生退款，红包显示已使用正常
2. **即使退款也不退券** — 该券 `ticketIsRefund=NO`，红包类券走 NonTicketRefundDomain，退券永远返回 false，退款只退现金实付不退券优惠

**新增**: wiki/traces/store-redpacket-not-return-after-refund.md — 排查过程与结论
**更新**: index.md — Traces 节新增链接

## [2026-11-04] domain-model | 提报活动企微通知人定时提醒

Grill 确认需求：marketing-megrez 创建提报活动时使用选人组件录入通知人（企微UserID）；每个活动是单日活动，在活动日期前一天 10:00 通过企微应用消息发送通知（消息卡片含活动信息，可跳转详情页）。通知人和审批流无关，独立管理。当天 10:00 前创建的明天活动也纳入通知范围。活动改期/取消不额外通知，发送失败只记日志。一步到位交付。

**新增**: wiki/synthesis/submission-notifier-schedule.md — 领域模型（NotificationTask 实体/状态机/定时任务流程/企微消息模板/影响分析）
**更新**: index.md — Synthesis 节新增链接

---

## [2026-10-26] synthesis | 多活动商品池批量搜索方案

Grill 确认方案：在 `/goods/search` 基础上新增多活动批量搜索，宽松交集语义。所有活动必须同区域，取覆盖所有活动日期的窗口 `[最早-1天, 最晚]` 传入 `tmDisplayStart/End`，调一次 `queryGoodsPageData` 完成搜索，分页不受影响。规则校验由报名阶段处理。`POST /goods/search/multiActivity`。

**新增**: wiki/synthesis/multi-activity-goods-search.md
**更新**: index.md — Synthesis 节新增链接

## [2026-10-22] synthesis | 反查多活动共同报名商品方案

Grill 确认方案：运营选中最多 20 个提报活动，反查**在所有活动中都报名**的 SKU 交集。SQL `GROUP BY skuSn HAVING COUNT = N`，排除已删除商品（sortSeq != -1），`searchReportInfo` 批量补名称和主图（查不到的 SKU 打 WARN 日志忽略）。活动 ID 不存在时报参数错误，不校验活动状态。返回 skuSn + skuName + primaryImages（新建轻量 DTO），不分页。`POST /activity/query/commonBindedItems`，放在 `ActivityChangeController`。

**新增**: wiki/synthesis/common-binded-items-query.md
**更新**: index.md — Synthesis 节新增链接

## [2026-10-22] synthesis | 跨活动橱窗结构一致性查询接口

30C 需求：B端需要快速判断多个提报活动的橱窗结构是否一致。新接口 `POST /activity/manager/scope/consistent`：入参活动ID列表，批量查 `t_submission_activity_item_scope` 后按 scopeName+scopeLevel 提取特征签名，集合比较。一致时仅返 `consistent:true`，不一致时返 false + 每活动完整橱窗详情。只读无锁。已编译通过。

**新增**: wiki/synthesis/scope-consistent-query.md
**更新**: index.md — Synthesis 节新增链接

## [2026-10-22] query | 30C 提报提交时 itemScopeList 落库位置

查 30C 提报活动提交（创建/编辑）时请求 `ActivityInfoRequest.itemScopeList` 的存储位置。结论：存 megrez 库 **`t_submission_activity_item_scope`**（提报活动橱窗表），由 `SubmissionSupport.createActivity()`/`updateActivity()`（:254/:287）→ `saveSecondItemScopeByAct()`（SubmissionItemScopeServiceImpl.java:126）写入，全删全插、`scopeLevel` 固定二级；单品类型（DAN_PQ/DAN_CX/DAN_SJYH）跳过不存。一级橱窗由 `batchCreateFirstItemScope()` 自动生成，不来自该字段。30C 拍档活动与普通提报共用同一创建链路。

**新增**: wiki/traces/submission-item-scope-storage.md
**更新**: index.md — Traces 节新增链接

## [2026-10-20] synthesis | 提报活动多活动批量报名接口（30C）

需求：30C 在现有「报名」基础上支持多活动批量报名。现有入口 `POST /activity/change/bindItem` 一次只能操作一个提报活动（活动 ID + 橱窗 ID + 一批 SKU），多活动只能前端循环，重复查商品、走规则校验、建兴站单品活动。已确认：所有活动共用同一批 SKU、仅普通报名、活动 ≤20 / SKU ≤500、活动之间错误隔离。新增 `POST /activity/change/multiActivityBindItem`，并做三层性能治理：①商品信息整个请求只查一次；②新增 `BindItemLocalCache`（ThreadLocal，仅多活动入口开启），缓存促销 SKU 查询、黑名单规则引擎、品牌白名单校验，未开启时原链路零影响；③兴站商品绑定异步化——主流程只绑主商品，兴站五要素/四要素由 `XzItemBindAsyncHandler` 本地线程池补绑，失败由每 10 分钟的 `InitXzItemMakeUpJob` 兜底；同时把 `getXzItemInfos` 的逐主站 SKU 查询改为兴站 SKU 并集分片批量查询（单活动最多 500 次降为 1~2 次）。逐活动仍复用原锁 key、独立事务、原校验与落库逻辑，单活动失败不影响其他。已通过 Maven 全模块编译。

**新增**: wiki/synthesis/multi-activity-bind-item.md
**更新**: index.md — Synthesis 节新增链接；删除错误的招商域方案页
**代码**: marketing-megrez 分支 `feature/multi-activity-bind-item`（未提交）

## [2026-10-20] trace | 提报活动"接收"接口（doReceive）逻辑

查 30C 提报活动页面"接收"按钮对应的 `POST /megrez/activity/change/doReceive`。逻辑：校验 activityIds 非空且活动未失效（无角色/状态/重复校验）→ 在事务内把当前登录人写入 `t_submission_activity_handler.receiveUserId/receiveUserName` → 写一条场景为"活动接收"的操作记录。不改业务状态、不建券、不发 MQ；列表和导出的"是否接收"由 receiveUserId 是否有值推导。重复点击会覆盖接收人。注意与营销玩法域建工具后发的 `MARKETING_SUBMISSION_RECEIVE_ACTIVITY_TOPIC` 接收 MQ 是两条独立链路。

**新增**: wiki/traces/submission-activity-receive.md
**更新**: index.md — Traces 节新增链接

## [2026-10-15] trace | 零食会员日满减券每用户限 2 张 — 退单后优惠不回来

用户 17573202190 当天 3 笔旺仔复原乳（SKU 500829523）：前 2 笔各用 15 元满减券（103.5→88.5、108→93）后取消退款，第 3 笔 108 元无券可用（ticketAmt=0）。根因：活动「满减促销湖南湘中零食会员日-1015」（2026101400155459574）`t_marketing_tool_custom_rule` ruleCode=2/16 配置 `userIssuedLimitAmount=2`，每用户当天限发 2 张；前 2 笔已发满额度，且购买券 `ticketIsRefund=NO` 退单只退现金不发券/不回补额度。符合活动规则，非故障。

**新增**: wiki/traces/snack-member-day-full-reduction-limit.md
**更新**: index.md — Traces 节新增链接

## [2026-10-14] query | 零食果饮日 4 个 SKU 追加出资失败排查

追加出资活动 `261012361485`（零食果饮日）4 个 SKU（037874075/038231665/038207933/038248608）无出资。日志（marketing-megrez）确认 10-12 11:15 唐敏慧对 submissionId 1560552 发起 3 次 `appendActivityFundDetail`，参数含这 4 个 SKU（VENDOR 100%），但从未落库：fund_info.tmSmp 停在 10-10 创建时、updateUsername 仍为创建人毛亚迪、bidding/工具侧均无追加落库日志、无 ERROR。根因：追加发生在商品绑定（temporaryBindItem 11:15:52 / item 落库 11:16）**之前**，排重校验要求追加 SKU 已在活动商品列表 ⇒ 校验拦截直接返回。商品已绑定，重试追加即可。

**更新**: wiki/traces/submission-fund-detail-query.md — 补充追加出资失败排查方法与根因

## [2026-10-14] query | 提报活动出资明细查询

查活动code `261012361485`（零食果饮日，DUO_PQ，区域101）出资明细。出资数据存在招商库 `marketing_bid_invite` 的 `t_marketing_fund_info`/`t_marketing_fund_detail`（按 submission 活动 id + instanceType='SUBMISSION' 关联），fundType=GOODS_RATE_BEARER。75 个 SKU：50 个 VENDOR 100%，25 个 XBSQ_SPYYB 100%。注意活动 code 可能漏位（261012361485 vs 261012361850 并存），查不到先 LIKE 确认。

**新增**: wiki/traces/submission-fund-detail-query.md — 出资明细查询链路
**更新**: index.md — Traces 节新增链接

## [2026-10-10] trace | 招商实例有玩法 vs 只有营销工具的判别

查"招商创建过程中，有玩法活动的招商实例 vs 只有营销工具的招商实例"由哪段代码决定。结论：判别点在 **marketing-activity 的 `BiddingInstanceServiceImpl.createAndActive()`**（不在招商侧）——总是先 createTool 创建营销工具，随后 `getBusinessType()` 取策略，仅当档期配置了"会场领券（VENUE_RECEIVE_TICKET）+ 大促限时限量（DCXSXL）"时返回 XSXL、策略非空才创建并激活玩法活动实例（`XsxlInstanceCreater` → `instanceService.saveInstance`）；否则 strategy==null 只留工具。数据来源为 `t_bid_invite_act_info_biz_instance.instanceInfo`（优惠方式实例 JSON）。注意 `activityTag`（活动关联标识）与"是否建玩法实例"（优惠配置决定）是两个不同维度。

**新增**: wiki/traces/bid-instance-play-vs-tool.md
**更新**: index.md — Traces 节新增链接

## [2026-10-08] implementation | 批量复审优化已发测试环境，验证效果良好

marketing-megrez 分支 `feature/batch-second-check-optimization`（commit 1cccb2b28）：兴站读取合并 + 标签移出主事务，已发布测试环境，批量复审超时问题验证有效。耗时日志落点：`【提报平台】内务复核通过耗时`（含 activityIds 数量与耗时）。上线前需 CI 编译，并回归单个复审（N=1）与临时变更回调路径（两者复用同一 `haSecondCheckPass`）。

**更新**: wiki/synthesis/batch-second-check-optimization.md — 4.2.1 补充测试验证；index.md — 摘要已同步

## [2026-10-08] trace | 门店发红包售后单记录核查

核查门店"和美星城AD区果妈兴盛优选免费送货上门"（430103105508 / 66880002729361 / 邓钟）发红包售后单。结论：
1. **查不到售后单是正常的** — BWXD 渠道退款不走 `t_activity_tool_after_sale_record`，在 `t_activity_expire_log` + 交易原订单直接退款。
2. 该门店 t_red_packet 共 40 笔已支付红包（2516.64 元），31 笔有退款记录、9 笔全额领用无需退款。
3. **疑点**：订单 261001009101081351290753（红包 2105478091324825607，165 元）营销侧已发退款（127.5 元，toolRefundedFlag=2），交易侧仍 PAID/INITIALIZED 未退款。**后续确认是已知原因**：交易与银行系统轧差导致其退款无法处理，无需继续追查。

**新增**: wiki/traces/store-redpacket-after-sale-record-review.md
**更新**: index.md — Traces 节新增链接

## [2026-10-07] requirements | 优化批量复审需求文档

新增 [[wiki/synthesis/batch-second-check-optimization|batch-second-check-optimization]]：提报系统 `haSecondCheckPass` 批量复审 >20 个活动超时。根因：整条链路在单事务 + `SECOND_CHECK_LOCK_KEY` 长持锁内逐活动串行处理，热点为 `createSkuSnTag`（逐多品活动同步 Dubbo 建标签，单次超时 15s）与 `batchCreateXzSingleActivity`（逐活动多次外部 RPC）。方案：主事务瘦身只留状态更新/橱窗绑定/记录，标签与兴站创建移出事务异步化（可重试、最终一致），校验层改批量查询。

**更新**: index.md — Synthesis 节新增链接

## [2026-10-07] requirements | 修订方案二为"事务内并行"

应讨论要求重写 batch-second-check-optimization 方案二：改为"两个热点不移出事务、事务内并行"。评估结论——可行但必须拆开执行：子线程不继承 Spring 事务，标签 DB 写（updateExt/updateTagCode）必须留在主事务；兴站 `directCreateXzSingleActivity` 已是 `REQUIRES_NEW` 独立事务（且共享 `transactionTemplate` 可变传播级别是并发雷，并行前必修）；锁与连接仍长占，仅作过渡。

**更新**: wiki/synthesis/batch-second-check-optimization.md — 4.2 方案二重写

## [2026-10-07] requirements | 核实方案三：MktTagFacade 不支持批量创建

核实结论：`MktTagFacade` 创建类方法仅 `createTag`（单条）与 `createTagWithRequestId`（幂等单条），全代码库无批量创建方法；本场景每活动一个不同标签，单条请求无法覆盖。方案三依赖下游新增批量 Facade（跨系统改造），从备选方案移除。

**更新**: wiki/synthesis/batch-second-check-optimization.md — 4.3 方案三改为"核实后不可行"

---

## [2026-10-07] implementation | 批量复审优化落地于 marketing-megrez 分支 feature/batch-second-check-optimization

在 marketing-megrez 仓库实现方案2（兴站合并读取 + 标签移出事务）：
1. `FourFactorSupport.batchCreateXzSingleActivity` 预取式重写：出资/主站商品按活动维度一次、兴站五要素/四要素/白名单仓按省区各一次，外部 RPC 由 6N 次降为常数次；新增 `doCreateXzSingleActivity`，`queryAndBuildCreateXzSingleActivityDTO` 拆 7/8 参重载。原单活动入口 `createXzSingleActivity` 未动。
2. `SubmissionServiceImpl.haSecondCheckPass`：`createSkuSnTag` 移出主事务到事务提交后同步执行（外部 RPC 不再占 DB 连接、标签失败不回滚复审结果）；分布式锁仍覆盖该方法，异步化留待后续。

**注**：本机构建无法验证（m2 缺 SNAPSHOT、nexus 不可达、根 pom 有既有配置问题），改动经人工逐段复查未编译，需 CI 验证。

**更新**: wiki/synthesis/batch-second-check-optimization.md — 4.2.1 实施状态；index.md — 摘要已同步

---

## [2026-10-07] requirements | 删除"事务内并行"方案二，改写为合并读取+标签异步

应讨论要求：删掉 batch-second-check-optimization 原方案二（事务内并行，用户认为过复杂），重写为"兴站合并读取 + 标签后置异步（推荐）"。核心：`createXzSingleActivity` 循环内本为批量接口（queryFundInfoResultMap / queryActivityProductInfoMap / getXzSkuSnMapByMainSkuSn 入参均是 List/Set）却逐活动调用，改为循环外各查一次将 RPC 降为常数次；`createTag` 单条 RPC（方案三已证无法批量）移至事务后线程池/MQ 异步，失败任务表兜底。零并发代码、事务边界不变。

**更新**: wiki/synthesis/batch-second-check-optimization.md — 方案二整节重写

---

## [2026-09-28] technical-review | 招商商品报名批量化改造技术方案

新增 [[wiki/synthesis/bid-batch-optimization|bid-batch-optimization]]，覆盖两个新接口：
1. `searchBidDateListV2` — 多 SKU 活动日期查询（支持最多 100 个 SKU 批量查可报名档期，平铺返回）
2. `batchBidV2` — 按 SKU 独立指定档期报名（每个 SKU 各自定义 actInfoIds，逐 SKU 独立校验/执行/报错）

**更新**: index.md — Synthesis 节新增链接

---

## [2026-07-15] trace | 非供应商出资比例校验规则

排查"参数错误 非供应商出资比例不能小于1"校验原因。根因：`marketing-bidding` 的 `MarketingFundManager.checkFundDetailParam()` 中，非 VENDOR 出资方（总部/省区/百万兴店等）的出资比例必须 ≥ 1%。供应商可以为 0 以支持"全部由平台承担"的场景。

**新增**: wiki/traces/non-vendor-fund-ratio-validation.md — 校验规则与排查路径
**更新**: index.md — Traces 节新增链接

## [2026-07-13] trace | 会场领券招商动态时段过期导致工具创建失败

排查招商 `202607110362`（平价菜场福利券）未生成营销玩法 code 的原因。招商已 ACTIVE、商品已报名通过（PASSED），但 `ToolActivityCreateJob` 定时任务尝试创建工具时失败。根因：招商配置了 DYNAMIC 动态开始时间，第一个发券时段（08:00-09:00）在商品审核通过后已过期，系统将开始时间推到当前（13:01），导致开始时间 > 结束时间，资金系统校验不通过（FE19851006329）。第二个正常时段也被阻塞。运营需在 BOSS 后台删除过期时段后重试。

**新增**: wiki/traces/venue-receive-ticket-create-failed.md — 排查过程与结论
**更新**: index.md — Traces 节新增链接

## [2026-07-11] trace | 招商系统列表数据权限过滤导致看不到自己创建的活动

排查饶心仪看不到自己创建的招商活动"平价菜场福利券"（code: 202607110362）。日志因会话过期无法查询，通过数据库和代码确认根因：`BidInviteServiceImpl.list()` 方法中 Kylin 数据权限按 `businessSubType` 过滤，饶心仪有 `SUBMISSION` 权限但没有 `AFFORDABLE_GROCERY_STORE`（平价菜场）权限，导致列表查不到。而 `create()` 方法不校验 Kylin 权限，所以能创建但看不到。

**新增**: wiki/traces/bid-invite-data-permission-filter.md — 排查过程与结论
**更新**: index.md — Traces 节新增链接

## [2026-07-08] query | 提报系统导出活动接口实现

查提报系统导出活动的接口实现细节。提供同步导出（`/submission/activity/export`）和异步导出（`/asyncExport`）两种模式，数据来自 marketing-activity 的 Dubbo 服务，生成 4 个 Sheet（活动信息/商品信息/供应商出资/真心实意活动），导出数量上限受 Apollo 配置 `exportQuantityLimit` 控制。

**新增**: wiki/traces/submission-export.md — 导出活动接口实现 trace（控制器/查询/Sheet 组装/异步导出）

**更新**: index.md — Traces 节新增链接

## [2026-07-02] trace | queryPassedItemPage 返回的 scheduleStartDate 字段来源

日志显示招商 `202412310887`（湘中--23点爆款）的 `scheduleStartDate: "2026-07-03"`。查源码确认：

- `scheduleStartTime`/`scheduleEndTime` 来自 `t_activity_bid_invite_activity_information` 表（datetime 字段）
- `scheduleStartDate`/`scheduleEndDate` 由 Java 代码 `BidInviteServiceImpl.handleOneAndSetScheduleDate()` 计算得出
- 非 OTHER 业务主类型（如 MARKETING_CHANNEL）：`scheduleStartDate = scheduleEndDate = scheduleEndTime` 的日期
- OTHER 类型：按 `scheduleStartType` 分 DYNAMIC（次日）和 NORMAL（当天），结束日期取 scheduleEndTime 当天

**新增**: wiki/traces/schedule-start-date-source.md
**更新**: index.md — Traces 节新增链接

## [2026-06-29] query | 按 SKU 查提报活动及营销工具 ID

SKU `037994327`，查 6 月 28 日使用了哪个优惠。先从提报表 `t_submission_activity_item` 找到该 SKU 报名了 2 个活动："0.2元-B025"（DAN_CX，唐鸥报名）和"兴盛囤货日"（CG，刘佳报名）。再从玩法系统 `t_activity_submission_ext` 找到对应的营销工具 ID（20 个，10 ACTIVATED + 10 FREEZE）。核心结论：SKU 在 6 月 28 日参与的主要是 0.2 元立减促销（PRICE 工具），兴盛囤货日（CG）仍在 WAIT_CREATE 未建券。

**新增**: wiki/traces/sku-submission-tool-mapping.md — 按 SKU 查提报活动及对应营销工具 ID 的完整查询流程
**更新**: index.md — Traces 节新增链接

## [2026-06-27] feature | SHYL 活动配置录入校验

在 `SHYLConfigComponent` 新增活动保存时的配置校验逻辑（`marketing-activity/.../flow/component/config/SHYLConfigComponent.java`）：

1. **SKU 重复校验** — 收集所有重复 `skuSn` 后一次性提示
2. **SKU 存在性校验** — 调 `PromotionClient.queryActivityProductBasicInfo()` 批量校验 SKU 是否真实存在（复用 `CardConfigComponent` 模式）
3. **单品券类型校验** — 用 `RightsSubTypeEnum`（`SINGLE_PRICE`/`SINGLE_COUPON`/`SINGLE_DISCOUNT`/`PROMOTION_SINGLE`）替代错误的 `ticketScene` 判断
4. **SKU 一致性校验** — 用 `queryToolActivityDetail()` 获取 `skuSnStr` 替代 `queryActivityMapByDB()` 的空字段

所有错误一次性收集后抛出。

**更新**: wiki/concepts/收货有礼.md — 活动配置校验规则节

## [2026-06-26] trace | 门店发红包退款全链路追踪

门店"东城惠民驿站"两笔门店发红包未退回，查不到售后单号。全链路追踪覆盖 xsyx-million-coupon → marketing-batch → 交易系统 三个系统。关键发现：

- `expiredActivityMinSec` 生产配置为 -120（2小时延迟），非代码默认 -40
- `createToolChannel=BWXD` 走 `directToolExpiredAfterSales()`，不写 `t_activity_tool_after_sale_record` 表，不发售后单号
- 第1笔（5元）已于 06-25 16:31 自动退款成功，第2笔（25元）预计 17:48 处理

**新增**: wiki/traces/store-redpacket-refund-full-flow.md
**更新**: index.md — Traces 节新增链接

## [2026-06-25] technical-review | 追加出资批量性能优化需求

从代码全链路追查 `appendActivityFundDetail` 性能瓶颈。根因：工具已创建分支中按 rowIndex 逐行循环调用，N=1000 时约 5000 次 Dubbo RPC，O(N²) 的数据写入量。下游 `appendBearerAndFunds` 实际已支持批量，注释"工具侧不支持批量追加"与代码不符。

**优化方向**：去循环 + 移出 saveSubmissionFund，从 O(N²)→O(1)。

**新增**: wiki/synthesis/append-fund-batch-optimization.md — 完整优化需求文档（背景/根因/方案/效果预估/风险/测试要点）
**更新**: index.md — Synthesis 节新增 append-fund-batch-optimization 链接

## [2026-06-23] query | 通过手机号查用户订单

用户手机号 19297315221，通过 coupon_query(phone) → 提取 certificateIdUse 作为订单ID → order_query(orderId) 查到订单详情。该用户 userId `568810001168196651`，微信名"用户5221"，2026-06-16 产生多笔未支付已关闭订单（主要在湖南宁乡娟兰商店买多力玉米油，湖北松滋买了粽子礼盒），所有订单均未付款，券状态 USED_FAIL。

**新增**: wiki/traces/order-lookup-by-phone.md — 手机号查订单查询方法

## [2026-06-18] knowledge | N件Y折 工具结构及用户优惠限购说明

排查营销工具ID `2026061700144152648`（N件Y折）中"用户优惠限购=1"的含义。通过代码确认：该字段表示每个用户在**整个活动周期内**最多可享受1次折扣，由 Redis 计数器跟踪。

**结构**：discountItemList（折扣阶梯，1~3级）、maxAmount（每单最高优惠，0不限）、userIssuedLimitAmount（用户总限购）。
**限购逻辑**：UserStatsSupport.isOutOfLimit() 查 Redis key `TOOL_ACTIVITY_USER_STATS:{activityId}:{userId}` 判断是否超限。

**新增**: wiki/concepts/n-piece-y-discount.md — N件Y折完整说明

## [2026-06-15] refactor | SHYL queryFirstOrderCoupon 改为按子单查

queryFirstOrderCoupon 入参去掉 skuSn，SubOrderReq 只保留 subOrderId。查询链路从 batchQueryByUserAndSku(userId, skuSnList) 改为 batchQueryBySubOrders(subOrderIds)，直接按 sub_order_id IN 批量查 t_shyl_order_record。

**修改 5 个文件：**
- SubOrderReq.java — 删除 skuSn 字段
- ShylOrderRecordMapper.java — 新增 batchQueryBySubOrders
- ShylOrderRecordMapper.xml — 新增对应 SQL
- ShylOrderManager.java — 新增 batchQueryBySubOrders
- ShylServiceImpl.java — 重写 queryFirstOrderCoupon 查询逻辑

**更新**: wiki/synthesis/shyl-technical-plan.md — SubOrderReq 定义和序列图
**更新**: wiki/concepts/收货有礼.md — 入参说明

---

## [2026-06-15] synthesis | 同类型满减排序修复方案

撰写修复技术方案：AbstractPromotionTicket 新增 getActualApplicableAmount(orderAmount) 方法，FullReductionTicket 覆写为按订单金额遍历阶梯返回实际命中面额，AbstractPromotionSelectorPromotion 排序中替换 getMaxAmount。

修改 3 个文件（algorithm-sdk），不改 getMaxAmount() 既有语义，其他子类默认用 getMaxAmount() 不受影响。

**新增**: wiki/synthesis/full-reduction-sorting-fix.md

## [2026-06-15] troubleshooting | 满减促销面额小的反而被选中

用户反馈两个满减工具（农副农资/农资农副）同时适用一个品，预期 49-3 胜出，实际返回 49-2。

**根因**：`AbstractPromotionSelectorPromotion.pickTicketAndItems()` 排序使用 `getMaxAmount()`（全阶梯最大面额），两券最高阶梯都是 79-5（500），tiebreaker 降级到 ticketId → 先创建的农副农资（含 49-2 阶梯）胜出。

**涉及代码**：FullReductionTicket.getMaxAmount() → 取 orderStep 最后一个元素（面额最大阶梯），不考虑当前购物车金额。

**更新**: wiki/traces/full-reduction-competing-selection.md

## [2026-06-15] query | 同品类满减促销择优规则

查 marketing-ticket-query 推荐购物车接口：一个品同时适用两个满减促销（49-3/49-2），哪个胜出。

结论：49-3 胜出。排序规则：面额大的先用 → 门槛小的先用 → 先创建的先用。49-3 面额更大，排前面先挑走商品，49-2 无商品可用。

涉及关键代码：AbstractPromotionSelectorPromotion.java:71-85（domain 层排序）、AbstractPromotionTicketSelector.java:21-39（算法 SDK 层排序）。

**新增**: wiki/traces/full-reduction-competing-selection.md

## [2026-06-12] technical-review | 收货有礼（SHYL）技术方案

根据已收集的文档信息和现有知识库，按 DGCP 六步范式输出 SHYL 技术方案。涉及 7 个系统，核心在 marketing-venue 新增 shyl 领域模块（MQ 消费/落库/发券/接口），新建 t_shyl_order_record 表，依赖 ReliableClaimV1Facade 发券。

**新增**: wiki/synthesis/shyl-technical-plan.md — SHYL 完整技术方案（背景/领域分析/概念设计/技术设计/影响评估/实施计划）
**更新**: index.md — Synthesis 节新增 shyl-technical-plan 链接

## [2026-06-13] impl-phase2 | SHYL 阶段2实施（Service + MQ + Facade）

创建 19 个文件，覆盖 Service、3 个 MQ Consumer、Dubbo Facade 及 DTO。

**新增文件：**

| 模块 | 文件 | 说明 |
|------|------|------|
| service-impl | `shyl/dto/PaySuccessDTO.java` | 支付 MQ 消息体 |
| service-impl | `shyl/dto/ConfirmReceiveDTO.java` | 确认收货 MQ 消息体（嵌套结构） |
| service-impl | `shyl/dto/AfterSalesDTO.java` | 售后 MQ 消息体 |
| service-impl | `shyl/ShylService.java` | 领域服务接口（3 MQ + 2 查询） |
| service-impl | `shyl/impl/ShylServiceImpl.java` | 服务实现（支付占坑/收货发券/售后释放） |
| service-impl | `shyl/mq/ShylPaySuccessConsumer.java` | PAYMENT_ORDER_PAID_SYNC_TOPIC |
| service-impl | `shyl/mq/ShylConfirmReceiveConsumer.java` | TRADE_MARKETING_FINISHED_ORDER_TOPIC |
| service-impl | `shyl/mq/ShylAfterSalesConsumer.java` | REFUND_MARKETING_AFTERSALE_DECR_AWARD_SYNC_TOPIC |
| facade-api | `api/facade/ShylFacade.java` | Dubbo 接口（2 个查询方法） |
| facade-api | `api/request/shyl/*` | 4 个请求 DTO（FirstOrderCouponRequest 等） |
| facade-api | `api/result/shyl/*` | 5 个结果 DTO（OrderCouponResult 等） |
| facade-impl | `ShylFacadeImpl.java` | @DubboService 实现 |

**Phase 1 补充修改：**
- `t_shyl_order_record` 添加 `quantity` 列（发券张数快照）
- `ShylOrderRecord` 实体添加 `quantity` 字段
- `ShylActivityManager` 添加 `findActiveShylActivityBySku` 方法
- `ShylService` 添加 `queryFirstOrderCoupon` / `queryCouponList` 方法

**注意：** 查询接口的面额和商品信息依赖工具查询客户端，当前为基础实现，待后续集成。

## [2026-06-13] impl-phase1 | SHYL 阶段1实施（DAL + Manager 基础设施）

创建 10 个文件于 `marketing-venue` 项目，覆盖 t_shyl_order_record 表结构和 5 个 Manager。

| # | 文件 | 说明 |
|---|------|------|
| 1 | `.../sql/create_shyl_order_record.sql` | DDL 建表（13列 + uk_user_sku_activity + 2索引） |
| 2 | `.../entity/ShylOrderRecord.java` | 实体（extends AbstractSuperEntity） |
| 3 | `.../mapper/ShylOrderRecordMapper.java` | Mapper 接口（insertOrUpdate + 7个方法） |
| 4 | `.../mapper/ShylOrderRecordMapper.xml` | SQL 映射（ON DUPLICATE KEY UPDATE） |
| 5 | `.../shyl/config/ShylConfig.java` | Apollo 配置（extends AbstractCustomerProperties） |
| 6 | `.../shyl/dto/ShylActivityConfig.java` | 活动配置 DTO |
| 7 | `.../shyl/manager/ShylCacheManager.java` | 分布式锁管理（复用 MktRedisLocker） |
| 8 | `.../shyl/manager/ShylActivityManager.java` | 活动管理（extends AbstractActivityNodeManager） |
| 9 | `.../shyl/manager/ShylOrderManager.java` | 订单记录管理（封装 Mapper） |
| 10 | `.../shyl/manager/ShylIssueManager.java` | 发券管理（调用 TicketIssuedClient） |

**审计列冲突解决：** `create_time`/`update_time` → `tmCreate`/`tmSmp`（匹配现有约定）

## [2026-06-12] technical-review-fix | SHYL 架构评审修复 + 售后 MQ topic 更正

1. 应用架构评审 9 项修复：SQL 补充 issue_status、补充辅助索引、pay/confirm/售后 三个时序图修正、requestId 格式修复、userId 来源说明、发券失败分支、活动提前终止策略、删除定时补偿任务检查项

## [2026-06-12] synthesize-shyl-simplify | SHYL 方案简化（Redis + 数据表精简）

基于架构师简化审查，按用户确认执行：

1. **Redis 精简**：删除 `shyl:issued:sku` 发券去重 Set、删除 `shyl:processed` 已处理标记、保留分布式锁（3种→1种）
2. **数据表精简**：删除 `request_id`、`order_time`、`confirm_time` 三个字段，同步更新 SQL INSERT/UPDATE 语句
3. 同步更新所有涉及时序图和流程图的相关步骤（确认收货去 Redis 校验、售后去 Redis 清理、支付成功去 processed 标记）
4. 上线检查清单移除 Redis 标记项

**更新**: wiki/synthesis/shyl-technical-plan.md — Redis 精简 + 数据表精简
2. 根据代码确认售后 MQ topic 为 `REFUND_MARKETING_AFTERSALE_DECR_AWARD_SYNC_TOPIC`（原 `ORDER_AFTER_SALES_TOPIC` 有误），同步更新时序图（按 orderId 查多条记录后循环处理）

**更新**: wiki/synthesis/shyl-technical-plan.md — 9 项修复 + 售后 MQ topic 修正

## [2026-06-11] rule | CodeGraph 搜索盲区：字符串字面量需用 Grep 兜底

MQ topic `SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC` 首次用 CodeGraph 未命中，后用 Grep 在 marketing-activity-management 找到。根因：CodeGraph 只索引符号，不索引注解中的字符串字面量。CLAUDE.md Type1 Query 第3条已更新：CodeGraph 查不到时兜底用 Grep。此经验也归档为 trace 页面。

**新增**: wiki/traces/codegraph-grep-fallback.md — CodeGraph 搜索盲区说明
**更新**: CLAUDE.md Type1 Query 第3条 — 增加 Grep 兜底规则

## [2026-06-11] knowledge | 收货有礼（SHYL）玩法需求记录

新增"收货有礼"（SHYL）玩法需求。用户在收货后，根据 skuSn 上的新品标发放同品券，每 skuSn 限发一次，每次固定张数。marketing-activity 创建 SHYL 类型活动，marketing-venue 以 shyl 领域实现。

**新增**: wiki/entities/shou-huo-you-li.md — 收货有礼玩法说明及系统实现
**更新**: index.md — 新增 shou-huo-you-li 链接

## [2026-06-11] query | activityTypeDesc 字段来源

`activity/flow/instance/list` 接口返回值中 `activityTypeDesc` 不来自任何数据库表，来自 `ActivityType` 枚举的硬编码中文描述。数据库 `TActivityInstance` 表只存 `activity_type` 代码（如 `B_TO_C_NEW_USER`），Java 层通过 `getTypeByValue()` 查枚举取 `getDesc()` 赋给 `activityTypeDesc`。

**新增**: wiki/traces/activity-type-desc-source.md — 枚举转换链路说明

## [2026-06-08] query | 从日志查询用户所属门店和运营区域

用户 `568810001122396884` 是否领取今日天降好礼奖品。营销库无用户-门店映射，通过 Track 日志搜索 marketing-venue 中该 userId 的请求，从订单 MQ 消息（XdPointsOrderListener/YqylSecondOrderNewListener）提取到门店信息：浏阳大鸡头村林建店（storeId: 66880000057810），运营区域 101002（湘中）。查抽奖表无记录，结论：用户今天未领取天降好礼。

**新增**: wiki/traces/user-store-from-logs.md — 从 Track 日志查用户门店和运营区域的方法

## [2026-06-08] query | CG 常规活动 WAIT_CREATE 实例排查（260605143855）

排查提报活动 `260605143855`（鲜粽抢先享）复审通过后未创建营销工具的原因。确认 `hasSearchTerms=0` 导致 `businessStatus=WAIT_CREATE`，CG 活动无搜推词不会创建 Instance 和营销工具。在 megrez 后台添加搜推词即可触发创建。

## [2026-06-08] query | TJHL 日志排查方法沉淀

排查用户 15675152524（userId: 568810000613275789）的天降好礼券问题。关键发现：
- **Track 日志要查 WARN 级别**，TJHL 业务异常大多在 WARN 而非 ERROR
- 该用户命中多个 TJHL 活动的"无配置奖品"
- **应用名参数用 `["marketing-venue"]` 而非 `businessLine-95:marketing-venue`**

**新增**: wiki/traces/tjhl-troubleshooting.md — TJHL 日志排查方法
**更新**: wiki/traces/user-store-from-logs.md — 补充查日志需覆盖所有级别的说明

**新增**: wiki/traces/cg-wait-create-instance.md — CG 常规活动 WAIT_CREATE 实例排查

## [2026-06-09] query | getSupportTemplateList 接口 id 字段来源

排查 `/activity/flow/template/getSupportTemplateList` 返回结果中 `id` 字段的数据库来源。结论：来自 `t_activity_business_type` 表（通过 `ActivityBusinessTypeMapper.getList()` 查询），而非 `t_activity_template`。

**新增**: wiki/traces/template-support-list-id-source.md — id 字段来源 trace
**新增**: /pitfalls.md — 踩坑记录（独立归档），记录本次判断失误和经验
**更新**: index.md — 新增"元信息"节，链接到踩坑记录

## [2026-06-08] query | 线上/线下商品定义与兴站跟随逻辑

从商品类型枚举（`SubmissionItemTypeEnum`/`BidInviteItemTypeEnum`）和数据库 `itemType` 字段确认：**线下商品 = XZ（兴站商品）**，**线上商品 = MAIN（主站商品）**。兴站自动跟随主站的条件：复审通过 + 单品活动(DAN_PQ/DAN_CX) + 区域灰度 + 商品出资校验。CG 等非单品活动不满足入口条件，只能通过补偿 MQ 机制（XzItemMakeUpImpl）补建。同时核实活动 `260608152098` 已创建 12 个营销工具并激活。

**新增**: wiki/traces/online-offline-xz-definition.md — 线上/线下商品定义与兴站跟随逻辑

## [2026-06-03] trace | conflictTicketId 字段说明

购物车推荐接口返回值中 `conflictTicketId` 字段的含义和冲突判断逻辑。参考：[[wiki/traces/conflict-ticket-id]]

## [2026-05-18] init | 初始化 wiki 结构

按照 Karpathy LLM Wiki 模式初始化目录结构。参考文档：[[raw/karpathy-llm-wiki]]

## [2026-05-18] ingest | 批量导入记忆库内容

从旧项目记忆库 `C:\Users\pc\.claude\projects\D--projects-claude-marketingKnowledge\memory\` 批量导入所有知识。

### 导入内容

**Personal（个人知识）**:
- wiki/synthesis/用户画像 — 用户档案/沟通风格/协作偏好
- wiki/concepts/DGCP领域图谱计算范式 — 六步范式方法论
- wiki/concepts/领域关系模型 — 关系即对象
- wiki/concepts/招选搭投 — 招商-选品-搭建-投放框架
- wiki/concepts/领域驱动设计实践 — 架构原则/编码规范
- wiki/synthesis/电商领域划分 — 四大核心领域
- wiki/synthesis/当前工作方向 — 重构/鼎划算/AI

**Entities（系统实体）**:
- marketing-tool-activity — 工具活动生命周期（建券/激活/冻结/失效）
- marketing-issued-ticket — 电子券发放落库
- marketing-ticket-query — 查券/算价（购物车算价+我的券）
- marketing-price — 商品券后价展示
- marketing-tool-ticket — 锁券/核销/退券
- web-marketing-boss — 运营后台 REST API
- marketing-megrez — 招商提报系统

**Concepts（业务概念）**:
- 优惠叠加规则、截单时间、电子券类型体系

**Comparisons（对比分析）**:
- 营销查询三驾马车对比、退券vs锁券对比

**Synthesis（综合）**:
- 营销工具全链路全景

### 来源文件

来自旧项目记忆库的 15 个 markdown 文件（5 个个人档案 + 10 个项目技术文档），现已全部转入 wiki 结构并建立交叉引用。

## [2026-05-18] query | 退券流程深度讨论

讨论要点：
- 退券不是恢复原券，而是原券不变+发新券
- 订单"已售后"状态不影响退券逻辑——校验只看券本身和活动状态，订单状态由售后系统在上游拦截
- canBeRefund() 领域层 vs refundVerify() 全局层的两层校验设计意图
- 三种领域类型的时间校验差异（普通券查 tmExpire、兴币不查时间）
- 幂等场景：MQ 重复消息由流水表拦截

**更新**: wiki/entities/marketing-tool-ticket.md — 补充"订单状态与退券无关"说明、退券失败分类表

## [2026-05-18] query | 满赠售后处理流程

从源码查证满赠（超值换购/免费菜/超值抢/到店满赠）在售后场景中退赠品的完整逻辑。

关键发现：
- 退赠品不是自动跟随主品，而是通过**门槛校验**（剩余门槛金额 vs 活动门槛）决定去留
- 四种满赠各有独立的 ExchangeAfterSaleHandler 实现
- GiftAfterSaleHandler 支持每满元阶梯计算，超出部分才需退回
- 资格校验（API）和实际退券（MQ）是两条独立流程
- 退券后通过 UnLockTicketHandler 回滚库存

**新增**: wiki/synthesis/满赠售后处理.md — 完整记录满赠售后处理逻辑

## [2026-05-18] query | 营销资金出资体系

从代码跨 4 个项目（megrez/tool-activity/issued-ticket/tool-ticket）查证出资体系全貌。

关键发现：
- 出资模式有三种: ALL_SAME / NOT_ALL_SAME / GOODS_RATE_BEARER
- 承担方类型（ActivityBearerType）决定谁实际支付券成本，5 种模式
- 资金全链路：提报保存出资配置 → 活动激活冻结资金 → 发券记录出资方 → 核销按比例承担 → 退券资金增资
- 外部依赖两个资金系统（bidding + funds）
- "104 账户"（营销资金账户）走预算计划流程，其他走 ChargeFacade 冻结/增资

**新增**: wiki/synthesis/营销资金出资体系.md — 完整出资架构
**更新**: wiki/entities/marketing-megrez.md — 出资体系补充出资模式/判定逻辑/资金键值

## [2026-05-18] design | 新人券工具设计

按 DGCP 六步范式设计新人券（NEW_USER_COUPON，typeNo=21）工具类型。

关键设计决策：
- 定位为**券类型**（区别于已有的 NEW_USER_PRICE 促销类型），需发放、用户可见可选
- rootType=SINGLE，与单品券同层互斥，系统择优
- 以**领取时**的新人身份为准，使用时不重复校验
- R12 新增 newUserCrowdConfig 配置（newUserDayLimit, restrictFirstOrder）
- 增发 NewUserIndexBuilder / NewUserExtBuilder
- algorithm-sdk 新增 V21NewUserCouponManager
- 建议平台全额出资

**新增**: wiki/synthesis/新人券工具设计.md

## [2026-05-18] ingest | marketing-bidding 招商出资服务

从 `BidInviteItemController.java` 学习招商出资服务的 Controller 层。

关键发现：
- marketing-bidding 与 marketing-megrez 是**两个独立系统**：megrez 管提报流程，bidding 管商品报名/审批/出资
- 基路径 `/bid/invite`，涵盖四大类端点：商品查询、报名操作（含批量）、取消申请（UME审批流）、审批（初审/复审/拒绝/监察拒绝）
- 区域BOSS数据权限通过 KylinManager 控制
- `/cancelBid`（撤销报名）已禁用
- 所有审批端点复用同一个 `bidInviteItemService.approve()`，通过 operationType 区分

**新增**: wiki/entities/marketing-bidding.md — 招商出资服务实体页
**更新**: wiki/entities/marketing-megrez.md — 补充与 bidding 的分工说明

## [2026-05-18] ingest | marketing-activity-management 活动管理中心

从 `ActivityFacade.java` 入口出发，梳理 12 个 Facade 的完整能力。

关键发现：
- **编排层定位**：不直接管理数据，协调 megrez（提报）+ bidding（招商）+ tool-activity（工具）
- 12 个 Facade 覆盖：活动创建/状态管理、招商报名、商品查询、标签管理、活动策划、权益管理、兴店活动、白名单品牌、导购回调
- 核心作者 huangxuwei，多个功能域由不同作者维护
- V2 方法名（expireV2/freezeV2）说明经历了接口迭代
- 整合了价格往期和履约成本数据的"商品统合查询"是运营选品的关键数据支撑

**新增**: wiki/entities/marketing-activity-management.md — 活动管理中心实体页

## [2026-05-18] ingest | 个人深度思考资料批量导入

从 `D:\projects\claude\marketingKnowledge\兴盛\` 批量导入个人深度思考资料（含 30+ markdown 文件和多张图片）。

### 导入内容

**新建页面（10 个）**:

**Concepts**:
- 营销系统模型重构 — 工具即库存/发放独立/招选搭投落地（整合自 5 篇系统解决之道文档）
- 营销玩法 — 玩法=任务+发放的三元组模型，玩法对照表
- 营销预算设计 — 预算独立领域/预算池/混合出资方案
- 指标累加系统设计 — 共享指标+用户指标双领域设计模式
- 圈选系统设计 — 圈选输入/规则/输出，数据爆炸问题

**Synthesis**:
- 消费者运营 — 拉新/留存/转化/复购/推荐五大目标
- 购物车与结算页设计 — CartContext / SettlementContext 领域设计
- 省钱卡领域建模 — 卡模板/卡实例/投放三大核心域

**Comparisons**:
- [[wiki/comparisons/兴盛vs拼多多模式对比]] — 自营 vs 商家平台模式差异分析

**更新页面（3 个）**:
- [[wiki/concepts/DGCP领域图谱计算范式]] — 补充哲学深度/四要素/范式对比
- [[wiki/concepts/领域驱动设计实践]] — 补充四步建模法/五步通用流程/减法哲学/系统成长观
- 招选搭投 — 补充各环节详述/现状问题/新版设计视角

### 来源文件

来自 `兴盛/` 目录的全部 markdown 文件，已复制到 `raw/模型思考/`、`raw/电商/`、`raw/招选搭投AI/`、`raw/工作/` 下作为不可变来源。

## [2026-05-18] refactor | 三大领域划分

按业务领域对营销系统进行分组归档。

**新增**:
- [[wiki/concepts/营销工具域]] — 电子券全生命周期管理（5个系统）
- [[wiki/concepts/营销玩法域]] — C端玩法交互与奖品发放（4个系统）
- [[wiki/concepts/招商提报域]] — 商品招商/出资/活动编排（4个系统）

**更新**: 全部14个实体页添加"所属领域"标识；index.md 按领域分组。

### 领域定义

| 领域 | 包含系统 | 核心数据 |
|------|---------|---------|
| 营销工具域 | tool-activity, issued-ticket, ticket-query, price, tool-ticket | 电子券 |
| 营销玩法域 | activity, venue, draw-engine, issue-award | 玩法实例、奖品记录 |
| 招商提报域 | megrez, bidding, activity-management, funds-facade-api | 招商活动、预算计划 |
| 跨域 | web-marketing-boss | — |

## [2026-05-18] ingest | marketing-issue-award 营销活动奖品发放工程

从 `ReliableClaimV1Facade.java`（核心入口）和其实现链学习。

关键发现：
- 入口只有一个方法 `reliableClaim()`，核心开关是 `awardInfo.syncIssue`
- **同步模式**：扣库存 → 发放（策略模式按奖品类型分发） → 记录 → 失败回滚
- **异步模式**：校验 → 幂等 → 保存请求记录 → 线程池异步处理（旧版兜底）
- 17 种奖品类型（TICKET/X_COIN/CASH/PACKAGE 等），各有不同发放策略
- 幂等：异步模式通过 DB unique key（DuplicateKeyException）实现
- 注意：`ReliableClaimV1Facade.java` 本身被 TSD 加密不可读，但从 impl 和 service 层推断出完整流程

**新增**: wiki/entities/marketing-issue-award.md — 营销活动奖品发放工程实体页

## [2026-05-18] ingest | marketing-draw-engine 营销抽兑奖系统

从 `LotteryFacade.java` 学习营销抽兑奖系统的两个核心接口。

关键发现：
- `draw()` — 抽奖流程：活动准入检查 → 抽奖算法 → 兑奖（支持灰度异步）
- `claim()` — 直接发奖流程：获取配置 → 校验/扣减机会 → 保存奖品单 → 兑奖
- draw 走算法抽奖（多个奖品），claim 指定奖品直接发放（只能一个奖品）
- 两个接口都通过 `@Idempotent` + `requestId` 保证幂等
- 兑奖统一走 `drawActivityService.claim()`，底层与 marketing-tool-activity 等系统联动

**新增**: wiki/entities/marketing-draw-engine.md — 营销抽兑奖系统实体页

## [2026-05-18] ingest | marketing-venue 营销会场

从 facade-api 和 service-impl 源码学习营销会场项目，梳理 42 个玩法模块。

关键发现：
- marketing-venue 是 C 端玩法交互展示服务，承接 marketing-activity 的玩法实例
- 42 个玩法按业务分 9 大类：抽奖游戏、分享助力、天降惊喜、新客、签到、下单返、门店工具、外部支付、节日活动
- 每个玩法独立 service 包 + Facade 接口
- 最近活跃的玩法：zxsy(2025-05)、xbxdf(2025-05)、tjhl(2026-04)、cms(2026-04)

**新增**: 
- [[wiki/entities/marketing-venue]] — 营销会场实体页，含全量玩法概要及最后编辑时间

## [2026-05-25] query | 抽兑奖入口查询

从源码查证抽兑奖入口的三个层次（Dubbo Facade → 上游调用方 → C端用户触点）。

关键发现：
- draw-engine 实际暴露 4 个 Facade（LotteryFacade / AwardFacade / AwardPoolFacade / ChanceFacade），之前 wiki 只记录了 LotteryFacade 的 draw/claim
- LotteryFacade 完整方法包括 C端核心（draw/claim/openLottery/participateDraw）、查询（8 个方法）、B端管理（saveDraw/editDraw 等）
- AwardFacade 管奖品/奖池 CRUD，ChanceFacade 管抽奖机会，AwardPoolFacade 管奖池配置
- C端触点分布在 marketing-venue 的 42 个玩法中，底层统一调 draw-engine

**更新**: wiki/entities/marketing-draw-engine.md — 补充 Facade 接口清单全貌（4 个 Facade）

## [2026-05-18] ingest | marketing-activity Boss 流程编排入口 Facade

从 `ActivityBossFlowInstanceFacade.java`、`ActivityBossFlowTemplateFacade.java` 和 `ActivityFlowFacade.java` 三个入口学习。

关键发现：
- `marketing-activity` 与 `marketing-tool-activity` 是两个独立项目。`marketing-activity` 是最早的营销系统单体，分离后未清理旧代码
- 三个 Facade 分两类：BOSS 端（Instance + Template）和 **C 端**（ActivityFlowFacade — 实例查询/事件接收/奖品信息，走缓存，给会场调用）
- Dubbo 配置 version=1.0.0, timeout=60s, retries=0
- `web-marketing-boss` 的 Integration 层封装调用：`ActivityInstanceClient.save()` → `activityBossFlowInstanceFacade.save()`

**新增**: 
- [[wiki/entities/marketing-activity]] — 营销玩法系统实体页，含三大 Facade 详情

## [2026-05-20] query | 复审同步到 marketing-activity 链路

从源码查证营销提报活动（marketing-megrez）复审通过后同步到 marketing-activity 的完整链路。

关键发现：
- 复审完成更新 `t_submission_activity` 的三个字段：`secondCheckFlag=1`、`secondCheckUserId`、`secondCheckUserName`
- 主流同步走 MQ 异步（`MARKETING_SUBMISSION_ACTIVITY_CHANGE_TOPIC`），由 `SubmissionActivityChangeListener` 消费
- 复审通过后 marketing-activity 依次执行：创建玩法实例、创建工具、激活活动（触发资金冻结）
- 兴站四要素旁路走 activity-management，不经过 MQ
- `syncSubmission()` RPC 接口定义了但未被调用

**更新**: 
- wiki/entities/marketing-megrez.md — 补充复审同步流程、同步链路图、表字段说明
- wiki/entities/marketing-activity.md — 补充提报活动同步消费端（MQ 监听器、分发策略、SECOND_CHECK 流程）

## [2026-05-20] query | 天降好礼（TJHL）全链路梳理

从招商提报系统出发，完整梳理天降好礼（TJHL）穿越 8 个系统的全链路流程，并记录涉及的所有数据库表。

关键发现：
- TJHL 在 megrez 中无独立活动类型，通过 URL 前缀 `/tjhl/` + 创建渠道 `BIDDING` 区分
- 复审通过后走 MQ 同步到 marketing-activity 创建玩法实例
- 工具激活触发资金预算冻结（marketing-funds）
- marketing-venue 的 TjhlFacade 提供三个 C 端接口：receive/issue/awardRecommend
- 支持三个版本：老版本（按人群+日期抽奖）、v3/v5（智能推荐）、v6（人群日期优化）
- TJHL 在 activity-management 编排层中仅有占位实现，实际激活不走编排层
- marketing-venue 的 TJHL 模块无专用数据库表，依赖 Redis + ES + 下游系统持久化
- 全链路涉及约 50+ 张数据库表

**新增**: wiki/traces/tjhl-full-flow.md — 天降好礼全链路 trace，含阶段分析/数据流图/全量表清单
**更新**: index.md — 新增 traces 索引

## [2026-05-20] structure | 新增 traces 问题追踪目录

新增跨域问题追踪内容形式，记录排查线索如何穿过多个系统。

**新增目录**: `wiki/traces/`

**新增页面**:
- [[wiki/traces/budget-activation-timeout]] — 资金计划激活超时（营销工具域→招商提报域→外部资金系统）
- [[wiki/traces/submission-sync-to-activity]] — 提报复审同步到营销活动（招商提报域→营销玩法域）

**更新**: index.md — 新增 Traces 索引节

## [2026-05-20] query | 资金系统超时导致计划激活失败

从源码查证"激活营销资金计划失败"的根本原因。

关键发现：
- 根因：`FundClient` 中 `MarketingAccountFacade` 的 Dubbo timeout 仅 **3000ms**，资金系统冻结操作耗时超过 3 秒
- `ChargeFacade` 同为资金系统调用，timeout 配置为 **6000ms**，可作为对标参考
- 调用链：`activeBudgetPlan()` → `ActiveBudgetProcessor.execute()` → `fundClient.activityAccount()` → `MarketingAccountFacade`
- `ActiveBudgetProcessor` 中 `chargeResult=false` 时静默吞异常（代码缺陷）
- 错误码：`BUDGET_ACTIVE_ERR`（347-020-003）= "计划激活失败"
- 紧急修复：将 `MarketingAccountFacade` timeout 从 3000ms 提升到 6000ms+

**更新**: 暂无 — 属排查记录，不涉及 wiki 知识变更，仅在原始源码中标注

## [2026-05-25] query | 奖品发放异步保证机制

从源码查证异步发放保证"一定成功"的三层设计。

关键发现：
- **先落库再异步**：`saveRequestRecord()` 在 `timeProcess()` 之前执行，DB 写成功即返回"保存成功"
- **DB 唯一键幂等**：`requestId + channel` 联合唯一键防重，不受 Redis 宕机影响
- **三层保证体系**：DB 保存（同步）→ 线程池+MQ（异步）→ INIT/PROCESSED 状态标记（可补偿）
- 同步模式走 `SynchronousCallRequestProcess.doSycnProcess()`，异步兜底走 `AbstractAutoSaveRequestProcess.doProcess()`
- 异步下发最终靠 `FissionManage` 裂变 → `MessageQueueManage` 发送 MQ

**新增**: wiki/traces/async-award-guarantee.md — 完整 trace，含源码标注/流程图/三层保证体系/补偿机制
**更新**: wiki/entities/marketing-issue-award.md — 异步流程精简，添加 wikilink 指向 trace

## [2026-05-18] ingest | marketing-funds-facade-api 营销资金预算 Facade

从 `marketing-funds/marketing-funds-facade-api` 学习 7 个 Facade 接口及全部 Request/Result DTO。

关键发现：
- 7 个 Facade 覆盖预算申请人/审核人/组织配置、预算计划全生命周期、工具申请单流程、券核销与退款
- BudgetPlanFacade 管理预算计划从创建→审核→激活→增资的完整链路
- BudgetToolRequestNoteFacade 处理工具申请单→审核→生成预算计划的流程
- 与营销资金出资体系联动：activeBudgetPlan(冻结)→useTicket(核销)→increaseBudget(退券增资)

**新增**: wiki/entities/marketing-funds-facade-api.md — 营销资金预算 Facade 实体页
**引用**: wiki/synthesis/营销资金出资体系.md — 补充 funds-facade 调用细节

## [2026-05-25] technical-review | 查券 NPE 技术方案

用户提供生产报错堆栈（`buildToolTicketDetailResults:258` NPE），分析后出具技术方案：

### 分析结果

- **根因（两处）**：ES 查询层 `activityDTO.getTmStart()` 在活动不存在时 NPE → 返回空 PageList；`buildToolTicketDetailResults` 层对 null list 无防御，for 循环 NPE
- **触发场景**：调用方传入不存在的工具活动 ID（数据不一致/缓存过期/并发延迟）
- **修改方案**：两处各加一个防御性 null 检查
- **风险**：低，纯新增判断，不修改既有逻辑

**新增**: wiki/synthesis/ticket-query-npe-analysis.md — 完整技术方案（背景/根因/方案/影响评估）
**更新**: CLAUDE.md — 新增 Technical Review 工作流：先出方案等确认，确认后归档到 synthesis

## [2026-06-06] query | 提报活动到营销工具ID映射查询

通过 Track 日志，从提报活动编码 `260607155716` 出发，沿 marketing-megrez → marketing-activity 链路找到对应的营销工具 ID（4 个：2026060600143787863/7864/7419/7865）。

关键发现：
- 工具 ID 记录在 **marketing-activity**（玩法系统）而非 marketing-tool-activity
- `submissionAutoCreateToolJob` 在二审通过后约 3 分钟自动执行建券
- `SubmissionReceiveDto` 中包含 `toolActivityId` 和 `submissionCode` 的映射关系
- 一个提报活动可能对应多个工具（按商品维度）
- 用户名 "提报自动化" 表示系统自动创建

**新增**: wiki/traces/submission-to-tool-mapping.md — 完整查询方法和链路说明

## [2026-06-06] knowledge | marketing-activity 数据库为 frxs_marketing_node

marketing-activity 项目对应的数据库是 `frxs_marketing_node`（营销基础领域，实例 ID 150），不是 `frxs_marketing_activity`。提报活动的工具 ID 映射存储在 `t_activity_submission_ext.activityExt` JSON 的 `toolActivityId` 字段中。

**更新**: wiki/entities/marketing-activity.md — 补充数据库信息
**更新**: wiki/traces/submission-to-tool-mapping.md — 补充数据库查询方式（3 步法）

## [2026-06-06] knowledge | 券表分片算法及 8 库 4 组映射

券表 `t_marketing_tool_ticket_{N}` 的分片算法（源码：marketing-issued-ticket `ComplexTicketTableShardingAlgorithm` / `ComplexTicketDatabaseShardingAlgorithm`）：
- **表分片**: `ticketId[11:17]` → `substring(3,6)` → `% 128`
- **库分片**: `ticketId[11:17]` → `substring(0,3)` → `% 8`
- 8 个物理库通过 DMS 分 4 组接入：coupon-0-1(162)、coupon-2-3(149)、coupon-4-5(148)、coupon-6-7(147)

**更新**: wiki/entities/marketing-issued-ticket.md — 补充分片算法和库映射表

## [2026-06-06] query | 通过 ticketId 反查券分库分表位置

用分片算法将两个 ticketId 反向定位到具体库表并确认存在：
- `202606060029999857093403882` → frxs_marketing_tool_7.t_marketing_tool_ticket_89（实例 147）
- `202606060029998187093262650` → frxs_marketing_tool_7.t_marketing_tool_ticket_50（实例 147）

**踩坑**: 第一个 ticket 我手算分片时报了 85（正确是 50），原因是心算 `substring(11,17)` 时数错字符位置。教训：分片计算必须用代码/工具，不要心算字符串偏移。

**更新**: wiki/entities/marketing-issued-ticket.md — 补充已验证实例表和"心算易错"警示

## [2026-06-06] query | CG 常规活动 WAIT_CREATE 状态分析

生产排查：CG 类型活动复审通过后卡在 marketing-activity 的 WAIT_CREATE 状态。根因是 `CgImpl.processSecondAudit()` 需要搜推词才能创建 HOT_WORLD 类型的 Instance，无搜推词则设 WAIT_CREATE 不动。解决方式：给活动加搜推词触发 SEARCH_TERMS_CHANGE MQ。

**新增**: wiki/traces/cg-wait-create.md — CG 活动 WAIT_CREATE 状态分析

## [2026-05-28] feature | 按SKU查询活动接口

30C导出Sheet2对标需求，B端按SKU查活动的 REST API 设计与实现。

### 设计
- 接收多SKU（上限100）、分页、日期/区域/活动类型筛选
- 响应27个字段，跨6个数据源编排

### 实现
- 主SQL JOIN t_submission_activity_item + t_submission_activity
- 活动扩展JSON → ActivityExtUtils 反序列化
- 商品信息 → GoodsSearchManager 批量查询
- 橱窗信息 → ItemScopeQuerySupport 按 submissionId 查询 scope_relation
- 出资信息 → MarketingFundManager 按 submissionId 查询基金信息
- 状态中文名 → BusinessStatusEnum 枚举（不依赖字典表）

### 踩坑
- `secondSaleRegionName` 不是数据库字段，需通过 SecondSaleRegionManager 解析
- `skuSn` 未在 buildResult 中设值导致响应为空
- SubmissionActivityExtMapper 预存编译错误（List<Eget...）
- 活动状态中文名不要依赖字典表，用 BusinessStatusEnum.getDesc()

**新增**: wiki/traces/sku-query-activity.md — 按SKU查询活动接口 trace

## [2026-05-25] query | drawId 生成机制

从源码查证 draw-engine 中 drawId 的生成方式。

关键发现：
- drawId 本质是 `t_activity_base_info` 表的 `activityId`，由 MySQL 自增主键生成
- 生成链路：B端 `saveDrawV2()` → `DrawActivityServiceImpl.saveV2()` → `ActivityBaseInfoServiceImpl.save()` → `mapper.insert()`
- 实体类标注 `@TableId(type = IdType.AUTO)`，insert 后 MyBatis-Plus 回写自增 ID 作为 drawId

**新增**: wiki/traces/draw-id-generation.md — drawId 生成机制 trace

## [2026-06-02] technical-review | lantern 模块删除方案

应要求评估 marketing-venue 中 `lantern`（元宵活动）模块的删除影响面。

### 评估结果
- **删除范围**：4 个包（service/facade-api/facade-impl/integration）共约 20+ 个文件
- **需协同修改**：GlobalActivityServiceImpl（调用方）+ web-marketing-prod LanternClient（Dubbo 消费者）
- **不受影响**：marketing-intelligence 的独立 lantern 模块、draw-engine 抽奖算法
- **风险**：低，3.5+ 年未维护的季节性活动；注意 Apollo 配置残留和 Dubbo 消费者确认

**新增**: wiki/synthesis/lantern-module-deletion.md — 模块删除影响分析
**分支**: del_lantern（基于 master，涉及 marketing-venue + web-marketing-prod）

## [2026-06-02] technical-review | superhotitem 模块删除方案

评估 marketing-venue 中 `service.superhotitem`（超级爆品活动）模块的删除影响面。

### 评估结果
- **删除范围**：service 包 ~74 个文件 + facade-impl 4 个 FacadeImpl + 3 个测试
- **需协同修改**：web-marketing-prod 的 SuperHotItemClient + SuperHotItemClientV3 + 两个 Controller
- **需运维清理**：Apollo 5 个 config.shg.* 配置项、ElasticJob 解除注册
- **不受影响**：facade-api 的 DTO 和 Dubbo 接口（pure interface，可保留）
- **风险**：可控，单一业务模块无外部系统依赖

**新增**: wiki/synthesis/superhotitem-module-deletion.md — 模块删除影响分析

## [2026-06-02] delete | superhotitem 模块代码删除

完成 del_superHotItem 分支代码删除操作。

### marketing-venue (82 个文件删除 + 6 个文件修改)

| 操作 | 数量 | 说明 |
|------|------|------|
| 删除 service/superhotitem 包 | ~54 文件 | 核心模块 |
| 删除 facade-api superhotitem 包 | 21 文件 | 4 接口 + 6 Request + 11 Result |
| 删除 facade-impl 文件 | 7 文件 | 4 FacadeImpl + 3 测试 |
| 修改引用文件 | 6 文件 | 清理交叉引用 |

### 跨模块引用清理

| 模块 | 文件 | 处理方式 |
|------|------|---------|
| AppFirstOrderFacadeImpl | facade-impl | 移除 2 个多余 import |
| zxsyplat/RelationshipConverter | service-impl | 删除 superConvert 方法 |
| zxsyplat/DrawMapStruct | service-impl | 删除 convertRequest(SuperHotItemDrawRequest) |
| zxsyplat/BonusConvert | service-impl | 删除 4 个 super* 方法 |
| xdhb/XdhbService | service-impl | 移除 1 个多余 import |
| xdhb/XdhbServiceImpl | service-impl | SuperHotItemStatusCodeConstant → XdhbStatusCodeConstant |
| xdhb/DrawMapStruct | service-impl | 移除 1 个多余 import |
| yqyl/YqylShortKeyManager | service-impl | 删除 3 个 superhotitem 方法 + import 清理 |
| yqyl/YqylShareCardManager | service-impl | 删除 3 个 superhotitem 方法 + import 清理 |
| yqyl/YqylRiskOrderProcessJob | service-impl | 移除 2 个多余 import |
| actcenter/ActCenterDrawEngineManager | service-impl | 移除 1 个多余 import |

**分支**: del_superHotItem（基于 master，涉及 marketing-venue + web-marketing-prod）

## [2026-11-30] query | 30C 批量关联商品是否查询拍档接口

查 30C 批量关联商品（multiActivityBindItem）链路是否调用拍档接口。结论：**不会**。报名主链路（商品预加载 → 逐活动锁/校验 → SubmissionSupport.bindItem 落库 → 兴站异步补绑）各环节均无 PartnerManager/PartnerClient 引用。拍档接口只在三个场景被调：① 创建/编辑提报活动时灰度内运营区域权限校验（AbstractActivitySaveParamCheckStrategy.java:99）；② 供应商企微报名提醒按供应商查拍档 UID（SubmissionServiceImpl.java:1084）；③ 独立查询端点 queryBuyer / getPartnerInfoByLoginUser。

**新增**: wiki/traces/multi-bind-item-partner-interface-check.md

## [2026-12-04] technical-review | 30C 多活动批量关联增量：一致性接口 true 返回详情 + 逐活动映射橱窗

Grill 确认 30C 增量需求共识。① scope/consistent：consistent=true 时也返回 activityScopes 详情（实现仅去掉 guard，DTO 不动，不排序，比较逻辑不变）；② multiActivityBindItem：删除 itemScopeId（前后端同版本上线，无过渡窗口），新增 activityScopeRelations 映射列表，元素 {activityId, itemScopeId, itemScopeName} 且 ID/name 二选一；列表必须与 activityIds 严格一一对应（缺/重/外 activityId → 整请求参数错误），name 解析不到或同名歧义同样整请求报错，name 前置批量解析后逐活动循环内零改动，兴站异步补绑零改动；不做归属/层级/跨活动对应校验（与现有单活动 bindItem 信任模型一致）。

**更新**: wiki/synthesis/scope-consistent-query.md、wiki/synthesis/multi-activity-bind-item.md（各增「2026-12-04 增量」章节）

## [2026-12-05] technical-review | 30C 多活动批量关联橱窗映射整体技术方案归档

应要求将本次 30C 增量整理为独立技术方案页：两接口（scope/consistent 一致时也返回详情；multiActivityBindItem 逐活动映射橱窗）完整定义、JSON 请求/响应示例、六个参数错误场景、处理流程、代码改动清单与联调要点。代码已实现于 marketing-megrez 分支 feature/multi-activity-scope-relation（facade-api + service-impl 编译通过，改动未提交）。

**新增**: wiki/synthesis/multi-activity-scope-relation.md

## [2026-12-07] query | 招商加标失败的日志落点确认

确认"复审通过加标签失败"是否有日志。结论：大部分失败有 ERROR 日志可搜——招商侧 TagClient 记「调用营销智能-修改标签明细失败」（含 tagCode+skuSn+原因，定位失败商品最直接）、auditPassHandler catch 记「商品标签-审核通过处理异常」、标签服务侧记「执行编辑标签规则操作, 获取分布式锁异常」（只含 tagCode）；跳过路径（未同步商品线）为 WARN。**盲区**：标签服务正常返回但打标成功集合为空时，招商侧静默返回 false，无日志无埋点，只能靠标签↔报名对账发现。

**更新**: wiki/traces/bid-tag-count-less-than-report.md（新增「失败时的日志落点」章节）

## [2026-12-07] query | 兴站 getStoreSkuSnMapByGoodsSkus 接口使用情况

查 `com.xsyx.million.facade.external.impl.marketing.MarketingActivityFacadeImpl#getStoreSkuSnMapByGoodsSkus`（主站 skuSn → 兴站 skuSn 映射）有哪些地方在用。结论：demo 工作区（营销线 40+ 仓库，全量 git grep 含 XML）内已无实际调用——只有 marketing-bidding 和 marketing-megrez 各封装了一个 @Deprecated 方法（bidding：MillionExternalClient.java:48；megrez：MillionExternalClient.java:51 的 querySimilarMillionProducts List 重载），两者在各自仓库内均无调用方，是死代码；实际"主站→兴站 skuSn"链路走商品基础侧 ActivityProductFacade#querySimilarMillionProducts（五要素/四要素）。provider（兴站侧）源码不在本机，其他团队是否仍调用需找兴站对接人（周政、邹东坡）确认。

**新增**: wiki/traces/million-getstoreskusnmap-usage.md
