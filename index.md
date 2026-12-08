# Marketing Knowledge Wiki — Index

## Entities（系统实体）

### 营销工具域
- [[wiki/entities/marketing-tool-activity|marketing-tool-activity]] — 营销工具活动生命周期管理（建券/激活/冻结/失效）
- [[wiki/entities/marketing-issued-ticket|marketing-issued-ticket]] — 电子券发放落库（MQ 消费/幂等/写入）
- [[wiki/entities/marketing-ticket-query|marketing-ticket-query]] — 查券/算价（购物车算价 + 我的券）
- [[wiki/entities/marketing-price|marketing-price]] — 商品券后价展示
- [[wiki/entities/marketing-tool-ticket|marketing-tool-ticket]] — 锁券/核销/退券
- [[wiki/entities/marketing-funds-facade-api|marketing-funds-facade-api]] — 营销资金预算服务 Dubbo RPC 接口层（7 个 Facade）

### 营销玩法域
- [[wiki/entities/marketing-activity|marketing-activity]] — 营销玩法系统（用户运营活动的模板→实例→事件驱动）
- [[wiki/entities/marketing-venue|marketing-venue]] — 营销会场（C 端玩法展示与交互，42 个玩法模块）
- [[wiki/entities/marketing-draw-engine|marketing-draw-engine]] — 营销抽兑奖系统（抽奖 / 直接发奖两大核心接口）
- [[wiki/entities/marketing-issue-award|marketing-issue-award]] — 营销活动奖品发放（可靠发放，同步/异步两种模式）

### 招商提报域
- [[wiki/entities/marketing-megrez|marketing-megrez]] — 提报系统
- [[wiki/entities/marketing-bidding|marketing-bidding]] — 招商系统
- [[wiki/entities/marketing-activity-management|marketing-activity-management]] — 活动管理中心（整合提报/招商/圈品的统一编排层）


### 跨域
- [[wiki/entities/web-marketing-boss|web-marketing-boss]] — 营销运营后台 REST API（跨三个域的统一入口）

## Concepts（概念）
- [[wiki/concepts/DGCP领域图谱计算范式|DGCP领域图谱计算范式]] — 六步范式方法论
- [[wiki/concepts/收货有礼|收货有礼 (SHYL)]] — 收货后按新品标发同品券的玩法
- [[wiki/concepts/领域关系模型|领域关系模型]] — 关系即对象
- [[wiki/concepts/领域驱动设计实践|领域驱动设计实践]] — 架构原则/编码规范/边界上下文
- [[wiki/concepts/营销工具域|营销工具域]] — 电子券全生命周期管理
- [[wiki/concepts/营销玩法域|营销玩法域]] — C端玩法交互与奖品发放
- [[wiki/concepts/招商提报域|招商提报域]] — 商品招商/出资/活动编排
- [[wiki/concepts/优惠叠加规则|优惠叠加规则]] — 优惠券/促销/换购叠加优先级
- [[wiki/concepts/截单时间|截单时间]] — 物流业务日概念
- [[wiki/concepts/电子券类型体系|电子券类型体系]] — 20+ 电子券类型编号映射
- [[wiki/concepts/n-piece-y-discount|N件Y折（满件折扣）]] — 满件折扣工具结构及用户限购说明

