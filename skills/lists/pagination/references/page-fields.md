# Page fields, sorting, and non-paginated lists

`PaginationMeta` contains `limit`, `offset`, `count`, and optional `totalCount`. `getTransactionHistory` also returns `incomeTotal` and `expenditureTotal`.

## When `totalCount` is present

| Method | `totalCount` behavior |
| --- | --- |
| `getApplications`, `getUsers`, `getRules`, `getScenarios`, `getSecrets`, `getPhoneNumbers`, `getNewPhoneNumbers`, `getPhoneNumberReports`, `getWabPhoneNumbers`, `getHistoryReports`, `getSmsHistory`, `getA2PSmsHistory` | Always present |
| `getTransactionHistory` | Present by default (`withTotalCount` defaults to `true`; key omitted when `false`) |
| `getCallHistory`, `getAuditLog` | Absent by default (`withTotalCount` defaults to `false`; pass `withTotalCount=true` if needed, slower on wide ranges) |
| `getKeyValueItems`, `getKeyValueKeys` | Never present (`KeyValuePaginationMeta`); stop only when `count < limit` or `count == 0` |

## Default sort order

- `descOrder` defaults to `false` (ASC): `getCallHistory`, `getTransactionHistory`, `getAuditLog`, `createBriefCallHistoryReport`.
- `descOrder` defaults to `true` (DESC): `getSmsHistory`, `getA2PSmsHistory`, `getHistoryReports`, `getPhoneNumberReports`.
- `getUsers.orderBy`: `userId` | `userName` | `userDisplayName` (ASC only; default `userName`).
- `getPhoneNumbers.orderBy`: `phoneNumber` | `deactivated` | `phonePrice` | `phoneCountryCode` | `purchaseDate` (DESC) | `phoneNextRenewal` | `verificationStatus` | `verificationName` | `unverifiedHoldUntil` | `canBeUsed` (all others ASC).

## Non-paginated lists

- `getPhoneNumberCategories`, `getPhoneNumberCountryStates`, `getPhoneNumberRegions` return `{ "result": [...], "count": N }` without `pagination`.
- `getAccountPhoneNumberCountries` returns a JSON array of ISO country codes (`string[]`).
