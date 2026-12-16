<p align="center">
  <img src="paner.png" width="100%" alt="Sift Banner">
</p>


# Sift

> **Status:** Experimental first test build (`v3.0.0-beta1`).
>
> **Fair warning:** This is the first app I ever built, and it took forever to get here. The code is messy, the main features are not fully stable yet, and this whole thing is basically an experiment. That’s also why it’s closed-source/proprietary—the code under the hood is a mess and I’d rather keep it private for now. Expect bugs, crashes, and breaking changes between builds.

Sift is a local Android gallery cleaner built with Jetpack Compose and Material 3. It lets you swipe through photos and videos to keep or mark for deletion, check storage usage, and clean things up directly on your device.

## Features

- **Swipe Cleanup:** Swipe right to keep or left to mark photos and videos for deletion.
- **Photos & Videos:** Image thumbnails and video support with duration badges.
- **Fullscreen Preview:** View media fullscreen with file details (size, date, duration).
- **Filters & Sorting:** Filter by All, Photos, Videos, Large (>50MB), Screenshots, Old (>1 year), or albums. Sort by newest, oldest, largest, smallest, or random.
- **Storage Breakdown:** Shows scanned item counts and storage used by photos, videos, and trash.
- **Lifetime Stats:** Tracks total items and storage cleaned across sessions.
- **Trash & History:** Two-step deletion puts marked items in Trash before final system confirmation. Includes restore and a local deletion history log.
- **Appearance & Haptics:** OLED dark mode (`#000000` background, `#0D0D0D` cards), system/light/dark toggle, and haptic profiles (Light, Crisp, Heavy, Off).
- **Dev QA Sandbox:** Built-in diagnostics screen for testing haptics, borders, touch targets, and colors.

## Technical Details

- **UI:** Jetpack Compose + Material 3 with hairline borders and neutral OLED surfaces.
- **Media Loading:** Coil 2.7.0 with `VideoFrameDecoder`.
- **Gallery Access:** `MediaStore` and `ContentResolver` running asynchronously on `Dispatchers.IO`.
- **Deletion Flow:** Two-step Trash review using Android's system delete confirmation intent (`MediaStore.createDeleteRequest`).
- **Persistence:** Local history and settings via `SharedPreferences`.
- **Compatibility:** Android 7.0 (API 24) to API 37+.

## Privacy

Sift runs entirely offline and locally on your device. No photos, videos, metadata, or analytics are transmitted anywhere, and the app does not require an internet connection.

## Copyright & Source

© 2026 Samy Kahwaji. All rights reserved.

This repository and its source code are proprietary / closed-source. Since this is my first app and the codebase is an experimental mess, I am keeping the source private for now. Copying, modifying, redistributing, or using this software or its code in other projects without explicit permission is prohibited.
