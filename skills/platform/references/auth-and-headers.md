# Auth, headers, and HTTP statuses

## Supported Authorization schemes

- **`Authorization: Bearer <jwt>`** (default): USER JWT (`alg=RS256/RS512`, `iss=<account_id>`, `kid=<key_uuid>`).
  - TTL is limited to **30 seconds** (15 s clock skew). Sign a fresh token (`vox-jwt sign`) immediately before each call; never reuse tokens.
  - Never read or print `~/.vox/credentials.json`, `$VOX_JWT_CREDENTIALS`, `printenv`, or PEM keys.
- **`Authorization: SID {account_id}/{session_id}`**: legacy `Logon` session forwarded by the proxy.
- **`X-Api-Key`**: not supported and ignored on `/v2/**`.

## Request rules

- Do not pass `account_id` or `session_id` in query or JSON body. Pass `childAccountId` / `childAccountIds` only where declared in the schema.
- All `POST`, `PATCH`, and `DELETE` requests with a body use `Content-Type: application/json`.
- Trailing tokens after JSON are rejected (`fail-on-trailing-tokens: true`).

## Success status codes

- **`200 OK` (JSON):** all `GET` endpoints (except `checkAccessMediaLink`, which returns empty `200`), all `POST` creates (`addApplication`, `addUser`, `addRule`, `addScenario`, `addSecret`, `setKeyValueItem`, `orderPhoneNumbers`, `startScenarios`, `startConference`, `create*Report`), `PATCH /v2/applications` (`setApplicationInfo`), and `DELETE /v2/phone-numbers` (`deactivatePhoneNumber`).
- **`200 OK` (file):** `downloadHistoryReport`, `downloadPhoneNumberReport` (CSV/ZIP).
- **`204 No Content` (empty body):** `delApplication`, `delUser`, `delRule`, `delScenario`, `delSecret`, `delKeyValueItem`, `deleteWabPhoneNumber`, `deleteRecordingFiles`, `setUserInfo`, `setRuleInfo`, `setScenarioInfo`, `setSecretInfo`, `setPhoneNumberInfo`, `setWabPhoneNumberInfo`, `bindOrUnbindPhoneNumbers`, `bindOrUnbindScenarios`, `reorderRules`, `reorderScenarios`, `sendSMS`, `transferMoneyBetweenAccountAndUsers`, `addWabPhoneNumber`.
