# WAB Numbers (`/v2/wab-numbers`)

Primary key within an account: `wabPhoneNumber` (valid phone number with detectable ISO country).

## Operations

- `getWabPhoneNumbers` (`GET /v2/wab-numbers`) — `200` paginated list (always includes `totalCount`).
- `addWabPhoneNumber` (`POST /v2/wab-numbers`) — `204`.
- `setWabPhoneNumberInfo` (`PATCH /v2/wab-numbers`) — `204`.
- `deleteWabPhoneNumber` (`DELETE /v2/wab-numbers`) — `204`.

## Constraints and quirks

- **`getWabPhoneNumbers` max `limit` is `100`** (unlike `1000` on other list endpoints).
- `voicePassword` <= 100 chars; passing `""` on `setWabPhoneNumberInfo` is rejected. `description` <= 200 chars.
- On `addWabPhoneNumber`, if both `applicationId` and `ruleId` are passed, `ruleId` must belong to `applicationId`; if only `ruleId` is passed, `applicationId` is inferred.
- On `setWabPhoneNumberInfo`, changing `applicationId` without passing `ruleId` automatically clears `ruleId = null`.
