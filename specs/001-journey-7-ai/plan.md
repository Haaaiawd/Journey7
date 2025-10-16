# Implementation Plan: Journey 7 AI日志成长产品

**Branch**: `001-journey-7-ai` | **Date**: 2025-10-16 | **Spec**: `/specs/001-journey-7-ai/spec.md`
**Input**: Feature specification from `/specs/001-journey-7-ai/spec.md`

## Summary

交付一套以 Flutter 为核心的跨平台移动端（优先安卓）实现方案，覆盖快速事件记录、AI 生成占位卡与插画、周视图管理、周总结与分享等必备功能。前端使用 Flutter 3.24 + Dart 3.5 构建，依赖后端/云服务完成 OpenAI 或 Gemini 模型调用、插画生成、统一云端存储与匿名分析。该计划确保性能指标达成（事件卡生成 P50 ≤ 3s/P95 ≤ 6s）并符合隐私策略（云端存储透明告知、删除可追踪）。

## Technical Context

**Language/Version**: Dart 3.5 (Flutter 3.24 stable), Java 21 (backend services)
**Primary Dependencies**: Flutter SDK, Riverpod 2.x, Dio 5.x, Firebase Core/Auth/Firestore/Storage, OpenAI official Java SDK v4.x, LangChain4j with Quarkus extensions (optional Vertex AI fallback)
**Storage**: Firebase Firestore (structured data), Firebase Storage (media), device-side SQLite queue for offline staging
**Offline Strategy**: 离线模式下用户可查看本地已缓存的事件（包括完整内容和插画），可创建新事件但仅保存文本和照片到本地队列（显示"待同步"状态），AI处理（预览生成、插画生成、周总结）必须等待网络恢复后在云端完成。网络恢复时自动同步本地队列到云端并触发AI处理
**Testing**: flutter_test, integration_test, golden_toolkit, mocktail, Firebase emulator suite
**Target Platform**: Android 14 (API 34) 优先，iOS 17+ 兼容；后续扩展到其他平台
**Project Type**: Cross-platform mobile app with supporting backend services
**Team Structure**: 2人协作开发
  - 角色A: 主攻Flutter移动端（UI实现、客户端逻辑、离线同步、前端测试）
  - 角色B: 主攻Java后端服务（AI集成、API开发、数据治理、后端测试）
  - 协作模式: 前后端并行开发，关键集成点双人协作
**Performance Goals**: 事件预览生成 P50 ≤ 2s/P95 ≤ 4s；插画事件卡生成 P50 ≤ 3s/P95 ≤ 6s；端到端总时长（含用户确认操作）P50 ≤ 5s/P95 ≤ 10s；周总结生成 ≤ 5s
**Constraints**: 隐私教育卡必选、HTTPS/TLS1.3、端到端加密敏感资源、离线队列支持、统一云端存储策略透明
**Scale/Scope**: MVP 覆盖约 12 个主要界面（记录、预览、周视图、详情、分享、设置等），面向首批 5k 试点用户，支持每周≤20条事件
**Timeline**: 预计10周完成MVP（Phase 1-10，基于2人并行工作负载）

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Performance-First**: 计划采用 Flutter + 原生通道优化关键路径，并通过后台异步插画生成满足 P95 指标；需在测试集中加入延迟基准测试。
- **Privacy by Design**: 云端存储与匿名统计依赖 Firebase 权限体系，所有敏感资源使用 Storage 安全规则 + 端到端加密；数据使用教育卡纳入首启流程。
- **TDD Discipline**: Flutter 模块落实单元、集成、E2E 金字塔；配置 GitHub Actions 运行 `flutter test`、集成测试与 Firebase emulator。
- **API Contract Stability**: 计划新增 `services/api` 层以 OpenAPI v1.0 形式暴露事件处理契约，采用版本化路径确保向后兼容。
- **Modular Architecture**: 采用 Clean Architecture（presentation/viewmodel/domain/data/infrastructure）分层，Flutter 使用 feature modules，后端使用独立服务模块。
- **Observability & Security**: 集成 Firebase Crashlytics + OpenTelemetry 代理；Dio 拦截器附带 trace-id，满足 HTTPS/TLS1.3 要求。

（当前无违例，进入 Phase 0；Phase 1 设计确认上述措施均已在文档中落地，无新增违例）

## Project Structure

### Documentation (this feature)

```
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```
apps/
└── mobile/
  └── flutter/
    ├── lib/
    │   ├── app/
    │   │   ├── config/
    │   │   ├── routing/
    │   │   └── theme/
    │   ├── features/
    │   │   ├── capture/
    │   │   ├── preview/
    │   │   ├── timeline/
    │   │   ├── weekly_summary/
    │   │   ├── sharing/
    │   │   └── settings/
    │   ├── data/
    │   │   ├── repositories/
    │   │   ├── datasources/
    │   │   └── models/
    │   └── infrastructure/
    │       ├── network/
    │       ├── analytics/
    │       └── encryption/
    ├── test/
    │   ├── unit/
    │   ├── widget/
    │   └── integration/
    └── integration_test/

services/
└── api/
  ├── openapi/
  ├── src/
  │   ├── application/
  │   ├── domain/
  │   ├── infrastructure/
  │   └── interfaces/
  └── tests/
```

**Structure Decision**: 采用 `apps/mobile/flutter` 作为跨端客户端主工程，`services/api` 承载对 OpenAI/Gemini 的服务端编排与数据治理，满足 Clean Architecture 和 API 契约稳定性要求。

## Complexity Tracking

*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
