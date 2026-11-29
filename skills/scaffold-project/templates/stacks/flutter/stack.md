---
title: Flutter
detect:
  - glob: pubspec.yaml
    contains: "sdk: flutter"
flags:
  - flutter_mvvm
  - flutter_riverpod
  - flutter_bloc
generators:
  - "flutter create --org ORG --project-name {{flutter_package}} --platforms PLATFORMS DIR   (alternatives: app; ask for ORG, offering com.neondrake, and PLATFORMS)"
  - "flutter create --template package --project-name {{flutter_package}} DIR   (package: a reusable Dart library with no platform folders)"
  - "(cd DIR && flutter pub add dev:mocktail dev:bdd_widget_test dev:build_runner)   (always, after either create)"
  - "(cd DIR && flutter pub add provider)   (app only, when flutter_mvvm is true)"
  - "(cd DIR && flutter pub add flutter_riverpod riverpod_annotation dev:riverpod_generator)   (app only, when flutter_riverpod is true)"
  - "(cd DIR && flutter pub add flutter_bloc dev:bloc_test)   (app only, when flutter_bloc is true)"
---
Flutter apps and packages built with the Flutter SDK. A pure Dart package, without `sdk: flutter` in its `pubspec.yaml`, is not this stack.

Ignore `detect` matches under `.symlinks/`, `.dart_tool/`, `.pub-cache/` and `build/`: the iOS build links plugin packages into `ios/.symlinks/`, and each has its own Flutter `pubspec.yaml`.

**Prerequisite:** the Flutter SDK. Check with `flutter --version`. It has no one-line official installer: if it's missing, point to https://docs.flutter.dev/get-started/install, skip this stack's generators and report why. Creating a project needs only the SDK. Building for a platform needs that platform's toolchain — the Android SDK, Xcode on macOS, and so on — so suggest `flutter doctor`, but never install toolchains.

**Generators.** The two `flutter create` commands are alternatives; the test packages follow either one. The architecture commands run only for an app, and only the one whose flag is true.

- `flutter_package`: the Dart package name — `name` in `pubspec.yaml`; on an empty repo, the snake_case form of `project_name` (`sp-live` → `sp_live`). It must be a valid lowercase Dart identifier.
- `ORG`: the reverse-domain prefix for the Android package and iOS bundle ID, e.g. `com.neondrake` gives `com.neondrake.sp_live`. Never accept `com.example`: app stores reject it.
- `PLATFORMS`: a comma-separated subset of `android`, `ios`, `web`, `linux`, `macos`, `windows`, asked as a multi-select. iOS and macOS folders can be created on any OS, but only build on macOS.
- `flutter create` skips files that already exist, such as the `.gitignore` from step 5 or a `README.md`. Never add `--overwrite`.

**Architecture flags.** `flutter_mvvm`, `flutter_riverpod` and `flutter_bloc` select the app's architecture and state management. At most one is true; with none, the conventions keep a placeholder. Decide them in this order:

1. On a repo with a Flutter `pubspec.yaml`, from its `dependencies`: `flutter_riverpod` or `hooks_riverpod` → `flutter_riverpod`; `flutter_bloc` → `flutter_bloc`; `provider` with neither → `flutter_mvvm`. If both Riverpod and Bloc are present, treat it as not inferred.
2. A `flutter_mvvm=yes`, `flutter_riverpod=yes` or `flutter_bloc=yes` argument. More than one set to `yes` stops the run before anything is written.
3. On a repo that isn't scaffolded, ask once after the stacks are chosen, as one single-select question, "Which architecture and state management should this app use?":
   - **MVVM (Flutter team's guide)** — views, `ChangeNotifier` view models, repositories and services, wired with `provider`. No code generation; matches docs.flutter.dev.
   - **Riverpod** — providers watched by widgets, with built-in loading, error and caching through `AsyncValue`; uses code generation.
   - **Bloc** — events in, immutable states out (or lighter Cubits); the most explicit and the most boilerplate.
   - **Decide later** — no flag; the conventions keep a placeholder.

On a scaffolded repo, when you cannot ask, or for a package, none is true. In a dry run with nothing inferred or given, none is true and the report lists the question under "Needs your decision".

**Command slots.** With FVM pinning the SDK — a `.fvmrc`, or `.fvm/fvm_config.json` from FVM 2 — `flutter_cmd` is `fvm flutter` and `flutter_dart` is `fvm dart`; otherwise `flutter` and `dart`. Keep the Generate line only when `build_runner` is in `dev_dependencies`, and the Integration test line only when `integration_test/` exists. Keep only the Expected layout line for the true architecture flag, or the plain one when none is.

**Gitignore.** No `gitignore` template: github/gitignore's `Dart.gitignore` ignores `pubspec.lock`, which an app must commit, and `*.js`, which breaks any JavaScript beside it. `gitignore-fragment` carries the lines of Flutter's own app `.gitignore` instead. `flutter_root` anchors the build-output lines to the app: `/` when Flutter keeps the repo root, `/DIR/` in a subdirectory. With several Flutter apps, repeat the anchored lines once per app. In a subdirectory, `flutter create` also writes its own `DIR/.gitignore`; leave it as generated.

No container support: Flutter builds client apps, and a web build is static files whose hosting is outside this stack.
