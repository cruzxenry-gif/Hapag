# Hapag 0.9.19-rc2 · Android 15 emulator checks

The test ran on Google’s Android 15 x86_64 AOSP image with a 4 KiB runtime
page size. The Cloud computer used software CPU emulation. The image
contained synthetic test data and no personal diary.

| Check | Result |
| --- | --- |
| Upgrade from 0.9.18 Glass Preview | Android accepted the rc2 APK splits as an in-place update and reported version code 21. |
| Diary retention | The test seeded and verified a synthetic diary while version 0.9.18 was installed. After the upgrade it still contained the expected meal, recipe and saved food. The December 10 diary showed Egg adobo at 161 kcal. |
| Offline launch | Android reported airplane mode on. Hapag opened Today and showed the Meals section. |
| Offline Tesseract through Android JNI | The updated app loaded the rebuilt x86_64 fallback engine and read “Nutrition Facts Calories 220 Protein 18 g” from a synthetic label. |
| Direct native OCR check | A separate Android executable loaded the rebuilt libraries and the bundled model and read the same expected values with airplane mode enabled. |
| 16 KiB package alignment | Both 64-bit ABIs passed the ELF check. Both 64-bit APK splits passed 16 KiB ZIP alignment. |
| 16 KiB runtime and physical scanner | Pending. The official 16 KiB image download timed out. Camera behavior and performance still need a real device. |

The software emulator showed startup and System UI stalls. The final Today
screen check passed after selecting Wait on a system dialog. This setup
cannot establish startup timing for a mid-range phone. The test covers a
synthetic upgrade and the offline fallback OCR engine. Full-app airplane-mode
coverage, a separate clean install, permissions, storage failures, traffic,
and Play-delivered signing still need release verification.
