# Tasks: Journey 7 AI日志成长产品

**Input**: Design documents from `/specs/001-journey-7-ai/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/openapi.yaml

**Team Structure**: 两人协作开发（角色A:主攻Flutter移动端, 角色B:主攻Java后端服务）
**Note**: 标记 `[A]` 的任务由角色A负责，`[B]` 的任务由角色B负责，`[A+B]` 需要两人协作

**⚡ 更新记录 (2025-10-16)**: 已根据 speckit.analyze 分析报告修复26个问题：
- ✅ 解决6个CRITICAL问题：TDD原则(C1)、插画风格配置(C2)、敏感信息检测(C3)、性能测试覆盖(C4)、周总结逻辑(C5)、硬删除机制(C6)
- ✅ 解决8个HIGH问题：需求重复、性能指标统一、水印设计、离线同步、时区处理、卡栈交互等
- ✅ 解决12个MEDIUM问题：术语统一、上报频率、满意度收集、trace传播、教育卡触发等
- 新增任务标记为 `T###a`（如T035a），保持原有任务ID稳定性
- TDD原则体现：在实现任务前增加"测试先行"任务（T029b, T030a, T036a, T039a等）

## Format: `[ID] [P?] [Role] [Story] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- **[Role]**: [A] Flutter前端 | [B] Java后端 | [A+B] 协作
- **[Story]**: Which user story this task belongs to (US1-US7)
- Include exact file paths in descriptions

**术语统一** (解决M1, M10):
- **Event Card** (事件卡): 完整的事件展示卡片，包含插画封面、标题、摘要
- **Illustration** (插画): Event Card 的封面图像
- **Placeholder Card** (占位卡): AI处理中显示的加载状态卡片
- **Badge** (微章): 周总结生成的徽章图像
- **Share Card** (分享卡): 导出用于社交分享的图片

---

## Phase 1: Setup (Shared Infrastructure) - 预计2天

**Purpose**: 项目初始化和基础结构搭建

**角色分工**: A搭建Flutter工程，B搭建Java API服务

- [ ] T001 [A] Create Flutter project structure at `apps/mobile/flutter/` with feature module layout
- [ ] T002 [A] Configure Flutter dependencies in `apps/mobile/flutter/pubspec.yaml` (riverpod, dio, firebase_core, firebase_auth, firebase_firestore, firebase_storage, sqflite)
- [ ] T003 [B] Create Quarkus project structure at `services/api/` with layered architecture
- [ ] T004 [B] Configure Maven dependencies in `services/api/pom.xml` (quarkus-resteasy, openai-java-sdk, langchain4j, firebase-admin, langfuse-client)
- [ ] T005 [A+B] Setup Firebase project and download config files (`google-services.json` for Android, `GoogleService-Info.plist` for iOS, generate `firebase-options.dart`) **[配置文件准备]**
- [ ] T006 [P] [A] Configure Flutter linting in `apps/mobile/flutter/analysis_options.yaml`
- [ ] T007 [P] [B] Configure Java code style in `services/api/.editorconfig` and `services/api/checkstyle.xml`
- [ ] T008 [A+B] Create `.env.sample` files with required environment variables (OPENAI_API_KEY, FIREBASE_*, LANGFUSE_*)
- [ ] T009 [P] [A] Setup Flutter test infrastructure in `apps/mobile/flutter/test/` and `apps/mobile/flutter/integration_test/`
- [ ] T010 [P] [B] Setup JUnit test infrastructure in `services/api/src/test/`

---

## Phase 2: Foundational (Blocking Prerequisites) - 预计3天

**Purpose**: 核心基础设施，所有用户故事的前置依赖

**⚠️ CRITICAL**: 此阶段必须完成才能开始用户故事开发

### Backend Foundational Tasks (角色B)

