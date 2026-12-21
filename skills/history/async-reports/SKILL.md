---
name: async-reports
description: >-
  Creates, polls, and downloads asynchronous history or phone-number reports
  in Platform API v2. Use when exporting call history, brief call history,
  transaction history, audit logs, or account phone numbers.
---

# Async reports

All asynchronous exports follow a 3-step lifecycle: **create → poll → download**.

## History reports

1. Create the report (`createCallHistoryReport`, `createBriefCallHistoryReport`, `createTransactionHistoryReport`, or `createAuditLogReport`) and save `historyReportId`.
2. Poll `getHistoryReports(historyReportId, historyType: "all")`.
   - Always pass `historyType: "all"` — omitting it defaults to `"calls"`, hiding non-call reports.
3. Stop polling when `completed` is non-null or `error` is present. If `error` is set, do not download.
4. Download the file with `downloadHistoryReport(historyReportId)`.

## Phone number reports

1. Create the report with `createPhoneNumberReport(withHeader?)` and save `reportId`.
2. Poll `getPhoneNumberReports(reportId)` until `completed` is non-null and `error` is absent.
3. Download the CSV with `downloadPhoneNumberReport(reportId)`.

## References

- Open [references/report-types.md](references/report-types.md) for required fields, file formats (CSV vs ZIP), and `additionalProperties` behavior per report operation.
