---
name: android-kotlin-quality
description: >-
  Enforces modern Android and Kotlin architecture, structured concurrency,
  lifecycle safety, immutable state modeling, and static analysis standards.
  Use when designing, writing, reviewing, or refactoring Android/Kotlin code,
  ViewModels, repositories, coroutines, Flows, Gradle build configs, or when
  addressing Android Lint, Detekt, ktlint, memory leaks, or lifecycle bugs.
---

# Android & Kotlin Quality Standards

Follow official modern Android development (MAD) and Kotlin production practices
(aligned with Google `android/skills` and Now in Android architecture).

## Core Rules

1. **Unidirectional Data Flow (UDF) & Immutable State**
   - Expose UI state from `ViewModel` as `StateFlow<UiState>` (backed by private
     `MutableStateFlow`) using immutable `data class` / `sealed interface` types.
   - Update state atomically via `_uiState.update { it.copy(...) }`; never mutate
     lists or fields in place.
   - Emit one-off events safely via state modeling (preferred) or a buffered
     `Channel` consumed with `repeatOnLifecycle(Lifecycle.State.STARTED)`.

2. **Structured Concurrency (MUST / MUST NOT)**
   - **MUST** scope coroutines to lifecycle-aware scopes (`viewModelScope`,
     `lifecycleScope`) or injected application `CoroutineScope`.
   - **MUST NOT** use `GlobalScope` or `runBlocking` in production app code.
   - **MUST** inject `CoroutineDispatcher`s (`@IoDispatcher`, `@DefaultDispatcher`)
     so classes remain deterministic and unit-testable.
   - **MUST** rethrow `CancellationException` whenever catching generic
     `Exception`/`Throwable` inside a `suspend` function or coroutine block:
     ```kotlin
     try {
         work()
     } catch (ce: CancellationException) {
         throw ce
     } catch (e: Exception) {
         handleFailure(e)
     }
     ```
   - **MUST** collect flows in UI with `collectAsStateWithLifecycle()` (Compose)
     or `repeatOnLifecycle(Lifecycle.State.STARTED)` (Views).

3. **Lifecycle, Context & Memory Safety**
   - Never hold `Activity`, `Fragment`, `View`, or `Context` references in a
     `ViewModel`, singleton, or long-lived object (use `Application` context only
     when strictly required via DI).
   - Avoid implicit leaks in callbacks, listeners, BroadcastReceivers, and
     `Handler`s; unregister in symmetric lifecycle hooks.
   - Prefer `SavedStateHandle` for process-death survival of critical UI inputs.

4. **Idiomatic Kotlin & Null/Error Safety**
   - Prefer explicit domain errors (`sealed interface Result` / `AppError`) over
     throwing unchecked exceptions for expected failure modes.
   - Avoid `!!` (not-null assertion) in production code; fail with explicit
     preconditions (`requireNotNull`, `checkNotNull`) only for true invariants.
   - Keep functions cohesive, prefer expression bodies for single-expression
     functions, and avoid God classes or deep inheritance trees.

5. **Gradle, Dependencies & Release Hygiene**
   - Centralize versions and coordinates in `gradle/libs.versions.toml` (Version
     Catalog).
   - Keep `minifyEnabled = true` / R8 rules verified for reflection, serialization
     (`kotlinx.serialization`, Gson/Moshi), and JNI boundaries (`@Keep` or
     explicit consumer ProGuard rules).
   - Enable and respect Android Lint, Detekt, and ktlint/Spotless checks without
     blanket `@Suppress` annotations (justify every local suppression).

6. **Modern Android API (35–36) Compatibility**
   - Handle system bar insets explicitly for enforced edge-to-edge layouts
     (avoid deprecated status/navigation bar color APIs).
   - Declare explicit `android:foregroundServiceType` attributes in the manifest
     and match them in `startForeground(...)` calls.
   - Support predictive back navigation via `OnBackPressedCallback` / Compose
     `BackHandler` instead of overriding deprecated `onBackPressed()`.

## Review & Refactor Workflow

1. Check module boundaries (UI -> Domain -> Data) and verify no UI/Android
   framework types leak into domain logic.
2. Audit every `launch`, `async`, `catch`, and `Flow` collector for structured
   concurrency and `CancellationException` safety.
3. Audit `UiState` and model classes for immutability, process-death safety,
   and API 35–36 behavioral changes.
4. Run the layered verification pipeline defined in `android-build-ci-automation`
   before finishing.

## Detailed Reference

For concrete RIGHT vs. WRONG Kotlin/Android patterns, Flow sharing (`SharingStarted.WhileSubscribed(5_000)`), and Gradle quality-gate snippets, read [references/kotlin-android-checklist.md](./references/kotlin-android-checklist.md).
