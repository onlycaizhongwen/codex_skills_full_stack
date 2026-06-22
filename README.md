# Codex Skills Full Stack

一套面向 Codex / oh-my-codex 的全栈开发技能链，用 `S01` 到 `S30` 将一个项目从自然语言需求推进到架构、数据、后端、前端、质量、DevOps、发布和监控。它不是单个脚手架，而是一组可按依赖顺序加载的 instruction skills，适合传统 Web、企业系统、AI 大模型应用、RAG、Agent、多模态和混合型项目。

## 项目定位

本仓库提供 `.codex/instructions/` 指令包，核心目标是让 Codex 在复杂项目中按确定流程产出可追溯的设计、代码和交付材料。

- 用 `registry.yaml` 描述 30 个技能的 DAG 依赖、输入输出、检查点和执行策略。
- 用 `system.md` 定义全局角色、通用原则、OpenSpec、Mermaid、中文文档等约束。
- 用 `skills.md` 提供技能索引、阶段速查和执行顺序说明。
- 用 `skills/Sxx-*.md` 承载每个技能的输入、输出、提示词和行为规则。

## 目录结构

```text
.codex/
  instructions/
    system.md                 # 全局系统指令
    registry.yaml             # 技能 DAG、依赖、检查点、产物声明
    skills.md                 # 技能索引与使用说明
    skills/
      S01-requirement.extract.md
      S02-user_journey.map.md
      ...
      S30-monitor.setup.md
```

运行技能链后，目标项目通常会生成以下产物：

```text
docs/skill-chain/             # 需求、架构、技术栈、校验、部署、发布等 Markdown 文档
openspec/                     # OpenSpec project/specs/changes
backend/                      # 后端代码
pages/ components/ store/ api/# 前端页面、组件、状态与 API 客户端
schema.sql migrations/ seed.sql
tests/unit/ tests/e2e/
.github/workflows/
Dockerfile docker-compose.yml .env.example
monitoring/
```

## 技能架构骨架

```mermaid
flowchart TB
  A[全局指令 system.md] --> B[技能注册表 registry.yaml]
  C[技能索引 skills.md] --> B
  B --> D[需求阶段 S01-S05]
  B --> E[设计阶段 S06-S08]
  B --> F[数据层 S09-S11]
  B --> G[后端开发 S12-S15]
  B --> H[前端开发 S16-S19]
  B --> I[质量保障 S20-S23]
  B --> J[工程交付 S24-S30]

  D --> E
  D --> F
  E --> G
  E --> H
  F --> G
  G --> I
  H --> I
  I --> J
```

## 技能清单

| 阶段 | 技能 | 目标产物 |
| --- | --- | --- |
| 需求 | `S01 requirement.extract` | `docs/skill-chain/requirements.md` |
| 需求 | `S02 user_journey.map` | `docs/skill-chain/user_journey.md` |
| 需求 / 建模 | `S03 domain_modeling` | `docs/skill-chain/domain_model.md`、`openspec/project.md`、`openspec/specs/` |
| 需求 / 契约 | `S04 api_contract.gen` | `docs/skill-chain/api_contract.md`、`openspec/changes/` |
| 架构 | `S05 architecture.recommend` | `docs/skill-chain/architecture.md` |
| 架构 | `S06 tech_stack.selector` | `docs/skill-chain/tech_stack.md` |
| 架构 | `S07 module_design` | `docs/skill-chain/module_design.md` |
| 安全 | `S08 security.design_review` | `docs/skill-chain/security_design.md` |
| 数据 | `S09 schema.design` | `schema.sql` |
| 数据 | `S10 migration.gen` | `migrations/` |
| 数据 | `S11 seed_data.gen` | `seed.sql` |
| 后端 | `S12 crud.gen` | `backend/` |
| 后端 | `S13 auth.impl` | `backend/` |
| 后端 | `S14 biz_logic.impl` | `backend/` |
| 后端 | `S15 error_handling.design` | `backend/` |
| 前端 | `S16 ui_scaffold.gen` | `pages/` |
| 前端 | `S17 component.generate` | `components/` |
| 前端 | `S18 state_design` | `store/` |
| 前端 | `S19 api_client.gen` | `api/` |
| 质量 | `S20 contract_validation` | `docs/skill-chain/validation_report.md` |
| 质量 | `S21 unit_test.gen` | `tests/unit/` |
| 质量 | `S22 e2e_test.scenario` | `tests/e2e/` |
| 质量 | `S23 code_review.automation` | `docs/skill-chain/review_report.md` |
| DevOps | `S24 dockerize` | `Dockerfile`、`docker-compose.yml` |
| DevOps | `S25 ci_pipeline.gen` | `.github/workflows/` |
| DevOps | `S26 env_config.manage` | `.env.example` |
| 交付 | `S27 deploy.guide` | `docs/skill-chain/DEPLOY.md` |
| 交付 | `S28 changelog.gen` | `docs/skill-chain/CHANGELOG.md` |
| 交付 | `S29 release_note.gen` | `docs/skill-chain/RELEASE.md` |
| 监控 | `S30 monitor.setup` | `monitoring/` |

## 执行流程

技能链按 `registry.yaml` 的 `depends_on` 字段执行。推荐流程如下：

