# 行业分析器插件 · 设计 Spec

> 状态：待用户过目
> 制定日期：2026-06-07
> 适用场景：把"行业分析"这件事，拆成 6 个可独立调用的 Skill，跨项目复用
> 首跑行业：医疗（2026Q2）

---

## 0. 全局决策汇总

| # | 决策点 | 拍板 | 备注 |
|---|---|---|---|
| 1 | 调用模式 | C：默认流水线 + Skill 可独立 | 任一 Skill 可单独跑（用现有 session.json） |
| 2 | 输出形式 | D：4 个 `*-output.md` + 主稿 `.md` + HTML | 多格式分层，源/整合/渲染三层 |
| 3 | 取数策略 | C：web 拿事实 + AI 做整合 | 找不到显式标注，不编造 |
| 4 | Skill 颗粒度 | 6 个 · 功能化命名 | 渲染拆出独立 Skill，职责更纯 |
| 5 | 行业喂入 | B：session.json 驱动 | 成章官建会话，6 个 Skill 共享 |
| 6 | 安装位置 | A：Mavis 全局 `~/.mavis/skills/` | 跨项目复用，工作区只放输出物 |
| 7 | 行业覆盖 | C：通用 + 医疗首跑 | Skill 内部行业自适应，预留 `industry-templates/` |
| 8 | HTML 渲染 | A：调 visual-page skill | 图表/SVG/对比表/timeline 天然适合 |

---

## 1. 背景与目标

### 1.1 背景

用户在做行业研究、市场分析、客户提案时，常需要快速产出"行业全景"——头部企业是谁、生态位怎么分布、数字化方案有哪些、市场机会和痛点在哪、政策红利在哪。**这类需求高频、跨行业、但单次输出的工作流相对稳定**，适合拆成可复用的 Skill 集合。

参考：用户已有的 sibling 项目"周报生成器"采用"中文角色天团 + 5 个 Agent 流水线"的架构，本项目延续这个范式（Skill 化、流水线、接力文件），但聚焦"行业分析"这件事。

### 1.2 目标

- **一次配置、多次复用**：建好 session.json，可重跑任意 Skill，可补查、可更新
- **跨项目可用**：Mavis 全局安装，写方案 / 做调研 / 客户提案都能调
- **可独立可组合**：默认一键全流程，但 6 个 Skill 也能单独召唤做"局部更新"
- **多格式交付**：源 md（可编辑/可复用）+ 主稿 md（可读）+ HTML（可分享/可演示）

### 1.3 非目标

- 不做实时数据监控/告警（一次分析一份报告）
- 不做行业间横向对比（每个 session 一个行业）
- 不做付费数据源对接（只用 web 公开搜索）

---

## 2. 架构总览

### 2.1 6 个 Skill 速览

| # | 英文目录名 | 中文名 | 职责一句话 |
|---|---|---|---|
| 1 | `top-enterprise-analyzer` | 头部企业分析器 | 行业 Top 10 企业排名（按市场产值/营收） |
| 2 | `ecosystem-mapper` | 生态图谱分析器 | 供应链生态位 + 代表公司 + 关键壁垒 |
| 3 | `digital-solutions-analyzer` | 数字化方案分析器 | 华为/阿里/百度/腾讯 + 垂直厂商方案 |
| 4 | `industry-opportunity-analyzer` | 行业机会分析器 | 场景/痛点/政策/未来 4 维洞察 |
| 5 | `industry-analysis-editor` | 行业分析成章官 | 整合 4 份 md → 主稿 + 跨维度洞察 |
| 6 | `industry-analysis-html-renderer` | HTML 渲染官 | 主稿 + 4 份 md → 可视化 HTML（调 visual-page skill） |

### 2.2 流水线时序

```
┌──────────┐
│  用户输入  │ "分析 X 行业"
└────┬─────┘
     ↓
┌────────────────────────┐
│ ⑤ 行业分析成章官        │ ← 读/建 session.json
│  （建会话+调度+整合）   │
└────┬───────────────────┘
     ↓ 派发
     ├──→ ① 头部企业分析器 → 01-top-enterprise.md
     ├──→ ② 生态图谱分析器 → 02-ecosystem.md
     ├──→ ③ 数字化方案分析器 → 03-digital-solutions.md
     ├──→ ④ 行业机会分析器 → 04-opportunity.md
     ↓ 整合
┌────────────────────────┐
│ ⑤ 成章官（第二轮）     │ ← 读 4 份 md
│  拼装主稿 + 跨维度洞察 │
└────┬───────────────────┘
     ↓
┌────────────────────────┐
│ ⑥ HTML 渲染官          │ ← 读 4 份 md + 主稿
│  调 visual-page skill  │
└────┬───────────────────┘
     ↓
┌────────────────────────┐
│  最终交付物             │
│  - 4 份分稿 .md         │
│  - 1 份主稿 .md          │
│  - 1 份可视化 .html      │
└────────────────────────┘
```

