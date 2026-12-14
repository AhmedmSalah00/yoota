# yoota

A sleek, dark-themed, portable desktop media downloader built with **Qt 6 (C++)**, powered under the hood by **yt-dlp** and **FFmpeg**.

> **Disclaimer:** Please use `yoota` responsibly and only download content for which you hold the necessary rights or permission, in accordance with platform terms of service.

---

## Features

* **All-in-One Portable Setup:** Automatically downloads and keeps `yt-dlp` and `FFmpeg` inside `yoota`'s own directory—no manual installation or Windows `PATH` configuration required.
* **Automatic Startup Updates:** Checks for updates for `yoota`, `yt-dlp`, and `FFmpeg` every time you launch the app.
* **Full Cover Art & Metadata Tagging:** Automatically embeds high-compatibility JPEG cover art and ID3/metadata tags (Title, Artist, Album) into downloaded audio and video files.
* **Clean Dark UI:** Single-page dark interface split into a large **Search / URL & Progress** area on top and a customizable **Preferred Options** panel (save path, format, bitrate) at the bottom.
* **Extensible Architecture:** Decoupled media engine and job model designed to support future additions like queues, playlists, and batch processing.

---

## Tech Stack

* **UI Framework:** Qt 6 (Qt Widgets, C++17, CMake)
* **Extraction & Post-Processing:** `yt-dlp` + `FFmpeg` / `ffprobe`

---

## Building from Source (Qt Creator)

1. Install **Qt 6** with **Qt Creator**, **CMake**, and a C++ compiler (MinGW 64-bit or MSVC).
2. Clone this repository:
   ```bash
   git clone https://github.com/AhmedmSalah00/yoota.git
   ```
3. Open `CMakeLists.txt` in **Qt Creator**, configure the kit, and click **Run**.
4. On first launch, `yoota` will automatically download `yt-dlp.exe` and `ffmpeg.exe` into its application folder.

---

## Roadmap

See [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md) for the full architecture breakdown, milestones, and step-by-step development phases.