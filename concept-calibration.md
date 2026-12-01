# 测试能力图谱 · 概念专家校准表

> 角色：测试开发专家。决策口径：`keep` 保留，`merge` 合并到上位名词，`rename` 改名。
> 成熟度：mature 成熟 / usable 可用 / emerging 演进中 / concept 概念。

| ID | 名称 | 决策 | 质量属性 | 测试对象 | 方法技术 | 执行方式 | 资产类型 | 成熟度 | 证据 | 理由 |
|---|---|---|---|---|---|---|---|---|---|---|
| pyramid | 测试金字塔 | keep | function|efficiency | org | strategy | manual | process | mature | 行业模型稳定，主流团队普遍采用 | 保留：测试分层投入的经典决策模型 |
| shift-left | 测试左移 | keep | function|efficiency | org|pipeline | strategy|practice | manual|auto | process | mature | 需求评审/静态扫描已大规模落地 | 保留：预防型质量策略主名词 |
| shift-right | 测试右移 | keep | reliability|observability | system|env | strategy|observe | auto | process|platform | usable | 灰度/拨测/混沌逐步普及但组织差异大 | 保留：线上质量反馈闭环主名词 |
| tdd | TDD 测试驱动开发 | keep | function | unit | practice|level | auto | tool|process | mature | JUnit/pytest/Jest 等生态成熟 | 保留：开发侧质量内建核心实践 |
| bdd | BDD 行为驱动开发 | keep | function | business | practice|strategy | manual|auto | process|tool | mature | Cucumber/SpecFlow 成熟，协作场景明确 | 保留：需求到用例的协作实践 |
| exploratory | 探索式测试 | keep | function | system|business | explore | manual | process | mature | 会话式测试长期存在且不可替代 | 保留：发现未知问题的手工实践 |
| risk-based | 风险驱动测试 | keep | function|efficiency | org | strategy|metric | manual | process | mature | 风险矩阵广泛但若落地需数据支撑 | 保留：资源分配与优先级决策模型 |
| unit | 单元测试 | keep | function | unit | level|practice | auto | tool|process | mature | 开发生态最成熟 | 保留：最小粒度测试层级 |
| integration | 集成测试 | keep | function|reliability | api|unit | level|contract | auto | tool|process | mature | 接口/契约工具成熟 | 保留：模块协作验证层级 |
| system | 系统测试 | keep | function|reliability | system|business | level|type | manual|auto | tool|process | mature | 端到端验证体系成熟 | 保留：完整系统验证层级 |
| acceptance | 验收测试 | keep | function | business|system | level|type | manual | process | mature | UAT/合同验收长期存在 | 保留：交付确认关口 |
| smoke | 冒烟测试 | keep | function|reliability | system|pipeline | type|practice | auto | tool|process | mature | CI 首道门禁普遍使用 | 保留：快速准入检查 |
| regression | 回归测试 | keep | function|reliability | system|api|ui | type|practice | auto | tool|process | mature | 自动化回归是持续交付安全网 | 保留：变更保障核心名词 |
| api-test | 接口测试 | keep | function|security | api | type|contract | manual|auto | tool | mature | Postman/REST Assured 等成熟 | 保留：业务验证主战场 |
| contract | 契约测试 | keep | function|compatibility | api | contract | auto | tool|process | mature | Pact/Spring Cloud Contract 成熟 | 保留：微服务兼容性专项 |
| ui-test | UI 测试 | keep | function|usability|compatibility | ui | type | manual|auto | tool | mature | 浏览器/移动端工具成熟 | 保留：用户可见层验证 |
| e2e | 端到端测试 | keep | function|reliability | system|business | type|practice | manual|auto | tool|process | mature | Playwright/Cypress 支撑完整旅程 | 保留：与系统测试区分在“场景链路”视角 |
| ui-auto | UI 自动化 | keep | function|usability | ui | type|practice | auto | tool|platform | mature | 框架成熟但维护成本高 | 保留：执行方式明确的自动化分支 |
| api-auto | 接口自动化 | keep | function|efficiency | api | type|practice | auto | tool|platform | mature | 投入产出比高，CI 集成成熟 | 保留：高性价比自动化分支 |
| framework | 自动化框架 | keep | efficiency | org|pipeline | platform|practice | auto | platform|tool | mature | pytest/TestNG/Robot 生态成熟 | 保留：承载 page-object 的上位名词 |
| continuous | 持续测试 | keep | efficiency|function | pipeline | strategy|practice | auto | platform|process | mature | CI/CD 内普遍实践 | 保留：流水线内测试总称 |
| test-data | 测试数据管理 | keep | efficiency|function | data|env | practice | auto | data|platform | mature | 脱敏/构造工具成熟 | 保留：稳定性与合规关键资产 |
| page-object | Page Object 模式 | merge | function|efficiency | ui | practice | auto | process|tool | mature | 属于框架设计模式而非独立能力 | 合并到 framework：避免与自动化框架重复 |
| load | 负载测试 | keep | performance | system|api | type|metric | auto | tool|metric | mature | JMeter/k6 成熟 | 保留：预期负载验证 |
| stress | 压力测试 | keep | performance|reliability | system | type|chaos | auto | tool|metric | mature | 极限与降级验证成熟 | 保留：超预期负载验证 |
| concurrency | 并发测试 | keep | performance|reliability | api|data | type|practice | auto | tool|metric | mature | 竞态/死锁验证工具成熟 | 保留：一致性风险独立成项 |
| benchmark | 基准测试 | keep | performance | system | type|metric | auto | tool|metric | mature | 基线与回归对比成熟 | 保留：性能标尺 |
| capacity | 容量测试 | keep | performance|efficiency | system|env | type|metric | auto | metric|platform | mature | 容量规划实践成熟 | 保留：扩容与成本决策 |
| stability | 稳定性测试 | keep | performance|reliability | system | type|practice | auto | tool|metric | mature | 长时间运行验证成熟 | 保留：耐久与泄漏发现 |
| perf-monitor | 性能监控 | merge | performance|observability | system | observe|metric | auto | metric|tool | mature | APM 已覆盖该能力 | 合并到 apm：避免与 APM/指标重复 |
| security | 安全测试 | keep | security | system|api | type|practice | manual|auto | tool|process | mature | SAST/DAST/SCA 生态成熟 | 保留：安全质量属性主名词 |
| compatibility | 兼容性测试 | keep | compatibility | ui|env | type|practice | manual|auto | tool|platform | mature | 云真机/云浏览器成熟 | 保留：环境覆盖主名词 |
| reliability | 可靠性测试 | keep | reliability | system | type|practice | auto | tool|process | mature | 容错/恢复验证成熟 | 保留：韧性质量属性主名词 |
| chaos | 混沌工程 | keep | reliability | env|system | chaos|practice | auto | tool|platform | emerging | 工具成熟但组织采用仍在增长 | 保留：主动故障注入实践，挂在可靠性下 |
| usability | 易用性测试 | keep | usability | ui|business | type|practice | manual | process | mature | 任务模型与问卷成熟 | 保留：体验质量属性 |
| accessibility | 无障碍测试 | keep | usability|compatibility | ui | type|practice | manual|auto | tool|process | mature | WCAG/axe 标准成熟 | 保留：合规属性独立成项 |
| logging | 日志 | keep | observability | env|system | observe | auto | tool|data | mature | ELK/Loki 成熟 | 保留：可观测基础能力 |
| metrics | 指标监控 | rename | observability|efficiency | system|org | observe|metric | auto | metric|tool | mature | Prometheus/Grafana 成熟 | 改名：原“指标”与维度轴混淆，改为“指标监控” |
| tracing | 链路追踪 | keep | observability|performance | system | observe | auto | tool|metric | mature | OpenTelemetry/Jaeger 成熟 | 保留：分布式定位主名词 |
| alerting | 告警 | keep | observability|reliability | env|system | observe|practice | auto | platform|process | mature | Alertmanager/PagerDuty 成熟 | 保留：响应闭环主名词 |
| apm | APM 应用性能管理 | keep | observability|performance | system | observe|metric | auto | tool|platform | mature | SkyWalking/Dynatrace 等成熟 | 保留：吸收性能监控后的上位名词 |
| synthetic | 拨测 | keep | observability|function|reliability | system|business | observe|type | auto | tool|platform | mature | 主动探测产品成熟 | 保留：线上主动体验验证 |
| defect | 缺陷管理 | keep | function|efficiency | org | metric|process | manual|auto | process|tool | mature | Jira/禅道成熟 | 保留：质量过程核心对象 |
| coverage | 测试覆盖率 | keep | function|efficiency | unit|api|system | metric | auto | metric|tool | mature | JaCoCo/Istanbul 成熟 | 保留：充分性度量主名词 |
| quality-gate | 质量门禁 | keep | function|efficiency|security | pipeline | metric|strategy | auto | process|platform | mature | SonarQube/CI 门禁成熟 | 保留：流程卡点主名词 |
| dora | DORA 指标 | keep | efficiency|observability | org|pipeline | metric | auto | metric|process | mature | 行业公认四指标 | 保留：研发效能度量标准 |
| test-report | 测试报告 | keep | efficiency | org | metric|process | manual|auto | process | mature | 报告工具成熟 | 保留：发布决策沟通产物 |
| quality-profile | 质量画像 | keep | efficiency|observability | org | metric|observe | auto | metric|platform | emerging | 需要数据平台支撑，普及度提升中 | 保留：综合洞察产物 |
| cicd | CI/CD 持续集成交付 | keep | efficiency | pipeline | platform|practice | auto | platform|tool | mature | Jenkins/GitHub Actions 成熟 | 保留：交付流水线主名词 |
| test-platform | 测试平台 | keep | efficiency | org|pipeline | platform | auto | platform|tool | mature | MeterSphere/TestOps 等成熟 | 保留：能力产品化主名词 |
| mock | Mock / Stub | keep | function|efficiency | api|data|env | practice | auto | tool|data | mature | Mockito/WireMock 成熟 | 保留：隔离依赖基础设施 |
| test-env | 测试环境 | keep | efficiency|compatibility | env | platform|practice | auto | platform|env | mature | K8s/Terraform 成熟 | 保留：吸收容器化后的上位名词 |
| traffic-replay | 流量回放 | keep | function|reliability | data|system | practice|type | auto | data|platform | emerging | 工具可用但落地门槛较高 | 保留：真实流量验证实践 |
| container | 容器化 | merge | efficiency|compatibility | env | platform | auto | platform|tool | mature | 属于环境实现方式 | 合并到 test-env：不作为独立测试能力名词 |
| static-scan | 静态代码扫描 | keep | function|security|efficiency | unit|pipeline | practice|strategy | auto | tool|process | mature | SonarQube/Semgrep 成熟 | 保留：左移质量内建核心实践 |
| canary | 灰度发布 | keep | reliability|efficiency | env|system | strategy|practice | auto | platform|process | mature | Argo Rollouts/Istio 成熟 | 保留：发布风险控制主名词 |
| cloud-device | 云真机 / 设备农场 | keep | compatibility | env|ui | type|platform | auto | platform|tool | mature | BrowserStack/阿里云真机成熟 | 保留：兼容性基础设施 |
| ai-case | AI 用例生成 | keep | function|efficiency | business|unit|api | practice | ai|auto | tool|platform | emerging | LLM 生成能力可用但需人工评审 | 保留：AI 原生能力入口 |
| self-healing | 自愈测试 | keep | function|efficiency | ui | practice | ai|auto | tool|platform | emerging | Healenium/Mabl 等可用 | 保留：解决 UI 自动化脆弱性 |
| ai-defect | 智能缺陷分析 | keep | function|efficiency | org | practice|metric | ai|auto | platform|tool | emerging | 去重/分类可用，根因仍在演进 | 保留：AI 增强缺陷治理 |
| ai-perf | 智能压测 | keep | performance|efficiency | system | practice|metric | ai|auto | tool|platform | emerging | 智能建模与归因早期可用 | 保留：AI 增强性能测试 |
| ai-log | 智能日志分析 | keep | observability|reliability | env|system | observe|practice | ai|auto | platform|tool | emerging | AIOps 工具逐步成熟 | 保留：AI 增强可观测 |
| ai-analysis | AI 质量洞察 | keep | efficiency|function | org | metric|strategy | ai|auto | platform|metric | concept | 多为平台愿景，标准化不足 | 保留：AI 决策层愿景名词，标为概念级 |

## 合并清单

- **Page Object 模式** → 合并到上位名词：合并到 framework：避免与自动化框架重复
- **性能监控** → 合并到上位名词：合并到 apm：避免与 APM/指标重复
- **容器化** → 合并到上位名词：合并到 test-env：不作为独立测试能力名词

## 改名清单

- **指标监控**：改名：原“指标”与维度轴混淆，改为“指标监控”
