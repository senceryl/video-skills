---
name: verification-and-tdd-gate
description: >-
  Enforces Test-Driven Development (Red-Green-Refactor) and a strict
  Verification-Before-Completion gate requiring fresh command output evidence
  before claiming any bug is fixed, test passes, or task is complete. Use before
  implementing new features or bug fixes, and before making any completion,
  passing-build, or ready-to-merge claim in any project.
---

# TDD & Verification-Before-Completion Gate

Grounded in `obra/superpowers` (`test-driven-development` and
`verification-before-completion`). Applies across Kotlin/Android and every other
codebase.

## Part 1: Test-Driven Development (Red -> Green -> Refactor)

When adding a behavior or fixing a bug:

1. **RED — Write the failing test first**
   - Write one focused test describing the expected behavior (or reproducing the
     exact bug).
   - Run the test and **confirm it fails for the expected reason** (not a syntax
     or setup error). If it already passes, the test does not prove the fix.
2. **GREEN — Write the minimal code to pass**
   - Implement the simplest clean change that satisfies the test and root cause.
   - Re-run the test and confirm it passes.
3. **REFACTOR — Clean up safely**
   - Remove duplication, tighten naming/types, and improve structure while
     keeping all tests green.
   - Re-run the test suite after refactoring.

### TDD Exemptions
- Pure UI layout/styling tweaks, static resource/manifest/Gradle configuration
  edits, and throwaway exploratory spikes do not require a failing test first.
- **Part 2 (Verification-Before-Completion) still applies** to every exempt
  change (e.g., compile, lint, or build verification).

## Part 2: Verification-Before-Completion Gate

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.
```

Before stating that code builds, tests pass, lint is clean, or a bug is fixed:

1. **Identify** the exact command(s) that prove the claim (compile, lint, unit
   tests, integration/UI tests, or verification script).
2. **Run** the command **after your final edit** (results from before the last
   edit are stale and invalid).
3. **Read** the complete output and verify the exit code (`0`) and actual
   pass/fail counts (confirm tests actually ran and were not skipped or 0 tests).
4. **Report** the exact command executed and observed result.

### Forbidden Shortcuts

- Never say *"should work"*, *"probably passes"*, or *"looks fixed"* without
  running verification when a runnable check exists.
- If a check cannot be run (e.g., no Android emulator/SDK in the environment),
  explicitly state what **was** verified, what **could not** be run, and why.
- Never trust a partial check (e.g., passing `compileDebugKotlin` does not prove
  `testDebugUnitTest` or `lintDebug` passes).
