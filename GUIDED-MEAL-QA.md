# Hapag setup and guided meal verification

Use a fresh, disposable Android emulator for the automated smoke check. It logs one meal using the normal editor. For the first pass use 360 × 800 dp and the default font scale.

```sh
python3 tools/test-guided-meal-ui.py --adb adb --serial emulator-5554 --screenshots /path/to/captures
```

The script checks skipping and replaying the tour, selecting foods, keeping Close and Save visible above the keyboard and through a long list, submitting a meal once under a double tap, and cancelling the diagnostics picker. It starts from Welcome and checks that the diary is empty before entering any meals.

| Screen or path | Check |
| --- | --- |
| Welcome | Get started, Skip, and Restore are available. On a short screen the plate gets smaller and the body scrolls. Try large fonts in both themes. |
| About you and Daily goal | Reach every label and activity with the keyboard showing. Check metric and imperial round trips and Back. Confirm the selected targets, then compare the calorie goal shown on Today. |
| Almost done | Type a peso amount, select a preset, and clear it with No budget. Compare the meal order to Add meal. |
| Tour and Add meal | Capture the real + before tapping it, after choosing a food, with four foods and the keyboard open, and at the end of the list. Check Skip in the editor, Back, sheet dismissal, and replay. Keep a draft intact when skipping. |
| Today and Progress | Toggle Week and Month at 360 × 800 dp and on a tall phone. Scroll Daily energy and the last row clear of the dock. Inspect macros and dense tiles in both themes at a larger font scale. |
| Diagnostics and restore | Cancel the diagnostic picker, then complete a later write. Success should appear after the write. Exercise a known backup on a separate test installation and inspect the original logs and goals. |
| Returning users and motion | Open with a diary, switch themes, and retry with Android animations disabled. The first-run tour should stay dismissed unless replayed. Test setup and the diary offline. |
| Scanner | Follow the printed-target checklist in [Scanner QA](../SCANNER-QA.md). Device camera results and JVM camera geometry are separate evidence. |

## Implementation notes

| Area | Cause or layout issue | Source |
| --- | --- | --- |
| Scanner | The old TextureView matrix treated the producer buffer as untransformed. TextureView can already present a rotated buffer. The matrix now accounts for the producer transform before placing raw-buffer landmarks in the measured center crop. Autofocus maps through the same guide and the centered stream crop. | `ScannerCamera.kt`, `ScannerViewport.kt`, `ScannerScreen.kt`, `ScannerViewfinder.kt` |
| First use | A modal instruction obscured the navigation action it described. The tour now measures the actual + and advances through the existing editor and its successful save callback. | `MealTour.kt`, `LiquidGoals.kt`, `LiquidDock.kt`, `LiquidDockState.kt`, `LiquidMealActions.kt`, `LiquidMealFeedback.kt` |
| Setup and Today | The estimate and saved goal both derive from the confirmed goal draft. The new regression test checks that identical inputs carry the same estimate into Today. Setup has persistent field labels, a bundled breakfast illustration and a responsive header. | `LiquidGoals.kt`, `LiquidToday.kt`, `hapag_tapsilog.xml`, `GoalEstimateTest.kt` |
| Sheets | The editor title was inside the list, the recovered caller applied a fixed height, and a separately measured footer reserved space after layout. The shared sheet now owns system insets, and the editor measures its title, scrollable content and footer together. | `LiquidTheme.kt`, `LiquidMealEditor.kt`, `LiquidSupport.kt`, `CatalogSheets.kt`, `LiquidDataScreen.kt` |
| Progress | Three equal columns squeezed the summary at narrower widths. Spending gets a separate row when there is insufficient room for three tiles. | `LiquidProgress.kt` |

## Verification from this run

- Gradle built the debug and release modules, passed Android lint with warnings, and ran 68 Kotlin unit tests. The catalog and SQLite migration scripts passed four more tests.
- The unsigned package verification checked UI entry points, linkage with the recovered runtime, the original diary save and delete methods, the offline OCR assets, and the bundled breakfast illustration. The checked package also passed 16 KiB native library alignment.
- The tapsilog illustration was rendered separately for visual review. The Android software emulator did not finish booting or start the package service. App screenshots, the UI smoke test, the light and dark layout matrix, and rear-camera verification are pending on a usable device.