### 2.3 独立调用

6 个 Skill 都可被独立召唤，典型场景：
- **重跑某维度**："重新跑头部企业分析器，session.json 在 output/医疗-2026Q2/" → 只覆盖 `01-top-enterprise.md`，其它保留
- **单独使用某 Skill**：不建 session.json，直接传参（默认走 AI 通用知识）
- **增量分析**：先跑头部企业，过几天想补"机会维度"，单独召唤 ④

---

## 3. 目录结构

### 3.1 全局 Skills（Mavis 发现）

```
~/.mavis/skills/
├── top-enterprise-analyzer/
│   ├── SKILL.md
│   └── references/
│       └── top-10-template.md        # 输出模板参考
├── ecosystem-mapper/
│   ├── SKILL.md
│   └── references/
│       └── ecosystem-positions.md    # 生态位通用框架
├── digital-solutions-analyzer/
│   ├── SKILL.md
│   └── references/
│       └── major-vendors-list.md     # 4 大厂方案检索清单
├── industry-opportunity-analyzer/
│   ├── SKILL.md
│   └── references/
│       └── opportunity-dimensions.md # 4 维度机会框架
├── industry-analysis-editor/
│   ├── SKILL.md
│   └── references/
│       └── synthesis-template.md     # 主稿整合模板
└── industry-analysis-html-renderer/
    ├── SKILL.md
    └── references/
        └── chart-suggestions.md      # 4 维对应图表建议
```

### 3.2 项目工作区（输出物 + 样例）

```
~/Downloads/周报生成器/行业分析器/
├── README.md                            # 怎么用、6 个 Skill 怎么调
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-06-07-industry-analyzer-design.md  # 本文件
├── examples/                            # 跑通的样例（首跑后填）
│   └── 医疗-2026Q2/
│       ├── session.json
│       ├── 01-top-enterprise.md
│       ├── 02-ecosystem.md
│       ├── 03-digital-solutions.md
│       ├── 04-opportunity.md
│       ├── industry-analysis-report.md
│       └── industry-analysis-report.html
├── industry-templates/                  # 行业特化模板（按需扩）
│   └── README.md                        # 怎么写一个行业模板
└── output/                              # 实际分析输出
    └── {industry-slug}/
        ├── session.json
        ├── 01-top-enterprise.md
        ├── 02-ecosystem.md
        ├── 03-digital-solutions.md
        ├── 04-opportunity.md
        ├── industry-analysis-report.md
        └── industry-analysis-report.html
```

---

## 4. session.json Schema

### 4.1 完整示例

```json
{
  "session_id": "med-2026q2-001",
  "industry": "医疗",
  "industry_slug": "healthcare-2026q2",
  "time_window": "2024-2026",
  "scope": "中国",
  "language": "zh-CN",
  "audience": "internal",
  "created_at": "2026-06-07T12:30:00-04:00",
  "updated_at": "2026-06-07T12:30:00-04:00",
  "status": {
    "top-enterprise": "pending",
    "ecosystem": "pending",
    "solutions": "pending",
    "opportunity": "pending",
    "report": "pending",
    "html": "pending"
  },
  "data_sources": [],
  "notes": "首跑 demo"
}
```

### 4.2 字段约束

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `session_id` | string | 是 | 格式 `{行业slug}-{时间}-{序号}` |
| `industry` | string | 是 | 行业中文名（如"医疗"） |
| `industry_slug` | string | 是 | URL-safe 英文/拼音（如"healthcare"） |
| `time_window` | string | 是 | 时间窗（如"2024-2026"） |
| `scope` | string | 是 | 中国 / 全球 / 区域名 |
| `language` | string | 是 | zh-CN / en-US |
| `audience` | string | 是 | internal / client / investor |
| `created_at` | ISO8601 | 是 | 会话创建时间 |
| `updated_at` | ISO8601 | 是 | 最后一次 Skill 写入时间 |
| `status.<dim>` | enum | 是 | pending / in_progress / done / failed |
| `data_sources` | array | 否 | 每个 Skill 跑完后追加 {dim, queries, results_summary} |
| `notes` | string | 否 | 自由备注 |

