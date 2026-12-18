<div align="center">
<img src="app/src/main/res/drawable/ic_launcher_logo_v4.png" width="140" height="140" alt="AIO Video Downloader Logo">

# AIO Video Downloader

**Ad-free, open-source video & audio downloader for Android — powered by yt-dlp.**

[![Build Android App](https://github.com/git2320/AIO-Video-Downloader/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/git2320/AIO-Video-Downloader/actions/workflows/build.yml)
[![Latest Release](https://img.shields.io/github/v/release/git2320/AIO-Video-Downloader?color=brightgreen&label=Download&logo=android)](https://github.com/git2320/AIO-Video-Downloader/releases/latest)
[![License](https://img.shields.io/badge/License-Open_Source-orange?style=flat-square)](#license)

</div>

## About

AIO Video Downloader is a fast, private, all-in-one media companion for Android. It combines a **video downloader** for 1000+ sites, an **HD media player**, and a **private vault** in one clean app with no ads.

This fork is maintained by **[git2320](https://github.com/git2320/AIO-Video-Downloader)**, based on the original project by [shibaFoss](https://github.com/shibaFoss/AIO-Video-Downloader).

## Features

- **Fast downloads** — yt-dlp engine with multi-threaded downloads from 144p to 4K.
- **1000+ sites** — YouTube, Instagram, Facebook, TikTok, X/Twitter, and more.
- **HD media player** — MP4, MKV, AVI, WebM playback with gesture controls.
- **Audio extraction** — Save videos as MP3 and play them in-app.
- **Private vault** — Hide downloads in an app-locked, gallery-invisible folder.
- **Built-in browser** — Find and grab media while browsing.
- **No ads, no tracking.**

## Download

Get the latest signed APK from **[GitHub Releases](https://github.com/git2320/AIO-Video-Downloader/releases/latest)**.

| Asset | Use |
|---|---|
| `app-universal-release.apk` | Works on any device |
| `app-arm64-v8a-release.apk` | Most modern phones (smaller) |
| `app-release.aab` | Google Play / bundle distribution |

Requires **Android 8.0+** (API 28). Enable "Install unknown apps" to install the APK.

## Build locally

```bash
./gradlew :app:assembleDebug
```

For a signed release build, place your keystore at `others/release_signature.jks` and create `others/release_keystore.properties`:

```properties
STORE_PASSWORD=your_store_password
KEY_ALIAS=your_key_alias
KEY_PASSWORD=your_key_password
```

Then run:

```bash
./gradlew :app:assembleRelease :app:bundleRelease
```

## GitHub Actions — build & publish

Workflow: [`.github/workflows/build.yml`](.github/workflows/build.yml)

- **Automatic builds** run on every push to `master`/`main`, every pull request, and manual dispatch.
- **Manual publish** (`Actions → Build & Publish Android App → Run workflow`) can:
  - build debug and signed release APKs/AAB,
  - set `version_name` and `version_code` (empty keeps current values),
  - add your `changelog` Markdown (empty auto-generates notes from commits since the last tag),
  - prepend the changelog to `CHANGELOG.md`,
  - create a GitHub Release with APKs, AAB, and `SHA256SUMS.txt`,
  - update `others/version_info.txt` for in-app update checks.

Required repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

## Tech stack

- Kotlin / Java, AndroidX, Material 3
- Gradle 9 / Android Gradle Plugin 8.13 / JDK 17
- `yt-dlp` + FFmpeg, Media3, ObjectBox, Supabase
- `compileSdk` / `targetSdk` 36, `minSdk` 28

## License

Open source. See [LICENSE.md](LICENSE.md) and [CHANGELOG.md](CHANGELOG.md) for release history.
