# Hapag Run 4 release checklist

Candidate 0.9.19-rc1, version code 20. Use Android-build and device evidence separately.

| Check | Status |
| --- | --- |
| Reproducible release AAB and APK, private signing configuration | Pass. Signed AAB and APK built from versioned source. |
| Full code and resource shrinking | Blocked. R8 shrinks the Kotlin/Java additions. The recovered application and framework DEX files are rejected as R8 program inputs. AAPT2 deduplicates resource values and retains recovered resource IDs. Full unused-resource removal remains unverified. |
| Scanner/JNI and diary/serialization/backup keep rules | Packaged linkage checked by the verifier. Exercise reflection, JNI, database, serialization and restore on device. |
| Debug preview/timing overlays and test fixtures | Pass for the manifest, Compose previews, camera geometry, scanner timing logs and coroutine debug probe resource. Recovered dependency behavior still needs a device audit. |
| Private crash storage and export | Implemented. Device crash and diagnostic export pending. |
| StrictMode and main-thread audit | Debug instrumentation added. Recovered diary loads via background coroutine. Scanner and backup use background workers. Trace startup, low storage, frame retention and camera lifecycle on device. |
| Fresh install and populated signed upgrade | Device pending. Verify 0.9.18 fixture data, old backup compatibility, profile and reminders. |
| Low storage and failed migration | Device pending. Diary recovery and a degraded library state preserve files. Private SQLite databases no longer use Android's destructive default corruption handler. Test blocked writes, failed restore and corrupted store handling. |
| Camera and notification denial | Rationale and denial fallback are present. Device pending. |
| Airplane mode | Bundled assets and barcode/parser tests support offline operation. Full run on device pending. |
| Cold start and scanner leaks | No device timing or memory trace yet. |
| Manifest, SDKs, and network inventory | Static audit drafted. Traffic and SDK behavior still pending. Network-state permission remains pending this check. |
| Privacy policy, Data safety, delete action and About | Policy is included in app. Worksheet needs runtime confirmation and owner contact for the public policy. Verify Android data clear and external file retention on device. |
| Nutrition disclaimer | Present in food detail, sources and About. |
| Adaptive icon and splash | Packaged. Inspect on device. |
| Edge-to-edge, back and Philippine formatting | Existing themes, insets and peso/date presentation reused. Predictive-back opt-in added. Check system gestures, cutouts, sheets and Philippine device formatting. |
| 320/360/412 dp and 0.85× through 2× fonts | Existing Compose preview definitions and width tests. Rendered matrix and device QA pending. |
| Target/64-bit and 16 KiB compatibility | Candidate targets API 35 and includes arm64-v8a and x86_64. Some x86_64 scanner ELF files are 4 KiB aligned. Block Play rollout until compatibility is verified. |
| Listing and graphics checklist | Text and capture plan drafted. Final listing, assets and console declarations pending. |

## Verify before release

Google documentation returned HTTP 403 from this environment. Verify [target API](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en), [64-bit support](https://developer.android.com/google/play/requirements/64-bit), [16 KiB page support](https://developer.android.com/guide/practices/page-sizes), [preview assets](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en), [Play App Signing](https://developer.android.com/studio/publish/app-signing), [health declarations](https://support.google.com/googleplay/android-developer/answer/14738291?hl=en), [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en), and account-specific testing obligations. Confirm the Play-delivered APK certificate can update installed previews, a public privacy-policy URL and contact are in place, and dataset/model distribution terms and attributions are documented.

## Candidate build results

- Gradle release build, 36 JUnit tests, Android lint and two offline library tests passed.
- Bundletool validated the signed AAB and built device APK splits. The APK and arm64 split both passed 16 KiB ZIP alignment. The APK certificate matches 0.9.18.
- Verified 661 unchanged recovered classes, original diary save/delete methods, 1,446 preserved resource IDs, and method linkage for 1,445 compiled UI classes.
- The host diary fixture retained a meal, a recipe, a saved food, goals, water and weight and matched the price and preference payload. The host fixture used DEX-converted classes and is separate from the pending on-device upgrade and restore tests.
- The AAB weighs 49,880,481 bytes (47.57 MiB). Bundletool estimates 28,664,801 bytes (27.34 MiB) for an arm64 device at API 35 and 420dpi with en-PH locale. Actual Play delivery may differ.

| Largest AAB entries | Compressed size |
| --- | ---: |
| ML Kit native libraries | 16.20 MiB |
| Tesseract native libraries and dependencies | 10.56 MiB |
| DEX | 9.82 MiB |
| Tesseract scanner assets | 9.09 MiB |
| ML Kit models | 1.00 MiB |
| Fonts | 276 KiB |
| Raster images | 105 KiB |
| Food library database | 9 KiB |
