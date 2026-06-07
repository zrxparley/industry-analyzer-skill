# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-07

### Added
- 6 个核心 Skill（首次发布）：
  - `top-enterprise-analyzer` — 头部企业 Top 10 排名
  - `ecosystem-mapper` — 供应链生态图谱
  - `digital-solutions-analyzer` — 4 大厂 + 垂直厂商数字化方案
  - `industry-opportunity-analyzer` — 场景/痛点/政策/未来 4 维机会
  - `industry-analysis-editor` — 整合主稿的成章官
  - `industry-analysis-html-renderer` — 可视化 HTML 渲染
- session.json 驱动的可重跑/可溯源会话机制
- 通用打底 + 行业特化模板（`industry-templates/`）的扩展点
- 首跑 demo：医疗行业 2026Q2 session（Top 10 头部企业 + 数据缺口附录）
- 设计 spec：`docs/superpowers/specs/2026-06-07-industry-analyzer-design.md`

### Notes
- 当前为 0.1.0 版，通用能力已可跑任意行业
- 首跑选"医疗"作为 demo，其它行业模板按需扩
