# Hapag offline scanner QA

The scanner opens from Foods → Scan label or Barcode. Its primary engine uses the Latin model already bundled with Hapag through the local ML Kit API. It reuses a recognizer for the session. Camera capture uses Android Camera2. Tesseract 3.05 is the capture-only fallback when the primary cannot start or return text, and ZXing decodes barcodes. The scanner does not request a model or send scan data. The APK disables the original DataTransport upload backend, job service, and alarm receiver. Hapag’s separate opt-in catalog update still uses HTTPS.

Thumbnail retention starts off. A saved thumbnail is a JPEG at most 360 px on its longest side and is stored with scanner metadata in the app-private library database. Open Food details to delete it. The legacy diary export preserves food nutrition and logged portions. Scanner-only metadata and thumbnails remain local to this install.

## Manual device checklist

| Scenario | Expected behavior |
| --- | --- |
| Fresh install in airplane mode on a phone without Google Play services | Open scanner, grant camera access, scan one label, and review it with both airplane mode and Wi-Fi off. Save one food and log its selected serving. No model download should appear. |
| Permission denied once and permanently | The explanation stays visible. Gallery import and manual entry still work. |
| Dim light, torch, glare | Dim light suggests the torch. Torch operates only on supported cameras. Strong highlights suggest tilting. Shutter remains available while the camera is running. |
| Curved can, small print, or tilted label | Reframe, pinch to zoom, tap the text to focus, and use shutter if the label never locks. Verify all suspect or missing values are marked for review. |
| Steady label and auto-capture | Three consistent stable readings open review with a light haptic. Turning off auto-capture survives reopening the scanner. |
| Rotate and background | Rotate during live preview. Check that camera direction and focus follow the screen. Leave the app and confirm the camera and torch stop. Resume and retake. |
| Slow device and fallback | On a low-RAM phone, verify the shutter uses capture-then-process and the UI stays responsive. Force the primary engine to be unavailable in a debug run and confirm the local Tesseract model can review a clear photo. |
| Gallery and retake | Import a rotated photo, edit calories and the name, retake, and confirm those edits remain. Check the per-100 g and per-serving conversion. |
| Serving given only in mL | Review displays the volume and requires a product-specific mass before saving per-100 g nutrition. |
| EAN-13, EAN-8, UPC-A, UPC-E, Code 128 | Scan each sample. A new code offers Scan its label. After confirming a save, rescan and verify the match and Add action. |
| Duplicate food or barcode | Update existing and Cancel are available. The same barcode cannot be saved as two foods. Updating a food leaves old logged meals unchanged. |
| Thumbnail and review safety | Confirm no food is saved by scan, auto-capture, retake, or dismissal. Save with photo off, then on, and delete the retained thumbnail in Food details. |
| Timing | On a mid-range phone record time from a focused label to first reading and to review. Compare first reading with the 1.5 s target. |

## Third-party scanner components

- [ZXing core 3.5.3](https://repo.maven.apache.org/maven2/com/google/zxing/core/3.5.3/), Apache License 2.0.
- [Tess-two 9.1.0](https://github.com/rmtheis/tess-two/tree/9.1.0), Apache License 2.0, including Tesseract, Leptonica, JPEG and PNG native libraries. The native binaries come from the Maven AAR, with its Java classes packaged through the existing APK assembly.
- [Tesseract English model 3.04.00](https://github.com/tesseract-ocr/tessdata/tree/3.04.00), Apache License 2.0. This model is compatible with the Tesseract 3.05 fallback.

The APK includes the license and native component notices under `assets/scanner`.
