# Hapag Data safety worksheet

Draft for reconciliation with the signed release and current Play definitions. Verify device traffic before submitting this form.

| Data or activity | Storage or recipient | Trigger and control |
| --- | --- | --- |
| Diary, weight, water, goals, recipes, prices, favorites, search history, food reports and settings | App-private files and SQLite on the phone | User actions. Clear all app data in Me. |
| Goal profile (birth year, sex, height, weight, activity, pregnancy or breastfeeding selection), historical targets, and onboarding draft | App-private SQLite. The completed profile and histories appear in user backup files. | Optional profile entry and edits. No account or profile upload. Delete with all app data. |
| Camera images, selected gallery images, label text and barcode | Camera and recognition on the device. Optional thumbnails or meal photos stored locally. | Camera permission requested for scanner or capture. Gallery uses system selection. A saved scan thumbnail can be removed. |
| Notification settings and whether a meal was logged | Stored and processed on the device | Permission requested only when a reminder is enabled. Boot permission reschedules work. |
| Backup, CSV and diagnostic exports | User-selected location. A document provider may sync there. | Explicit system picker action. External copies can be deleted from their chosen destination. |
| Weekly backup | App-private storage | Optional and off by default. Keeps the latest three copies. |
| Manual library update | GitHub sees an HTTPS GET for the pack manifest and possibly the database, with ordinary transport metadata | User selects Check for library updates. No diary/search/photo text in either URL or request body. |
| Crash diagnostics | Latest redacted trace in app-private storage | Captured on a crash. Export is user-initiated. No automatic diagnostic upload. |
| SDK-managed telemetry | Unverified in a runtime trace | ML Kit/Google transport code is bundled. Check startup, idle, scanner use, updates and reboot on a device before certifying Data safety answers. |

## Packaged SDKs and libraries

- AndroidX Activity, Lifecycle, Core, Compose, Material 3, Startup, Emoji2, ProfileInstaller and supporting AndroidX libraries.
- Kotlin, coroutines and Haze.
- ZXing Core 3.5.3 and tess-two 9.1.0 with Tesseract, Leptonica, libjpeg and libpng.
- Bundled Google ML Kit text recognition and its recovered Google Play services Tasks, Base and Basement, Firebase component/encoder infrastructure and Android Data Transport. Transport service and receiver entries are disabled in the recovered manifest. That alone does not establish runtime network behavior.
- Roboto is bundled under its SIL Open Font License. Food sources include USDA SR28 records, Hapag starter estimates and user or label-entered foods.

## Permission audit

The release uses Camera and Post notifications at runtime. Receive boot completed supports reminder rescheduling and persisted backup scheduling. Internet supports the manual pack check. Access network state is retained pending SDK runtime verification, since the recovered Google dependencies contain network-state paths. The app-local dynamic receiver permission is signature-scoped. No broad storage permission is granted. The manifest disables Android app backup because Hapag has user-directed local and file export flows.