### 4.3 status 流转规则

- 任一 Skill 启动时把自己 status 改为 `in_progress`
- 写完对应文件后改为 `done`
- 失败时改为 `failed` 并在 `data_sources` 写明原因
- ⑤ 成章官 跑完改 `report`，⑥ 渲染官 跑完改 `html`

---

## 5. 6 个 Skill 的"产出契约"

### 5.1 头部企业分析器（top-enterprise-analyzer）

| 维度 | 内容 |
|---|---|
| **输入** | `output/{slug}/session.json`（读 industry / scope / time_window） |
| **处理流程** | 1. web_search 行业头部企业（按市值/营收排序）2. 取 Top 10 3. 每家深挖（营收、主营、份额、关键数据） |
| **输出文件** | `output/{slug}/01-top-enterprise.md` |
| **必含要素** | 10 家公司 × {排名 / 公司名 / 市值或营收 / 主营业务 / 市场份额 / 数据来源 / 备注} |
| **格式要求** | 顶部"行业头部企业 Top 10 概览表"+ 逐家 200-300 字详解 |
| **找不到** | 显式标"未找到，参考线索：..."+ 给出 1-2 个备选 |
| **stop_condition** | `01-top-enterprise.md` 存在，10 家公司齐，4 要素齐 |
| **style** | 数据精确、来源可追溯、不夸大 |

### 5.2 生态图谱分析器（ecosystem-mapper）

| 维度 | 内容 |
|---|---|
| **输入** | `output/{slug}/session.json` |
| **处理流程** | 1. web_search 行业供应链结构 2. 识别上中下游 + 横向支持 4 个生态位 3. 每位找代表公司 + 关键壁垒 |
| **输出文件** | `output/{slug}/02-ecosystem.md` |
| **必含要素** | 4 生态位 × {环节名 / 代表公司 ≥3 / 核心壁垒 / 关键指标} |
| **格式要求** | 文字描述 + 1 个 Mermaid 生态图（可渲染） |
| **找不到** | 标"该生态位公开信息有限，给出 1-2 个线索" |
| **stop_condition** | `02-ecosystem.md` 存在，4 生态位齐，每位 ≥3 家公司，Mermaid 图可渲染 |
| **style** | 结构化、可视化优先、突出关键瓶颈 |

### 5.3 数字化方案分析器（digital-solutions-analyzer）

| 维度 | 内容 |
|---|---|
| **输入** | `output/{slug}/session.json` |
| **处理流程** | 1. web_search 4 大厂 × 行业方案 2. web_search 行业垂直厂商方案 3. 每方案整理 4 要素 |
| **输出文件** | `output/{slug}/03-digital-solutions.md` |
| **必含要素** | 4 大厂全覆盖（华为/阿里/百度/腾讯）× {方案名 / 目标场景 / 差异化策略 / 客户案例 / 行业定位} + 垂直厂商 ≥3 家 |
| **格式要求** | 先 4 大厂各 1 节，再垂直厂商合并 1 节，每方案含具体产品/案例或核心定位 |
| **找不到具体方案** | 退而求其次：整理"核心解决方案定位 + 差异化策略" |
| **stop_condition** | `03-digital-solutions.md` 存在，4 大厂全覆盖 + ≥3 垂直厂商 |
| **style** | 具体、对比明确、定位清晰 |

### 5.4 行业机会分析器（industry-opportunity-analyzer）

| 维度 | 内容 |
|---|---|
| **输入** | `output/{slug}/session.json` |
| **处理流程** | 1. web_search 行业痛点 2. web_search 需求场景 3. web_search 政策文件 4. AI 整合推演未来 |
| **输出文件** | `output/{slug}/04-opportunity.md` |
| **必含要素** | 4 大节：① 需求场景（3-5 个典型场景 × 客户/痛点/现有方案缺口）② 需求痛点（3-7 个按客户分层）③ 政策机会（3-5 项 × 发布时间/责任部门/资金/影响）④ 潜在未来发展（3-5 个趋势 × 时间窗/驱动因素/潜在赢家） |
| **格式要求** | 4 大节、表格 + 列表混合 |
| **找不到** | 标"未找到具体政策文件，参考线索：..." |
| **stop_condition** | `04-opportunity.md` 存在，4 大节齐全，政策有时间窗 |
| **style** | 前瞻、有数据、有时间窗 |