- [ ] T011 [B] Implement OpenAI client wrapper in `services/api/src/infrastructure/openai/OpenAIClientAdapter.java`
- [ ] T012 [B] Implement Firebase Admin SDK setup in `services/api/src/infrastructure/firebase/FirebaseAdminConfig.java`
- [ ] T013 [B] Implement Firestore repository base in `services/api/src/infrastructure/firestore/FirestoreRepositoryBase.java`
- [ ] T014 [B] Implement Firebase Storage service in `services/api/src/infrastructure/storage/FirebaseStorageService.java`
- [ ] T015 [B] Setup Langfuse tracing interceptor in `services/api/src/infrastructure/observability/LangfuseInterceptor.java`
- [ ] T016 [B] Implement OpenTelemetry configuration in `services/api/src/infrastructure/observability/OpenTelemetryConfig.java`
- [ ] T017 [B] Create domain entities from data-model.md in `services/api/src/domain/entities/` (Event, EventPreview, Week, User, DataConsent)
- [ ] T018 [B] Implement JWT authentication filter in `services/api/src/interfaces/auth/JwtAuthFilter.java`
- [ ] T019 [B] Setup CORS and security headers in `services/api/src/interfaces/SecurityConfig.java`
- [ ] T019a [B] Create illustration style configuration file in `services/api/src/infrastructure/illustration/style_config.json` (unified design tokens: color palette, borders, fonts) **[解决C2: 插画风格统一]**

### Frontend Foundational Tasks (角色A)

- [ ] T020 [A] Implement Firebase initialization in `apps/mobile/flutter/lib/app/config/firebase_config.dart` **[代码实现：初始化Firebase SDK]**
- [ ] T021 [A] Setup Riverpod providers structure in `apps/mobile/flutter/lib/app/config/providers.dart`
- [ ] T022 [A] Setup Dio HTTP client with interceptors in `apps/mobile/flutter/lib/infrastructure/network/api_client.dart`
- [ ] T022a [A] Inject trace-id in Dio interceptor and correlate with Firebase Crashlytics error reports in `apps/mobile/flutter/lib/infrastructure/network/trace_interceptor.dart` **[解决M8: 前端trace传播]**
- [ ] T023 [A] Implement local SQLite database setup in `apps/mobile/flutter/lib/infrastructure/local/local_database.dart`
- [ ] T024 [A] Create domain models from data-model.md in `apps/mobile/flutter/lib/data/models/` (event_model, week_model, user_model)
- [ ] T025 [A] Implement repository interfaces in `apps/mobile/flutter/lib/data/repositories/` (event_repository, week_repository)
- [ ] T026 [A] Setup app routing in `apps/mobile/flutter/lib/app/routing/app_router.dart`
- [ ] T027 [A] Create theme configuration in `apps/mobile/flutter/lib/app/theme/app_theme.dart`
- [ ] T028 [A] Implement error handling framework in `apps/mobile/flutter/lib/infrastructure/error/error_handler.dart`
- [ ] T029 [A] Setup analytics tracking in `apps/mobile/flutter/lib/infrastructure/analytics/analytics_service.dart`
- [ ] T029a [B] Implement baseline performance metrics collection in `services/api/src/infrastructure/observability/PerformanceBaseline.java` (P50/P95 tracking for all API endpoints) **[解决C4基础: 性能监控基础设施]**

**Checkpoint**: 基础设施就绪 - 用户故事开发可以并行开始

---

## Phase 3: User Story 1 - 快速记录日常事件 (Priority: P1) 🎯 MVP核心 - 预计5天

**Goal**: 用户能够快速输入文本和照片，AI生成结构化预览和插画事件卡

**Independent Test**: 用户打开应用 → 输入文本 → 提交 → 看到预览页面 → 确认 → 3-6秒内看到完整事件卡

**Team Strategy**: A负责前端UI流程，B负责后端AI调用和图像生成

### Backend Implementation (角色B) - Day 1-2

- [ ] T029b [B] [US1] **测试先行**: Write unit tests for EventPreviewService (AI extraction logic, edge cases: emoji-only input, multimodal analysis) **[解决C1: TDD原则]**
- [ ] T030 [P] [B] [US1] Implement EventPreviewService in `services/api/src/application/services/EventPreviewService.java` (OpenAI GPT-4o multimodal extraction)
- [ ] T030a [B] [US1] **测试先行**: Write unit tests for EventIllustrationService (DALL-E 3 generation, style config integration) **[解决C1: TDD原则]**
- [ ] T031 [P] [B] [US1] Implement EventIllustrationService in `services/api/src/application/services/EventIllustrationService.java` (DALL-E 3 generation with unified style from T019a config)
- [ ] T031a [B] [US1] Implement SensitiveImageDetectionService in `services/api/src/application/services/SensitiveImageDetectionService.java` (OCR + classification model for ID cards, bank cards) **[解决C3: 敏感信息检测]**
- [ ] T032 [B] [US1] Implement /v1/events/preview POST endpoint in `services/api/src/interfaces/rest/EventPreviewResource.java` per contracts/openapi.yaml
- [ ] T033 [B] [US1] Implement /v1/events POST endpoint in `services/api/src/interfaces/rest/EventResource.java` (create event with illustration job)
- [ ] T034 [B] [US1] Implement async illustration generation worker in `services/api/src/application/workers/IllustrationWorker.java` (max 3 retries on failure, fallback to default illustration after exhausted retries, update event status accordingly) **[解决M4: 插画生成失败兜底]**
- [ ] T035 [B] [US1] Add content moderation filter in `services/api/src/application/services/ContentModerationService.java`
- [ ] T036 [B] [US1] Implement performance tracking for AI calls in `services/api/src/infrastructure/observability/PerformanceMetrics.java`

