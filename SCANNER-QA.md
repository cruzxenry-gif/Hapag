# Hapag offline scanner QA

The scanner opens from Foods → Scan label or Barcode. Its primary engine uses the Latin model already bundled with Hapag through the local ML Kit API. It reuses a recognizer for the session. Camera capture uses Android Camera2. Tesseract 3.05 is the capture-only fallback when the primary cannot start or return text, and ZXing decodes barcodes. The scanner does not request a model or send scan data. The APK disables the original DataTransport upload backend, job service, and alarm receiver. Hapag’s separate opt-in catalog update still uses HTTPS.

Thumbnail retention starts off. A saved thumbnail is a JPEG at most 360 px on its longest side and is stored with scanner metadata in the app-private library database. Open Food details to delete it. The legacy diary export preserves food nutrition and logged portions. Scanner-only metadata and thumbnails remain local to this install.

## Manual device checklist

| Scenario | Expected behavior |
| --- | --- |
| Fresh install in airplane mode on a phone without Google Play services | Open scanner, grant camera access, scan one label, and review it with both airplane mode and Wi-Fi off. Save one food and log its selected serving. No model download should appear. |
| Permission denied once and permanently | The explanation stays visible. Gallery import and manual entry still work. |
| Dim light, torch, glare | Dim light suggests the torch. Torch operates only on supported cameras. Strong highlights suggest tilting. Shutter remains available while the camera is running. |
| Close focus on a curved can and small print | Start at normal reading distance at 1×. Tap the text and check that the focus ring appears at the tap and focus and metering hold for about three seconds before continuous AF resumes. Check 2× and pinch, and verify the guide covers the same area as the recognition boxes. |
| Shake versus blur | Move the phone briskly to get “Hold steady”. Put it down and move the label too close to focus to get “Move back a little · Tap to focus”. Check that steady, sharply focused frames resume reading. |
| Tilted and rotated Philippine panels | Scan a curved panel at about 45°, 60°, and 90° with units in row names and a %RENI column. Check that the amount column drives the values. Mask one optional value with glare and check that it stays missing or amber in review. |
| Steady label and auto-capture | Watch the sweep, recognition boxes, five-field checklist, and shutter ring. Each required field must agree in at least two of the last four readings before lock. Check the haptic, frozen image, and high-resolution confirmation before review. Turning off auto-capture survives reopening the scanner. |
| Timeout and reduced motion | Hold a difficult label in the guide for at least eight seconds. Check the timeout message, Tips, and Enter manually while the camera continues reading. With system animations disabled, confirm transitions are instant and scan progress remains visible. |
| Rotate and background | Rotate the phone during preview and verify the UI stays portrait. Leave the app and confirm the camera and torch stop. Resume and check that the preview reacquires focus. |
| Slow device and fallback | On a low-RAM phone, verify the shutter uses capture-then-process and the UI stays responsive. Force the primary engine to be unavailable in a debug run and confirm the local Tesseract model can review a clear photo. |
| Gallery and retake | Import a rotated photo, edit calories and the name, retake, and confirm those edits remain. Check the per-100 g and per-serving conversion. |
| Serving given only in mL | Review displays the volume and requires a product-specific mass before saving per-100 g nutrition. |
| EAN-13, EAN-8, UPC-A, UPC-E, Code 128 | Scan each sample. Check the library match and Add action in both scanner modes. For a new code, scan the barcode then the nutrition panel without leaving Label mode. Review, save, and verify that the barcode now finds the saved food. |
| Duplicate food or barcode | Update existing and Cancel are available. The same barcode cannot be saved as two foods. Updating a food leaves old logged meals unchanged. |
| Thumbnail and review safety | Confirm no food is saved by scan, auto-capture, retake, or dismissal. Save with photo off, then on, and delete the retained thumbnail in Food details. |
| Timing | Run at least 20 scans on a mid-range phone. In a debuggable build collect `adb logcat -s HapagScanner:D`. The `first_box_ms` and `lock_ms` events are elapsed from the start of live analysis. Compare first boxes with 300 ms, typical lock with 1–3 s, and 90th-percentile lock with 4 s. Verify preview responsiveness while collecting timings. |

## Preview geometry checks

On a 16:9, 19.5:9, and 20:9 device or emulator, compare the same square target against the guide with 90° and 270° rear sensors where available. On a foldable or tablet, resize the window and repeat. In a debuggable build, use **Tips → Show camera geometry** to see preview size, target rotation, and analysis size. Tap a feature at each guide corner and confirm the focus and recognition overlays track it. Background and resume the scanner, then capture a still and check that the same region is reviewed.

The JVM viewport matrix exercises four portrait ratios plus a landscape window. It checks uniform physical scale and round-trips the guide coordinates at every display rotation for both rear sensor orientations.

## Third-party scanner components

- [ZXing core 3.5.3](https://repo.maven.apache.org/maven2/com/google/zxing/core/3.5.3/), Apache License 2.0.
- [Tess-two 9.1.0](https://github.com/rmtheis/tess-two/tree/9.1.0), Apache License 2.0, including Tesseract, Leptonica, JPEG and PNG native libraries. The native binaries come from the Maven AAR, with its Java classes packaged through the existing APK assembly.
- [Tesseract English model 3.04.00](https://github.com/tesseract-ocr/tessdata/tree/3.04.00), Apache License 2.0. This model is compatible with the Tesseract 3.05 fallback.

The APK includes the license and native component notices under `assets/scanner`.

## Upright target and shared crop

Print an upright word, a circle, a square and a known barcode on one page. With the rear camera, compare Label and Barcode at 1× and 2×. Keep each shape near the center, then move it near each guide corner. The word should read upright, the circle should stay round, the square should keep equal sides, and recognition and the captured crop should follow the visible guide. Try a sideways phone and return to portrait, background and resume, then close and reopen. Try *Gallery* with a rotated image and check the review orientation separately. The fixture tests check geometry and zoom mapping. Focus, exposure, producer behavior and live recognition still need a rear-camera check.
