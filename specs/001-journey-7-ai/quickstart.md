# Quickstart

## Prerequisites

1. **Tooling**
   - Flutter 3.24.x (`flutter --version` to verify)
   - Dart 3.5.x
   - Android Studio Ladybug+ with Flutter plugin
   - Xcode 16 (for future iOS builds)
   - Java 21 SDK (for LangChain4j service)
2. **Accounts & Services**
   - Firebase project with Firestore, Storage, Authentication enabled
   - OpenAI API key (primary AI provider for GPT-4o/DALL-E 3)
   - Langfuse workspace (prompt analytics and versioning)
   - Optional: Google Cloud project with Vertex AI enabled (fallback provider)
3. **CLI Utilities**
   - `firebase-tools` (`npm i -g firebase-tools`)
   - `melos` for Flutter workspace management (optional but recommended)

## Bootstrap Steps

1. **Clone repository & fetch submodules**
   ```powershell
   git clone git@github.com:journey7/app.git
   cd app
   git submodule update --init --recursive
   ```

2. **Configure Flutter app**
   ```powershell
   cd apps/mobile/flutter
   flutter pub get
   flutter config --enable-windows-desktop --enable-macos-desktop  # optional for dev
   ```

3. **Set up Firebase**
   ```powershell
   firebase login
   firebase use <journey7-project-id>
   flutterfire configure --project=<journey7-project-id>
   copy .env.sample .env
   # populate FIREBASE_*, OPENAI_API_KEY, LANGFUSE_* variables
   # optional: VERTEX_API_KEY for fallback provider
   ```

4. **Run local emulators**
   ```powershell
   firebase emulators:start --only firestore,storage,auth --import=../emulator-data
   ```

5. **Launch Flutter app (Android focus)**
   ```powershell
   cd apps/mobile/flutter
   flutter run -d emulator-5554 --flavor dev --target lib/main_dev.dart
   ```

6. **Start backend service (OpenAI API orchestration)**
   ```powershell
   cd services/api
   ./mvnw quarkus:dev
   # Service will expose REST endpoints that call OpenAI SDK
   # Endpoints: /v1/events/preview, /v1/events, /v1/weeks/*/close, etc.
   ```

7. **Execute tests**
   ```powershell
   cd apps/mobile/flutter
   flutter test
   flutter test --coverage
   flutter drive --driver=test_driver/integration_test.dart --target=integration_test/main.dart
   ```

8. **Update agent context after new integrations**
   ```powershell
   cd D:\PROJECTALL\Journey7
   .\.specify\scripts\powershell\update-agent-context.ps1 -AgentType copilot
   ```

## Next Actions

- Follow implementation tasks derived from `plan.md`
- Keep Langfuse dashboard open during development to monitor prompt success and latency
- Prior to release, enable staged rollout flags in Firebase Remote Config
