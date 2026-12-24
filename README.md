# TITAN PRO 2.7.2 AAP — Android APK

TITAN **PRO ANDROID 2.7.2 AAP** as a **self-contained Android APK**.

- Full modular Flask engine (numpy, pandas, flask, waitress) via **Chaquopy**
- Data locked to **Internal Storage / AAP**
- Server port **10021** (no conflict with previous Titan APKs)
- Completely new app icon & logo
- AAP path locks neutralized at build time so the engine can start

## Build APK

1. Upload `TITAN_PRO_ANDROID_2_7_2_AAP.zip` to the **root** of this repository
2. Go to **Actions** → **Build Titan 2.7.2 AAP APK** → **Run workflow**
3. Wait ~15–25 min
4. Download the APK from **Artifacts** or the **Release**

## Install

1. Uninstall any previous Titan app with the same package if needed
2. Install the APK
3. Grant **All files access** (Android 11+)
4. Wait 30–90 seconds for the engine to boot
5. Data & logs: `/storage/emulated/0/AAP/`
