# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A TikTok-style Reddit media viewer as a native Android app in Kotlin (`android/`). It shows media posts (images, GIFs, videos, galleries, embeds) from public subreddits and multireddits in a vertical swipe feed. The former web app was removed because Reddit blocks unauthenticated `.json`/JSONP requests from browsers.

`devvit/` is a prototype port to Reddit's Developer Platform (Devvit Web, TypeScript), because the public Data API used by the Android app ends in March 2027. See `devvit/README.md`; it has its own dependencies (Devvit SDK, esbuild, Biome) and tests (`npm test`).

## Important Constraints

- **No dependencies**: Only Android platform APIs and `kotlin-stdlib`. Do not add AndroidX, Compose or third-party libraries (supply-chain concern). Only the Android Gradle plugin is declared in `gradle/libs.versions.toml`.
- **Reddit access**: Public data via `https://oauth.reddit.com` with an app-only `client_credentials` token. Client ID/secret are entered on the device and stored encrypted (`Credentials.kt`). Never commit `android/secret.txt` (gitignored; holds the secret for local testing).
- **Virtual scrolling**: Only the current page and its two neighbours exist (`SnapPager`). Keep it that way.

## Architecture (`android/app/src/main/java/de/hasan/mediaviewer/`)

- `MainActivity.kt` – top bar (feed input, mute, settings), feed loading/pagination (`after` cursor, 50 per request), history for back, credentials dialog, immersive mode.
- `MultiSidebar.kt` – left drawer (☰, or typing `u/name`) listing a user's public multireddits via `/api/multi/user/{name}`; last user is remembered.
- `SnapPager.kt` – generic paging container (vertical feed, horizontal galleries). Owns the page lifecycle: only the current page is active while resumed; pages are released when they leave the window.
- `PostPage.kt` – one post page: media item per type plus info overlay. `Playable`s (video, embed, gallery) run only while their page is active.
- `SeparateAudio.kt` – Reddit video files have no sound; the audio file (`DASH_AUDIO_128.mp4` / `CMAF_AUDIO_128.mp4`, derived from `fallback_url`) plays in a second `MediaPlayer`, re-synced every second.
- `Post.kt` – JSON → `Post`/`Media` (Image, Video, Gallery, Embed, Link). Crossposts use the parent's media.
- `RedditClient.kt` – token handling and listings; `normalize()` turns user input into a feed path.
- `ImageLoader.kt` – download, downsample to screen, decode (incl. animated), LRU cache; `HttpResponseCache` provides the disk cache.
- `Http.kt`, `Ui.kt`, `Credentials.kt` – shared HTTP helpers, view helpers (`dp`, `fade`, `onTap`), Keystore-encrypted credentials.

## Development

Command-line only (no Android Studio). SDK at `%LOCALAPPDATA%\Android\Sdk`, platform `android-36`, the new `android` CLI in `cmdline-tools/latest/bin`.

```bash
cd android
./gradlew.bat assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n de.hasan.mediaviewer/.MainActivity
```

Test device: Galaxy A53 via wireless adb (`adb mdns services` finds the current port). Check crashes with `adb logcat -d -s AndroidRuntime:E`, audio players with `adb shell dumpsys audio`. No automated tests.
