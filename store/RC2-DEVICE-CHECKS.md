# Hapag 0.9.19-rc2 · Android 15 emulator checks

The upgrade and interaction tests ran on Google’s Android 15 x86_64 AOSP
image with a 4 KiB runtime page size. The follow-up native test also ran on
Google’s Android 15 x86_64 16 KiB image, revision 5. Android reported
`getconf PAGE_SIZE = 16384`. Both emulators used software CPU emulation.
All diary and nutrition label examples were synthetic.

| Check | Result |
| --- | --- |
| Upgrade from 0.9.18 Glass Preview | Android accepted the rc2 APK splits as an in-place update and reported version code 21. |
| Diary retention | The test seeded and verified a synthetic diary while version 0.9.18 was installed. After the upgrade it still contained the expected meal, recipe and saved food. The December 10 diary showed Egg adobo at 161 kcal. |
| Offline launch | Android reported airplane mode on. Hapag opened Today and showed the Meals section. |
| Offline Tesseract through Android JNI | The updated app loaded the rebuilt x86_64 fallback engine and read “Nutrition Facts Calories 220 Protein 18 g” from a synthetic label. |
| Direct native OCR check | A separate Android executable loaded the rebuilt libraries and the bundled model and read the same expected values with airplane mode enabled. |
| 16 KiB package alignment | Both 64-bit ABIs passed the ELF check. Both 64-bit APK splits passed 16 KiB ZIP alignment. |
| Clean install on 16 KiB Android | Pass. The signed bundletool splits installed on a fresh x86_64 emulator in airplane mode and Android reported version code 21. Hapag then opened Today in airplane mode with an empty diary and the Add Almusal slot visible. |
| 16 KiB native OCR | Pass. The app’s JNI scanner test ran in airplane mode and read Calories 220 and Protein 18 g from the sample. A standalone Android process also loaded all four rebuilt x86_64 libraries and read the same values using the bundled model. |
| Camera permission denied | Pass on the 4 KiB image. Hapag explained camera access, Android showed its permission prompt, and denial kept Gallery and manual entry available. |
| Notification permission denied | Pass on the 4 KiB image. Hapag explained the reminder permission and left the reminder off after denial. |
| Backup export and restore | Pass on the 4 KiB image. The file picker saved a versioned backup with a valid SHA-256 checksum and the synthetic diary. Hapag previewed one meal and one recipe, completed Replace, and showed the restored Egg adobo at 161 kcal. |

The software emulators showed system service stalls. The upgraded and clean
Today screens both rendered after Android finished opening the app. This setup
cannot establish startup timing for a mid-range phone. The test covers a
synthetic upgrade, package alignment, fallback OCR, permission denials, and
a successful backup and restore. Full-app airplane-mode coverage, a physical
phone scan and startup measurement, storage failures, network traffic,
and Play-delivered signing still need release verification.