### Frontend Implementation (角色A) - Day 1-3

- [ ] T036a [A] [US1] **测试先行**: Write widget tests for capture_screen (input validation, image picker integration) **[解决C1: TDD原则]**
- [ ] T037 [P] [A] [US1] Create capture screen UI in `apps/mobile/flutter/lib/features/capture/presentation/capture_screen.dart`
- [ ] T038 [P] [A] [US1] Implement image picker integration in `apps/mobile/flutter/lib/features/capture/presentation/widgets/image_picker_widget.dart`
- [ ] T039 [A] [US1] Implement EventCaptureViewModel in `apps/mobile/flutter/lib/features/capture/presentation/event_capture_viewmodel.dart`
- [ ] T039a [A] [US1] **测试先行**: Write unit tests for EventPreviewViewModel (state management, edit logic) **[解决C1: TDD原则]**
- [ ] T040 [A] [US1] Create preview screen UI in `apps/mobile/flutter/lib/features/preview/presentation/preview_screen.dart`
- [ ] T041 [A] [US1] Implement EventPreviewViewModel in `apps/mobile/flutter/lib/features/preview/presentation/event_preview_viewmodel.dart`
- [ ] T042 [A] [US1] Create placeholder card widget in `apps/mobile/flutter/lib/features/capture/presentation/widgets/placeholder_card.dart`
- [ ] T043 [A] [US1] Implement offline queue for capture in `apps/mobile/flutter/lib/data/datasources/local/offline_queue_datasource.dart`
- [ ] T043a [A] [US1] Implement network state monitoring and auto-sync service in `apps/mobile/flutter/lib/infrastructure/sync/sync_service.dart` (listen to connectivity changes, trigger queue upload, handle conflicts) **[解决H4: 离线同步逻辑]**
- [ ] T044 [A] [US1] Add validation logic for empty/invalid input in `apps/mobile/flutter/lib/features/preview/domain/validators/input_validator.dart`

### Integration & Testing (角色A+B) - Day 4-5

- [ ] T045 [A+B] [US1] Integration test: full capture flow with mock AI response
- [ ] T046 [A+B] [US1] Performance test: verify P50 ≤ 2s for preview, P95 ≤ 6s for illustration
- [ ] T047 [A] [US1] Handle edge case: emoji-only input shows "未提取到有效事件内容"
- [ ] T048 [B] [US1] Handle edge case: AI timeout keeps placeholder, completes async

**Checkpoint**: User Story 1 完全可用，用户能够创建事件卡

---

## Phase 4: User Story 2 - 查看和管理本周事件 (Priority: P1) - 预计4天

**Goal**: 用户能够在周视图查看事件，查看详情，编辑和删除

**Independent Test**: 用户打开应用 → 看到周视图 → 点击事件卡 → 查看详情 → 编辑/删除

**Team Strategy**: A负责所有UI界面，B负责后端CRUD接口

### Backend Implementation (角色B) - Day 1-2

- [ ] T049 [P] [B] [US2] Implement GET /v1/events?weekId endpoint in `services/api/src/interfaces/rest/EventResource.java`
- [ ] T050 [P] [B] [US2] Implement GET /v1/weeks/{weekId} endpoint in `services/api/src/interfaces/rest/WeekResource.java`
- [ ] T051 [P] [B] [US2] Implement PATCH /v1/events/{eventId} endpoint in `services/api/src/interfaces/rest/EventResource.java`
- [ ] T052 [P] [B] [US2] Implement DELETE /v1/events/{eventId} endpoint in `services/api/src/interfaces/rest/EventResource.java`
- [ ] T053 [B] [US2] Implement WeekAggregationService in `services/api/src/application/services/WeekAggregationService.java` (compute recorded_days, events_count)
- [ ] T053a [B] [US2] Implement timezone change detection and trigger Week re-aggregation in `services/api/src/application/services/WeekAggregationService.java` (detect user timezone shift, recalculate week boundaries, adjust event attribution) **[解决H5: 时区处理逻辑]**
- [ ] T054 [B] [US2] Add soft delete logic for events in `services/api/src/domain/repositories/EventRepository.java`
- [ ] T054a [B] [US2] Implement data retention worker in `services/api/src/application/workers/DataRetentionWorker.java` (daily scan for records marked deleted >30 days, hard delete with cascading cleanup) **[解决C6: 30天硬删除机制]**

