# SC-Leyman Mobile Releases

Public binaries-only release channel for **SC-Leyman** (*Student Coursework, Leyman*). Source code remains private in `KHILVANSH/sc-leyman`.

## Latest Release: v1.0.4 — Live Firebase Project (sc-leyman) & Google Sign-In
- **Direct APK Download:** https://github.com/KHILVANSH/sc-leyman-releases/releases/download/v1.0.4/sc-leyman-v1.0.4.apk
- **SHA-256:** `df4731f25e1c6732b6ad053bce87434f6660551b57e4ae8cd5ff14b1930a66fe`

## Patch History

### v1.0.4 — Live Firebase Project (sc-leyman) & Google Sign-In
- Bundled live google-services.json for Firebase project sc-leyman with release SHA-1/SHA-256 and Web OAuth client.
- Hardened FirebaseBootstrap so optional App Check or Remote Config checks never block app initialization.
- Enabled graceful Firebase Auth fallback when Cloud Functions v2 endpoints are not yet deployed on Spark tier.

### v1.0.3 — Reliable Live Updates, Per-Release Patch Notes & Auth Polish
- Switch update checks to rate-limit-free GitHub CDN manifest (latest.json) with cache-busting so new versions appear immediately.
- Surface explicit network-check status instead of false 'Up to date' messages when offline or blocked.
- Render real per-version patch notes dynamically in What's New and update prompts.
- Prevent auth prechecks from signing out users on projects without deployed Cloud Functions and surface Firebase linking status cleanly.

### v1.0.2 — Automatic Launch & Settings Update Banner
- Added automatic app-launch update banner card on Key Entry screen with one-tap APK download.
- Wired shared appUpdateProvider state into Settings so installed vs latest versions stay in sync.

### v1.0.1 — QR Scanner Repair, Auth Messaging & Bespoke Launcher Icon
- Added R8 ProGuard keep rules for CameraX, ML Kit BarcodeRegistrar, and mobile_scanner in release APKs.
- Replaced QR modal with _QrScannerSheet supporting torch toggle, camera switch, retry, and gallery QR image analysis.
- Added google-services Gradle wiring, release emulator isolation, and readable Play Services / Firebase error mapping.
- Replaced default Flutter launcher icons with transparent Ink & Citrus architectural monogram.

### v1.0.0 — Initial SC-Leyman Production Release
- Instant zero-login classroom entry using 40-bit Crockford Base32 LEYM-XXXX-XXXX keys and deep links.
- PDF reader with page thumbnails, jump-to-page, night mode, resume-reading, bookmarks, and offline cache budgets.
- Threaded comments, announcement board, deadline calendar with .ics export, and aggregate owner analytics.
