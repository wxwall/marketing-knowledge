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
- [[wiki/traces/sku-submission-tool-mapping|sku-submission-tool-mapping]] — 按 SKU 查提报活动及对应营销工具 ID
- [[wiki/traces/submission-export|submission-export]] — 提报系统导出活动接口实现（同步/异步/4 Sheet）
- [[wiki/traces/schedule-start-date-source|schedule-start-date-source]] — queryPassedItemPage 返回的 scheduleStartDate 字段来源
- [[wiki/traces/bid-invite-data-permission-filter|bid-invite-data-permission-filter]] — 招商系统列表数据权限过滤导致看不到自己创建的活动
- [[wiki/traces/venue-receive-ticket-create-failed|venue-receive-ticket-create-failed]] — 会场领券招商动态时段过期导致工具创建失败
- [[wiki/traces/non-vendor-fund-ratio-validation|non-vendor-fund-ratio-validation]] — 非供应商出资比例校验规则（≥1%，VENDOR 除外）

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
- [[wiki/synthesis/append-fund-batch-optimization|append-fund-batch-optimization]] — 追加出资批量性能优化需求（O(N²)→O(1)）
- [[wiki/synthesis/bid-batch-optimization|bid-batch-optimization]] — 招商商品报名批量化改造（多 SKU 日期查询 + 按 SKU 独立指定档期报名）

## Sources（来源）

- [[raw/karpathy-llm-wiki|Karpathy LLM Wiki]] — 本 wiki 的元方法论参考
