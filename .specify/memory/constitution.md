<!--
Sync Impact Report:
Version: 1.0.0 (Initial Constitution)
Modified principles: N/A (Initial version)
Added sections: All core principles and governance framework
Removed sections: N/A
Templates status:
  - .specify/templates/plan-template.md: ⚠ pending validation
  - .specify/templates/spec-template.md: ⚠ pending validation
  - .specify/templates/tasks-template.md: ⚠ pending validation
Follow-up TODOs: Validate consistency across all template files after constitution establishment
-->

# Journey 7 (J7) Constitution

## Core Principles

### I. Performance-First Development (NON-NEGOTIABLE)

**用户体验由性能定义。所有功能必须以可测量的性能指标为先导。**

- AI 事件卡生成必须满足：P50 ≤ 3s、P95 ≤ 6s（端到端延迟）
- 图像生成采用少步模型（SDXL-Turbo/LCM，1-4 步），避免传统扩散模型的高延迟
- 超时策略：占位卡 + 后台异步完成 + 无感替换（绝不阻塞用户流程）
- 性能指标必须在每个 PR 的测试报告中体现（使用性能测试工具如 k6、Locust 或内置 profiler）

**理由**：产品核心价值承诺是"秒级事件卡"，延迟超过 6s 将破坏"即时成就感"体验。

### II. Privacy by Design (NON-NEGOTIABLE)

**隐私保护是产品的基本信任契约，必须从架构层面保障。**

- 默认最小化数据收集：仅保留 AI 结构化输出（title/summary/date/topics），原始素材按用户策略处理
- 三档隐私策略必须在代码中显式实现并审计：
  1. 仅本地（Local Only）：所有处理在设备端，零上传
  2. 上传即删（Process & Delete）：服务端处理后立即删除原始数据
  3. 云端保留（Cloud Backup）：明确告知并获取用户同意
- iOS Journaling Suggestions 集成必须严格遵循 Apple 隐私标准：仅在用户 picker 选择后共享数据
- 所有网络请求必须使用 HTTPS/TLS 1.3+，敏感数据传输时额外加密（端到端加密 E2EE）
- 删除操作必须不可逆：数据库软删除后 30 天内硬删除，并清理所有关联存储

**理由**：隐私违规可能导致法律风险（GDPR/CCPA）及用户信任崩溃，且 Apple App Store 审核严格。

### III. Test-Driven Development (TDD) Discipline

**所有新功能和重构必须先编写测试，测试失败后再实现代码。**

- 测试金字塔结构：
  - 单元测试（70%）：覆盖核心逻辑（AI 解析、数据转换、业务规则）
  - 集成测试（20%）：API 契约、数据库交互、第三方服务（AI 模型、图像生成）
  - E2E 测试（10%）：关键用户路径（快速记录 → 事件卡生成 → 周收束）
- 测试覆盖率要求：核心模块 ≥ 80%，新功能 ≥ 90%
- CI/CD 必须运行全量测试，失败则阻塞合并
- 性能测试纳入回归测试：P95 延迟超过基线 10% 视为失败

**理由**：AI 多模态系统复杂度高，TDD 可提前发现边界情况并降低回归风险。

### IV. API Contract Stability

**服务间契约和数据模型变更必须向后兼容，或通过版本化隔离破坏性变更。**

- AI 结构化输出 Schema（JSON）必须严格定义并版本化：
  ```json
  {
    "schema_version": "1.0",
    "title": "string (max 24 chars)",
    "summary": "string (max 120 chars)",
    "normalized_date": "YYYY-MM-DD",
    "topics": ["string array"]
  }
  ```
- Schema 变更分类：
  - PATCH：新增可选字段（向后兼容）
  - MINOR：新增必填字段但提供默认值（向后兼容）
  - MAJOR：删除字段或改变数据类型（破坏性变更，需新版本端点）
- 所有 API 端点必须包含版本号（如 `/v1/events`），弃用版本保留至少 3 个月并提供迁移指南
- 集成测试必须覆盖契约验证（使用 Pact 或 JSON Schema Validator）

**理由**：多端协作（移动端/服务端）中，契约破坏会导致生产事故。

### V. Modular Architecture & Separation of Concerns

**代码必须按职责清晰分层，避免单体耦合。**

