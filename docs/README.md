# qa-atlas 文档索引

> 按最近更新日期汇聚（倒序）。每份文档保持独立职责，不做强行合并，避免丢失论证与评审证据。

| 更新日期 | 文档 | 职责 | 状态 |
|---|---|---|---|
| 2026-12-04 | `QA-OWNER-ROLE-VIEW.md` | 角色视角方案：测试质量 Owner 画像、机会-方案树、7 天上手路径、指标与分阶段落地 | **方案稿 / 未落地** |
| 2026-12-04 | `AI-CAPABILITY-RESEARCH.md` | 能力分类与论据：六阶段、A/B/C 口径细化、B/C 与 Top3 推导关系、14 项能力映射 | 现行 |
| 2026-12-04 | `VISUAL-REVIEW-qa-atlas.md` | 视觉评审：A/B 决策、定稿增强、本轮证据迁移复评与验收 | 现行 |
| 2026-12-04 | `REQUIREMENT-ANALYSIS.md` | 需求分析：用户问题、主链路、功能优先级、新增验收标准 | 现行 |
| 2026-12-04 | `PRD-ai-test-capability-atlas.md` | 产品需求：目标、用户、功能范围、方案区与证据悬停提示定义 | 现行 |
| 2026-12-04 | `DEMO-PLAN-ai-test-capability-atlas.md` | Demo 叙事、首页降噪与详情阅读链、演示脚本、完成标准 | 现行 |
| 2026-12-04 | `METRICS-ai-test-capability-atlas.md` | 北极星指标、输入/护栏指标、事件建议、验证实验 | 现行 |
| 2026-12-04 | `OUTCOME-ROADMAP-ai-test-capability-atlas.md` | 结果导向路线图：研究→验证→定稿→上线 | 现行 |

## 阅读顺序建议

1. `REQUIREMENT-ANALYSIS.md` — 先看为什么做、做什么、不做什么。
2. `AI-CAPABILITY-RESEARCH.md` — 看能力分类依据与证据口径。
3. `PRD-ai-test-capability-atlas.md` — 看产品定义与功能范围。
4. `VISUAL-REVIEW-qa-atlas.md` — 看视觉决策、定稿与本轮证据迁移复评。
5. `DEMO-PLAN-ai-test-capability-atlas.md` — 看 Demo 叙事与演示脚本。
6. `METRICS-ai-test-capability-atlas.md` — 看如何衡量成功。
7. `OUTCOME-ROADMAP-ai-test-capability-atlas.md` — 看阶段路径。
8. `QA-OWNER-ROLE-VIEW.md` — 看生命周期之上的角色视角提案（尚未落地）。

## 为什么不做合并

这些文档分别承担“需求、研究、产品、评审、演示、指标、路线”七种不同职责，读者对象与使用场景不同。合并会让单篇过长、难以定位，且会丢失 A/B 决策与证据链路。因此采用本索引按日期汇聚，而非物理合并。

## 变更记录

| 日期 | 变更 |
|---|---|
| 2026-12-04 | 证据区删改为轻量 Hover 提示：删除详情独立证据大区块与导航项，证据等级 chip 悬停/聚焦展开浮层（A 级权威标准链接、B/C 推导说明），首页节点 tooltip 追加证据摘要；同步 PRD/Demo/需求/研究/视觉评审。 |
| 2026-12-04 | 详情去重与屏效重设计：阶段信息只保留顶部徽章、抽屉加宽至 600px、四问/方案/证据链接/Top3 改双栏、新增吸顶分区导航；同步 PRD/Demo/视觉评审。 |
| 2026-12-04 | 首页移除 A/B/C 证据等级；详情新增主流技术方案区与证据与依据面板；B/C 明确标注 Top3 推导关系；新增 `QA-OWNER-ROLE-VIEW.md` 角色视角方案稿（未落地）。 |
| 2026-12-04 | 新增国内大厂优先的技术原理与业界参考（`index.html` 详情抽屉）；删除 B 版中心辐射原型；新增本文档索引。 |
| 2026-12-04 | 按软件生命周期六阶段重做分类，A 版横向泳道定稿并上线。 |
| 2026-12-04 | 移除清单/优先尝试/推荐组合链路。 |
