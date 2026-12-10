# Hapag Glass Preview

The native UI is editable Kotlin in `native/liquid`. It uses the same Jetpack Compose, Material 3, and Haze versions as the published Hapag 0.9.8 app. The APK build reuses the recovered diary implementation, including nutrition records, goals, backups, recipes, and offline label scanning. The original Kotlin and Gradle project could not be recovered in full.

| Path | Purpose |
| --- | --- |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidTheme.kt` | Dark theme, glass surfaces, green and olive background lighting, and meal sheet container. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidToday.kt` | Date header, Today, calorie ring, meals, budget, and hydration. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidProgress.kt` | Week navigation, daily energy, water and spending charts, and weight check-ins. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidMealActions.kt` | Meal actions, Undo, and opening a diary day from Progress. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidDock.kt` | Floating navigation, saved tab state, and meal shortcuts. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidMealEditor.kt` | Editor controls, recent food chips, portion control, and sticky save bar. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidFoods.kt` | Food and recipe library, segmented filters, category chips, and food cards. |
| `native/liquid/src/main/kotlin/ph/hapag/rebuild/LiquidPortionInput.kt` | Editable portions, steppers, presets, and shared food details. |
| `native/abi/` | Compile-time signatures for the recovered app. The packaged app uses the actual recovered classes. |

## Build the Glass Preview

Use JDK 21, Android SDK Platform 35 and Build-Tools 35.0.0. Download the verified 0.9.8 APK and Apktool 2.12.1 using the links below.

```sh
cd native
./gradlew :liquid:assembleDebug :liquid:lintDebug :liquid:testDebugUnitTest
cd ..
bash tools/build-liquid-preview.sh Hapag-0.9.8-preview.apk apktool_2.12.1.jar "$ANDROID_HOME" Hapag-Glass-Preview-unsigned.apk
bash tools/verify-liquid-preview.sh Hapag-0.9.8-preview.apk Hapag-Glass-Preview-unsigned.apk apktool_2.12.1.jar "$ANDROID_HOME"
```

Sign the aligned APK using the Glass Preview signing key. Its package is `ph.hapag.glasspreview`, which makes it a separate installation from the published preview. To carry over a diary, export it in the old app and import the archive in **Me → Backup and restore** in the Glass Preview.

Archive the signed APK, Kotlin sources, Gradle wrapper, and Git history on each update. After committing the release, tag it and run:

```sh
git tag hapag-0.9.18-glass-preview
bash tools/archive-liquid-preview.sh hapag-0.9.18-glass-preview Hapag-Glass-Preview.apk /path/to/new/backup
```

Keep the signed APK and source bundle together. Store the signing key and password separately in owner-controlled private storage.

## Stability previews

Open `LiquidStabilityPreviews.kt` in Android Studio with the `liquid` debug variant. The matrix shows the calorie and macro counters, Progress tiles and chart, bottom nav, and the Add meal layout at 320, 360, 392, 412, and 480dp. Each width has 85%, 100%, 130%, and 200% font scale in both themes. The system-font preview covers 320dp at 130%. Previews use tint-only backdrops. Device checks are needed to see hardware blur and gesture or three-button insets.

`StabilityLayoutTest` checks the minimum width budgets and the clearance inside the ring. The font and its redistribution license are packaged under `assets/fonts`.

## Run 3 checks

- With an Android device connected and the diary loaded, run `python3 tools/test-dock-ui.py`. It sends ten rapid taps near the tab slot edges and checks that the Progress screen and selected tab agree. Repeat after scrolling Today and Foods, and confirm that re-tapping the current tab returns it to the top. Use Android FrameTimeline or a device trace to measure tap-to-frame time and scroll FPS.
- Scanner viewport tests cover 16:9, 19.5:9, 20:9, 4:3, and a landscape window across 90° and 270° sensors and all four display rotations. In a debuggable preview, use **Tips → Show camera geometry** to compare the camera stream sizes with the guide during device testing. [Scanner checklist](SCANNER-QA.md)
- In **Me → Data & reminders**, create a JSON backup with a custom food, recipe, favorite, meal photo, portion price, hydration, and weight. Open it on a separate test installation and verify the counts and restored rows for both Merge and Replace. Try a legacy `.hapag` archive and a truncated JSON file. Check that the damaged file leaves the diary unchanged.
- Check CSV meal costs against the diary total, including older meals with a single total and no per-food prices. Turn on one reminder and verify permission denial, a tap into the chosen meal type, skipping an already logged meal, and rescheduling after reboot. Android may defer an inexact alarm or weekly job.

## Hapag 0.9.8 recovery

This checkout was recovered from the signed Hapag 0.9.8 Preview APK. The released app uses Kotlin, Jetpack Compose, Material 3, and Haze. This recovery contains the compiled app in editable Smali form, Android resources, and JADX's Java-like references. The original Kotlin source, project history, Gradle files, and signing key could not be recovered from the APK.

| Path | Contents |
| --- | --- |
| `recovered/smali/ph/hapag/rebuild/` | All 672 classes in the app DEX, including the screens, diary, food catalog, meal and recipe logic, and backup implementation. This is the code the recovery build assembles. |
| `recovered/resources/` | Decoded Android manifest, vectors, styles, and camera file provider paths. |
| `recovered/reference/ph/hapag/rebuild/` | Readable decompiler output for tracing the original Kotlin behavior. Some methods were only partially recovered in this view. Use Smali when a decompiled method is incomplete. |

## Rebuild from the published release

Use Java, Bash, `sha256sum`, `unzip`, the published APK, and [Apktool 2.12.1](https://github.com/iBotPeaches/Apktool/releases/tag/v2.12.1). The build script verifies the base APK, reuses its packaged Android libraries and assets, assembles the recovered app code, and rebuilds the Android resources.

[Download the published APK](https://raw.githubusercontent.com/cruzxenry-gif/Hapag/refs/heads/downloads/hapag-0.9.8-preview/Hapag-0.9.8-preview.apk)

```sh
bash tools/rebuild-recovery.sh Hapag-0.9.8-preview.apk apktool_2.12.1.jar Hapag-0.9.8-recovered-unsigned.apk
```

The rebuilt APK is unsigned. Use the published APK for updates to existing 0.9.8 installs. Those installs require the original signing key for any future in-place update. A rebuild signed with a different key can be tested on a device or profile where that package is absent. Preserve any existing diary with **Me → Backup and restore** before switching installations.

## What was verified

- The published APK matched the archived SHA-256 and passed Android signature verification.
- Reassembling and disassembling the app DEX reproduced all 672 recovered Smali files. The compiled libraries, OCR models, and packaged native libraries matched the published APK.
- The rebuilt APK kept application ID `ph.hapag.rebuild`, version code 9, minimum SDK 26, target SDK 35, and all 1,446 resource IDs and names.

The package was checked in Cloud. Phone testing and recovery of the original Kotlin project remain open.

## Offline food library

See [catalog data and attribution](data/README.md). Build the curated pack with `python3 tools/build-food-catalog.py`. Hapag searches the bundled SQLite FTS index offline. The optional check in Data sources uses the publication manifest under `downloads/food-library` and keeps the last usable catalog if the download fails.

## Offline label scanner

Use **Foods → Scan label** or **Barcode**. See [scanner device checks and library attribution](SCANNER-QA.md). The scanner uses Camera2, the existing bundled Latin OCR model, a bundled capture-only Tesseract fallback, and ZXing. User confirmation is required before a food is saved.
