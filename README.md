# Agent Skills Collection (`video-skills`)

`.agents/skills.json` üzerinden `.gemini/skills/` dizinine bağlı 11 modüler agent skill'i: video üretimi (Google Flow, Colab GPU, Drive), sinematik prompt/yönetmenlik, alt ajan delegasyonu (Codex / OpenCode DeepSeek) ve Android/Kotlin geliştirme.

## Skill Kataloğu

### Video Üretimi & Colab / Drive

| Skill | Kapsam | Kaynak / Lisans |
| :--- | :--- | :--- |
| `video-production` | Google Flow (`flow.google.com`), Google Colab GPU çalışma zamanları ve Google Drive (`gdrive` CLI) ile uçtan uca video/tanıtım filmi üretimi | Özel |
| `video` | AI yönetmen, senarist ve kurgucu kuralları: dramaturji, kamera/ışık sözlüğü, storyboard, tempo, izleyici tutma (retention) ve Veo/Kling/Seedance prompt rehberleri | `smixs/visual-skills` (CC-BY-4.0 — Serge Shima) |
| `colab-drive-media` | Video, ses ve büyük veri setlerini yerel PC yerine otomatik olarak Google Drive / Colab lokal SSD (`/content/`) üzerinden işleme akışı | Özel |

### Alt Ajan Delegasyonu

| Skill | Kapsam |
| :--- | :--- |
| `codex-subagent` | Uzun süreli kodlama, mimari/tasarım ve derin bug analizi işlerini OpenAI Codex CLI (`codex.cmd`) üzerinden GPT'ye devretme |
| `opencode-deepseek-coder` | Kod yazdırma ve implementasyon aşamasını ücretsiz `opencode/deepseek-v4.1-flash-free` (`opencode.cmd`) modeline devretme |

### Android & Kotlin Geliştirme

| Skill | Kapsam | Referans |
| :--- | :--- | :--- |
| `android-kotlin-quality` | UDF, `StateFlow`, structured concurrency, lifecycle güvenliği, R8 ve API 35–36 uyumluluğu | `references/kotlin-android-checklist.md` |
| `jetpack-compose-quality` | State hoisting, recomposition/stability, side-effect disiplini, Material 3 ve edge-to-edge | `references/compose-performance-and-stability.md` |
| `android-testing-strategy` | JVM/Robolectric öncelikli test piramidi, `StandardTestDispatcher`, Turbine, Compose UI testleri | `references/compose-robolectric-coroutines-recipes.md` |
| `root-cause-debugging` | 4 aşamalı kök neden analizi, backward tracing, 3-strikes kuralı ve Android/Gradle triage | `references/root-cause-tracing-and-android-triage.md` |
| `android-build-ci-automation` | Katmanlı Gradle doğrulama akışı, Lint/Detekt/ktlint, ADB/emülatör, Maestro ve CI | `references/gradle-adb-ci-commands.md` |
| `verification-and-tdd-gate` | Red-Green-Refactor TDD döngüsü, TDD muafiyetleri ve taze çıktı kanıtı kapısı | — |

## Lisans ve Atıf

- **`video`** skill'i [smixs/visual-skills](https://github.com/smixs/visual-skills) deposundan alınmıştır ve **CC-BY-4.0** lisansı altındadır (Serge Shima).
