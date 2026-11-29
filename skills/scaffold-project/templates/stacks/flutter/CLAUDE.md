### Flutter

- Install: `{{flutter_cmd}} pub get`
- Generate: `{{flutter_dart}} run build_runner build --delete-conflicting-outputs` — after editing a `.feature` file{{#flutter_riverpod}} or a `@riverpod` provider{{/flutter_riverpod}}. Never edit generated files.
- Analyze: `{{flutter_cmd}} analyze`
- Format: `{{flutter_dart}} format --output=none --set-exit-if-changed .`
- Test: `{{flutter_cmd}} test`
- Integration test: `{{flutter_cmd}} test integration_test`
- Run: `{{flutter_cmd}} run -d DEVICE`; `{{flutter_cmd}} devices` lists them.
- Build: `{{flutter_cmd}} build TARGET` — `apk` or `appbundle`, `ios` or `ipa`, `web`, `linux`, `macos`, `windows`.
{{#flutter_mvvm}}
- Expected layout: `pubspec.yaml` at the app root; `lib/ui/FEATURE/` with `view_models/` and `widgets/`, shared widgets and themes in `lib/ui/core/`, `lib/data/repositories/` and `lib/data/services/`, `lib/domain/models/`, `lib/routing/`; `test/` mirrors `lib/`; one folder per platform (`android/`, `ios/`, …).
{{/flutter_mvvm}}
{{#flutter_riverpod}}
- Expected layout: `pubspec.yaml` at the app root; `lib/features/FEATURE/` with `data/`, `domain/` and `presentation/`, shared code in `lib/core/`, `lib/routing/`; `test/` mirrors `lib/`; one folder per platform (`android/`, `ios/`, …).
{{/flutter_riverpod}}
{{#flutter_bloc}}
- Expected layout: `pubspec.yaml` at the app root; the app shell in `lib/app/`, `lib/FEATURE/` with `bloc/` or `cubit/`, `view/` and `widgets/`, repositories in `lib/data/`; `test/` mirrors `lib/`; one folder per platform (`android/`, `ios/`, …).
{{/flutter_bloc}}
{{^flutter_mvvm}}
{{^flutter_riverpod}}
{{^flutter_bloc}}
- Expected layout: `pubspec.yaml` at the package root, code under `lib/` from `lib/main.dart` (apps), tests under `test/`; one folder per platform (`android/`, `ios/`, …) for apps.
{{/flutter_bloc}}
{{/flutter_riverpod}}
{{/flutter_mvvm}}
