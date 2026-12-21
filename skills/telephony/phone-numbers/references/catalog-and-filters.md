# Ordering locators and `getPhoneNumbers` filter pitfalls

## `orderPhoneNumbers` (`anyOf`)

Provide one of:
1. `phoneIds: int32[]`
2. `phoneNumbers: string[]` (if `phoneCount` is also set, `phoneCount` must equal `phoneNumbers.length`)
3. `countryCode` + `phoneCategoryName` + `phoneRegionId` (plus optional `countryState`, `phoneCount`, `regulationAddressId`, `singleSubscription`, `description`)

## `getPhoneNumbers` pitfalls

- **Never pass both `applicationId` and `applicationName`** in the same request — rejected with HTTP `400`.
- `ruleName` requires `applicationId` or `applicationName`.
- `withCarrierName=true` returns HTTP `403` (`492 FORBIDDEN_PARAMETER`) if the feature is not enabled on the account.
- Calendar date filters (`fromPhoneNextRenewal`, `toPhoneNextRenewal`, `fromPhonePurchaseDate`, `toPhonePurchaseDate`, `fromUnverifiedHoldUntil`, `toUnverifiedHoldUntil`) take ISO date **`yyyy-MM-dd`**, NOT timestamps (even though `PhoneNumberItem.phonePurchaseDate` in the response is UTC `date-time`).
- `sandbox`: `TRUE | FALSE | ALL` (default `FALSE`).
- `canceled` defaults to `false`; omitting `deactivated`, `isBound`, `isBoundToRule`, `isSmsSupported`, `autoCharge`, or `canBeUsed` applies no filter.
