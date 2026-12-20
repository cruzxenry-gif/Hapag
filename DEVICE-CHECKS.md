# Hapag 0.9.20-rc1 release checks

The release build, 43 Kotlin unit tests, Android lint and two offline catalog tests passed. Package validation checked the existing diary method linkage, original resource IDs and 16 KiB native alignment for both 64-bit ABIs. Both signed files and both source archives passed their SHA-256 checks.

## Android 15 upgrade in airplane mode

The x86_64 AOSP emulator upgraded from 0.9.19-rc2, version code 21, to the signed 0.9.20-rc1 APK, version code 22. The existing one-meal synthetic diary stayed byte-for-byte identical after installation. After launching Hapag, the new goals database contained the previous calorie goal and budget, a manually edited profile marker, and a historical baseline. The existing profile bypassed Welcome.

The software emulator needed several minutes for Android startup and installation-time bytecode optimization. Its timing is unsuitable for measuring onboarding completion time on a phone.

## Pending device checks

A separate clean Android profile started at a 320dp viewport with 130% system font scale. Android System UI and the emulator's media provider stalled during startup. The full fresh onboarding flow, keyboard layout, process-death resume, and restore from Welcome still need an interactive device pass. The skip defaults, estimate rules, unit conversions, restriction rules, and historical lookup also have local unit coverage.
