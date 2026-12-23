# SC-Leyman Mobile Releases

Public binaries-only release channel for **SC-Leyman** (*Student Coursework, Leyman*). Source code remains private in `KHILVANSH/sc-leyman`.

## Latest Release: v1.0.19 — Subject Trash Recovery, Notification Loaders, Native Haptics & Confirmations
- **Direct APK Download:** https://github.com/KHILVANSH/sc-leyman-releases/releases/download/v1.0.19/sc-leyman-v1.0.19.apk
- **SHA-256:** `b55f3b61c7fea31eac173217a5a881fc69c2e30fbd0c3e7c559fd361ddfa3d94`

## Patch History

### v1.0.19 — Subject Trash Recovery, Notification Loaders, Native Haptics & Confirmations
- Added accidental removal protection for subjects in Classroom Settings: removing a subject moves it into a recoverable Deleted Subjects trash bin where editors can restore subjects or permanently delete them.
- Added optimistic selection, inline background progress bars, and save/error feedback to notification preference buttons in Settings so changes feel responsive instead of stalled.
- Upgraded Android tactile feedback to native VibrationEffect waveforms (tick, click, double-pulse success, warning, heavy delete thump, and triple-buzz error) alongside matching micro-sound cues.
- Added clear warning confirmation dialogs for irreversible and high-impact actions across Mobile and Web Admin (delete classroom, delete material, rotate key, transfer ownership, remove member, demote co-owner, reset counters, clear offline cache, empty subject trash, and admin revocations).

### v1.0.18 — Instant Startup, Theme Presets, Cleanup Recovery & Minimal Splash
- Fixed cold-start hangs by moving Firebase App Check, Analytics, Remote Config, shader warm-up, and notification permission prompts off the pre-first-frame startup path.
- Fixed ghost classrooms left behind after 72-hour inactivity cleanup: deleted rooms now show a clean unavailable state, prune automatically from Recent Classrooms and Web Library/Saved, and emit a final removal notification.
- Replaced Instrument Serif display headings with Space Grotesk for crisp readability across Mobile and Web, and added clearer key entry guidance with format examples and a clear button.
- Added 6 curated high-contrast theme presets (Obsidian Citrus, Paper Ink, Midnight Slate, Forest Chalk, Graphite Ember, Daylight Slate) in Mobile Settings and the Web header palette picker.
- Redesigned the Mobile and Web splash screen into a clean, theme-matched layered ticket-stub monogram animation with a fail-safe completion timer.
- Fixed false offline-mode banners on campus/restricted networks by switching connectivity probes to the SC-Leyman API and DNS fallback, and fixed singular/plural room counters.

### v1.0.17 — Inline Full Previews, Instant Notifications, Sounds & Owner R2 Telemetry
- Upgraded coursework cards on Mobile and Web with full-width uncropped inline image and PDF Page-1 previews plus an interactive Quick Peek zoom viewer.
- Fixed expired thumbnail links and Photon fallback handling, with automatic batch signing across classrooms.
- Redesigned SplashScreen reveal and live bulletin button/viewer with Grid Blur-In skeleton loaders before updates resolve.
- Fixed real-time push notifications and inbox streams for announcements, deadlines, materials, and global updates across signed-in and anonymous devices.
- Smoothed forward and back page transitions with pure GPU parallax glides and added subtle micro-sounds and haptics (configurable in Settings).
- Added Owner-exclusive Cloudflare R2 bucket storage and pay-as-you-go free-tier remaining telemetry.

### v1.0.16 — Material Preview Cards, Office Formats & Smooth Optical Motion
- Added first-page PDF thumbnail generation on upload and crisp image/document preview cards with Grid Blur-In loading skeletons across Mobile and Web.
- Added full support for PPT/PPTX, DOC/DOCX, XLS/XLSX, RTF, TXT, MD, CSV, and GIF coursework formats alongside inline PDF/image readers and Web file uploads.
- Removed all 120 Hz device marketing claims across onboarding and UI surfaces.
- Upgraded page and element motion with subtle optical blur-settle route transitions, Hero thumbnail reveals, tactile press scaling, and staggered card entrances.

### v1.0.15 — Splash Reveal, Grid Blur-In Skeletons, Saved Hub, QR Invite Cards & About
- Added native Android obsidian launch styling plus an editorial Ink & Citrus SplashScreen reveal with deep-link bypass.
- Upgraded skeleton loaders on mobile (SkeletonCardLoader) and web (SkeletonCard) with architectural Grid Blur-In animations.
- Added SavedCourseworkScreen (/saved) on mobile and hydrated bookmarked coursework cards on web /library.
- Upgraded classroom invite sharing on mobile and web with high-DPI PNG QR Invite Cards embedded alongside direct https://sc-leyman.web.app/j/{KEY} links.
- Enhanced page transitions (Settings/Modal parallax scrim & horizontal drilldown) and added an About SC-Leyman section inside Settings.