- 强制分层架构（Clean Architecture 风格）：
  1. **Presentation Layer**：UI 组件/ViewModel（SwiftUI/React），仅负责渲染和用户交互
  2. **Business Logic Layer**：用例（Use Cases）/领域服务，包含业务规则（如周收束逻辑、隐私策略判断）
  3. **Data Layer**：Repository 模式抽象数据源（本地数据库/网络 API/iOS Journal Suggestions）
  4. **Infrastructure Layer**：AI 服务客户端、图像生成适配器、网络层
- 依赖倒置：上层依赖接口（Protocol/Interface），具体实现注入
- 每个模块必须可独立测试（Mock 外部依赖）
- 禁止跨层直接调用（如 UI 直接操作数据库）

**理由**：模块化提升可测试性和可维护性，支持未来扩展（如多风格包、动效微章）。

### VI. Observability & Debugging

**系统行为必须可观测，问题必须可快速定位。**

- 结构化日志必须包含：
  - 请求 ID（trace_id）：跨服务追踪
  - 用户 ID（脱敏）：用户行为分析
  - 时间戳、日志级别、模块名、错误堆栈
- 关键指标监控（使用 OpenTelemetry 或类似标准）：
  - 请求延迟（P50/P95/P99）
  - 错误率（按端点/服务分类）
  - AI 模型推理时间、图像生成时间
  - 数据库查询耗时
- 错误报告必须包含上下文（用户操作路径、设备信息、网络状态）
- 生产环境日志必须脱敏（删除 PII：个人姓名、地址、原始图片 URL）

**理由**：AI 系统的非确定性和异步特性使得可观测性成为必需。

### VII. Security & Vulnerability Management

**安全漏洞必须主动扫描并及时修复。**

- 依赖库必须通过自动化工具扫描（npm audit/pip-audit/SwiftLint），高危漏洞必须在 7 天内修复
- 所有用户输入必须验证和净化：
  - 文本长度限制（标题 ≤ 24 字符，摘要 ≤ 120 字符）
  - 图片上传限制（格式：JPG/PNG/HEIC，大小 ≤ 10MB，数量 ≤ 9）
  - SQL 注入防护：使用参数化查询或 ORM
  - XSS 防护：输出 HTML 时转义
- API 必须包含速率限制（Rate Limiting）：防止滥用和 DDoS
- 敏感配置（API Key/数据库密码）必须通过环境变量或密钥管理服务（AWS Secrets Manager/Azure Key Vault）注入，禁止硬编码

**理由**：安全漏洞可能导致用户数据泄露、服务中断和法律诉讼。

### VIII. Incremental Delivery & Feature Flagging

**新功能必须通过渐进式发布验证，降低全量上线风险。**

- 功能开关（Feature Flags）策略：
  - 新功能默认关闭，通过远程配置逐步开启（如 Firebase Remote Config）
  - 支持 A/B 测试：对比不同实现的用户指标（留存率、事件创建完成率）
  - 紧急回滚能力：发现问题立即关闭功能，无需重新发版
- MVP 优先级（MoSCoW 方法）：
  - Must：快速记录（A）、事件卡（B）、周收束（C）、周视图（D）、隐私策略（F）、基础分享（G）
  - Should（M1+）：主题筛选、月度聚合、趋势分析
  - Could（M2）：多风格包、动效微章
  - Won't：复杂可视化、社交协作
- 每个迭代交付可独立验证的用户价值（如"快速记录 + 占位卡"先上线，图像生成后续优化）

**理由**：产品复杂度高（AI + 多端），渐进式验证可降低失败成本并快速迭代。

## Quality Standards

### Code Review & Collaboration

**所有代码变更必须经过审查，确保质量和知识共享。**

- PR 必须包含：
  - 清晰的变更描述（What/Why/How）
  - 相关 Issue/Task 链接
  - 测试用例及覆盖率报告
  - 性能影响评估（如涉及关键路径）
- 审查 Checklist：
  - ✅ 符合架构分层原则
  - ✅ 测试覆盖率达标
  - ✅ 无明显性能瓶颈
  - ✅ 代码风格一致（通过 Linter 自动检查）
  - ✅ 无安全漏洞
- 审查时限：非紧急 PR 在 24 小时内完成首轮审查

### Documentation Standards

**代码必须自解释，复杂逻辑必须文档化。**

- README 必须包含：项目概述、快速开始、架构图、环境变量说明
- API 文档必须自动生成（Swagger/OpenAPI 或类似工具）
- 复杂算法/业务规则必须有内联注释或单独设计文档（如周收束生成逻辑、隐私策略判断流程图）
- 架构决策记录（ADR）：重大技术选型（如选择 SDXL-Turbo 而非 Stable Diffusion）必须文档化，包含背景、选项对比、决策理由

