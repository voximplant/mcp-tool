# Phone Numbers (`/v2/phone-numbers`)

## Operations

- **Account numbers:** `getPhoneNumbers` (`GET`), `orderPhoneNumbers` (`POST`, billable, `200`), `setPhoneNumberInfo` (`PATCH`, `204`), `deactivatePhoneNumber` (`DELETE`, `200`), `bindOrUnbindPhoneNumbers` (`PATCH /binding`, `204`), `isAccountPhoneNumber` (`GET /account-check`, `200`), `getAccountPhoneNumberCountries` (`GET /countries/account`, `200 string[]`).
- **Catalog:** `getPhoneNumberCategories` (`GET /categories`), `getPhoneNumberCountryStates` (`GET /country-states`), `getPhoneNumberRegions` (`GET /regions`), `loadRegionInfo` (`GET /regions/actual`), `getNewPhoneNumbers` (`GET /new`).
- **Async reports:** `createPhoneNumberReport` (`POST /reports/async`), `getPhoneNumberReports` (`GET /reports`), `downloadPhoneNumberReport` (`GET /reports/download`).

## Constraints and quirks

- **`getPhoneNumbers`:** never pass both `applicationId` and `applicationName` together (HTTP `400`). `ruleName` requires `applicationId` or `applicationName`. `withCarrierName=true` returns `403` when not enabled on the account.
- **Dates:** calendar filters (`fromPhoneNextRenewal`, `toPhoneNextRenewal`, `fromPhonePurchaseDate`, `toPhonePurchaseDate`, `fromUnverifiedHoldUntil`, `toUnverifiedHoldUntil`) require ISO date `yyyy-MM-dd`, whereas `PhoneNumberItem.phonePurchaseDate` in responses is UTC `date-time`.
- **Enums:** `sandbox` (`TRUE | FALSE | ALL`, default `FALSE`); `verificationStatus` (`REQUIRED | IN_PROGRESS | VERIFIED | NOT_REQUIRED`); `numberStatus` on `getNewPhoneNumbers` (`ALL | AVAILABLE | RESERVED`).
- **Binding:** `bind=true` + `applicationId` without `ruleId` resets `ruleId = null` while keeping the application binding; `bind=false` clears both `applicationId` and `ruleId`.
