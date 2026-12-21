# Length limits for pipeline names

Longest names this generator emits use counter `999` and 16-char `conversationId`:

| API field         | Typical constraint         | Longest generated example             |
|-------------------|----------------------------|---------------------------------------|
| `applicationName` | `[a-z][a-z0-9-]{1,64}`     | `application-<16 hex>-999` (32 chars) |
| `userName`        | `[a-z0-9][a-z0-9_-]{2,49}` | `user-<16 hex>-999` (25 chars)        |
| `ruleName`        | length < 100               | `rule-<16 hex>-999` (25 chars)        |
| `rulePattern`     | large upper bound          | same as `ruleName`                    |
| `scenarioName`    | length < 30                | `scenario-<16 hex>-999` (29 chars)    |

`rulePattern` is a regular expression. Pipeline names use only `[a-z0-9-]`, so the pattern is a literal destination
string (hyphen is literal outside a character class).

Do not embed `conversationId` in scenario source, `scriptCustomData`, or user custom data; management identity lives
only in these generated names.