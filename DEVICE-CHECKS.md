# Hapag 0.9.21-rc1 verification

- Android release build passed. All 45 Kotlin tests and both offline catalog tests passed. Android lint reported zero errors and 13 warnings.
- The APK manifest reports `ph.hapag.glasspreview`, version `0.9.21-rc1`, code 23. APK signing verification confirmed the same signer as 0.9.20-rc1. The signed app bundle passed Bundletool validation.
- The packaged build passed the diary save and delete linkage checks, the checks for 32 unchanged bundled library files, and 16 KiB ELF checks for arm64-v8a and x86_64.
- The source ZIP and full Git history bundle passed archive verification. The pre-update copy is in `Hapag-before-run-6`.
- The isolated Android emulator stayed offline during the test window. Interactive install and upgrade checks, TalkBack, and the visual matrix remain pending. The source archive contains the test steps in `store/RUN-6-QA.md`.