### Frontend Implementation (角色A) - Day 1-3

- [ ] T055 [A] [US2] Create week timeline screen UI in `apps/mobile/flutter/lib/features/timeline/presentation/week_timeline_screen.dart`
- [ ] T056 [A] [US2] Implement 7-day progress bar widget in `apps/mobile/flutter/lib/features/timeline/presentation/widgets/week_progress_widget.dart`
- [ ] T057 [A] [US2] Implement event card list by day in `apps/mobile/flutter/lib/features/timeline/presentation/widgets/event_card_list.dart`
- [ ] T058 [A] [US2] Implement card stack for multiple events per day in `apps/mobile/flutter/lib/features/timeline/presentation/widgets/card_stack_widget.dart` (bottom cards micro-offset stacking, tap +N triggers expand animation [slide in from bottom-right], tap overlay dismisses) **[解决H6: 卡栈交互细化]**
- [ ] T059 [A] [US2] Create event detail screen UI in `apps/mobile/flutter/lib/features/timeline/presentation/event_detail_screen.dart`
- [ ] T060 [A] [US2] Implement event edit dialog in `apps/mobile/flutter/lib/features/timeline/presentation/widgets/event_edit_dialog.dart`
- [ ] T061 [A] [US2] Implement WeekTimelineViewModel in `apps/mobile/flutter/lib/features/timeline/presentation/week_timeline_viewmodel.dart`
- [ ] T062 [A] [US2] Add pull-to-refresh for week view in `apps/mobile/flutter/lib/features/timeline/presentation/week_timeline_screen.dart`

### Integration (角色A+B) - Day 4

- [ ] T063 [A+B] [US2] Integration test: open app shows current week with events
- [ ] T064 [A+B] [US2] Integration test: edit event updates display without regenerating illustration
- [ ] T065 [A+B] [US2] Integration test: delete event updates week progress
- [ ] T065a [A+B] [US2] Performance test: verify week view loading ≤1s (P50), ≤1.5s (P95) with 50 events **[解决C4: 性能测试覆盖]**

**Checkpoint**: User Story 2 完全可用，用户能够管理本周事件

---

## Phase 5: User Story 3 - 周末自动收束与周总结 (Priority: P1) - 预计4天

**Goal**: 系统在周末自动提醒用户生成周总结和微章

**Independent Test**: 模拟周末 → 收到通知 → 生成周总结 → 看到微章和总结文本 → 分享周卡

**Team Strategy**: B负责AI总结生成和微章，A负责UI和通知

### Backend Implementation (角色B) - Day 1-2

- [ ] T066 [B] [US3] Implement WeeklySummaryService in `services/api/src/application/services/WeeklySummaryService.java` (call GPT-4o with structured prompt template: extract highlights → identify challenges → generate next-week suggestions, output 150-200 char JSON with sections: "本周亮点", "遇到的挑战", "下周两步建议") **[解决C5: 周总结逻辑明确]**
- [ ] T067 [B] [US3] Implement BadgeGenerationService in `services/api/src/application/services/BadgeGenerationService.java` (DALL-E 3 badge)
- [ ] T068 [B] [US3] Implement POST /v1/weeks/{weekId}/close endpoint in `services/api/src/interfaces/rest/WeekResource.java`
- [ ] T069 [B] [US3] Add async worker for summary generation in `services/api/src/application/workers/WeeklySummaryWorker.java`
- [ ] T070 [B] [US3] Handle empty week edge case (zero events) in `services/api/src/application/services/WeeklySummaryService.java`

### Frontend Implementation (角色A) - Day 1-3

