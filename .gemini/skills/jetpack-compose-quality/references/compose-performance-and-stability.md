# Jetpack Compose Performance & Stability Reference

## 1. Defer State Reads to Layout / Draw Phase

### RIGHT (skips recomposition on scroll/animation)
```kotlin
Box(
    modifier = Modifier
        .offset { IntOffset(x = 0, y = scrollState.value) }
        .graphicsLayer { alpha = animatedAlpha.value }
)
```

### WRONG (recomposes on every single frame)
```kotlin
Box(
    modifier = Modifier
        .offset(y = scrollState.value.dp)
        .alpha(animatedAlpha.value)
)
```

## 2. `derivedStateOf` for Threshold Checks

### RIGHT
```kotlin
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

### WRONG
```kotlin
// Recomposes every pixel scrolled
val showScrollToTop = listState.firstVisibleItemIndex > 0
```

## 3. `LazyColumn` Keys & `contentType`

### RIGHT
```kotlin
LazyColumn(state = listState) {
    items(
        items = feedItems,
        key = { it.id },
        contentType = { it.type },
    ) { item ->
        FeedRow(item = item, onClick = onItemClick)
    }
}
```

## 4. Expensive Work in Composition

### RIGHT
```kotlin
val sortedItems = remember(items, sortOrder) {
    items.sortedWith(sortOrder.comparator)
}
```

### WRONG
```kotlin
// Re-sorts on every recomposition
val sortedItems = items.sortedWith(sortOrder.comparator)
```

## 5. Side-Effect Quick Matrix

| Need | API |
| :--- | :--- |
| Run suspend work on enter / key change | `LaunchedEffect(key)` |
| Launch coroutine from click / callback | `rememberCoroutineScope()` |
| Register & clean up listener/observer | `DisposableEffect(key) { onDispose { } }` |
| Sync Compose state to external non-Compose object | `SideEffect { }` |
| Keep latest callback inside long-lived effect | `rememberUpdatedState(onTimeout)` |
| Convert non-Compose async state into `State<T>` | `produceState(initialValue, key)` |
| Collect `StateFlow` lifecycle-safely | `flow.collectAsStateWithLifecycle()` |

## 6. Compose Compiler Metrics (Kotlin 2.0+ Compose Compiler Plugin)

Add to module `build.gradle.kts` when diagnosing non-skippable Composables or unstable classes:

```kotlin
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

With the Kotlin 2.0+ Compose Compiler Gradle plugin, reports are generated automatically whenever `reportsDestination` / `metricsDestination` are configured (no `-P` flag is required unless you manually guard the block with a Gradle property). Run:
```bash
./gradlew :app:compileReleaseKotlin --rerun-tasks
```
Inspect `build/compose_compiler/*-composables.txt` for `restartable` without `skippable`, and `*-classes.txt` for `unstable` fields (common culprits: `kotlin.collections.List`, `java.time.*` in older setups, or `var` fields).
