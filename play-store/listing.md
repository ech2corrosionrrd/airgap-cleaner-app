# Google Play Store Listing — AirGap Cleaner

## Title (max 30 chars)
- **EN:** AirGap Cleaner — Offline
- **UK:** AirGap Cleaner — Офлайн

## Short Description (max 80 chars)
- **EN:** 100% offline duplicate & messenger cleaner. Zero internet permission.
- **UK:** 100% офлайн очищувач дублікатів і месенджерів. Без інтернету.

## All Files Access (`MANAGE_EXTERNAL_STORAGE`) Policy Note
- Версія **`play`** працює **виключно** через Play-safe API (`MediaStore` + `SAF` `ACTION_OPEN_DOCUMENT_TREE`) і **не оголошує** `MANAGE_EXTERNAL_STORAGE` (перевіряється в `AirGapManifestTest`), тому не потребує декларації All Files Access у Google Play Console.
- Версія **`foss`** додає `MANAGE_EXTERNAL_STORAGE` через `app/src/foss/AndroidManifest.xml` для опціонального глибокого сканування APK, `.nomedia`-каталогів та `Android/media/`.
