# HS GAME BOOSTER

Android gaming companion tuned for the Samsung Galaxy F15 5G and Free Fire / Free Fire MAX.
Kotlin, framework APIs only (no third-party libraries), no root, no ads, no internet permission.

## Build the APK

**Android Studio (easiest):** File > Open this folder, let Gradle sync, then Build > Build APK(s).
Or run `gradle assembleDebug` (Gradle 8.9, JDK 17, Android SDK 35).
APK path: `app/build/outputs/apk/debug/app-debug.apk`

**No PC setup:** push this folder to a GitHub repo. The included workflow (`.github/workflows/build.yml`)
builds the APK; download it from the run's Artifacts.

Install the APK on the phone (allow "install unknown apps" once).

## What each tab does

| Tab | Real behaviour |
|---|---|
| Home | Live gauges: CPU (or thermal load), RAM, battery, temperature; heat state, cooling advice, 60 s graphs |
| Anti-Lag | Lists apps you used in the last 6 h (needs Usage access). You select, it calls `killBackgroundProcesses`. Shows free RAM before/after |
| Game | Game Mode = Do Not Disturb (with permission, previous state restored) + live notification monitor with heat alerts; quick links to system settings |
| Free Fire | Recommended in-game settings for Free Fire and MAX from RAM class, display Hz and current heat; launches the game with Game Mode on |
| Battery | Level, temperature, health, voltage, cycle count (when reported), saving tips |

## Honest limits (by design - no fake numbers)

- Android 8+ blocks apps from reading system CPU load and most CPU temperature sensors. When blocked, the
  app shows Android's own thermal state/headroom, or "not exposed". It never invents a value.
- Android does not let normal apps list all running processes, so Anti-Lag works from recently used apps.
  Closing is a request; Android may restart apps. There is no "RAM cleaner" claim.
- Heat control only advises and alerts. It never alters or bypasses thermal protection.
- Free Fire optimisation is recommendations only. No game files are read or modified.
- Galaxy F15 5G is detected by model prefix `SM-E156`; other phones get RAM-based profiles.

## Before publishing to Google Play

The release build is signed with the debug key for personal use. Use your own keystore, and re-check
the foreground-service "special use" declaration in Play Console.