- [ ] T071 [A] [US3] Implement local notification scheduling in `apps/mobile/flutter/lib/infrastructure/notifications/notification_service.dart` (scheduled for 20:00 every Sunday based on local timezone) **[解决M6: 周末提醒时机明确]**
- [ ] T072 [A] [US3] Create weekly summary screen UI in `apps/mobile/flutter/lib/features/weekly_summary/presentation/summary_screen.dart`
- [ ] T073 [A] [US3] Implement "立即收束" button in week timeline in `apps/mobile/flutter/lib/features/timeline/presentation/week_timeline_screen.dart`
- [ ] T074 [A] [US3] Implement WeeklySummaryViewModel in `apps/mobile/flutter/lib/features/weekly_summary/presentation/summary_viewmodel.dart`
- [ ] T075 [A] [US3] Create badge display widget in `apps/mobile/flutter/lib/features/weekly_summary/presentation/widgets/badge_widget.dart`
- [ ] T076 [A] [US3] Add share week card button in `apps/mobile/flutter/lib/features/weekly_summary/presentation/summary_screen.dart`

### Integration (角色A+B) - Day 4

- [ ] T077 [A+B] [US3] Integration test: trigger closure generates summary + badge in <5s
- [ ] T078 [A+B] [US3] Integration test: empty week generates encouragement message
- [ ] T079 [A] [US3] Setup notification permission request on first launch
- [ ] T079a [A+B] [US3] Performance test: verify weekly summary generation ≤5s (P95) with 20 events **[解决C4: 性能测试覆盖]**

**Checkpoint**: User Story 3 完全可用，周收束功能正常

---

## Phase 6: User Story 7 - 数据使用说明与同意 (Priority: P2) - 预计2天

**Goal**: 首次启动显示数据使用教育卡，用户同意后才能使用

**Independent Test**: 首次启动 → 显示教育卡 → 点击同意 → 进入主界面

**Team Strategy**: A负责UI流程，B负责同意记录存储

### Backend Implementation (角色B) - Day 1

- [ ] T080 [P] [B] [US7] Implement DataConsentService in `services/api/src/application/services/DataConsentService.java`
- [ ] T081 [P] [B] [US7] Implement POST /v1/consent endpoint in `services/api/src/interfaces/rest/ConsentResource.java`
- [ ] T082 [P] [B] [US7] Add consent verification middleware in `services/api/src/interfaces/middleware/ConsentCheckFilter.java`

### Frontend Implementation (角色A) - Day 1-2

- [ ] T083 [A] [US7] Create data consent screen UI in `apps/mobile/flutter/lib/features/settings/presentation/data_consent_screen.dart`
- [ ] T084 [A] [US7] Implement consent flow logic in `apps/mobile/flutter/lib/features/settings/presentation/data_consent_viewmodel.dart`
- [ ] T085 [A] [US7] Add first-launch detection in `apps/mobile/flutter/lib/app/config/app_lifecycle.dart`
- [ ] T086 [A] [US7] Create privacy policy viewer in `apps/mobile/flutter/lib/features/settings/presentation/privacy_policy_screen.dart`
- [ ] T087 [A] [US7] Add "数据与隐私" section in settings in `apps/mobile/flutter/lib/features/settings/presentation/settings_screen.dart`

### Integration (角色A+B) - Day 2

- [ ] T088 [A+B] [US7] Integration test: first launch shows consent, second launch skips
- [ ] T089 [A+B] [US7] Integration test: reject consent blocks app usage

**Checkpoint**: User Story 7 完全可用，数据同意流程符合隐私要求

---

## Phase 7: User Story 4 - 指定日期补记事件 (Priority: P2) - 预计2天

**Goal**: 用户能够在周视图长按日期格补记过去的事件

**Independent Test**: 长按周三 → 选择补记 → 输入文本 → 提交 → 事件出现在周三位置

**Team Strategy**: A负责UI交互，复用US1的后端API

### Frontend Implementation (角色A) - Day 1-2

- [ ] T090 [A] [US4] Add long-press gesture detector in `apps/mobile/flutter/lib/features/timeline/presentation/widgets/week_progress_widget.dart`
- [ ] T091 [A] [US4] Implement date picker dialog in `apps/mobile/flutter/lib/features/capture/presentation/widgets/date_picker_dialog.dart`
- [ ] T092 [A] [US4] Modify capture screen to accept pre-filled date in `apps/mobile/flutter/lib/features/capture/presentation/capture_screen.dart`
- [ ] T093 [A] [US4] Add validation: only allow current week dates in `apps/mobile/flutter/lib/features/capture/domain/validators/date_validator.dart`

