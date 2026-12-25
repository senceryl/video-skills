---
name: jetpack-compose-quality
description: >-
  Guides Jetpack Compose UI architecture, recomposition performance, compiler
  stability, state hoisting, side-effect discipline, accessibility, and adaptive
  Material 3 layouts. Use when building, reviewing, optimizing, or migrating
  Jetpack Compose screens, Composables, Lazy lists, animations, modifiers, or
  fixing excessive recompositions, jank, or XML-to-Compose migrations.
---

# Jetpack Compose Quality & Performance

Ground every Compose decision in Google `android/skills` (`jetpack-compose-performance`,
`adaptive`, `migrate-xml-views-to-jetpack-compose`) and modern Compose compiler
stability guidelines.

## Core Rules

1. **Composable API Design & State Hoisting**
   - Separate stateful route/screen Composables (which talk to `ViewModel`) from
     stateless, previewable UI Composables (which accept `uiState` + lambdas).
   - Accept `modifier: Modifier = Modifier` as the **first optional parameter** on
     every reusable Composable and apply it to the root layout element only.
   - Pass only the minimum state a child needs; do not pass `ViewModel` instances
     deep down the UI tree.

2. **Recomposition & Stability Hygiene (MUST / MUST NOT)**
   - **MUST** keep UI state classes immutable (`val` properties, `@Immutable` /
     `@Stable` when appropriate, `ImmutableList` / `PersistentList` or immutable
     wrapper classes when strong skipping is not enabled).
   - **MUST** defer frequently changing state reads (`ScrollState`, animated
     values, `LazyListState`) into lambda-based modifiers (`Modifier.offset { }`,
     `Modifier.graphicsLayer { }`, `drawBehind { }`) instead of reading them in
     the composition phase.
   - **MUST** use `remember { derivedStateOf { ... } }` when derived UI state
     changes less frequently than the inputs (e.g., `firstVisibleItemIndex > 0`).
   - **MUST NOT** perform sorting, filtering, formatting, or object allocations
     directly inside a Composable body without `remember(keys) { ... }`.
   - **MUST** provide stable, unique `key` (and `contentType` for heterogeneous
     lists) on every `LazyColumn` / `LazyRow` / `LazyVerticalGrid` `items(...)`
     call.

3. **Side-Effect Discipline**
   - **MUST NOT** trigger side effects (network calls, analytics, navigation,
     snackbar calls, mutating external state) directly inside a Composable body.
   - Use the right effect API:
     - `LaunchedEffect(key)`: suspend work tied to composition lifecycle / key changes.
     - `DisposableEffect(key)`: register/unregister listeners with `onDispose`.
     - `SideEffect`: publish Compose state to non-Compose objects after successful recomposition.
     - `rememberUpdatedState`: reference latest lambda/value inside a long-lived `LaunchedEffect` without restarting it.
     - `rememberCoroutineScope`: launch coroutines from user-event callbacks (`onClick`).

4. **Accessibility, Adaptive Layouts & Edge-to-Edge**
   - Provide meaningful `contentDescription` for informative icons/images (`null`
     only for purely decorative visuals) and preserve `48.dp` minimum touch targets.
   - Respect system bars using `Scaffold` `innerPadding` and `WindowInsets`
     (`safeDrawing`, `imePadding`, `navigationBarsPadding`) with edge-to-edge enabled.
   - Support adaptive layouts (`WindowSizeClass`, `NavigationSuiteScaffold`,
     responsive grids) instead of hardcoding portrait-only phone dimensions.
   - Add `@Preview` (light/dark, font scale) for stateless Composables.

5. **Diagnose Before Optimizing**
   - Always measure performance on a **release / R8-minified** build (never judge
     jank solely on a debuggable build).
   - Inspect recomposition counts in Layout Inspector or enable Compose Compiler
     Metrics/Reports to verify `@Stable` / `skippable` status before refactoring.

## Detailed Reference

For RIGHT vs. WRONG recomposition snippets, Compose Compiler Metrics Gradle setup,
and the side-effect decision table, read [references/compose-performance-and-stability.md](./references/compose-performance-and-stability.md).
