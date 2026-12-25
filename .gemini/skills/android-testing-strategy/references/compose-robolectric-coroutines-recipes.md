# Compose, Robolectric & Coroutines Test Recipes (Reference)

## 1. `MainDispatcherRule` (JUnit 4)

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val testDispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) {
        Dispatchers.setMain(testDispatcher)
    }

    override fun finished(description: Description) {
        Dispatchers.resetMain()
    }
}
```

## 2. ViewModel + `StateFlow` Test with Turbine

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class ProfileViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    @Test
    fun emitsContentWhenRepositorySucceeds() = runTest {
        val fakeRepo = FakeProfileRepository(result = Result.success(sampleProfile))
        val vm = ProfileViewModel(fakeRepo)

        vm.uiState.test {
            assertEquals(ProfileUiState.Loading, awaitItem())
            advanceUntilIdle()
            assertEquals(ProfileUiState.Content(sampleProfile), awaitItem())
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

## 3. Host-Side Compose UI Test via Robolectric (`src/test/`)

In module `build.gradle.kts`:
```kotlin
android {
    testOptions {
        unitTests.isIncludeAndroidResources = true
    }
}
```

Test class:
```kotlin
@RunWith(AndroidJUnit4::class)
@Config(sdk = [34])
class LoginScreenTest {

    @get:Rule
    val composeRule = createComposeRule()

    @Test
    fun submitButtonCallsOnSubmitWithEnteredEmail() {
        var submittedEmail: String? = null

        composeRule.setContent {
            LoginScreen(
                uiState = LoginUiState(),
                onSubmit = { submittedEmail = it },
            )
        }

        composeRule.onNodeWithText("Email").performTextInput("dev@example.com")
        composeRule.onNodeWithText("Sign In").performClick()

        assertEquals("dev@example.com", submittedEmail)
    }
}
```

## 4. Synchronization: RIGHT vs. WRONG

### RIGHT
```kotlin
composeRule.waitUntil(timeoutMillis = 5_000) {
    composeRule.onAllNodesWithText("Loaded").fetchSemanticsNodes().isNotEmpty()
}
composeRule.onNodeWithText("Loaded").assertIsDisplayed()
```

### WRONG
```kotlin
Thread.sleep(2000) // Flaky on CI and slow locally
composeRule.onNodeWithText("Loaded").assertIsDisplayed()
```
