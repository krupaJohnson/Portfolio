---
slug: scrollwise
title: Scrollwise
tagline: An Android wellbeing app that counts the short videos you watch and lets you scroll hands-free with a thumbs up or down.
years: 2026
role: Solo: product, Android app, on-device gesture pipeline, UI and promo video
status: Working prototype
repo: https://github.com/Krupa1316/Scrollwise
stack: [Kotlin, Android, Accessibility Service, Camera2, MediaPipe, SQLite, Remotion]
---

## Overview
Short-video feeds are built to never end, and most people have no idea how many videos they watch in a day. Scrollwise makes that visible. It counts every YouTube Short, Instagram Reel and TikTok you swipe through, shows the count live on a small floating bubble over the video, and lets you set a daily target and keep a streak of days under it.

It also lets you scroll without touching the screen: hold a thumbs up to the front camera for the next video, a thumbs down for the previous one. That helps when your hands are busy, such as when eating, cooking or with the phone on a stand.

Everything stays on the phone. The app has no internet permission, stores only numbers (never what you watch), and lets you export or delete your data.

## How it works
1. **Noticing short videos.** An Android Accessibility service listens to two event types only (window changes and scrolls), and only for the four supported app packages, so other apps never wake it. While a video app is in front, the filter is lifted so it notices when you leave.
2. **Counting a video.** A swipe counts when a full-screen list settles on a single item, so half swipes and feeds never count. Where the list reports positions (Instagram, TikTok), only new positions count. YouTube Shorts reports none, so each video is identified by the labels on screen (channel, caption) and counted if it is less than 70% similar to the last 10 videos.
3. **Finding the app in front.** Window events arrive during switch animations, so an event only schedules a look at the real front window 250 ms and 1 s later. The lock screen, always-on display and notification shade hide the bubble and stop the camera.
4. **Gestures.** A foreground camera service runs the front camera at about 320×240 and 10 fps, only while a short-video app is visible and the screen is on. A 32×24 brightness grid of each frame decides *when* to look. Google's MediaPipe gesture recognizer then checks for a thumbs up or down a few times a second while a hand is around, less often without a hand, and not at all when nothing moves.
5. **Firing.** The same sign seen on 2 checks in a row, at least 300 ms apart, fires once; it can fire again only after the sign has been gone for 500 ms. The swipe itself is performed by the Accessibility service, and the bubble shows ✓ as soon as the video changes, or ✗ if it doesn't.
6. **Storage.** One SQLite table holds reels, seconds and gestures per day, hour and app, with today's counts cached in memory so the bubble never reads the disk.

## Features
- Live count of short videos on a draggable glass bubble over YouTube Shorts, Instagram Reels and TikTok
- Daily target with "On track" status, a week chart and a streak of days under the target
- Today's view: per-app counts and minutes, and the day as an hour-by-hour curve
- Hands-free scrolling with thumbs up / down, with an optional camera window showing what the camera sees
- First-launch disclosure of what Accessibility and the camera are used for, before anything is switched on
- No internet permission; export as CSV or delete everything from Settings

## Results
- Release build succeeds; the arm64 APK is 19.7 MB, most of it MediaPipe's native library and the 8.4 MB gesture model. Source: `./gradlew :app:assembleRelease` and `ls -l`, see the capture below
- The built APK requests only camera, foreground-service and notification permissions, and no internet. Source: `aapt2 dump badging`, see the capture below
- On the Pixel 8 emulator, with gestures on and the camera running with no hand in view: 83–88 MB of memory (PSS), 0% CPU once you leave the video app. Source: `adb shell dumpsys meminfo` and `top` on the emulator; phone battery use has not been measured yet

## Challenges and decisions
- **From movement to hand signs.** The first gesture design read the direction of hand movement from the camera. It mixed up faces and hands, read the hand dropping back down as "previous", and depended on how each person moved. Switching to a thumbs up / down sign with MediaPipe's trained recognizer made it work for anyone, with no tuning.
- **Battery first.** Every part is event-driven: no polling, no screen capture, a camera that only runs inside short-video apps with the screen on, and a cheap motion grid in front of the model.
- **Counting without positions.** YouTube Shorts doesn't report which item is on screen, so videos are identified by their on-screen labels. Exact matching failed because like counts and captions change while a video loads; similarity against recent videos fixed it.
- **Honest positioning.** The app uses the Accessibility API but isn't an accessibility tool, so it is described as digital wellbeing, with the in-app disclosure Google Play requires. One consequence: Google Play Protect can block installs from messaging apps in some countries, so a Play test track is the next step.

## Run it
```
git clone https://github.com/Krupa1316/Scrollwise
cd Scrollwise
./gradlew :app:assembleRelease
adb install app/build/outputs/apk/release/app-arm64-v8a-release.apk
```
Then open Scrollwise, accept the disclosure and switch it on in Accessibility settings.

## Screenshots
- 01-home-bubble-circles.png — Home with today's count and the week, the bubble and its menu over YouTube Shorts (the video behind is blurred because it is someone else's content), and the "My reels today" circles. Real counts from the Android emulator
- 02-today-and-settings.png — Today's check-in with per-app counts and the hour-by-hour curve, and Settings for the counter, bubble, gestures, camera window and daily target

## Terminal captures
- 01-release-build.txt — Release build, APK sizes per processor type, and the permissions and label of the built APK

## Video
- promo.mp4 — Promo video (animated). Made with Remotion; the app screens in it are drawn in code to look like the app, so this is a promo, not a screen recording

## Note on these captures
The screenshots and terminal output come from running the app and its build on 19–20 October 2026. The promo video is an animation, not a recording of the app.
