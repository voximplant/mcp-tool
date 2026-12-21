# History & Media (`/v2/history`)

## Operations

- **Synchronous history:** `getCallHistory` (`GET /calls`), `getSmsHistory` (`GET /sms`), `getA2PSmsHistory` (`GET /a2p-sms`, see `resources/domains/history/a2p-sms.md`), `getTransactionHistory` (`GET /transactions`), `getAuditLog` (`GET /audit`).
- **Media recordings:** `checkAccessMediaLink` (`GET /media-link/check`, empty `200`), `deleteRecordingFiles` (`DELETE /media-link`, `204`, `anyOf` `recordId` | `recordUrl`, priority to `recordId`).
- **Async reports:** `createCallHistoryReport` (`POST /calls/async`), `createBriefCallHistoryReport` (`POST /calls/brief/async`), `createTransactionHistoryReport` (`POST /transactions/async`), `createAuditLogReport` (`POST /audit/async`), `getHistoryReports` (`GET /reports`), `downloadHistoryReport` (`GET /reports/download`).

## Constraints and quirks

- **String ID filters:** `callSessionHistoryId`, `userId`, `childAccountId`, `transactionId`, `subscriptionId`, `auditLogId`, and `messageId` query filters are **strings**. `userId` and `childAccountId` accept `"all"`.
- **Default date windows when `fromDate` / `toDate` are omitted:**
  - `getCallHistory`, `getTransactionHistory`, `getSmsHistory`: last 1 month until `now` (or `min(fromDate + 1 month, now)` when only `fromDate` is set).
  - `getA2PSmsHistory`: start of day 1 month ago; no upper bound when `toDate` is omitted.
  - `getAuditLog`: **no default window** (returns all available history).
  - `createBriefCallHistoryReport`: `fromDate` and `toDate` are **both required**.
- **`getHistoryReports`:** `historyType` defaults to `"calls"` — pass `historyType: "all"` when checking non-call reports.
- **`with*` defaults on `getCallHistory`:** `withCalls=false`, `withRecords=false`, `withOtherResources=true`, `withTotalCount=false`.
