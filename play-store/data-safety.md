# Data Safety у Play Console — AirGap Cleaner

## Підсумок
AirGap Cleaner **не збирає та не передає третім сторонам жодних даних користувача**:
- Дозвіл `INTERNET` та всі мережеві дозволи (`ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_NETWORK_STATE`, `AD_ID`) відсутні в злитому маніфесті (перевіряється `verifyPlayReleaseNoNetworkPermissions` і `AirGapManifestTest`).
- Уся обробка (MediaStore, SAF, Room, `dHash`, `SHA-256`, безпечне видалення через `MediaStore.createTrashRequest`) виконується локально на пристрої.
- Одноразова покупка Pro обробляється через Google Play Billing (Google обробляє платіжні дані; застосунок лише отримує факт володіння товаром і кешує його в локальному DataStore).

## Відповіді у формі Data Safety
- **Чи збирає або передає застосунок будь-які обов'язкові типи даних?** — **Ні** (No).
- **Експорт звіту (`.json`):** ініціюється виключно користувачем через системний діалог `CreateDocument` (SAF), тому не вважається збором даних додатком.
