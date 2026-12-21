# Entity & Cross-API Relationship Map

## Hierarchy from root `Account`

`Account` (`accountId` from `Authorization` JWT `iss` or `SID`) owns all resources below:

```text
Account
 ├── Application (applicationId: int32, applicationName: string)
 │    ├── User (userId: int32, userName) ──► CallHistory, TransactionHistory, SendSMS
 │    ├── Rule (ruleId: int32, ruleName) ──► StartScenarios / StartConference ──► CallHistorySession
 │    │     └── M:N ordered ──► Scenario (scenarioId: int32)
 │    ├── Scenario [app-scoped: applicationId != null] (scenarioId: int32)
 │    ├── Secret (secretId: int64, secretName)
 │    └── KeyValueItem (applicationId + key: string)
 │
 ├── Scenario [account-wide: applicationId == null] (scenarioId: int32)
 │
 ├── PhoneNumber (phoneId: int32/int64, phoneNumber, subscriptionId: int32)
 │    ├── optional binding ──► Application (applicationId) & Rule (ruleId inside that application)
 │    ├── catalog ──► Country (countryCode) ─► State (countryState) ─► Region (phoneRegionId) ─► NewPhoneNumber (phoneId)
 │    └── links ──► TransactionHistory (subscriptionId), CallHistory (localNumber), SmsHistory / A2PSmsHistory
 │
 ├── WabPhoneNumber (wabPhoneNumber: string)
 │    └── optional binding ──► Application (applicationId) & Rule (ruleId inside that application)
 │
 ├── History & Media
 │    ├── CallHistorySession (callSessionHistoryId: int64) ──► applicationId, ruleName, userId
 │    │     ├── CallHistoryCallItem (callId: int64) ──► transactionId
 │    │     ├── CallHistoryRecordItem (recordId: int64, recordUrl) ──► checkAccessMediaLink, deleteRecordingFiles, transactionId
 │    │     └── CallHistoryResourceItem (resourceUsageId: int64) ──► refCallId, transactionId
 │    ├── SmsHistoryItem (messageId: int64) ──► sourceNumber, destinationNumber, transactionId
 │    ├── A2PSmsHistoryItem (messageId: int64) ──► sourceNumber, destinationNumber, transactionId
 │    ├── TransactionHistoryItem (transactionId: int64) ──► applicationId, subscriptionId, userId
 │    ├── AuditLogItem (auditLogId: int64) ──► accountId, subuserId, adminUserId
 │    └── HistoryReport (historyReportId: int64) ──► applicationId[]
 │
 └── PhoneNumberReport (reportId: int64)
```

## Cross-API ID discovery matrix

Never guess IDs. Resolve them using this table:

| Known | Call | IDs / fields obtained |
| --- | --- | --- |
| Application name | `getApplications(applicationName=...)` | `applicationId`, `applicationName`; with `withRules=true&withScenarios=true` also `rules[].ruleId` and `rules[].scenarios[].scenarioId` |
| `applicationId` | `getRules(applicationId=..., withScenarios=true)` | `ruleId`, `ruleName`, `videoConference`, `scenarios[].scenarioId` |
| `applicationId` | `getUsers(applicationId=...)` | `userId`, `userName`, `parentAccounting`, `balance`; with `withSkills`/`withQueues` also `skillId`, `acdQueueId` |
| `applicationId` | `getSecrets(applicationId=...)` → `getSecretValue(...)` | `secretId`, `secretName` → `secretValue` |
| `applicationId` | `getKeyValueKeys(applicationId=...)` → `getKeyValueItem(...)` | `key` list → `value`, `expiresAt` |
| `applicationId` or `ruleId` | `getPhoneNumbers(applicationId=[...])` / `getWabPhoneNumbers(applicationId=...)` | `phoneId`, `phoneNumber`, `subscriptionId`, `phoneRegionId`, `wabPhoneNumber` |
| Scenario name / mask | `getScenarios(scenarioNameMask=...)` → `getScenarios(scenarioId=..., withScript=true)` | `scenarioId`, `applicationId` (`null` = account-wide), `scenarioScript` |
| `callSessionHistoryId` from `startScenarios` / `startConference` | `getCallHistory(callSessionHistoryId="<id>", withCalls=true, withRecords=true)` | `calls[].callId`, `calls[].transactionId`, `records[].recordId`, `records[].recordUrl`, `otherResourceUsage[].transactionId` |
| `recordId` / `recordUrl` | `checkAccessMediaLink` / `deleteRecordingFiles` | access check or deletion of recording + transcription |
| `transactionId` (from Call / SMS / A2P / Record) | `getTransactionHistory(transactionId="<id>", withExtendedInfo=true)` | `amount`, `currency`, `receiptUrl`, `subscriptionId`, `applicationId`, `userId` |
| `subscriptionId` (from PhoneNumber) | `getTransactionHistory(subscriptionId="<id>")` or `deactivatePhoneNumber(subscriptionIds=[...])` | billing charges or deactivation |
| Phone number string | `isAccountPhoneNumber(phoneNumber=...)` → `getPhoneNumbers(phoneNumbers=[...])` | ownership check → `phoneId`, `applicationId`, `ruleId`, `subscriptionId` |