## Traces（问题追踪）
- [[wiki/traces/budget-activation-timeout|budget-activation-timeout]] — 资金计划激活超时（Dubbo 3s → 6s）
- [[wiki/traces/submission-sync-to-activity|submission-sync-to-activity]] — 提报复审同步到营销活动
- [[wiki/traces/tjhl-full-flow|tjhl-full-flow]] — 天降好礼全链路（横跨 8 个系统）
- [[wiki/traces/async-award-guarantee|async-award-guarantee]] — 奖品异步发放的可靠保证机制（三层保证/先落库再异步/DB唯一键幂等）
- [[wiki/traces/draw-id-generation|draw-id-generation]] — 抽兑奖 drawId 生成机制（MySQL 自增主键）
- [[wiki/traces/sku-query-activity|sku-query-activity]] — 按SKU查询活动接口实现（6数据源/BusinessStatusEnum/踩坑记录）
- [[wiki/traces/full-reduction-competing-selection|full-reduction-competing-selection]] — 同品类满减促销择优规则（面额大的先用）
- [[wiki/traces/conflict-ticket-id|conflict-ticket-id]] — 购物车推荐接口券冲突字段说明
- [[wiki/traces/cg-wait-create|cg-wait-create]] — CG 常规活动 WAIT_CREATE 状态分析
- [[wiki/traces/cg-wait-create-instance|cg-wait-create-instance]] — CG 常规活动 WAIT_CREATE 实例排查
- [[wiki/traces/online-offline-xz-definition|online-offline-xz-definition]] — 线上/线下商品定义与兴站跟随逻辑
- [[wiki/traces/template-support-list-id-source|template-support-list-id-source]] — getSupportTemplateList 接口 id 字段来源
- [[wiki/traces/submission-to-tool-mapping|submission-to-tool-mapping]] — 提报活动 → 营销工具 ID 映射查询
- [[wiki/traces/user-store-from-logs|user-store-from-logs]] — 从 Track 日志查询用户所属门店和运营区域
- [[wiki/traces/activity-type-desc-source|activity-type-desc-source]] — activity/flow/instance/list 接口 activityTypeDesc 字段来源
- [[wiki/traces/tjhl-troubleshooting|tjhl-troubleshooting]] — 天降好礼日志排查方法（WARN 级别/无配置奖品等）
- [[wiki/traces/codegraph-grep-fallback|codegraph-grep-fallback]] — CodeGraph 搜索盲区：字符串字面量需用 Grep 兜底
- [[wiki/traces/order-lookup-by-phone|order-lookup-by-phone]] — 通过手机号查用户订单（coupon_query → order_query）
- [[wiki/traces/store-redpacket-refund-full-flow|store-redpacket-refund-full-flow]] — 门店发红包退款全链路追踪（3 系统/2h 延迟/BWXD 不走售后记录表）
- [[wiki/traces/store-redpacket-after-sale-record-review|store-redpacket-after-sale-record-review]] — 门店发红包售后单记录核查（BWXD 无售后单，发现 1 笔交易侧未退款）
- [[wiki/traces/sku-submission-tool-mapping|sku-submission-tool-mapping]] — 按 SKU 查提报活动及对应营销工具 ID
- [[wiki/traces/submission-export|submission-export]] — 提报系统导出活动接口实现（同步/异步/4 Sheet）
- [[wiki/traces/schedule-start-date-source|schedule-start-date-source]] — queryPassedItemPage 返回的 scheduleStartDate 字段来源
- [[wiki/traces/bid-invite-data-permission-filter|bid-invite-data-permission-filter]] — 招商系统列表数据权限过滤导致看不到自己创建的活动
- [[wiki/traces/venue-receive-ticket-create-failed|venue-receive-ticket-create-failed]] — 会场领券招商动态时段过期导致工具创建失败
- [[wiki/traces/non-vendor-fund-ratio-validation|non-vendor-fund-ratio-validation]] — 非供应商出资比例校验规则（≥1%，VENDOR 除外）
- [[wiki/traces/bid-instance-play-vs-tool|bid-instance-play-vs-tool]] — 招商实例有玩法 vs 只有营销工具的判别（createAndActive 按会场领券+大促限时限量决定）
- [[wiki/traces/submission-fund-detail-query|submission-fund-detail-query]] — 提报活动出资明细查询（activityCode → 招商库 fund_info/detail）
- [[wiki/traces/snack-member-day-full-reduction-limit|snack-member-day-full-reduction-limit]] — 零食会员日满减券每用户限2张，退单后优惠不回来
- [[wiki/traces/submission-activity-receive|submission-activity-receive]] — 提报活动"接收"接口（只记接收人+操作记录，不改状态不发MQ）
- [[wiki/traces/submission-item-scope-storage|submission-item-scope-storage]] — 30C 提报提交时 itemScopeList 存入 t_submission_activity_item_scope（二级橱窗，全删全插）
- [[wiki/traces/store-redpacket-not-return-after-refund|store-redpacket-not-return-after-refund]] — 门店发红包退单后不退券（ticketIsRefund=NO/NonTicketRefundDomain）
- [[wiki/traces/sku-price-service-coupon-query|sku-price-service-coupon-query]] — SKU 在价格服务中的优惠/券使用查询（price_daily/journal + 分享场景过滤链）
- [[wiki/traces/sku-lowest-price-daily-write-mechanism|sku-lowest-price-daily-write-mechanism]] — t_sku_lowest_price_daily 写入机制（消息驱动非定时任务，消费 PORTAL_PRODUCT_INFO_ETL）
- [[wiki/traces/promotion-exchange-goods-storage-cache|promotion-exchange-goods-storage-cache]] — 超值换购商品清单存储与缓存（skusn_rel 表/Redis 无兜底/改金额安全路径）
- [[wiki/traces/supply-chain-ops-sync-goods-sku-impact|supply-chain-ops-sync-goods-sku-impact]] — SUPPLY_CHAIN_OPS_SYNC_TO_MARKETING_TOPIC 消费方及 goodsSku 为空对下游（ES/DB 筛选漏查、列表展示为空）的影响分析
- [[wiki/traces/bid-item-activity-not-returned-38273254|bid-item-activity-not-returned-38273254]] — 按SKU查招商活动信息返回空：038273254 无报名记录（非数据权限）
- [[wiki/traces/search-online-goods-empty-38273254|search-online-goods-empty-38273254]] — 招商选品 searchOnlineGoods 返回空：skuSet 用错列 + 展示时间不匹配
- [[wiki/traces/goods-sync-logging|goods-sync-logging]] — t_sync_goods_info 同步链路的日志埋点（消费层打"待入库数据"，写库方法不打）
- [[wiki/traces/goods-sale-time-sync|goods-sale-time-sync]] — 售卖时间变更是否同步到 t_sync_goods_info（三条消息路径/价格topic不带时间）
- [[wiki/traces/goods-sale-time-change-not-received-38273254|goods-sale-time-change-not-received-38273254]] — 038273254 改售卖时间未同步：全链路无日志，判定未收到消息
- [[wiki/traces/goods-sale-time-field-source|goods-sale-time-field-source]] — t_sync_goods_info 售卖/展示时间字段来源（镜像自供应链/商品线档期）
- [[wiki/traces/gift-activity-stock-check|gift-activity-stock-check]] — 满赠活动不判定赠品库存（创建/校验只查基础信息与冲突）
- [[wiki/traces/submission-notifier-modify-interface|submission-notifier-modify-interface]] — 提报系统"修改通知人"接口入参分析（活动标识 + 通知人列表；合并写 ext）
- [[wiki/traces/xsyx-retry-server-host|xsyx-retry-server-host]] — xsyx.retry.server.host 配置用途（venue/task 分布式重试框架的服务端地址）
- [[wiki/traces/bid-tag-count-less-than-report|bid-tag-count-less-than-report]] — 招商工具标签商品数少于报名数（11-27/11-28 档期；11-23 批量复审打爆标签服务分布式锁→加明细失败少标，后陆续补标）
- [[wiki/traces/tjhl-instance-crowd-time-check|tjhl-instance-crowd-time-check]] — TJHL 活动实例创建时的人群时间判断（人群有效期须覆盖活动期/创建不校验可用性/日期配置须在活动期内）
- [[wiki/traces/tjhl-edit-crowd-end-time-short|tjhl-edit-crowd-end-time-short]] — TJHL 编辑实例报"人群和活动时间不匹配"（人群有效期止比活动止早1天；动态时间漂移/对照人群数据）
- [[wiki/traces/multi-bind-item-partner-interface-check|multi-bind-item-partner-interface-check]] — 30C 批量关联商品不查拍档接口（拍档只在活动保存校验/企微提醒/独立查询端点用）
- [[wiki/traces/store-redpacket-refund-progress-check|store-redpacket-refund-progress-check]] — 门店发红包退款进度排查（券到期+2h发起/三步定位/无售后单正常/未支付关闭无退款）
- [[wiki/traces/bind-cross-activity-scope|bind-cross-activity-scope]] — 30C 多活动批量报名传错橱窗 ID（传成 12-12 活动的橱窗），商品集关联写到别的活动名下
- [[wiki/traces/million-getstoreskusnmap-usage|million-getstoreskusnmap-usage]] — 兴站 getStoreSkuSnMapByGoodsSkus 接口使用情况（bidding/megrez 两处 @Deprecated 封装均无调用方，死代码）