### Integration (角色A+B) - Day 2

- [ ] T094 [A+B] [US4] Integration test: backfill event for past date updates week progress
- [ ] T095 [A] [US4] Handle edge case: reject dates from previous weeks with error message

**Checkpoint**: User Story 4 完全可用，补记功能正常

---

## Phase 8: User Story 5 - 基础分享事件卡 (Priority: P2) - 预计3天

**Goal**: 用户能够生成分享卡图片并分享到社交平台

**Independent Test**: 打开事件详情 → 点击分享 → 选择平台 → 生成分享卡 → 保存/分享

**Team Strategy**: B负责分享卡图片生成，A负责平台分享集成

### Backend Implementation (角色B) - Day 1-2

- [ ] T096 [B] [US5] Implement ShareCardService in `services/api/src/application/services/ShareCardService.java` (image composition)
- [ ] T097 [B] [US5] Implement POST /v1/share/cards endpoint in `services/api/src/interfaces/rest/ShareResource.java`
- [ ] T098 [B] [US5] Add watermark overlay in `services/api/src/application/services/WatermarkService.java` (right-bottom corner, 16px margin, 48x48px logo + 12pt text, 8px spacing, 70% opacity per FR-027) **[解决H3: 水印规范明确]**
- [ ] T099 [B] [US5] Support multiple dimensions in `services/api/src/application/services/ShareCardService.java` (auto-select based on platform: Instagram→1080x1350, WeChat→800x800, Twitter→1200x675, generate & cache both) **[解决H8: 分享卡尺寸逻辑]**

### Frontend Implementation (角色A) - Day 1-3

- [ ] T100 [A] [US5] Create share dialog UI in `apps/mobile/flutter/lib/features/sharing/presentation/share_dialog.dart`
- [ ] T101 [A] [US5] Implement platform share integration in `apps/mobile/flutter/lib/features/sharing/domain/platform_share_service.dart`
- [ ] T102 [A] [US5] Implement ShareViewModel in `apps/mobile/flutter/lib/features/sharing/presentation/share_viewmodel.dart`
- [ ] T103 [A] [US5] Add image save to gallery in `apps/mobile/flutter/lib/features/sharing/domain/image_saver.dart`
- [ ] T104 [A] [US5] Integrate WeChat SDK for sharing in `apps/mobile/flutter/lib/features/sharing/infrastructure/wechat_share_plugin.dart`

### Integration (角色A+B) - Day 3

- [ ] T105 [A+B] [US5] Integration test: generate share card for event
- [ ] T106 [A+B] [US5] Integration test: generate share card for week summary
- [ ] T107 [A] [US5] Test share to multiple platforms (WeChat, Instagram, etc.)
- [ ] T107a [A+B] [US5] Performance test: verify share card generation ≤3s (P95) **[解决C4: 性能测试覆盖]**

**Checkpoint**: User Story 5 完全可用，分享功能正常

---

## Phase 9: User Story 6 - iOS候选事件建议 (Priority: P3, iOS Only) - 预计2天

**Goal**: iOS用户能够从系统建议中快速创建事件

**Independent Test (iOS Only)**: 启用建议 → 打开capture → 点击"从建议中选择" → 选择照片 → 预填数据

**Team Strategy**: A负责iOS实现（B此阶段可并行做其他优化）

### Frontend Implementation (角色A, iOS Only) - Day 1-2

- [ ] T108 [A] [US6] Add Journaling Suggestions entitlement in `apps/mobile/flutter/ios/Runner/Runner.entitlements`
- [ ] T109 [A] [US6] Implement JournalingSuggestionsPicker plugin in `apps/mobile/flutter/lib/features/capture/infrastructure/ios/journaling_suggestions_plugin.dart`
- [ ] T110 [A] [US6] Add "从建议中选择" button in capture screen (iOS only) in `apps/mobile/flutter/lib/features/capture/presentation/capture_screen.dart`
- [ ] T111 [A] [US6] Create education card for first use in `apps/mobile/flutter/lib/features/capture/presentation/widgets/suggestions_education_card.dart` (triggered on first tap of "从建议中选择" button, mark as read after display, do not show again per FR-038) **[解决M9: iOS教育卡触发明确]**
- [ ] T112 [A] [US6] Add toggle in settings for enabling/disabling suggestions in `apps/mobile/flutter/lib/features/settings/presentation/settings_screen.dart`

