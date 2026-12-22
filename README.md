# Shahriar Downloader v1.0.0
by Shahriar Hasan

Paste or share any video link, pick quality, download. Bengali-first, simple one-screen design. No ads, no account, no tracking.

## Download
- ShahriarDownloader-v1.0.0.apk (60 MiB, arm64-v8a, Android 8.0+)
- SHA-256: 12dc6ed02f51fe56a1a680aa9c7fc894dd05ff285f4d313da6a842fed6aff366
- Full source code is attached as ShahriarDownloader-v1.0.0-source.zip

## Features
- Quality: Best / 8K / 4K / 1080p / 720p / 480p / MP3 / M4A / best audio, H.264 preference, full format list
- Playlist (whole or single), batch queue, .txt import, 1-3 simultaneous downloads, pause/resume
- Background downloads with notification progress, fast multi-connection mode
- Built-in browser with stream detection, built-in player with PiP, PIN vault, scheduled downloads
- Subtitles embed (Bangla/English), SponsorBlock skip, trim sections, HD thumbnail download
- Cookies import for own-account login videos, duplicate guard, YouTube search, engine auto-update
- Convert downloads to MP3 / GIF / ringtone
- Files save to Downloads/ShahriarDownloader

## Honest limits
- Private/login videos need your own account cookies.
- DRM-protected content (e.g. Netflix) cannot be downloaded.
- Engine: yt-dlp via youtubedl-android 0.18.1. Credits to the yt-dlp and youtubedl-android projects.

## Install
Download the APK, open it, allow install if Android asks, open the app and wait for the engine to get ready on first launch.

## Build
Build with ./build.sh (manual aapt2, javac, d8, zipalign, apksigner; libraries fetched from Maven Central). Package com.shahriar.downloader, minSdk 26, targetSdk 34, arm64-v8a.