### v1.0.14 — Accurate Download Metrics, Web Auth Persistence & Mobile Navbar Fix
- Fixed inflated download metrics by separating in-app inline previews (viewCount) from explicit file downloads & offline pinning (downloadCount), and added an owner/admin Reset Counts button.
- Prevented the Android soft keyboard from popping up automatically on the mobile home page unless the classroom key input is tapped.
- Fixed web login persistence across page reloads by awaiting authStateReady() before anonymous session fallback.
- Fixed mobile website navbar layout collisions by collapsing primary links into a responsive menu and bounding the top-left Event Window pill width.

### v1.0.13 — Dynamic Event Window, Live Metrics, Feedback & Co-Owner Controls
- Added animated filled heart & citrus-primary saved ribbon feedback with live like counts across Mobile Reader and Web Classroom views.
- Fixed live classroom metrics (Views, Downloads, Likes, Bookmarks, Comments, and Open Reports) via server-verified recordEngagement and getClassroomAnalytics recalculation.
- Added direct email Co-Owner & student invites (addClassroomMemberByEmail), role promotions, and removal in Classroom Settings and the Web Admin Roster.
- Added classroom Moderation & Reports feeds plus an Activity & Notifications inbox bell drawer.
- Replaced the static top-left SC-Leyman header with an Apple-style expandable Event & Update Window supporting live countdowns and counters restricted strictly to the Owner and owner-approved Admins.

### v1.0.12 — Coursework Viewer Fix, Web Join QR, Admin Roster & Smoother Motion
- Fixed permission denied error when opening uploaded images and coursework by scoping materialVersions, comments, and readReceipts Firestore queries with classroomId and guarding owner-only receipt counts.
- Updated QR codes and shared invite links to https://sc-leyman.web.app/j/{KEY} (plus App Link intent filters) so external QR scans open the live web join page instead of unresolved hosts.
- Added Classroom Roster inspection (getClassroomRoster) in the Web Admin Console and mobile classroom settings so admins and owners can see enrolled students, emails, and roles.
- Upgraded Ink & Citrus page transitions, back-navigation glide, tactile button/card feedback, and staggered list entrances.

### v1.0.11 — Cloudflare Worker API Backend & Clean Error Reporting
- Added Cloudflare Worker API backend (sc-leyman-api) with native R2 file storage and Spark-compatible Firebase Service Account integration so classroom creation, key joins, and uploads work without Blaze billing.
- Routed mobile and web classroom actions through BackendClient / invokeBackend with automatic fallback when Firebase Functions are available.
- Replaced raw FirebaseFunctionsException Pigeon stacktraces with concise single-line actionable messages across Create Room, Join Key, Classroom Home, Settings, and Reader screens.

### v1.0.10 — Streamlined Classroom Creation & Inside-Room Subjects
- Removed subject and unit fields from classroom creation so creating a room needs only its name and optional description.
- Added in-classroom Subjects management and filtering (mobile & Web PWA) so owners and students organize and browse multiple subjects and their coursework files inside a classroom.
- Removed forced Unit 1 defaults during upload and updated search and deadlines to index per-material subjects.

### v1.0.9 — Crashlytics Registrar R8 Fix, Resumable Updater & Keep Display On
- Preserved all Firebase ComponentRegistrar constructors and Firebase SDK components under R8 release shrinking so Google & email sign-in connect cleanly.
- Upgraded the in-app APK updater with HTTP Range resumption across socket drops, 30s chunk timeouts, clean error messages, and automatic APK cleanup.
- Fixed notification tap deep-link routing (scley://update) to open without Page Not Found flashes.
- Added Keep Display On toggles in the download sheet and Settings to prevent screen sleep interruptions during updates or study sessions.

### v1.0.8 — Bulletproof Firebase Native Linking & Sign-In Recovery
- Added Android string-resource fallback for Firebase initialization so release builds always bind to google-services.json even when auto-init is delayed.
- Preserved FlutterFire Pigeon/core/auth classes and R$string symbols across R8 release minification.
- Added automatic Firebase initialization retry and explicit backend diagnostics when signing in.

### v1.0.7 — In-App Release Installer, Custom Update Icon & Edge-to-Edge Web PWA
- Download, SHA-256 verify, and install APK updates completely inside SC-Leyman without browser redirects.
- Automatically delete cached APK installers on launch, cancel, or declined installs so zero update space lingers.
- Added bespoke Ink & Citrus notification icon that opens the in-app installer directly on tap.
- Removed native iOS target & AAB bundles in favor of the Android APK + full-bleed flush Web PWA.

### v1.0.6 — Super Admin Governance & Open Room Requests
- Recognize root Super Admin (khilvanshsharma@gmail.com), delegated Admins, and direct Class Owner grants across mobile and web.
- Allow any signed-in Google or email account to submit classroom creation requests directly without college-domain locks or internal Function errors.

### v1.0.5 — Google Sign-In Resource Fix, Live 2-Min Update Alerts & iOS/Desktop PWA
- Preserved default_web_client_id and Firebase string resources in release APK/AAB shrinker rules and resolved serverClientId natively so Google Sign-In succeeds reliably.
- Added parallel uncached update checking against Firebase Hosting and GitHub release redirect assets, with 2-minute live polling, resume refresh, and Android status-bar notifications.
- Upgraded sc-leyman.web.app into an installable iOS, iPadOS, and Desktop PWA with Web QR scanning, inline coursework viewer, saved rooms library, and offline app shell.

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
