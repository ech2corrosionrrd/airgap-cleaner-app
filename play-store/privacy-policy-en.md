# Privacy Policy for AirGap Cleaner

*Last updated: December 20, 2026*

## 1. Introduction
**AirGap Cleaner** is a 100% offline, privacy-first duplicate finder and messenger media cleaner for Android. All scanning, hashing, perceptual photo comparison, and file cleanup run exclusively on your device.

## 2. Zero Data Collection & Zero Internet Permission
- **No Internet Permission:** AirGap Cleaner does not declare `android.permission.INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_NETWORK_STATE`, or `AD_ID`. Any transitive permissions from third-party libraries are explicitly stripped at build time.
- **No Personal Data Collected:** AirGap Cleaner does not collect, transmit, sell, or share any personal data, file names, folder paths, media thumbnails, or cryptographic hashes.
- **No Ads, Analytics, or Trackers:** The application contains no advertising SDKs, analytics libraries, or remote crash-reporting telemetry.
- **No Cloud Backups:** `allowBackup` is disabled and exclusion rules prevent local hash caches and cleanup history from syncing to cloud backups.

## 3. Local Storage Access & Operations
- **Media & Folder Access (Google Play edition):** Reads device media via `MediaStore` and user-selected folders via Storage Access Framework (`SAF`). The Google Play edition never declares `MANAGE_EXTERNAL_STORAGE`.
- **Media & Folder Access (FOSS edition):** In addition to `MediaStore` and `SAF`, the FOSS edition optionally supports All Files Access (`MANAGE_EXTERNAL_STORAGE`)—only if you explicitly grant it—to scan accessible `Android/media/` messenger folders and user folders (`Download`, `Documents`, `DCIM`, `Pictures`, `Music`, `Movies`).
- **On-Device Database & Last Scan Snapshot:** File metadata hashes (`SHA-256`, `dHash`), ignored duplicate groups, excluded folders, and cleanup history stay inside the app's private SQLite/Room database, and the latest scan summary (`last_scan_result.bin`) stays in private app storage (`filesDir`)—both excluded from cloud backups and device transfers.
- **Local Export:** If you export a diagnostic/audit report (`.json`), it is saved only to the local location you pick in the Android system file picker.

## 4. In-App Purchase (Play Flavor)
In the Google Play edition, the optional one-time **AirGap Cleaner Pro** purchase is processed solely by **Google Play** via local IPC (`BillingClient`). Payment details are handled by Google under the Google Privacy Policy. AirGap Cleaner receives only your purchase entitlement status and caches it locally so Pro continues working offline. The FOSS edition contains no Play Billing code.

## 5. Contact
For privacy questions, please use the developer contact email listed on the AirGap Cleaner Google Play store page (`https://ech2corrosionrrd.github.io/airgap-cleaner-app/`).