## Comparisons（对比）

- [[wiki/comparisons/营销查询三驾马车对比|营销查询三驾马车对比]] — ProductPrice vs PriceReduction vs TicketQuery
- [[wiki/comparisons/退券vs锁券对比|退券vs锁券对比]] — 同步锁券 vs 异步退券
- [[wiki/comparisons/兴盛vs拼多多模式对比|兴盛vs拼多多模式对比]] — 自营 vs 商家平台模式差异

## 元信息

- [[wiki/concepts/pitfalls|踩坑记录]] — 代码排查中的判断失误和教训

## Synthesis（技术方案）

- [[wiki/synthesis/shyl-technical-plan|shyl-technical-plan]] — 收货有礼（SHYL）技术方案（涉及7个系统的完整设计）
- [[wiki/synthesis/ticket-query-npe-analysis|ticket-query-npe-analysis]] — 查券 NPE 技术方案（ES 查询层/防御性修复/影响评估）
- [[wiki/synthesis/full-reduction-sorting-fix|full-reduction-sorting-fix]] — 同类型满减排序 bug 修复方案（getMaxAmount 区分度不足）
- [[wiki/synthesis/lantern-module-deletion|lantern-module-deletion]] — marketing-venue lantern 模块删除影响分析
- [[wiki/synthesis/superhotitem-module-deletion|superhotitem-module-deletion]] — marketing-venue superhotitem 模块删除影响分析
- [[wiki/synthesis/multi-activity-goods-search|multi-activity-goods-search]] — 多活动商品池批量搜索（同区域跨日期，一次分页查询）
- [[wiki/synthesis/common-binded-items-query|common-binded-items-query]] — 反查多活动共同报名商品（多活动ID→交集SKU→商品信息）
- [[wiki/synthesis/append-fund-batch-optimization|append-fund-batch-optimization]] — 追加出资批量性能优化需求（O(N²)→O(1)）
- [[wiki/synthesis/bid-batch-optimization|bid-batch-optimization]] — 招商商品报名批量化改造（多 SKU 日期查询 + 按 SKU 独立指定档期报名）
- [[wiki/synthesis/multi-activity-bind-item|multi-activity-bind-item]] — 提报活动多活动批量报名（30C；共享 SKU，逐活动隔离；12-04 增量：activityScopeRelations 逐活动映射橱窗，ID/name 二选一）
- [[wiki/synthesis/scope-consistent-query|scope-consistent-query]] — 跨活动橱窗结构一致性查询（30C；比 scopeName+scopeLevel；12-04 增量：true 时也返回 activityScopes 详情）
- [[wiki/synthesis/multi-activity-scope-relation|multi-activity-scope-relation]] — 30C 多活动批量关联橱窗映射整体技术方案（两接口改造+示例+校验规则；已实现待联调）
- [[wiki/synthesis/batch-second-check-optimization|batch-second-check-optimization]] — 优化批量复审需求（批量 >20 超时；兴站读取合并 + 标签移出事务，已发测试环境验证通过）
- [[wiki/synthesis/submission-notifier-schedule|submission-notifier-schedule]] — 提报活动企微通知人定时提醒（接口文档/ElasticJob/选人组件/MQ消息）
- [[wiki/synthesis/submission-notifier-resultmap-error|submission-notifier-resultmap-error]] — 通知功能发布报错分析（引用不存在的 BaseResultMap，mapper 语句解析整体挂掉；一行修复）
- [[wiki/synthesis/promotion-exchange-update-ticket-amt|promotion-exchange-update-ticket-amt]] — 超值换购活动未开始时修改优惠金额接口方案（冻结→改金额→解冻，1步原子操作）

## Sources（来源）

- [[raw/karpathy-llm-wiki|Karpathy LLM Wiki]] — 本 wiki 的元方法论参考
