# SANZ LAST Z TOOL (starter project)

Android Studio project for an unofficial, no-root companion dashboard.

## Included
- Start/Stop manual farming tracker
- Item targets: Modification Blueprint, Wrench, Shark hero upgrade material
- Resource counters: diamonds, wood, food, electricity
- Manual free-reward checklist prompt

## Important limitation
This app does not read or modify Last Z game memory, automate gameplay, bypass anti-cheat, create purchases, or add server-side inventory/currency. Counters are manual. Real auto-loot or inventory changes would require an authorized game API or official integration.

## Build
Open this folder in Android Studio (current stable), allow Gradle sync, then choose **Build > Build APK(s)**. The generated debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Build on GitHub (without Android Studio)
1. Create a new GitHub repository and upload the contents of this project to the repository root.
2. Open the **Actions** tab and enable workflows if GitHub asks.
3. Select **Build SANZ LAST Z TOOL APK** and press **Run workflow** (or push to `main`).
4. Open the completed workflow run and download `SANZ-LAST-Z-TOOL-debug-apk` under **Artifacts**.
5. Extract the ZIP and install `app-debug.apk` on your Android device. You may need to allow installs from that source.

This workflow creates a debug APK for testing, not a Play Store release. The app is a manual companion tracker; it does not inject items or automate the game's online inventory.
