# Marketing Knowledge Wiki — Schema

## Architecture

三层架构：
- **raw/** — 原始资料，不可变，LLM 只读不写
- **wiki/** — LLM 生成的 markdown 知识库，LLM 全权维护
- **CLAUDE.md** — 本配置文件，定义结构和约定

## Directory Structure

```
marketing-knowledge/
├── CLAUDE.md              # 本文件 — 架构和约定
├── index.md               # 目录 — 每页一行，含链接和摘要
├── log.md                 # 日志 — 按时间记录所有操作
├── raw/                   # 原始资料（不可变）
│   └── assets/            # 下载的图片附件
└── wiki/                  # LLM 生成的知识库
    ├── entities/          # 实体 — 公司、人物、工具、平台
    ├── concepts/          # 概念 — 营销术语、框架、模型
    ├── sources/           # 来源摘要 — 每篇资料一条
    ├── comparisons/       # 对比分析
    └── synthesis/         # 综合论述、趋势总结
```

## Page Format

每个 wiki 页面包含 YAML frontmatter:

```yaml
---
title: 页面标题
tags: [相关标签]
created: 2026-05-18
updated: 2026-05-18
sources: [指向 raw/ 中来源文件的链接]
---
```

正文使用 Obsidian 风格的 `[[wikilink]]` 交叉引用。

## Workflows

### Ingest
1. 将资料放入 raw/
2. 读取资料，与用户讨论要点
3. 在 wiki/sources/ 中创建摘要页
4. 更新相关 entity、concept 页面
5. 更新 index.md
6. 追加 log.md 条目

### Query

查询分为两类：**业务流程查询**（了解业务逻辑/做技术方案）和 **线上问题排查**（定位线上故障/异常）。

#### Type 1: 业务流程查询

**目标** — 了解业务逻辑、业务流程、代码结构，或基于此做技术方案评审。不需要访问线上数据。

**工作流：**
1. **先查 wiki** — 读 index.md 定位相关页面，读具体页面后尝试综合回答
2. **wiki 不足时再查代码** — 只有 wiki 内容不够覆盖结论时，才使用 CodeGraph 工具链（codegraph_context / codegraph_search 等）从代码确认
3. **优先用 CodeGraph** 查代码。但 CodeGraph **不索引字符串字面量**（如 MQ topic、配置值），此类目标或 CodeGraph 查不到时，**兜底用 Grep** 全文搜索
4. 只从 wiki 里定义的源码路径和 CodeGraph 索引范围内查，不越界搜索
5. **CodeGraph projectRoot 统一为 `C:\Users\pc\IdeaProjects\demo`**（多模块 Maven 根目录）。entity 页面 `源码位置` 里的路径是模块子目录，不是 CodeGraph 的 base path，**勿混淆**。
6. **不得使用任何线上 data/log MCP 工具**（mcp__kylin__dms_query、mcp__kylin__track_search、mcp__kylin__coupon_query、mcp__kylin__store_search 等 Kylin 系列 MCP 工具），此类查询不涉及线上数据
7. 如果回答需要查项目源码才能给出，则**必须**将答案归档到 wiki/traces/ 作为独立 trace 页面，并更新 index.md 和 log.md
8. 如果回答完全来自 wiki 现有知识，则不需要归档
9. **禁止摘抄代码** — trace 页面和对话回答中都不出现代码块。只说结论、逻辑、关键文件名:行号

#### Type 2: 线上问题排查

**目标** — 定位线上故障、异常数据、用户反馈问题。需要访问线上日志或数据库。

**前置条件：** 问题涉及的业务领域，wiki 中应有对应的 entity / concept 页面作为索引。如果 wiki 中完全没有该领域的知识，先执行 Type 1 建立理解。

**工作流：**
1. **先理清业务逻辑** — 读 wiki 对应页面理解业务链路，明确问题可能出在哪个环节
2. **优先查券数据** — 如果用户给出了 userId、marketingToolId、手机号中的任一信息，优先使用 `mcp__kylin__coupon_query` 查券数据，确认用户持券状态
3. **查门店信息** — 需要查门店名称、门店ID、门店编码时，使用 `mcp__kylin__store_search` / `mcp__kylin__store_detail`
4. **再查线上 DB** — 券或门店查不到或信息不够时，使用 `mcp__kylin__dms_query` 查线上数据库（可先用 `mcp__kylin__dms_table_lookup` 定位表所在的实例和数据库）
5. **需要关键信息时再查日志** — 查 DB 后仍缺少线索（如缺少关键调用链路、不知道数据怎么变的），先用 `mcp__kylin__track_apps` 确认应用名，再用 `mcp__kylin__track_log_count` 估算命中数，最后用 `mcp__kylin__track_search` 拉日志详情
6. **跨系统追查** — 如果问题涉及多个系统，逐个环节追查，不要武断排除
7. **归档** — 结论归档到 wiki/traces/，更新 index.md 和 log.md（同 Type 1 规则）
8. **禁止摘抄代码** — trace 页面和对话回答中都不出现代码块

**注意：**
- 使用 Kylin MCP 工具时如果触发登录页（浏览器扫码），等待不超过 1 分钟，超时则放弃
- 不要因为一次没查到就武断说"这个系统没有这个信息"


### Technical Review（技术方案评审）

当用户要求评估技术方案（如"评下这个方案"、"分析下这个报错"、"看下怎么改"）时：

1. **先出方案，等确认** — 分析问题根因，给出修改方案和影响面评估，等用户确认"可行"后，才将方案归档
2. **用户确认后** — 同步到 wiki/synthesis/ 目录作为独立分析页
3. **同步步骤**：
   - 在 wiki/synthesis/ 创建分析页（含背景、根因、方案、影响评估）
   - 更新 index.md 添加链接
   - 追加 log.md 条目

### Lint
- 定期检查：矛盾、过时、孤立页面、缺失引用
- 建议新问题和新来源

## Response Style

### 默认视角：产品经理

除非用户点名要技术细节（如"看下代码"、"查下源码"、"这个怎么实现的"），否则一律以**产品经理视角**回答：

- 说**用户感知的流程、业务规则、产品逻辑**
- 不说实现细节（Dubbo、MQ、Facade、幂等、数据库等）
- 用自然语言，不用代码块
- 如果问题涉及多个参与方，说清楚谁做了什么
- 切换不需要通知 — 用户换种方式问即可自动适配

### 自动判断规则

| 用户提问特征 | 采用的视角 |
|------------|-----------|
| 讲业务流程、用户场景、规则、运营操作 | **PM 视角**（默认） |
| 提到类名、方法名、Dubbo、源码路径 | **技术视角** |
| 说"看下代码"、"查下"、"源码" | **技术视角** |
| 问题模棱两可 | 先 PM 视角回答，末尾问"是否需要看代码实现" |