### Integration (角色A) - Day 2

- [ ] T113 [A] [US6] Integration test (iOS): select photo suggestion pre-fills capture form
- [ ] T114 [A] [US6] Handle edge case: user closes picker without selecting shares nothing

**Checkpoint**: User Story 6 完全可用（仅iOS），建议功能正常

---

## Phase 10: Polish & Cross-Cutting Concerns - 预计3天

**Purpose**: 完善性能、安全、可观测性和文档

### Performance & Security (角色A+B)

- [ ] T115 [P] [A] Implement loading skeleton screens across all features
- [ ] T116 [P] [B] Add rate limiting to API endpoints in `services/api/src/interfaces/middleware/RateLimitFilter.java`
- [ ] T117 [P] [A] Implement image caching in `apps/mobile/flutter/lib/infrastructure/cache/image_cache_service.dart`
- [ ] T118 [P] [B] Add input sanitization for all endpoints in `services/api/src/interfaces/validators/InputSanitizer.java` (verify Firestore queries use safe API without string concatenation, add integration tests covering SQL injection attack scenarios) **[解决M12: SQL注入防护验证]**
- [ ] T119 [A+B] Run security audit with OWASP tools on backend
- [ ] T120 [A+B] Performance profiling: verify all P50/P95 metrics meet requirements

### Observability & Monitoring (角色B)

- [ ] T121 [P] [B] Configure Firebase Crashlytics in `services/api/src/infrastructure/observability/CrashlyticsConfig.java`
- [ ] T122 [P] [B] Add structured logging to all services in `services/api/src/infrastructure/logging/StructuredLogger.java`
- [ ] T123 [P] [B] Setup Langfuse dashboard for prompt analytics
- [ ] T124 [P] [B] Create performance dashboard in Firebase Console

### Documentation & DevOps (角色A+B)

- [ ] T125 [P] [A+B] Complete quickstart.md validation: run all setup steps
- [ ] T126 [P] [B] Generate API documentation from OpenAPI spec with Swagger UI
- [ ] T127 [P] [A] Add inline documentation for complex UI components
- [ ] T128 [A+B] Setup GitHub Actions CI/CD pipeline in `.github/workflows/ci.yml`
- [ ] T129 [A+B] Configure Firebase emulator for local development
- [ ] T130 [P] [A] Create app icon and splash screen
- [ ] T130a [P] [A] Implement in-app satisfaction feedback popup in `apps/mobile/flutter/lib/features/settings/presentation/feedback_dialog.dart` (triggered after weekly summary, collect 1-5 star rating, track SC-013~SC-016 metrics) **[解决M3: 满意度收集机制]**
- [ ] T131 [P] [A] Setup Android release signing in `apps/mobile/flutter/android/app/build.gradle`

**Final Checkpoint**: 所有用户故事完成，产品可发布

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: 无依赖 - 可立即开始（预计2天）
- **Foundational (Phase 2)**: 依赖Setup完成 - 阻塞所有用户故事（预计3天）
- **User Stories (Phase 3-9)**: 全部依赖Foundational完成
  - **Phase 3 (US1)**: MVP核心，必须最先完成（预计5天）
  - **Phase 4 (US2)**: 依赖US1（需要事件数据），可与US7并行（预计4天）
  - **Phase 5 (US3)**: 依赖US1和US2（需要事件和周视图），可与US7并行（预计4天）
  - **Phase 6 (US7)**: 独立，可与US2/US3并行开发（预计2天）
  - **Phase 7 (US4)**: 依赖US1（复用capture流程），预计2天
  - **Phase 8 (US5)**: 依赖US1和US3（分享事件卡和周卡），预计3天
  - **Phase 9 (US6)**: iOS only，依赖US1，可并行或延后（预计2天）
- **Polish (Phase 10)**: 依赖所有目标用户故事完成（预计3天）

### Team Parallel Strategy (两人协作)

#### Week 1-2: Setup + Foundational
- **Day 1-2**: Phase 1 Setup（A搭Flutter，B搭Java API）
- **Day 3-5**: Phase 2 Foundational（A搭前端基础，B搭后端基础）

#### Week 3-4: MVP核心 (US1)
- **Day 6-10**: Phase 3 US1（A做capture/preview UI，B做AI调用）

#### Week 5-6: 周视图与周总结 (US2+US3)
- **Day 11-14**: Phase 4 US2（A做timeline UI，B做CRUD API）
- **Day 15-18**: Phase 5 US3（A做summary UI+通知，B做总结生成）

