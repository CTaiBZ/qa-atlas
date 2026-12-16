# AI 测试能力图谱

一张以 ISTQB CTFL v4.0 测试过程为主轴的交互式能力地图，帮助测试人员与研发团队在一屏内看清 AI 在测试全过程的作用，以及测试活动如何贯穿软件生命周期。

## 在线访问

<https://ctaibz.github.io/qa-atlas/>

站点由 GitHub Pages 从 `main` 分支自动构建发布。

## 功能

- **六阶段主轴**：按 ISTQB Fundamental Test Process 组织测试计划、测试分析、测试设计、测试实现、测试执行、测试完成六个阶段，测试监控与控制作为贯穿活动。
- **14 项 AI 测试能力**：归入对应阶段，点击节点打开详情抽屉，查看定义、方案、证据与外部参考。
- **搜索与筛选**：支持关键词搜索，以及阶段、场景、角色三维筛选。
- **Agent 评测方法框架**：独立于能力清单的阅读层，用五段问题链说明如何验证 Agent 的测试结果可信，包含检查清单与红线。
- **SDLC × STLC 关系矩阵**：展示测试活动在软件生命周期各阶段的分布与贯穿关系。

项目聚焦"用 AI 做测试"。它不是测试平台、自动化框架、工具选型库或 CI/CD 产品；Agent 评测部分只说明验证方法，不扩展为"测试 AI 系统本身"的能力清单。

## 本地运行

项目是纯静态单页，无需构建。直接双击打开 `index.html` 即可查看。

如需通过本地 HTTP 服务预览，在项目目录执行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000/>。

## 目录结构

```text
qa-atlas/
├── index.html                   # 站点入口：图谱、筛选、详情抽屉、评测框架与关系矩阵
├── agent-eval/                  # Agent 评测总结与配图
│   ├── Agent评测知识分享.md
│   └── assets/
├── docs/                        # 需求、研究、产品、评审、演示、指标与路线图文档
│   └── README.md                # 详细文档索引
└── concept-calibration.*        # 概念校准的中间产物（md / tsv / json）
```

## 数据与依据

- 阶段划分依据 ISTQB CTFL v4.0 Fundamental Test Process。
- 测试活动与生命周期关系依据 SDLC / STLC 结构与 Boehm 修复成本曲线。
- Agent 评测方法参考 `agent-eval/Agent评测知识分享.md`，并附 OpenAI、Microsoft、Google Cloud、Anthropic 的公开来源链接。

## 详细文档

需求、研究、PRD、视觉评审、Demo 方案、指标与路线图见 [`docs/README.md`](docs/README.md)。
