---
name: colab-drive-media
description: Automatically routes video, audio, dataset, and other large media workflows for Google Colab through Google Drive instead of downloading/re-uploading files locally. Use whenever working with videos, large files, media processing, rendering, transcription, or datasets in Google Colab (`colab-mcp`).
---

# Google Colab + Google Drive Media Workflow

When processing videos, audio, large datasets, or other heavy files with Google Colab (`colab-mcp`), always work **directly through Google Drive** instead of downloading files to the local PC and uploading them back.

## Core Rules

1. **No unnecessary local downloads:** Do **not** download videos or large media to the local Windows machine just to pass them into Colab or inspect them. Keep them in Google Drive unless the user explicitly requests a local copy.
2. **Use `gdrive` for file discovery/management:** When locating, organizing, or uploading files in Drive, use the `gdrive` skill/plugin if available.
3. **Mount Drive in Colab first:** At the start of a media/dataset workflow in Colab, mount Google Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
   Access files directly via `/content/drive/MyDrive/...`.
4. **Optimize heavy I/O inside Colab (not on PC):** For intensive frame-by-frame or multi-pass operations (`ffmpeg`, OpenCV, Whisper, ML training/inference), copy inputs from Drive into Colab's fast local VM disk (`/content/`), process there, and save final outputs back to `/content/drive/MyDrive/...`:
   ```bash
   cp "/content/drive/MyDrive/<input_file>" /content/input_media
   # process /content/input_media -> /content/output_media
   cp /content/output_media "/content/drive/MyDrive/<output_file>"
   ```
   This keeps all traffic inside Google's servers (zero local bandwidth/quota cost) while avoiding Drive mount I/O bottlenecks.
5. **Persist outputs to Drive:** Always write final rendered videos, transcripts, checkpoints, or processed outputs to `/content/drive/MyDrive/...` so they survive Colab runtime disconnects.