### 5.5 行业分析成章官（industry-analysis-editor）

| 维度 | 内容 |
|---|---|
| **输入** | `session.json` + 4 个 `*.md`（01-04） |
| **处理流程** | 1. 读 4 份 md 2. 提取执行摘要（核心数字 + 关键洞察）3. 4 章节整合（去重、衔接、补充细节）4. 加跨维度洞察（不同维度的关联）5. 加行动建议（按读者 audience 调整） |
| **输出文件** | `output/{slug}/industry-analysis-report.md` |
| **必含要素** | 5 块：① 执行摘要（200-400 字）② 头部企业 ③ 生态图谱 ④ 数字化方案 ⑤ 行业机会 + 底部跨维度洞察 + 行动建议 |
| **格式要求** | 每块顶部 H2 标题，引用标注"数据来自：01-top-enterprise.md" |
| **stop_condition** | `industry-analysis-report.md` 存在，5 块齐 |
| **style** | 整合者视角、不重复上游、补充洞察、衔接自然 |

### 5.6 HTML 渲染官（industry-analysis-html-renderer）

| 维度 | 内容 |
|---|---|
| **输入** | `session.json` + 4 个 `*.md` + 主稿 |
| **处理流程** | 1. 读所有输入 2. 调 visual-page skill，传入 4 维度 + 主稿摘要 3. 生成单页可滚 HTML |
| **输出文件** | `output/{slug}/industry-analysis-report.html` |
| **必含要素** | 4 大节可视化：① 头部企业 → 排序表 ② 生态图 → SVG 图谱 ③ 方案对比 → 对比表 ④ 行业机会 → 政策 timeline + 趋势 cards |
| **格式要求** | 单页可滚、视觉清晰、可分享 |
| **stop_condition** | HTML 存在，4 大节都有可视化元素 |
| **style** | 数据可视化优先、视觉清晰、配色专业 |

---

## 6. 数据流与状态管理

### 6.1 完整数据流

```
用户输入: "分析 医疗 行业"
    ↓
[⑤ 成章官] 创建 session.json，status 全部 pending
    ↓
[① 头部企业] 读 session.json → web 搜索 → 写 01-top-enterprise.md
    改 status.top-enterprise = done
    ↓
[② 生态图谱] 读 session.json → web 搜索 → 写 02-ecosystem.md
    改 status.ecosystem = done
    ↓
[③ 数字化方案] 读 session.json → web 搜索 → 写 03-digital-solutions.md
    改 status.solutions = done
    ↓
[④ 行业机会] 读 session.json → web 搜索 + AI 推演 → 写 04-opportunity.md
    改 status.opportunity = done
    ↓
[⑤ 成章官] 读 4 份 md → 写 industry-analysis-report.md
    改 status.report = done
    ↓
[⑥ HTML 渲染官] 读 4 份 md + 主稿 → 调 visual-page → 写 industry-analysis-report.html
    改 status.html = done
```

### 6.2 重跑规则

- 任意 Skill 重新跑时，**只覆盖对应文件**，不动其它 Skill 产物
- session.json 中对应 status 重置为 `in_progress`，跑完改 `done`
- ⑤ 成章官可在 4 份 md 任意子集更新后重跑，重新合成主稿
- ⑥ HTML 渲染官可在主稿更新后重跑，重新渲染

---

## 7. 错误处理

| 失败类型 | 处理 |
|---|---|
| Skill 执行异常 | session.json 对应 status 改 `failed`，`data_sources` 追加错误信息，**不阻塞**其它 Skill |
| 部分数据缺失 | 显式标注"未找到，参考线索：..."，不编造不假装 |
| web 搜索失败 | 保留 AI 整合部分，标"`web_search` 失败原因" |
| 渲染失败 | 保留 .md 主稿，标"`*.html` 渲染失败，可手动重试" |
| session.json 损坏 | 提示用户重建会话，列出已存在的中间产物（不删） |
| Skill 找不到 | 提示用户用 `mavis skill list` 检查安装 |

---

## 8. 验证方案

### 8.1 首跑目标

