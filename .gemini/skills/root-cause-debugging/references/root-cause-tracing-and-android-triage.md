# Root-Cause Tracing & Android Triage Reference

## 1. Backward Root-Cause Tracing

When a failure happens deep inside a stack (e.g., `NullPointerException`,
`IllegalStateException`, or wrong UI state):

1. Start at the exact failing line and identify the bad value/invariant.
2. Ask: *"Who passed or mutated this value?"* Move one caller up.
3. Repeat until you find the **first** place where valid input/state became
   invalid (the origin).
4. Fix the origin, then add guardrails (`require`, `check`, type safety) at the
   entry boundary (defense-in-depth).

## 2. Condition-Based Waiting (Never Arbitrary Sleeps)

Replace `Thread.sleep(500)` / `delay(500)` with deterministic waits:
- **Coroutines tests**: `advanceUntilIdle()`, `runCurrent()`, `Turbine` `awaitItem()`.
- **Compose UI tests**: `composeTestRule.waitForIdle()`, `composeTestRule.waitUntil(timeoutMillis) { ... }`.
- **Integration/E2E**: poll a concrete state predicate with a bounded timeout and
  descriptive failure message.

## 3. Android / Kotlin / Compose Triage Playbook

| Symptom | First Diagnostic Step | Common Root Causes |
| :--- | :--- | :--- |
| **Crash / Exception** | Read full `Caused by:` bottom-most frame in Logcat (`adb logcat -d -v threadtime *:E`) | Null/uninitialized state, wrong DI binding, missing manifest/permission, ProGuard/R8 stripped class/field |
| **ANR (App Not Responding)** | Inspect main thread stack in `/data/anr/traces.txt` or `adb bugreport` | Disk/Room/SharedPreferences/network on main thread, lock contention, `runBlocking` on `Dispatchers.Main` |
| **Compose Infinite Recomposition / Freeze** | Check `LaunchedEffect` keys, state mutations during composition, Layout Inspector recomposition count | Writing `MutableState` directly in Composable body, unstable lambda/object recreated every frame as `LaunchedEffect` key |
| **Coroutine Silently Stuck or Leaking** | Search for `catch (e: Exception)` / `runCatching` inside `suspend` functions | `CancellationException` swallowed, missing `repeatOnLifecycle`, `StateFlow` collected with wrong scope |
| **Release-only Crash** | Retrace stack trace with `mapping.txt` (`retrace.sh`) | Missing `@Keep` / ProGuard rule for reflection/JSON DTO or Parcelable |
| **Gradle / KSP / kapt Failure** | Run `./gradlew <task> --stacktrace --info` (never rely only on truncated summary) | Kotlin/KSP/Compose Compiler version mismatch, stale build cache (`--rerun-tasks`), duplicate transitive classes (`./gradlew :app:dependencies`) |
