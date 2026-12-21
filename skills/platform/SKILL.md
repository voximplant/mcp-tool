---
name: platform
description: >-
  Calls a Platform API v2 tool from this MCP server: picks the operation,
  fills arguments from its schema, and sets Authorization to a Bearer JWT.
  Use when invoking a platform tool, a v2 method, or an Authorization header.
---

# Platform

Each tool is one Platform API v2 operation (`operationId`). Tool arguments match that operation's schema.

1. Pick the `/v2/**` tool that matches the task; avoid legacy `/platform_api/**` when a v2 tool exists.
2. Never guess resource IDs — discover them with the corresponding `get*` tool (`resources/reference/entity-map.md`).
3. Send only schema-declared fields in camelCase with exact JSON types (no scalar coercion, no duplicate array items).
4. Set `Authorization: Bearer <jwt>` using a fresh USER JWT (`vox-jwt sign`) immediately before every call.
5. Keep `account_id` and `session_id` out of tool arguments.
6. Expect `200 OK` JSON on reads/creates and `204 No Content` on most `PATCH`/`DELETE` and action endpoints.

## References

- Open [references/auth-and-headers.md](references/auth-and-headers.md) when troubleshooting `Authorization`, JWT TTL, SID sessions, or `200` vs `204` status codes.
- Open [references/type-quirks.md](references/type-quirks.md) before passing `scenarioId`, history ID filters, list query params, or `oneOf`/`anyOf` locators.
- For list responses (`limit`, `offset`, `count`, `totalCount`), use the `pagination` skill (`skills/lists/pagination/SKILL.md`).
