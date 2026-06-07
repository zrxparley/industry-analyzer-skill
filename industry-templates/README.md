# 行业特化模板（industry-templates）

> 通用 Skill 已经能跑任何行业。如果某个行业需要"特殊处理"（如维度权重、典型公司库），把模板放这里。

---

## 什么时候需要写行业模板

当你发现：
- 通用 Skill 跑某个行业时，输出不准 / 缺关键信息
- 某个行业有"专属的 Top 公司库"或"特殊生态位"
- 某个行业的政策密度高，需要额外的"政策追踪"维度

→ 写一个 `industry-templates/{行业}/` 目录，里面放：
- `notes.md`：行业特殊性说明
- `top-enterprises.md`：典型 Top 10 候选名单（搜索起点）
- `ecosystem-hints.md`：特殊生态位 / 关键节点
- `policy-watchlist.md`：核心政策清单
- `vendors.md`：典型厂商 / 客户 / 案例

---

## 模板示例结构

```
industry-templates/
└── 医疗/
    ├── notes.md              # 行业特殊性说明
    ├── top-enterprises.md    # 医疗 Top 10 候选
    ├── ecosystem-hints.md    # 医疗生态关键节点
    ├── policy-watchlist.md   # 医疗核心政策
    └── vendors.md            # 医疗数字化厂商清单
```

---

## 写模板的最小建议

1. **top-enterprises.md**：列 8-12 家候选公司 + 一句话定位（让 Skill 跑的时候起点更准）
2. **ecosystem-hints.md**：列出 4 生态位的子环节（如医疗：上游→原料药/医疗器械/试剂）
3. **policy-watchlist.md**：3-5 项关键政策名 + 发布部门（Skill 会基于这些去搜全文）
4. **vendors.md**：4 大厂医疗方案候选 + 3-5 家垂直医疗信息化厂商

---

## 当前的模板状态

暂无任何行业模板。所有行业都走通用路径。

如果你跑完某个行业后觉得"该行业应该有个模板"，按上面的目录结构写一份提交即可。
