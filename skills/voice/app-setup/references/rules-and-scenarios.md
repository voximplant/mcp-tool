# Rules, scenarios, and execution preconditions

## Scenario scope and binding compatibility

- **Account-wide (`applicationId == null`):** can bind to rules of any application.
- **App-scoped (`applicationId != null`):** can bind **only** to rules of that same application. Binding to another application's rule fails with HTTP `400` (`627 SCENARIO_APPLICATION_MISMATCH`).
- `addScenario(rewrite: true)` succeeds only when `applicationId` matches the existing scenario's scope (else `409` / `133`).
- `getScenarios(withScript: true)` returns the script **only** when `scenarioId` is also passed (parent-account scripts are not returned).

## `addRule` vs `bindOrUnbindScenarios`

- `addRule.scenarioId` is a **string** (`"123"` or `"123;456"`), NOT an array or integer.
- `bindOrUnbindScenarios.scenarioId` and `reorderScenarios.scenarioId` are **`int32[]`** with unique elements.
- Positioning (`nextRuleId` / `prevRuleId` / `nextScenarioId` / `prevScenarioId` / `first: true` / `last: true`): pass at most one; never pass `false`; never self-reference; forbidden when `bind: false`.

## Execution preconditions

- Both `startScenarios` and `startConference` require **at least one bound scenario** on `ruleId` (else `400` / `375 SCENARIO_NOT_BOUND`).
- If `userId` is passed, the user must belong to the same `applicationId` as `ruleId`.
- `startConference` picks video vs audio servers according to `rule.videoConference`.
- `getCallHistory.callSessionHistoryId` is a **string** query parameter (`"<id>"`).
