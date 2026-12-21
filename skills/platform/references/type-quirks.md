# Type quirks and closed schemas

## Same field name, different JSON type

| Field | Where it is a `string` | Where it is an `int32[]` / integer |
| --- | --- | --- |
| `scenarioId` | `addRule` (`"123"` or `"123;456"`) | `bindOrUnbindScenarios`, `reorderScenarios`, `delScenario` (`[123]`), `getScenarios` (`int32`) |
| `userId`, `childAccountId` | `getCallHistory`, `getTransactionHistory` (`"123"` or `"all"`) | `getUsers`, `addUser`, `setUserInfo`, `delUser`, `startScenarios` (`int32` / `int32[]`) |
| `callSessionHistoryId`, `transactionId`, `subscriptionId`, `auditLogId`, `messageId` | History GET filters (`string`) | Response objects (`int64` / `int32`) and `deactivatePhoneNumber.subscriptionIds` (`int32[]`) |

## Closed request bodies

- Every v2 JSON body rejects unknown fields with HTTP `400` (`msg: "unknown field"`, `fieldName: "<name>"`).
- **Only exceptions (`additionalProperties: true`):** `createCallHistoryReport`, `createTransactionHistoryReport`, `createAuditLogReport`.

## Arrays and query lists

- All ID/number arrays enforce `@UniqueElements`; duplicate items return HTTP `400`.
- Query-string lists (e.g. `getPhoneNumbers`, `getPhoneNumberCategories`) use `form` style without `explode` (comma-separated in raw HTTP, array in MCP tool arguments).
