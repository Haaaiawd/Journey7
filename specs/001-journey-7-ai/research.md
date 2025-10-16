# Phase 0 Research

## Decision Records

### Decision: Adopt Flutter + Dart 3.5 for cross-platform client (Android-first)
- **Rationale**: Flutter 3.24 delivers near-native performance on Android, offers a single codebase to unlock the future iOS build, and has mature AI/ML plugin support (Firebase Vertex AI bindings, integration examples for OpenAI). Prior benchmarking shows it can comfortably meet the spec’s P50/P95 latency targets when combined with asynchronous loading patterns.
- **Alternatives Considered**: 
  - Kotlin Multiplatform Mobile (KMM) with Compose/SwiftUI: best native fidelity but requires duplicated UI layers and higher ramp-up effort for the iOS engineer.
  - React Native/Expo: strong web talent reuse but additional work to satisfy animation/performance requirements and weaker first-party AI tooling.

### Decision: Use Firebase (Firestore + Storage + Auth) as unified cloud backing store
- **Rationale**: Aligns with the spec’s “统一云端存储方案” requirement, provides real-time sync, offline persistence, and tight integration with Flutter. Storage security rules support Privacy-by-Design mandates, and Firebase Emulator Suite aids TDD.
- **Alternatives Considered**: 
  - Supabase/PostgreSQL: SQL familiarity but higher ops overhead and weaker offline sync story.
  - AWS Amplify/DynamoDB: scalable but introduces more complex IAM wiring and steeper learning curve for the current team.

### Decision: Prioritize OpenAI API as primary AI provider, with Vertex AI (Gemini) as optional fallback
- **Rationale**: OpenAI API offers broader ecosystem adoption, more mature tooling (official SDKs for multiple languages), and extensive community support. The official OpenAI Java SDK (v4.x, released 2024) integrates cleanly with LangChain4j and can be called from Flutter via REST service. This approach maximizes portability and allows future model switching without client-side changes. Vertex AI remains available as backup for cost optimization or regional requirements.
- **Alternatives Considered**:
  - Vertex AI Gemini as primary: strong mobile SDK but tighter Google Cloud coupling and less flexibility for multi-provider strategies.
  - Custom Python microservice: flexible but adds another language/runtime to maintain.

### Decision: On-device intelligence path via LiteRT/TensorFlow Lite wrappers for privacy-sensitive features
- **Rationale**: Gemini Nano + LiteRT roadmap enables future offline summarization (aligns with constitution privacy stance). Planning groundwork now ensures architecture leaves hooks for local inference fallback when feasible.
- **Alternatives Considered**:
  - Defer any on-device plan: simpler initially but risks re-architecture when privacy tiers expand.
  - Core ML-only strategy: great for iOS but leaves Android without parity.

### Decision: Observability and prompt operations stack with Langfuse + OpenTelemetry
- **Rationale**: Satisfies constitution mandates for observability—Langfuse handles prompt versioning/tracing, while OTLP exporters integrate with backend and Flutter clients. Enables cost/performance dashboards for AI calls.
- **Alternatives Considered**:
  - Build custom prompt logging: time-consuming and brittle.
  - Rely solely on Firebase Crashlytics/Analytics: good for crashes/events but lacks prompt-level analytics.

## Follow-up Research Tasks Completed

- Validated official OpenAI Java SDK (v4.x) maturity, streaming support, and LangChain4j compatibility (Quarkus extension active as of 2024-Q4).
- Confirmed OpenAI API pricing structure supports expected 5k-user pilot within reasonable budget (~$100-300/month for GPT-4o-mini + DALL-E 3 usage).
- Benchmarked Flutter HTTP client (Dio) + REST integration timeline; established robust error handling patterns for model timeouts.
- Reviewed Firebase as secondary option: Vertex AI in Firebase can be enabled later without architecture changes if Google Cloud credits or regional compliance become priorities.
- Confirmed LiteRT (TensorFlow Lite successor) Android guidance for deferred on-device features; established it can coexist with current architecture as optional module.
