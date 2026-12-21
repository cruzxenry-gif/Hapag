# Hapag widget QA

Use the signed preview or an equivalent local package. In **Me → Widgets**, pin Hapag Today and Hapag Shortcuts if your launcher supports pinning. Otherwise add both from the launcher picker. Reconfigure from the launcher’s Edit or settings action where it offers one.

## Android support to check

| Android version | Device coverage to record |
| --- | --- |
| Android 8–8.1, API 26–27 | Minimum SDK. Check options-based resizing, the image preview and the initial configuration screen. |
| Android 9–11, API 28–30 | Check portrait and landscape options, restart, configuration and launcher shortcuts. |
| Android 12–12L, API 31–32 | Verify size mappings, system corner radii, layout preview and optional reconfiguration. |
| Android 13–15, API 33–35 | Verify immutable taps, receiver behavior, launcher resizing, and large text. |
| Android 16 and any newer available production release | Repeat the responsive, privilege, and rendering checks. Confirm version availability using the official Android API table. |

Repeat on **Pixel Launcher**, **Samsung One UI Home**, **Xiaomi HyperOS/MIUI**, **Oppo ColorOS**, and **Honor MagicOS / Huawei EMUI** where available. Record Android version, launcher version, device model, grid size, and screenshots for any problem. This release’s hosted workspace has no connected device or hardware-accelerated emulator.

## Preview matrix

Open `WidgetMatrixPreviews.kt` in Android Studio using the `liquid` debug variant. The fixture supplies the widget’s real RemoteViews layout and sample diary data at 110×110, 150×150, 250×64, 340×150, 340×250, and 480×300 dp. It combines each size with light and dark glass and font scales 1.0, 1.3, and 2.0. The previews check the layout resources. Launcher behaviors require devices. The automated size tests exercise the layout decisions independently.

## Manual checklist

- Install over the previous signed release with existing meals. Open Hapag once to seed the new snapshot. Install fresh in a second profile and verify that widget taps go through onboarding before logging.
- Resize Today in both directions across 199/200 dp width, 89/90 dp height, and 199/200 dp height. Try the smallest reported bounds, landscape, and a tablet or foldable. Check the calorie text and ring first, then controls, macro bars, date, and scan. Confirm Shortcuts changes between a strip and a 2×2 grid. Inspect touch targets, TalkBack descriptions, large type, and corner clipping.
- Compare the launcher thumbnail and configuration preview. Add several widgets, assign different settings, reopen configuration, and remove one widget. Confirm the remaining instances keep their settings. Verify that the app toggle for Increase contrast forces Solid.
- Check all glass levels over white, black, grey, red, yellow, green, blue, and a patterned wallpaper. Check **Show calorie numbers** and **Hide all totals**, including TalkBack and calorie labels on meal chips.
- Log, edit, delete, and undo a meal. Verify each widget reflects the committed change within one second under ordinary load. Check a goal change, a budget change, a theme change, onboarding completion, and backup restore. Verify there is no display of stale totals after clearing data.
- Verify the new day and **Add your first meal** state after midnight and after changing time zone or date. Test process death, screen sleep and reboot. An inexact non-wakeup alarm may be deferred while a device sleeps. Reopening Hapag refreshes the snapshot.
- Tap the widget body, plus, scan, barcode, empty slots, and logged slots. Test cold and warm starts and locked-device behavior. Check the app icon’s three launcher shortcuts. Its Log water shortcut opens the hydration controls. Use airplane mode throughout.
- Tap Water twice on two widgets while the app is closed. Verify one 250 mL glass per accepted tap, the updated total, and persistence after a relaunch. Repeat while logging a meal and during a restore. The app’s 20,000 mL cap still applies. Confirm a failed or refused save never displays extra water.
- Verify that the app has no repeating widget update period, foreground service, exact alarm permission or new permissions. Inspect battery usage after ordinary idle and logging sessions.

## API references

The public SDK API inventory and current AOSP source verify responsive `RemoteViews(Map)`, `OPTION_APPWIDGET_SIZES`, and the widget corner attributes at API 31, and `requestPinAppWidget` at API 26. The earlier path builds the portrait and landscape layouts from the options bundle. Reconfigurable metadata is supplied and the launcher chooses how to expose it. [AppWidgetManager](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/appwidget/AppWidgetManager.java) · [AppWidgetProviderInfo](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/appwidget/AppWidgetProviderInfo.java) · [RemoteViews](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/java/android/widget/RemoteViews.java) · [System radii](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/core/res/res/values/dimens.xml)

The package receives boot, app replacement, manual clock and time-zone events. The Android alarm service sets `FLAG_RECEIVER_INCLUDE_BACKGROUND` on the clock and time-zone broadcasts. The runtime receiver covers date changes while the app process is alive. The next local midnight uses an inexact non-wakeup alarm. The receiver renders a clean day from a stale snapshot, with goals kept. The current developer.android.com pages returned HTTP 403 in the workspace. [Broadcast exemptions](https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions) · [API levels](https://source.android.com/docs/setup/reference/build-numbers)


## Measured glass contrast

Worst secondary text ratios across the seven reference wallpapers, including the top highlight. The dark recipe uses 94% secondary ink to keep Subtle readable. Subtle and Standard controls also have a backing tint under their sage fill.

| Theme | Subtle | Standard | Solid |
| --- | ---: | ---: | ---: |
| Dark | 4.90:1 | 5.90:1 | 9.33:1 |
| Light | 4.82:1 | 5.32:1 | 6.51:1 |

The weakest secondary action label is 4.62:1 and the weakest secondary icon is 3.26:1 in the same reference calculation.

[Android alarm service](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/apex/jobscheduler/service/java/com/android/server/alarm/AlarmManagerService.java)
