# Hapag 0.9.22-rc1

## Home screen

Add **Hapag Today** from Android’s widget picker. It starts with calories and macros at the default size. Smaller sizes prioritize calories and a shortcut. Larger sizes can show hydration, the remaining food budget, and more shortcuts. Use your launcher’s widget settings, where available, to adjust the appearance or hide nutrition numbers.

The widget reads the existing offline diary and goal history. It refreshes after diary changes and schedules an inexact update around local midnight. The midnight update can be deferred by Android.

## Verification

- The release APK and AAB use version code 24. The APK uses the same signing identity as Hapag 0.9.21-rc1.
- The APK is 89,757,312 bytes. The AAB is 50,092,770 bytes. The widget release adds about 71 kB to the previous APK and requests no additional permissions.
- The 49 Kotlin tests and two offline catalog tests passed. Widget tests cover size selection, calorie display modes, no-goal and over-goal states, and date rollover.
- Packaging verifies app linkage, widget registration and layouts, existing resource IDs, unchanged diary save and delete methods, unchanged nutrition library assets, and 16 KB page alignment of 64-bit libraries.
- On-device launcher rendering, shortcut interactions, and an install-and-upgrade smoke test remain unverified. The software Android emulator did not finish starting during the checks. No physical device was connected.
- The source archive includes `store/RUN-7-WIDGET-QA.md` for the wider launcher, accessibility, privacy, and refresh checks.

## Changes in source

The widget provider, responsive renderer, and settings UI are in `native/liquid/src/main/kotlin/ph/hapag/rebuild/Widget*.kt`. Native widget artwork and layouts are in `native/liquid/res`. The app’s Today, Foods, and logging actions handle shortcuts and trigger refreshes. Release packaging and privacy documentation include the widget.
