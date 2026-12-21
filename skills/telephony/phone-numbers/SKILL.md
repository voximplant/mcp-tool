---
name: phone-numbers
description: >-
  Discovers available phone numbers, orders them, binds or unbinds them to
  applications and rules, updates settings, or deactivates numbers.
  Use when searching, purchasing, routing, or managing phone numbers or WAB numbers.
---

# Phone numbers workflow

## 1. Discover catalog and order

1. Call `getPhoneNumberCategories(countryCode?, phoneCategoryName?)` to inspect `countryHasStates`, `canListPhoneNumbers`, and `requiredVerification`.
2. If `countryHasStates == true`, call `getPhoneNumberCountryStates(countryCode, phoneCategoryName?)` → choose `countryState`.
3. Call `getPhoneNumberRegions(countryCode, phoneCategoryName, countryState?, omitEmpty: true)` → choose `phoneRegionId`.
4. Call `loadRegionInfo(countryCode, phoneCategoryName, phoneRegionId, countryState?)` to check live stock (`phoneCount`), pricing, and verification/regulation requirements.
5. If `canListPhoneNumbers == true` and specific numbers are needed, call `getNewPhoneNumbers(..., numberStatus: "AVAILABLE")` → pick `phoneId` / `phoneNumber`.
6. **Confirm with the user before ordering (billable):** call `orderPhoneNumbers` and save `phoneNumbers[].phoneId`, `phoneNumber`, and `subscriptionId`.

## 2. Bind, configure, or deactivate

- Bind or unbind phone numbers via `bindOrUnbindPhoneNumbers` (or WAB numbers via `addWabPhoneNumber` / `setWabPhoneNumberInfo`).
- Update settings via `setPhoneNumberInfo` (at least one changeable field required).
- **Confirm with the user before deactivating:** call `deactivatePhoneNumber(phoneIds | phoneNumbers | subscriptionIds)`.

## References

- Open [references/binding-matrix.md](references/binding-matrix.md) when binding, rebinding, clearing only `ruleId`, or unbinding Phone / WAB numbers.
- Open [references/catalog-and-filters.md](references/catalog-and-filters.md) for `orderPhoneNumbers` locator combinations, `getPhoneNumbers` filter pitfalls, and date/enum formats.
