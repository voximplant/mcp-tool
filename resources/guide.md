# Platform API v2

Clients call `/v2/**`. Paths are kebab-case. Path parameters, query parameters, JSON fields, and `operationId` are camelCase. Schema names are PascalCase.

## Access

Send one header: `Authorization: Bearer <jwt>` (or `Authorization: SID {account_id}/{session_id}`). `X-Api-Key` is not supported on `/v2/**`. The MCP server forwards the header and does not mint tokens — sign a fresh USER JWT (TTL <= 30 s) before every call. Keep `account_id` and `session_id` out of tool arguments.

## Public vs full OpenAPI

Public `/v2/**` (`/v3/api-docs/public`) exposes 9 domains: Applications, Users, Rules, Scenarios, Secrets, Key Value, Phone Numbers, WAB Numbers, and History. `Avatar`, `CallList`, and `/v2/phone-numbers/reports/awaiting-business-configuration` exist only in `/v3/api-docs/full`.

## Resource index

- **Cross-API reference:**
  - `resources/reference/entity-map.md` — `Account`-rooted entity graph and cross-API ID discovery matrix.
  - `resources/reference/cascades.md` — cascading delete and unbind behavior.
- **Domain references:**
  - `resources/domains/applications.md`
  - `resources/domains/users.md`
  - `resources/domains/rules-and-scenarios.md`
  - `resources/domains/secrets-and-kv.md`
  - `resources/domains/phone-numbers.md`
  - `resources/domains/wab-numbers.md`
  - `resources/domains/history/overview.md`
  - `resources/domains/history/a2p-sms.md`

## Errors and time

Error responses contain `error`, `errors[]` (`msg`, `code`, `fieldName`), `timestamp`, and `traceId` (mirrored in `X-Trace-Id`). The service time zone is UTC.
