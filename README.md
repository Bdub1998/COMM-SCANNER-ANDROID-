# Andalusia Scanner — Personal Android Background Player

A personal native Android (Kotlin) app for [Andalusia Scanner](https://andalusiascanner.com/) subscribers built for continuous background & Lock Screen audio playback—with no PC software, no 7-day expiration, and no app store fee.

## Included Features
- **Continuous Lock Screen & Background Audio:** Runs as a native Android Media Playback Foreground Service with a wake lock and audio-focus handling so live calls keep playing while your screen is locked.
- **Lock Screen & Notification Controls:** Shows the active call's **Agency** and **Summary** on your Lock Screen with Play/Pause, Next, and Stop buttons.
- **County & Agency Filters:** Filter by County (**All / Covington / Coffee**) and Agency (**All / Sheriff / Police / Fire / EMS**).
- **Live Transcripts & On-Demand Replay:** Read full call transcripts and tap any past call to replay its audio immediately.

## How to Build & Install for Free (No Android Studio Needed)
1. Create a new free public repo on GitHub (or upload to a separate Android repo) and upload the unzipped files (including `.github/workflows/build-apk.yml`).
2. Open the **Actions** tab → click **Build Android APK** → wait ~1–2 minutes for the green checkmark.
3. Download **`AndalusiaScanner-apk`** under **Artifacts** and unzip it to get **`AndalusiaScanner.apk`**.
4. Open **`AndalusiaScanner.apk`** directly on your Android phone (allow "Install unknown apps" if prompted) and tap **Install**—it never expires.
