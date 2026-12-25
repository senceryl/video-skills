# Android & Kotlin Quality Checklist (Reference)

## 1. Flow Sharing & ViewModel State

### RIGHT
```kotlin
@HiltViewModel
class ProfileViewModel @Inject constructor(
    observeProfile: ObserveProfileUseCase,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher,
) : ViewModel() {

    val uiState: StateFlow<ProfileUiState> = observeProfile()
        .map<Profile, ProfileUiState> { ProfileUiState.Content(it) }
        .catch { emit(ProfileUiState.Error(it.message ?: "Unknown error")) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5_000),
            initialValue = ProfileUiState.Loading,
        )
}
```

### WRONG
```kotlin
// Leaks upstream subscription or restarts work on every rotation, hardcodes Dispatchers.IO
class ProfileViewModel(private val repo: ProfileRepo) : ViewModel() {
    val state = MutableLiveData<Profile>()
    init {
        GlobalScope.launch(Dispatchers.IO) {
            state.postValue(repo.load())
        }
    }
}
```

## 2. CancellationException Safety

Always rethrow `CancellationException` in `try/catch` or `runCatching` inside coroutines:

```kotlin
suspend inline fun <T> suspendRunCatching(block: () -> T): Result<T> = try {
    Result.success(block())
} catch (ce: CancellationException) {
    throw ce
} catch (t: Throwable) {
    Result.failure(t)
}
```

## 3. Repository & Dispatcher Injection

- Repositories own switching to `ioDispatcher` (`withContext(ioDispatcher)`) for blocking I/O or Room/File calls; callers remain main-safe.
- Never hardcode `Dispatchers.IO` or `Dispatchers.Default` inside repositories or ViewModels — inject them via DI so tests can pass `StandardTestDispatcher`.

## 4. R8 & Serialization Hygiene

- Prefer `kotlinx.serialization` (compile-time generated serializers) over reflection-based JSON parsers.
- When using reflection-based libraries (Retrofit/Moshi/Gson), verify `-keep` rules against a minified `release` or `benchmark` build.

## 5. Quality Gate Commands

- Lint: `./gradlew lintDebug`
- Detekt (if installed): `./gradlew detekt`
- ktlint / Spotless (if installed): `./gradlew ktlintCheck` or `./gradlew spotlessCheck`
- StrictMode in debug builds: enable `StrictMode.ThreadPolicy` and `StrictMode.VmPolicy` in debug `Application.onCreate()` to surface disk/network on main thread and leaked closables early.
