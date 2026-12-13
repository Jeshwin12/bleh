# Car Nebula Launcher — TN 09 CL 3540 (2017 Dzire 1.2L Petrol)

Lightweight Android 10–14 Jetpack Compose car head-unit launcher with GPS speedometer, Tamil Nadu speed camera alerts, Universal MediaSession (Spotify / Bitchord / Mochy Music), and optional ELM327 OBD2 support.

## Build the APK Automatically on GitHub (No Android Studio Needed)

1. Extract `CarNebulaLauncher-Android-Kotlin.zip` on your PC or phone.
2. Create a new repository on GitHub (e.g. `car-nebula-dzire`).
3. Push or upload the **contents inside** the `CarNebulaLauncher/` folder so that `.github/workflows/build-apk.yml`, `settings.gradle.kts`, and `app/` are at the root of the repository:
   ```bash
   cd CarNebulaLauncher
   git init
   git add .
   git commit -m "Initial Car Nebula Launcher for TN 09 CL 3540"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/car-nebula-dzire.git
   git push -u origin main
   ```
4. Open your repository on GitHub and click the **Actions** tab.
5. Wait ~2–3 minutes for **Build Car Nebula Android APK** to turn green, click into the run, and download **CarNebulaLauncher-TN09CL3540-APK** from the **Artifacts** section.

## Install on Your Dzire Android Stereo

1. Unzip the downloaded artifact to get `app-debug.apk`.
2. Copy `app-debug.apk` onto a FAT32 USB pen drive and plug it into your car stereo's USB port.
3. Open **File Manager** on the stereo and tap `app-debug.apk` to install *(enable "Install from unknown sources" if prompted)*.
4. Go to **Settings → Apps → Default Apps → Home App** and choose **Car Nebula Launcher**.
5. Grant **Location** (for real GPS speed & Tamil Nadu speed cameras) and **Notification Access** (so music controls sync with Spotify, Bitchord, and Mochy Music).