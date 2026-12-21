# Async report types and constraints

| Operation | Path | Output | Key constraints |
| --- | --- | --- | --- |
| `createCallHistoryReport` | `POST /v2/history/calls/async` | CSV | Unknown JSON fields ignored (`additionalProperties: true`) |
| `createBriefCallHistoryReport` | `POST /v2/history/calls/brief/async` | ZIP (CSV) | **`fromDate` and `toDate` are required**; closed body (`additionalProperties: false`); `descOrder` defaults to `false` |
| `createTransactionHistoryReport` | `POST /v2/history/transactions/async` | CSV | Supports `decimalSeparator`; unknown JSON fields ignored (`additionalProperties: true`) |
| `createAuditLogReport` | `POST /v2/history/audit/async` | CSV | Unknown JSON fields ignored (`additionalProperties: true`) |
| `createPhoneNumberReport` | `POST /v2/phone-numbers/reports/async` | CSV | Optional `withHeader`; closed body |

## Polling & download endpoints

- History: `getHistoryReports` (`GET /v2/history/reports`, pass `historyType: "all"`) → `downloadHistoryReport` (`GET /v2/history/reports/download`).
- Phone numbers: `getPhoneNumberReports` (`GET /v2/phone-numbers/reports`) → `downloadPhoneNumberReport` (`GET /v2/phone-numbers/reports/download`).
- All `fromDate`, `toDate`, `createdFrom`, and `createdTo` parameters require RFC 3339 UTC without fractional seconds (`2026-08-01T00:00:00Z`).
