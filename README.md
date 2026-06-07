# 行业分析器 · Industry Analyzer

> 一个 6-Skill 流水线插件，跨项目复用的"行业全景"分析能力。
> 给定任意行业 → 自动产出 Top 10 头部企业 / 生态图谱 / 数字化方案 / 行业机会 4 维报告。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills: 6](https://img.shields.io/badge/Skills-6-blue.svg)](#6-个-skill-速查)
[![Status: 0.1.0](https://img.shields.io/badge/Status-0.1.0-green.svg)](CHANGELOG.md)

---

## 它能干什么

帮你把"行业全景"这件事拆成 4 个独立维度，自动跑一遍输出一份完整报告：

| 维度 | 解决的问题 |
|---|---|
| **头部企业** | 行业 Top 10 都有谁？按市值/营收排序 |
| **生态图谱** | 供应链上中下游怎么分布？哪些公司占据关键位？ |
| **数字化方案** | 华为/阿里/百度/腾讯 + 垂直厂商在行业的方案是什么？ |
| **行业机会** | 场景/痛点/政策/未来趋势 4 维洞察 |

输出物 3 层：
- **4 份分稿 `.md`**（中间产物，可单独查阅）
- **1 份主稿 `.md`**（跨维度洞察 + 行动建议）
- **1 份 HTML 可视化页**（可分享/可演示）

---

## 6 个 Skill 速查

| Skill | 中文名 | 必含要素 |
|---|---|---|
| `top-enterprise-analyzer` | 头部企业分析器 | 10 家公司 × {排名/营收/主营/份额/来源} |
| `ecosystem-mapper` | 生态图谱分析器 | 4 生态位 × ≥3 家公司 + Mermaid 图 |
| `digital-solutions-analyzer` | 数字化方案分析器 | 4 大厂全覆盖 + ≥3 垂直厂商 |
| `industry-opportunity-analyzer` | 行业机会分析器 | 4 大节：场景/痛点/政策/未来 |
| `industry-analysis-editor` | 行业分析成章官 | 5 块：执行摘要 + 4 章 + 跨维度洞察 + 行动建议 |
| `industry-analysis-html-renderer` | HTML 渲染官 | 4 大节都有可视化（排序表/SVG/对比/timeline）|

详见 [`skills/`](skills/) 目录。

---

## 安装

### 前置

- [Mavis](https://github.com/MiniMax-ai/MiniMax-Code)（或任何支持 Skill 加载的 AI Agent 框架）
- macOS / Linux（Windows 通过 WSL）

### 步骤

把 6 个 Skill 装到 Mavis 全局目录：

```bash
# 克隆本仓库
git clone https://github.com/zrxparley/industry-analyzer.git
cd industry-analyzer

# 复制 6 个 Skill 到 Mavis 全局
cp -R skills/* ~/.mavis/skills/

# 验证安装
mavis skill list mavis | grep -E "top-enterprise|ecosystem-mapper|digital-solutions|industry-opportunity|industry-analysis-editor|industry-analysis-html"
```

预期输出：6 个 Skill 全部识别。

---

## 怎么用

### 一键全流程

直接召唤 **行业分析成章官**（Skill 5），它会接管全流程：

```
"用 行业分析器 跑一份 医疗 行业的分析报告，时间窗 2024-2026，scope 中国"
```

成章官会：
1. 自动创建 `output/{行业-slug}/session.json`
2. 派发 ①②③④ 4 个分析 Skill 跑 4 份 md
3. 整合为 `industry-analysis-report.md`
4. 派发 ⑥ HTML 渲染官 出 `industry-analysis-report.html`

### 单独召唤某个 Skill

```
"用 头部企业分析器 跑 医疗 行业，session 在 output/医疗-2026Q2/"
"重跑 数字化方案分析器，session 在 output/医疗-2026Q2/"
"把 4 份 md 整合成主稿（用 行业分析成章官）"
```

### 完整工作流

```
用户: "分析 {行业}"
    ↓
⑤ 成章官 → 建 session.json
    ↓
① 头部企业分析器 → 01-top-enterprise.md
② 生态图谱分析器 → 02-ecosystem.md
③ 数字化方案分析器 → 03-digital-solutions.md
④ 行业机会分析器 → 04-opportunity.md
    ↓
⑤ 成章官（第二轮）→ industry-analysis-report.md
    ↓
⑥ HTML 渲染官 → industry-analysis-report.html
```

---

## 目录结构

```
industry-analyzer/
├── skills/                            # 6 个 Skill（核心）
│   ├── top-enterprise-analyzer/
│   ├── ecosystem-mapper/
│   ├── digital-solutions-analyzer/
│   ├── industry-opportunity-analyzer/
│   ├── industry-analysis-editor/
│   └── industry-analysis-html-renderer/
├── docs/
│   └── superpowers/specs/             # 设计 spec
├── examples/                          # 跑通的样例
│   ├── session-template.json
│   └── 医疗-2026Q2/                   # 首跑 demo
├── industry-templates/                # 行业特化模板（按需扩）
├── output/                            # 实际分析输出（gitignore 可选）
├── README.md
├── LICENSE
├── CHANGELOG.md
└── .gitignore
```

---

## session.json Schema

每个分析 session 有一个 `session.json`，记录配置和状态：

```json
{
  "session_id": "med-2026q2-001",
  "industry": "医疗",
  "industry_slug": "healthcare-2026q2",
  "time_window": "2024-2026",
  "scope": "中国",
  "language": "zh-CN",
  "audience": "internal",
  "status": {
    "top-enterprise": "pending",
    "ecosystem": "pending",
    "solutions": "pending",
    "opportunity": "pending",
    "report": "pending",
    "html": "pending"
  }
}
```

字段说明：
- `industry` / `industry_slug`：行业名 + URL-safe 标识
- `time_window`：时间窗（如"2024-2026"）
- `scope`：地理范围（中国 / 全球 / 区域）
- `audience`：目标读者（internal / client / investor）
- `status`：每个 Skill 的运行状态

完整 schema 见 `docs/superpowers/specs/2026-06-07-industry-analyzer-design.md` §4。

---

## 行业特化模板

通用 Skill 已能跑任何行业。如果某行业需要"特殊处理"，写一个 `industry-templates/{行业}/` 即可。结构：

```
industry-templates/
└── {行业}/
    ├── notes.md                 # 行业特殊性说明
    ├── top-enterprises.md       # 典型 Top 10 候选
    ├── ecosystem-hints.md       # 特殊生态位 / 关键节点
    ├── policy-watchlist.md      # 核心政策清单
    └── vendors.md               # 典型厂商 / 客户 / 案例
```

详见 `industry-templates/README.md`。

---

## 设计文档

完整设计 spec 在 [`docs/superpowers/specs/2026-06-07-industry-analyzer-design.md`](docs/superpowers/specs/2026-06-07-industry-analyzer-design.md)，包含：
- 8 个决策点的完整记录
- 6 个 Skill 的输入/输出/必含要素/stop_condition
- session.json schema
- 错误处理规则
- 验收清单

---

## 路线图

- [ ] 0.2.0：跑通完整 6-Skill pipeline 的"医疗"端到端 demo（4 个分析 + 成章官 + 渲染）
- [ ] 0.3.0：跑通"教育/SaaS/新能源"等其它行业 demo
- [ ] 0.4.0：增量更新（只重跑过期的 Skill）
- [ ] 0.5.0：多语言输出（en-US）
- [ ] 1.0.0：多行业横向对比

---

## 贡献

欢迎 PR！尤其是：
- 新行业的 `industry-templates/` 模板
- 6 个 Skill 的契约优化
- HTML 渲染的视觉改进

详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)（占位中）。

---

## 许可

[MIT](LICENSE)

---

## 致谢

- 设计灵感来自 [superpowers](https://github.com/obra/superpowers) 项目（Skill 化的工作流）
- 架构对齐 sibling project [ni-haixia-tcm-skill](https://github.com/zrxparley/ni-haixia-tcm-skill)
- 渲染工具：[visual-page skill](https://github.com/MiniMax-ai/MiniMax-Code) (mavis 自带)
