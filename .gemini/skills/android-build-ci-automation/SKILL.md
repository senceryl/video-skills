---
name: android-build-ci-automation
description: >-
  Standardizes Android Gradle build verification, static analysis (Android Lint,
  Detekt, ktlint), ADB/emulator automation, Gradle Managed Devices, Maestro E2E
  flows, and CI pipeline checks. Use when running or automating Android builds,
  CI workflows, release/R8 checks, ADB diagnostics, emulator UI automation, or
  diagnosing Gradle build/cache failures.
---

# Android Build, Lint & CI/UI Automation

Standardizes repeatable Gradle, static-analysis, ADB/emulator, and CI
automation pipelines for Android/Kotlin projects.

## Core Rules

1. **Layered Local Verification Pipeline (Fast -> Slow)**
   Always run verification from fastest feedback to heaviest check:
   1. **Compile**: `./gradlew compileDebugKotlin` (or affected module only)
   2. **Format & Static Analysis**: `./gradlew ktlintCheck detekt lintDebug`
      (whichever tasks exist in the repo; discover via `./gradlew tasks --all`)
   3. **JVM & Robolectric Unit Tests**: `./gradlew testDebugUnitTest`
   4. **Minified Release Smoke Build** (for DI/serialization/R8 changes):
      `./gradlew assembleRelease` (or `compileReleaseKotlin`)
   5. **Instrumentation / E2E UI Automation** (when emulator/device or Maestro
      is configured): `./gradlew connectedDebugAndroidTest`, Gradle Managed
      Devices (`pixel6Api34DebugAndroidTest`), or `maestro test .maestro/`

2. **Gradle Hygiene & CI Determinism**
   - Always invoke the project wrapper (`./gradlew` on Unix, `.\gradlew.bat` on
     Windows) — never rely on a globally installed `gradle` binary.
   - On CI or when troubleshooting failures, pass `--stacktrace` (and
     `--no-daemon` in ephemeral CI runners).
   - Keep Gradle Configuration Cache compatibility intact (avoid capturing
     `Project` references inside task actions).
   - Never run `./gradlew clean` blindly unless diagnosing stale build artifacts;
     prefer incremental builds or `--rerun-tasks` on the single affected task.

3. **ADB & Emulator Automation Discipline**
   - Before invoking `adb` commands, verify target device state via
     `adb devices -l`; always pass `-s <serial>` when multiple devices exist.
   - Capture artifacts when an automated UI run fails: Logcat (`adb logcat -d`),
     UI hierarchy (`adb exec-out uiautomator dump /dev/tty`), and screenshot
     (`adb exec-out screencap -p > failure.png`).
   - Disable system animations on CI emulators (`window_animation_scale`,
     `transition_animation_scale`, `animator_duration_scale = 0`) to eliminate
     UI automation flakiness.

4. **Actionable Reporting**
   - Never summarize a Gradle failure from the final `BUILD FAILED` line alone;
     locate the first failing task, compiler error, Lint issue, or test failure
     report (`build/reports/...`).

## Detailed Reference

For copy-ready Windows/Unix Gradle, ADB, emulator animation-disable, Maestro,
and GitHub Actions CI commands, read [references/gradle-adb-ci-commands.md](./references/gradle-adb-ci-commands.md).
