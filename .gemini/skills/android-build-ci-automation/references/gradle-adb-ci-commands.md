# Gradle, ADB & CI Automation Cookbook (Reference)

## 1. Gradle Verification Commands

```powershell
# Windows PowerShell (replace .\gradlew.bat with ./gradlew on macOS/Linux)
.\gradlew.bat compileDebugKotlin --stacktrace
.\gradlew.bat testDebugUnitTest --stacktrace
.\gradlew.bat lintDebug --stacktrace

# Run a single unit/Robolectric test class or method
.\gradlew.bat :app:testDebugUnitTest --tests "com.example.LoginViewModelTest.submitsValidCredentials"

# Inspect dependency tree for version conflicts
.\gradlew.bat :app:dependencies --configuration debugRuntimeClasspath

# Check Gradle Managed Device task (if configured in build.gradle.kts)
.\gradlew.bat pixel6Api34DebugAndroidTest --stacktrace
```

## 2. ADB & Emulator Automation Commands

```powershell
# List connected devices/emulators
adb devices -l

# Disable animations for deterministic instrumentation / UI automation
adb -s <serial> shell settings put global window_animation_scale 0
adb -s <serial> shell settings put global transition_animation_scale 0
adb -s <serial> shell settings put global animator_duration_scale 0

# Clear app state before a clean E2E run
adb -s <serial> shell pm clear com.example.app

# Capture filtered Logcat errors
adb -s <serial> logcat -d -v threadtime *:E

# Capture screenshot on failure
adb -s <serial> exec-out screencap -p > failure.png
```

## 3. Maestro E2E UI Automation (Optional)

```powershell
# Run all flows in .maestro/
maestro test .maestro/

# Run a single flow with JUnit XML output for CI
maestro test --format junit --output build/reports/maestro.xml .maestro/login_flow.yaml
```

## 4. Recommended GitHub Actions CI Job Order

1. `setup-java` (JDK 17 or 21 matching project `jvmToolchain`)
2. `gradle/actions/setup-gradle@v4` (automatic Gradle caching)
3. Fast quality gate: `./gradlew ktlintCheck detekt lintDebug testDebugUnitTest --stacktrace`
4. Optional release/R8 check: `./gradlew assembleRelease --stacktrace`
5. Upload `**/build/reports/**` and `**/build/test-results/**` on `if: always()`.
