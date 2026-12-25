---
name: root-cause-debugging
description: >-
  Enforces systematic, evidence-based root-cause debugging before proposing any
  code fix. Use whenever investigating any bug, crash, stack trace, ANR, test
  failure, flaky behavior, Gradle/KSP build error, Jetpack Compose recomposition
  loop, coroutine cancellation bug, or unexpected runtime behavior in any project.
---

# Systematic Root-Cause Debugging

Grounded in `obra/superpowers` (`systematic-debugging`) with specialized triage
procedures for Android, Kotlin, Jetpack Compose, and Gradle.

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.
```

Symptom patches are failures. Never guess a patch, wrap code in blanket
`try/catch`, add unexplained `?.` null checks, bump timeouts, insert `delay()`,
or delete/relax failing assertions without proving why the defect occurs.

## Four-Phase Debugging Protocol

### Phase 1: Reproduce & Capture Exact Evidence
1. Capture the exact failure output (full stack trace, exception chain including
   `Caused by:`, exit code, failing test name, or Logcat lines).
2. Establish a **single deterministic reproduction command or minimal steps**.
   - If you cannot reproduce it yet, **STOP** and add instrumentation/logging or
     narrow inputs; do not guess fixes.
3. Check recent changes (`git diff`, `git log -n 10`, dependency/version diffs)
   if the failure is a regression.

### Phase 2: Form Ranked Hypotheses
- List **2 to 4 concrete, falsifiable hypotheses** ranked by likelihood.
- For each hypothesis, explicitly state:
  - What mechanism would produce the observed symptom.
  - What single piece of evidence will **confirm** or **eliminate** it.

### Phase 3: Gather Discriminating Evidence (Backward Tracing)
1. Trace **backward** along the data and control flow from the crash/assertion
   site to the origin of the invalid value or state (root-cause tracing).
2. Change **one variable at a time** when testing a hypothesis (targeted log,
   debugger/test probe, or minimal reproduction test).
3. Inspect the actual runtime boundary (UI -> ViewModel -> UseCase -> Repository
   -> Serialization/DB/Framework) rather than assuming an interface contract holds.

### Phase 4: Fix Root Cause, Harden & Verify
1. Write a **failing regression test** that reproduces the root cause before
   applying the fix (whenever technically feasible).
2. Apply the minimal, clean fix at the **root cause** (not the symptom site).
   - Add **defense-in-depth** validation at module boundaries if invalid inputs
     could recur from another caller.
3. Re-run the exact reproduction command AND the relevant test suite to prove
   the failure is resolved with zero regressions.

## Hard Rules & Red Flags

- **Three-Strikes Rule**: If **3 fix attempts fail** or produce new failures,
  **STOP**. Revert speculative edits, re-read all evidence from scratch, and
  question your core architectural/root assumption before touching code again.
- **Forbidden "Fixes"**:
  - Swallowing exceptions (`catch (e: Exception) {}`) — follow
    `android-kotlin-quality` for `CancellationException` rethrow rules.
  - Adding arbitrary `Thread.sleep` / `delay()` to mask race conditions — follow
    `android-testing-strategy` and the reference below for condition-based waiting.
  - Adding `?.` or default fallbacks without explaining why the value became `null`.
  - Skipping, commenting out, or weakening failing tests.
- **Rationalization Check**: Even if a bug looks "obvious" or "a one-line fix",
  verify the root cause first. "Quick guesses" waste more time than 2 minutes of
  evidence gathering.

## Detailed Reference

For backward root-cause tracing, condition-based waiting, and Android-specific
triage commands (Logcat, ANR traces, Compose loops, Coroutines, R8, Gradle/KSP),
read [references/root-cause-tracing-and-android-triage.md](./references/root-cause-tracing-and-android-triage.md).
