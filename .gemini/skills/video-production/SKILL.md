---
name: video-production
description: Use when producing videos, promo films, or short films ("video üretimi", "tanıtım videosu", "sinematik video", "kısa film", "video production") using Google Flow (flow.google.com), Google Colab GPU runtimes, and Google Drive (gdrive CLI)—including switching GPUs, managing Colab sessions/compute units, handling Drive rate limits or FUSE mounts, and generating/downloading clips in Flow.
---

# Video Production — Google Flow, Colab & Drive Playbook

Operational rules and known pitfalls for producing videos with **Google Drive (`gdrive`)**, **Google Colab (GPU runtimes)**, and **Google Flow (`flow.google.com`)** without wasting credits, compute units, or hitting silent platform bugs.

*Companion skills:* `gdrive` (CLI flags), `colab-drive-media` (Drive media routing), `video` (dramaturgy, retention, storyboarding).

## 1. Google Drive (`gdrive` CLI) — Asset & Script Sync

- **Namespaces:** Always run bare `gdrive` with `readonly` (`ls`, `download`, `tree`, `quota`) or `mutate` (`mkdir`, `upload`, `update`). Update existing scripts/assets in place with `gdrive mutate update <FILE_ID> <local_path>` instead of creating duplicates.
- **Rate-limit retry (`403 RATE_LIMIT_EXCEEDED`):** Sequential uploads/updates frequently hit `defaultPerMinutePerProject`. Wrap multi-file loops in a retry loop (`5` attempts, `8–10s` sleep) and check existing folder contents before re-uploading.
- **PowerShell capture trap:** Inside helper functions returning a Drive ID, log with `Write-Host`—never `Write-Output`—or logs concatenate into the returned ID array and break `--parent`.
- **Never cache on Drive FUSE:** Keep `/content/drive/MyDrive/...` strictly for persistent inputs, scripts, and final outputs. Never point caches, symlinks, or `mmap`-heavy workloads (e.g., `HF_HOME`, temp workdirs) at Drive FUSE—FUSE breaks symlinks/`mmap` and causes deserialization errors. Copy inputs to Colab local SSD (`/content/...`), process there, and copy final outputs back to Drive.

## 2. Google Colab — GPU Runtime & Session Lifecycle

- **GPU & High-RAM selection:** Use the `browser` subagent (`Model: "flash"`) on `colab.research.google.com` -> `Çalışma zamanı -> Çalışma zamanı türünü değiştir` (`Runtime -> Change runtime type`) to pick the target GPU (`A100`, `L4`, `T4`, etc.) and `Yüksek RAM` (High-RAM). Colab may auto-fallback (e.g., `A100 -> L4`) under capacity pressure; verify assigned GPU, VRAM, RAM, Disk, and hourly compute-unit burn rate in `Kaynaklar` (`Resources`).
- **Strict single-session hygiene:** `colab-mcp` may remain attached to a separate CPU `scratchpad` session while a browser tab runs a GPU notebook. Open `Çalışma zamanı -> Oturumları yönet` (`Manage sessions`) and terminate all unused sessions so only **1 active GPU session** consumes compute units.
- **Script-via-Drive execution:** Keep scripts locally, push to Drive (`scripts/`), mount Drive once in Cell 1 (`from google.colab import drive; drive.mount('/content/drive')`), and run via `!python3 -u /content/drive/MyDrive/.../script.py` for clean reproducibility across disconnects.
- **Long-running jobs:** After launching a long cell, wait `20–40s` to verify clean startup with zero tracebacks, keep the tab open, and use a one-shot `schedule` timer instead of tight browser polling. Check Drive `outputs/` via `gdrive readonly ls` before inspecting Colab UI.
- **Mandatory teardown:** Once final outputs are safely persisted on Drive and local disk (or after any user-requested hold window), run `Çalışma zamanı -> Çalışma zamanı bağlantısını kes ve sil` (`Disconnect and delete runtime`), then confirm **`0 etkin oturum`** (`Etkin oturum yok`) and `Kullanım oranı: 0` in `Kaynaklar`.

## 3. Google Flow (`flow.google.com`) — Video Clip Generation

- **Tab isolation:** Drive Flow via the `browser` subagent (`Model: "flash"`) in a separate tab; never close or navigate away from an active Colab runtime tab.
- **Check credits & models first:** Inspect remaining Flow credits and reset time in the top-right profile menu before generating. In generation settings (`Ayarlar`), check `Model ailesi seçin` for available video models and per-generation credit costs (e.g., `Omni 1.2 Flash` / `Veo 3.1 - Lite`), mode (`İçerik öğeleri` / `Kareler`), aspect ratio (`9:16` / `16:9`), resolution, and output count (`x1–x4`).
- **Grid preview bug workaround:** Hovering cards in Flow's project grid frequently fails with `ERR_BLOCKED_BY_ORB` or `ERR_CONNECTION_CLOSED`. Always open each generated clip in its **individual edit/detail view** to preview and download reliably.
- **Download resolution & credit check:** Click `Medyayı indir` in the clip's detail view. Check whether `1080p Yükseltilmiş` shows any extra credit charge before clicking (on PRO it can download free; `4K Yükseltilmiş` requires upgrade). If `1080p` charges extra credits, download `720p Orijinal boyut` instead.
- **Visual QA before handoff:** Downloads land in `browser_sandbox/downloads/`. Copy into the workspace and visually inspect extracted frames before uploading to Drive/Colab.