```mermaid
flowchart LR
  S1[S01 需求提取] --> A1{审批}
  A1 --> S2[S02 用户旅程]
  S2 --> A2{审批}
  A2 --> S3[S03 领域建模 + OpenSpec]
  S3 --> A3{审批}
  A3 --> S4[S04 API 契约]
  S4 --> A4{审批}
  A4 --> S5[S05 架构推荐]
  S5 --> A5{审批}
  A5 --> S6[S06 技术栈]
  S6 --> A6{审批}
  A6 --> S7[S07 模块设计]
  S7 --> A7{审批并冻结 baseline}
  A7 --> S8[S08 安全设计]
  S8 --> S9[S09-S19 数据/后端/前端]
  S9 --> S20[S20-S23 质量保障]
  S20 --> S24[S24-S30 工程交付]
```

关键门禁：

- `S01` 到 `S07` 每个里程碑完成后必须等待用户明确回复 `APPROVED` 或 `批准`。
- 未完成 `S07` 审批前，不进入 `S08`。
- `S07` 获批后，OpenSpec baseline 视为冻结，后续设计、代码、测试和交付都要追溯到 OpenSpec。
- `S12` 后要求后端接口可调用。
- `S20` 后要求前后端契约一致。
- `S23` 后要求无严重代码审查问题。
- `S27` 后要求系统达到可部署状态。

## 使用说明

### 1. 放入 Codex 项目

将本仓库的 `.codex/instructions/` 放在目标项目根目录。Codex 会读取这些 instruction 文件作为项目级工作约束。

### 2. 从第一个技能开始

在 Codex 对话中输入：

```text
加载 <skill id="S1">，开始全栈项目开发
```

也可以指定连续技能，但必须遵守审批门禁：

```text
依次加载 <skill id="S1">、<skill id="S2">、<skill id="S3">，完成需求分析与领域建模
```

### 3. 按产物继续推进

每个技能都声明了输入和输出。下一步执行前，先确认上一步产物存在且内容可追溯。例如：

- `S04 api_contract.gen` 依赖 `S03 domain_modeling` 的领域模型和 OpenSpec。
- `S12 crud.gen` 依赖 API 契约、数据库结构、技术栈和模块设计。
- `S20 contract_validation` 会对 OpenSpec、API 契约、后端实现和前端 API 客户端做一致性校验。

### 4. 使用 OpenSpec 管理需求追溯

从 `S03` 开始维护 `openspec/`：

- `openspec/project.md` 描述项目背景。
- `openspec/specs/` 记录 capability、requirement 和 scenario。
- `openspec/changes/` 记录 API、能力或交付变更。

后续代码、测试、监控和发布说明都应能追溯到 OpenSpec requirement 或 scenario。

## 设计原则

- **DAG 优先**：严格按 `registry.yaml` 依赖执行，不跳步。
- **中文 Markdown 优先**：文档产物统一输出为中文 Markdown。
- **OpenSpec 优先**：需求、API、服务边界、测试和交付内容必须可追溯。
- **Mermaid 优先**：架构图、技术栈图、模块关系图、服务拓扑图和数据流图使用 Mermaid。
- **双模兼容**：同一套技能兼容传统 Web 项目和 AI 大模型项目。
- **混合选型**：支持 Python、Go、Java、Spring Cloud Alibaba、向量数据库、BERT、RAG、Agent 等组合。
- **门禁明确**：关键阶段需要人工审批，避免从模糊需求直接进入实现。

## 典型场景

### 传统 Web / 管理系统

适用于 CRM、审批流、报表系统、后台管理、表单系统等。技能链会重点生成需求、领域模型、数据库结构、CRUD、鉴权、前端页面和部署配置。

### AI 大模型项目

适用于 LLM 对话、RAG 知识库、语义搜索、Agent 编排、多模态分析等。技能链会额外关注：

- LLM Gateway 与模型出口治理。
- 向量检索、Embedding、知识入库和引用来源。
- Prompt 安全、Token 限流、语义缓存和可观测性。
- Python AI 服务与 Java / Go 业务核心之间的边界。

### 混合型项目

适用于传统业务系统叠加 AI 能力的场景。推荐让业务核心负责鉴权、审计、任务编排和数据一致性，AI 服务只处理模型推理、检索增强和智能分析。

## 扩展新技能

新增技能时建议遵守以下约定：

1. 在 `.codex/instructions/skills/` 新增 `Sxx-name.md`。
2. 在文件顶部使用 `<skill id="Sxx" name="...">` 包裹技能内容。
3. 写清 `Meta`、输入、输出、Prompt、行为规则和使用示例。
4. 在 `registry.yaml` 中登记 `id`、`name`、`category`、`inputs`、`outputs`、`depends_on`。
5. 在 `skills.md` 中补充索引和执行说明。
6. 如果技能产生文档，默认写入 `docs/skill-chain/`；规格类内容写入 `openspec/`。

## 维护建议

- 修改技能提示词后，同步更新 `registry.yaml` 的输入输出声明。
- 修改执行顺序后，同步检查检查点和下游依赖。
- 修改面向 AI 项目的约束时，重点复核 `S05`、`S06`、`S08`、`S20`、`S30`。
- 发布前检查 Markdown 编码为 UTF-8，确保 GitHub 上中文可正常显示。

## 许可证

当前仓库未声明许可证。对外分发或商业使用前，建议补充 `LICENSE`。
