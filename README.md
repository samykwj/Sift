# Sift

> **Status:** In active development. Public build will be released once testing is complete.

Sift is an Android gallery cleaner built with Jetpack Compose and Material 3. It lets you swipe through local photos and videos to keep or mark for deletion, view storage usage, and manage cleanup locally on your device.

## Features

- **Swipe Cleanup:** Swipe right to keep or left to mark photos and videos for deletion.
- **Photos & Videos:** Supports image thumbnails and inline video playback with duration badges.
- **Fullscreen Preview:** View media fullscreen with file details (size, date, duration).
- **Filters & Sorting:** Filter by All, Photos, Videos, Large (>50MB), Screenshots, Old (>1 year), or albums. Sort by newest, oldest, largest, smallest, or random.
- **Storage Breakdown:** Shows scanned item counts and storage used by photos, videos, and trash.
- **Lifetime Stats:** Tracks total items and storage cleaned across sessions.
- **Trash & History:** Two-step deletion keeps marked items in a Trash tab before system-level cleanup confirmation. Includes restore and a local deletion history log.
- **Appearance & Haptics:** OLED dark mode (`#000000` background, `#0D0D0D` cards), system/light/dark toggle, and configurable haptic profiles (Light, Crisp, Heavy, Off).
- **Dev QA Sandbox:** Built-in diagnostics screen for testing haptics, borders, touch targets, and color roles.

## Technical Details

- **UI:** Jetpack Compose + Material 3 with hairline borders and neutral OLED surfaces.
- **Media Loading:** Coil 2.7.0 with `VideoFrameDecoder`.
- **Gallery Access:** `MediaStore` and `ContentResolver` running asynchronously on `Dispatchers.IO`.
- **Deletion Flow:** Two-step trash review using Android's system delete confirmation intent (`MediaStore.createDeleteRequest`).
- **Persistence:** Local history and settings via `SharedPreferences`.
- **Compatibility:** Android 7.0 (API 24) to API 37+.

## Privacy

Sift runs entirely offline and locally on your device. No photos, videos, metadata, or analytics are transmitted anywhere, and the app does not require an internet connection.

## Copyright

© 2026 Samy Kahwaji. All rights reserved.

This repository and its source code are proprietary. Copying, modifying, redistributing, or using this software or its code in other projects without explicit permission is prohibited.
