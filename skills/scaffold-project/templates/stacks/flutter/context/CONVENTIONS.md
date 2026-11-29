
## Flutter

### Architecture and state
{{#flutter_mvvm}}
MVVM, as in the Flutter team's architecture guide (docs.flutter.dev/app-architecture):

- **Views** are widgets. They hold layout, simple conditionals and animation, never business logic.
- **View models**, one per screen, extend `ChangeNotifier`. They expose state and commands to their view, which rebuilds through `ListenableBuilder`. A view model depends on repositories, never on services.
- **Repositories** are the single source of truth for app data. They turn service output into domain models and own caching and retries. Repositories never depend on each other; combine them in a view model, or in a use case when several screens share the logic.
- **Services** wrap one external source each — an HTTP API, local storage, a platform plugin. They are stateless.
- Repositories and services are created above `MaterialApp` with `provider`'s `MultiProvider`; each route builds its view model with `context.read`.
- Repositories return a sealed `Result<T>` (`Ok` or `Error`, in `lib/utils/`) rather than throwing across layers. A user action that runs async work is a `Command` exposing running, error and completed states.
{{/flutter_mvvm}}
{{#flutter_riverpod}}
Riverpod, feature-first:

- Each feature has `data/` (repositories and their sources), `domain/` (models) and `presentation/` (widgets and their notifiers). Code shared across features goes in `lib/core/`.
- Declare providers with `@riverpod` code generation. Mutable state lives in `Notifier` or `AsyncNotifier` classes; read-only and derived values are functional providers.
- Widgets that read providers are `ConsumerWidget`s. Use `ref.watch` in `build`, `ref.read` in callbacks, and `ref.listen` for one-off effects such as navigation and snackbars. Never `ref.read` in `build`.
- Async state is an `AsyncValue`, handled as loading, error and data with a `switch`. Never track loading with hand-written booleans.
- Repositories are exposed as providers, so tests replace them with overrides.
- Providers auto-dispose, the code-generation default. Use `keepAlive: true` only for state that must outlive its screens.
- `runApp` wraps the app in a `ProviderScope`.
{{/flutter_riverpod}}
{{#flutter_bloc}}
Bloc, feature-first:

- Each feature has `bloc/` or `cubit/`, `view/` and `widgets/`; the app shell is in `lib/app/`. Repositories live in `lib/data/`, moving to a package under `packages/` once more than one app shares them.
- Prefer a Cubit. Use a Bloc when events need transforming — debounce, restartable or sequential handling — or a traceable event log.
- States are immutable, with value equality: sealed classes, or one class with a status enum and `copyWith`.
- A Bloc or Cubit receives its repositories through its constructor, provided with `RepositoryProvider` and `BlocProvider`. Blocs never depend on other blocs: share data through repository streams, or react in the UI.
- `BlocBuilder` rebuilds; `BlocListener` handles one-off effects such as navigation and snackbars; `BlocSelector` or `context.select` limits rebuilds to the fields a widget uses.
{{/flutter_bloc}}
{{^flutter_mvvm}}
{{^flutter_riverpod}}
{{^flutter_bloc}}
<!-- State management and layering: which package holds UI state, how lib/ is organized, how dependencies are provided. -->
{{/flutter_bloc}}
{{/flutter_riverpod}}
{{/flutter_mvvm}}

### Widgets
- Split UI into small widget classes, not helper methods that return widgets: classes rebuild independently and can be `const`.
- Use `const` constructors wherever the lints allow.
- `build` methods have no side effects: no network calls, no state changes.

### Navigation
<!-- Router and route definitions. go_router, maintained by the Flutter team, is the usual choice once an app has deep links or more than a few screens. -->

### Packages and SDK
- Add dependencies with `flutter pub add`; never hand-edit versions to work around a conflict.
- Commit `pubspec.lock` for apps.
- `.metadata` is written by the Flutter tool for upgrades; commit it and never edit it.
<!-- Flutter SDK version: an FVM pin (.fvmrc) or the environment constraint in pubspec.yaml, and how it is upgraded. -->

### Lints and formatting
- `analysis_options.yaml` includes `package:flutter_lints/flutter.yaml`, as `flutter create` writes it; `flutter analyze` reports no issues.
- Format with `dart format`; its output is the style.

### Testing
- Behavior specs are Gherkin `.feature` files under `test/`, beside the code area they cover, run as widget tests by `bdd_widget_test`. `build_runner` generates a `_test.dart` file for each; never edit it. The step definitions in each `step/` folder are written by hand and shared between features.
- Unit-test logic below the UI — {{#flutter_mvvm}}view models with fake repositories, {{/flutter_mvvm}}{{#flutter_riverpod}}notifiers through `ProviderContainer.test()` with overrides, {{/flutter_riverpod}}{{#flutter_bloc}}blocs and cubits with `bloc_test`'s `blocTest`, {{/flutter_bloc}}repositories, pure functions and edge cases — with `flutter_test`.
- Mock collaborators with `mocktail`. For a repository, a hand-written fake implementing its interface is often clearer than a mock.
<!-- End-to-end flows: whether integration_test/ is used, on which devices, and whether CI runs it. -->
