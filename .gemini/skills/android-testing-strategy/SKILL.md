---
name: android-testing-strategy
description: >-
  Guides writing, structuring, and debugging fast, deterministic Android and
  Kotlin tests including JUnit unit tests, Coroutines/Flow tests with Turbine,
  Jetpack Compose UI tests on JVM via Robolectric, and instrumentation tests.
  Use when creating or fixing unit tests, ViewModel tests, Compose UI tests,
  flaky tests, Robolectric setup, or choosing between src/test and src/androidTest.
---

# Android, Kotlin & Jetpack Compose Testing Strategy

Aligned with `skydoves/android-testing-skills` and modern Android test pyramid
best practices for fast, emulator-free feedback loops without flakiness.

## Core Rules

1. **Host (JVM) vs. Device (Instrumentation) Decision Matrix**
   - **`src/test/` (JVM — Default / Fastest)**:
     - Pure Kotlin domain/data logic, ViewModels, Repositories, Mappers.
     - Jetpack Compose UI behavior tests running locally on JVM via
       **Robolectric** (`@RunWith(AndroidJUnit4::class)` + `createComposeRule()`).
   - **`src/androidTest/` (Emulator / Device — Selective)**:
     - Real Room/SQLite migration tests (when Android SQLite parity matters),
       hardware/camera/biometric/WebView/WorkManager OS integrations, visual
       rendering fidelity, and end-to-end critical user journeys.
   - **MUST** prefer `src/test/` (Robolectric + JVM) over `src/androidTest/`
     whenever real device hardware or OS graphics rendering is not required.

2. **Coroutines & Flow Testing (MUST / MUST NOT)**
   - **MUST** use `kotlinx-coroutines-test` (`runTest`), inject `TestDispatcher`
     (default to `StandardTestDispatcher` for explicit execution control), and
     install a `MainDispatcherRule` for `ViewModel` tests.
   - **MUST** use **Turbine** (`flow.test { awaitItem() ... }`) to assert
     `StateFlow` / `SharedFlow` emissions cleanly and verify no unconsumed events.
   - **MUST NOT** use `Thread.sleep`, real `Dispatchers.IO`, or wall-clock
     `delay()` waits in unit tests.

3. **Jetpack Compose UI Testing**
   - Query nodes by **user-visible semantics first** (`onNodeWithText`,
     `onNodeWithContentDescription`, `hasClickAction()`, `SemanticsProperties`);
     use `Modifier.testTag(...)` only when semantic queries are ambiguous.
   - Synchronize properly using `composeTestRule.waitForIdle()`,
     `composeTestRule.waitUntil(timeoutMillis) { ... }`, or `mainClock` for
     animations — never sleep loops.
   - Test stateless Composables directly with `createComposeRule()` and explicit
     state fixtures before writing full-screen tests.
   - Run accessibility checks where supported and note Robolectric accessibility
     service limitations when configuring validators.

4. **Test Doubles & Maintainability**
   - Prefer **lightweight fakes** (e.g., `FakeUserRepository`) implementing the
     repository/gateway interface over complex mock setups (`MockK`/`Mockito`)
     that couple tests to private implementation details.
   - Follow **Arrange -> Act -> Assert** (Given-When-Then) with descriptive test
     names reflecting behavior, not method names.
   - Every bug fix **MUST** include a regression test that fails without the fix
     and passes with it.

## Verification

Run the narrowest relevant test class first, then the module suite:
- JVM & Robolectric: `./gradlew :module:testDebugUnitTest --tests "*.MyFeatureTest"`
- Device/Emulator: `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.MyUiTest`

## Detailed Reference

For copy-ready templates (`MainDispatcherRule`, `StandardTestDispatcher` +
Turbine ViewModel tests, Robolectric Compose UI test setup, and `waitUntil`
synchronization), read [references/compose-robolectric-coroutines-recipes.md](./references/compose-robolectric-coroutines-recipes.md).
