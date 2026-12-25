# Video Skills (`video-skills`)

`.agents/skills.json` üzerinden `.gemini/skills/` dizinine bağlı 5 video üretimi ve sinematik prompt skill'i: **Google Flow**, **Google Colab GPU**, **Google Drive** ve AI yönetmenlik/dramaturji kuralları.

## Skill Kataloğu

| Skill | Kapsam | Kaynak / Lisans |
| :--- | :--- | :--- |
| `video-orchestrator` | Sahne planı, bütçe takibi, kesintiden sonra devam ve teslim koordinasyonu | Özel |
| `video-quality-control` | FFmpeg ile dosya kontrolü, görüntü ve ses incelemesi, zaman kodlu hata raporu | Özel |
| `video-production` | Google Flow (`flow.google.com`), Google Colab GPU çalışma zamanları ve Google Drive (`gdrive` CLI) ile uçtan uca video/tanıtım filmi üretimi (kredi/oturum hijyeni, FUSE tuzakları, indirme ve görsel QA) | Özel |
| `video` | AI yönetmen, senarist ve kurgucu kuralları: dramaturji, kamera/ışık sözlüğü, storyboard, tempo, izleyici tutma (retention) ve Veo/Kling/Seedance prompt rehberleri | `smixs/visual-skills` (CC-BY-4.0 — Serge Shima) |
| `colab-drive-media` | Video, ses ve büyük veri setlerini yerel PC yerine otomatik olarak Google Drive / Colab lokal SSD (`/content/`) üzerinden işleme akışı | Özel |

## Kurulum

Skilleri agent'ınızın global skill dizinine (ör. Antigravity için `~/.gemini/config/skills/`) kopyalamanız veya bu depoyu `.agents/skills.json` ile çalışma alanı olarak açmanız yeterlidir.

## Lisans ve Atıf

- **`video`** skill'i [smixs/visual-skills](https://github.com/smixs/visual-skills) deposundan alınmıştır ve **CC-BY-4.0** lisansı altındadır (Serge Shima).
