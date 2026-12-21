# Applications (`/v2/applications`)

## Operations

- `getApplications` (`GET /v2/applications`) — `200` paginated list (always includes `totalCount`).
- `addApplication` (`POST /v2/applications`) — `200` `AddApplicationResponse`.
- `setApplicationInfo` (`PATCH /v2/applications`) — `200` `SetApplicationInfoResponse`.
- `delApplication` (`DELETE /v2/applications`) — `204`.

## Constraints and quirks

- **`applicationName`:** on `addApplication` / `setApplicationInfo`, pass a short name without `.` (`^[^.]+$`). PlatformAPI expands it to `<name>.<account>.voximplant.com` and enforces total length <= 63 and node-wide uniqueness. On `getApplications`, `applicationName` acts as a substring filter.
- **`withRules`:** if omitted on `getApplications`, it inherits `withScenarios` (which defaults to `false`).
- **`showDeleted`:** defaults to `false`; when `true`, adds `deleted` to items.
- **`delApplication`:** strictly `oneOf` — non-empty `applicationId: int32[]` XOR `allApplications: true`. Never pass `allApplications: false`.
- Deleting an application cascades to its users, rules, app-scoped scenarios, and secrets (see `resources/reference/cascades.md`).