### Simplicity & Technical Debt Management

**优先简单解决方案，技术债务必须可控。**

- YAGNI 原则：不实现当前不需要的功能（如 MVP 阶段不做复杂小道可视化）
- 技术债务管理：
  - 每次 Sprint 分配至少 20% 时间偿还技术债
  - 债务必须记录在 Issue 中并标记优先级（Critical/High/Medium/Low）
  - 关键路径的债务（如性能优化、安全漏洞）必须在下个 Sprint 解决
- 重构必须有测试保护：重构前覆盖率达标，重构后测试全部通过

## Development Workflow

### Version Control & Branching Strategy

**代码版本管理必须清晰，支持并行开发和快速回滚。**

- Git Flow 变体：
  - `main`：生产环境，仅接受来自 `release/*` 的合并
  - `develop`：开发主分支，集成所有特性
  - `feature/*`：功能分支，从 `develop` 切出，完成后合并回 `develop`
  - `release/*`：发布分支，冻结功能，仅修复 bug
  - `hotfix/*`：紧急修复，从 `main` 切出，修复后合并回 `main` 和 `develop`
- Commit 规范（Conventional Commits）：
  - `feat: 添加事件卡生成占位符逻辑`
  - `fix: 修复周收束日期边界判断错误`
  - `perf: 优化 AI 解析并发处理，P95 降低 1.2s`
  - `docs: 更新隐私策略说明`
  - `test: 增加周视图聚合逻辑的单元测试`

### CI/CD Pipeline

**自动化流程必须覆盖构建、测试、部署全生命周期。**

- CI 阶段（每次 PR 触发）：
  1. 代码风格检查（Linter/Formatter）
  2. 单元测试 + 集成测试
  3. 代码覆盖率报告（未达标则警告）
  4. 依赖漏洞扫描
  5. 构建产物验证
- CD 阶段（合并到 `main` 后）：
  1. 构建生产镜像/包
  2. 部署到 Staging 环境
  3. 执行冒烟测试（E2E 关键路径）
  4. 手动批准后部署到生产环境
  5. 监控指标 1 小时（错误率/延迟异常则自动回滚）

### Release & Deployment Strategy

**发布必须可控、可追溯、可回滚。**

- 语义化版本（Semantic Versioning）：
  - MAJOR：破坏性 API 变更（如删除隐私策略档位）
  - MINOR：新功能（如新增主题筛选）
  - PATCH：bug 修复、性能优化
- 发布清单：
  - ✅ 版本号更新（`package.json`/`Info.plist`）
  - ✅ CHANGELOG 更新（用户可读的变更说明）
  - ✅ 数据库迁移脚本（如有）
  - ✅ Feature Flags 配置就绪
  - ✅ 回滚预案准备
- 灰度发布：
  - 1%（内部测试） → 10%（早期采用者） → 50% → 100%
  - 每阶段监控 24 小时无异常后进入下一阶段

## Governance

**本宪章是 Journey 7 项目的最高技术契约，所有开发活动必须遵守。**

### Amendment Process

- 宪章修订必须：
  1. 在 Issue 中提出修订提案（说明背景、原因、影响范围）
  2. 团队评审并达成共识（至少 2/3 成员同意）
  3. 更新宪章文档并按语义化版本号升级
  4. 同步更新所有相关模板（`.specify/templates/*`）
- 版本升级规则：
  - MAJOR：移除或重新定义核心原则（如废弃某项非协商原则）
  - MINOR：新增原则或大幅扩展现有原则
  - PATCH：澄清措辞、修复错别字、非语义调整

### Compliance Review

- 每个 Sprint Review 必须包含宪章合规检查：
  - 是否所有 PR 都有性能测试报告？
  - 是否新功能都有测试覆盖？
  - 是否隐私策略得到验证？
- 违反非协商原则（Performance-First、Privacy by Design、TDD）的 PR 必须拒绝合并

### Continuous Improvement

- 宪章每季度回顾一次，根据实践反馈优化
- 技术债务和改进建议在每次 Retrospective 中讨论并记录
- 学习型文化：鼓励分享失败案例和最佳实践（如内部技术博客/Wiki）

**Version**: 1.0.0 | **Ratified**: 2025-10-15 | **Last Amended**: 2025-10-15