**首跑 session**：医疗-2026Q2
- industry: 医疗
- scope: 中国
- time_window: 2024-2026
- audience: internal

### 8.2 验收清单

| # | 验收项 | 通过标准 |
|---|---|---|
| 1 | 6 个 Skill 全部成功 | 全部产出对应文件 |
| 2 | session.json 状态 | 全部 `done` |
| 3 | 主稿完整性 | 4 维度齐全 + 跨维度洞察有意义 |
| 4 | HTML 渲染 | 4 大节都有可视化元素 |
| 5 | Top 10 数据精度 | 与公开榜单交叉验证（至少 7/10 命中） |
| 6 | 4 大厂方案 | 华为/阿里/百度/腾讯 全覆盖 |
| 7 | 政策 | ≥3 项，含发布时间/责任部门/影响 |
| 8 | 端到端耗时 | ≤30 分钟（首跑） |

### 8.3 端到端跑通后

把 `output/healthcare-2026q2/` 整体复制到 `examples/医疗-2026Q2/`，作为样例供后续参考。

---

## 9. 关键决策日志

| # | 决策 | 理由 |
|---|---|---|
| 1 | 6 个 Skill 而非 5 | 渲染独立后，⑤ 成章官 专注"整合"，⑥ 渲染官 专注"画出来"，职责更纯 |
| 2 | session.json 驱动而非纯 prompt | 可重跑、可溯源、Standalone 调用也能复用 |
| 3 | 全局安装而非项目级 | 跨项目复用，符合"周报生成器"的全局 Skill / 项目 output 模式 |
| 4 | 通用打底 + 行业模板 | 一次写好所有行业能用，特定行业按需扩 `industry-templates/` |
| 5 | 数据来源 web + AI 混合 | 2026H1 数据超出训练 cutoff，必须 web 拿事实 |
| 6 | 多格式分层（md + md + html） | 源层可复用、整合层可阅读、HTML 可分享，三层各司其职 |
| 7 | 渲染走 visual-page skill | 行业分析天然有图表/图谱/timeline，visual-page 完美对位 |
| 8 | 首跑选医疗 | 用户指定，医疗行业资料丰富、维度齐全，适合做端到端 demo |

---

## 10. 落地步骤

1. ✅ 8 题决策拍板
2. ✅ 本 spec 文件已写入（`docs/superpowers/specs/2026-06-07-industry-analyzer-design.md`）
3. ✅ Spec 自审通过（详见 §10.1）
4. ⏳ 用户过目 spec
5. ⏳ 调 writing-plans skill 出实施计划
6. ⏳ 创建 6 个 Skill 的 SKILL.md + references/
7. ⏳ 跑通医疗-2026Q2 端到端 demo
8. ⏳ 把 demo 复制到 `examples/医疗-2026Q2/` 作为样例

### 10.1 Spec 自审小结

- **占位符扫描**：无 TBD/TODO，所有字段和契约有明确值
- **内部一致性**：6 个 Skill 命名（中英）、status 枚举（pending/in_progress/done/failed）、输出文件命名（01-/02-/03-/04- + 主稿 + html）、session.json status 字段在 §2 / §4 / §5 / §6 / §8 多处使用完全一致
- **范围检查**：单 spec 范围内可被一个 writing-plans 拆解实施，6 个 Skill 边界清晰
- **歧义检查**：Top 10 排序口径在 §5.1 明确为"按市值/营收"；"4 大厂"在 §5.3 明确为华为/阿里/百度/腾讯；"找不到"的处理在 §5 + §7 一致

---

## 11. 未来演进（预留）

- **行业模板库**：`industry-templates/{行业}/` 按需扩展（教育、金融、SaaS、餐饮 ...）
- **多行业横向对比**：支持 2-3 个行业 session 并排对比
- **增量更新**：只重跑过期的 Skill（如 Top 10 季度更新，政策月度更新）
- **多语言输出**：当前默认 zh-CN，预留 language 字段切换 en-US
- **自定义图表库**：visual-page skill 的图表如果不够用，渲染官可调 mckinsey-presentation-generator skill

---

## 12. 参考

- Sibling project: `~/Downloads/周报生成器/MiniMax-Code-周报撰写天团-设计方案.md`（角色化 Agent 天团、流水线、接力文件模式）
- Mavis Skill 体系：`~/.mavis/skills/`（全局安装规范）
- 渲染工具：visual-page skill（图表/SVG/对比表/timeline 渲染）
