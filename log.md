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