#### Week 7: 数据同意 (US7)
- **Day 19-20**: Phase 6 US7（A做consent UI，B做存储）

#### Week 8-9: 补记与分享 (US4+US5)
- **Day 21-22**: Phase 7 US4（A做补记UI，复用B的API）
- **Day 23-25**: Phase 8 US5（A做分享集成，B做分享卡生成）

#### Week 10: iOS特性与Polish (US6+Polish)
- **Day 26-27**: Phase 9 US6（A做iOS建议，B可做优化）
- **Day 28-30**: Phase 10 Polish（A+B共同完善）

**Total Estimated Time**: 约10周（50工作日，两人并行）

### MVP Scope (最小可行产品)

**MVP1 (4周)**: US1 + US2 + US7
- 用户能够创建事件卡
- 用户能够查看和管理本周事件
- 用户同意数据使用说明

**MVP2 (6周)**: MVP1 + US3 + US4
- 用户能够生成周总结
- 用户能够补记过去的事件

**Full Release (10周)**: MVP2 + US5 + US6 + Polish
- 用户能够分享事件卡和周卡
- iOS用户能够使用系统建议
- 完整的性能、安全和可观测性

---

## Parallel Opportunities per User Story

### Phase 3: User Story 1 (US1)

**Backend parallel tasks (角色B)**:
```
T030 EventPreviewService (AI extraction)
T031 EventIllustrationService (DALL-E generation)
T035 ContentModerationService
T036 PerformanceMetrics
```

**Frontend parallel tasks (角色A)**:
```
T037 capture_screen.dart
T038 image_picker_widget.dart
T040 preview_screen.dart
T042 placeholder_card.dart
```

### Phase 4: User Story 2 (US2)

**Backend parallel tasks (角色B)**:
```
T049 GET /v1/events
T050 GET /v1/weeks/{weekId}
T051 PATCH /v1/events/{eventId}
T052 DELETE /v1/events/{eventId}
```

**Frontend parallel tasks (角色A)**:
```
T055 week_timeline_screen.dart
T056 week_progress_widget.dart
T057 event_card_list.dart
T058 card_stack_widget.dart
T059 event_detail_screen.dart
T060 event_edit_dialog.dart
```

### Phase 10: Polish

**Parallel tasks**:
```
[A] T115 Loading skeletons
[B] T116 Rate limiting
[A] T117 Image caching
[B] T118 Input sanitization
[B] T121 Crashlytics
[B] T122 Structured logging
[B] T123 Langfuse dashboard
[A] T127 Component documentation
[A] T130 App icon
[A] T131 Release signing
```

---

## Implementation Strategy

### MVP-First Approach (推荐)

1. **Weeks 1-4**: Complete Setup + Foundational + US1 + US2 + US7
2. **STOP and VALIDATE**: Test end-to-end with real users
3. **Weeks 5-6**: Add US3 (weekly closure)
4. **Deploy MVP2**: Users can create, manage, and summarize events
5. **Weeks 7-10**: Add remaining stories + polish
6. **Final Release**: Complete product

### Critical Path

```
Setup (2d) → Foundational (3d) → US1 (5d) → US2 (4d) → US3 (4d) → Polish (3d)
Total: 21 days for MVP2 (单人串行)
Total: ~30 days for MVP2 (两人并行,含协作时间)
```

### Risk Mitigation

- **AI性能风险**: 早期压测OpenAI API，预留fallback到Vertex AI
- **Firebase配额风险**: 监控usage，预留升级Blaze plan
- **跨平台兼容性**: 优先Android，iOS延后至Phase 9
- **两人协作冲突**: 严格模块划分，A主攻Flutter，B主攻Java
- **进度延误**: MVP1完成即可演示价值，后续故事可灵活调整

---

## Notes

- **[P]** 标记的任务可以并行执行（不同文件，无依赖）
- **[A]** 角色A负责Flutter前端开发
- **[B]** 角色B负责Java后端开发
- **[A+B]** 需要两人协作的任务（如集成测试、API契约验证）
- **[Story]** 标签映射到spec.md中的用户故事，便于追溯
- 每个用户故事应该是独立可交付的增量
- 在每个Checkpoint停下来验证故事是否独立可用
- 提交代码时遵循commit规范（feat/fix/perf/docs/test）
- 遇到阻塞及时沟通，调整任务分配
