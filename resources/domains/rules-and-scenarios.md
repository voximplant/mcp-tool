# Rules (`/v2/rules`) & Scenarios (`/v2/scenarios`)

## Rules operations

- `getRules` (`GET /v2/rules`) — requires `applicationId` or `applicationName`.
- `addRule` (`POST /v2/rules`) — `200 { ruleId }`.
- `setRuleInfo` (`PATCH /v2/rules`) — `204`.
- `reorderRules` (`POST /v2/rules/reorder`) — `204` (`ruleId: int32[]` within one application).
- `delRule` (`DELETE /v2/rules`) — `204`; strictly `oneOf`: `ruleId: int32[]` (no scope) XOR `allRules: true` with exactly one of `applicationId: int32[]` or `acrossAllApplications: true`.

## Scenarios operations

- `getScenarios` (`GET /v2/scenarios`) — `withScript=true` works **only** when `scenarioId` is specified (and never returns parent-account scripts).
- `addScenario` (`POST /v2/scenarios`) — `200 { scenarioId }`. `rewrite=true` requires matching `applicationId` scope.
- `setScenarioInfo` (`PATCH /v2/scenarios`) — `204`.
- `delScenario` (`DELETE /v2/scenarios`) — `204`; strictly `oneOf`: `scenarioId: int32[]` XOR `allScenarios: true`.
- `bindOrUnbindScenarios` (`POST /v2/scenarios/bind`) — `204`.
- `reorderScenarios` (`POST /v2/scenarios/reorder`) — `204`.
- `startScenarios` (`POST /v2/scenarios/start`) — `200 { callSessionHistoryId, mediaSessionAccessUrl, mediaSessionAccessSecureUrl, mediaSessionCheckUrl? }`.
- `startConference` (`POST /v2/scenarios/start-conference`) — `200 { callSessionHistoryId, mediaSessionAccessUrl, mediaSessionAccessSecureUrl }`.

## Constraints and quirks

- `ruleName`: 1–100 chars without `;`. `rulePattern` and `rulePatternExclude`: <= 10240 chars, valid PostgreSQL and Java regexes (`""` clears `rulePatternExclude` on PATCH).
- `scenarioName`: 1–30 chars without `;`. `scenarioScript` <= 524288 chars.
- **`addRule.scenarioId` is a string** (`"123"` or `"123;456"`), while `bindOrUnbindScenarios.scenarioId` is `int32[]`.
- App-scoped scenarios (`applicationId != null`) can only bind to rules of the same application (`400` / `627 SCENARIO_APPLICATION_MISMATCH`).
- `startScenarios` and `startConference` require >= 1 bound scenario (`400` / `375 SCENARIO_NOT_BOUND`) and `userId` (if given) belonging to `rule.applicationId`.
