# Secrets (`/v2/secrets`) & Key Value (`/v2/key-value`)

## Secrets

In public v2, secrets are always scoped to an `applicationId`.

- `getSecrets` (`GET /v2/secrets`) — requires `applicationId` or `applicationName`. Returns metadata only (no `secretValue`).
- `getSecretValue` (`GET /v2/secrets/value`) — requires (`applicationId` or `applicationName`) **AND** (`secretId` or `secretName`).
- `addSecret` (`POST /v2/secrets`) — `200 { secretId }`.
- `setSecretInfo` (`PATCH /v2/secrets`) — `204` (`applicationId`, `secretId`, + >= 1 changeable field).
- `delSecret` (`DELETE /v2/secrets`) — `204` (`applicationId`, `secretIds: int64[]`).
- Limits: `secretName` `^[A-Za-z][A-Za-z0-9_]{0,63}$`; `secretValue` 1–8192 chars; `description` <= 200 chars.

## Key Value

Composite primary key: `(applicationId: int32, key: string)`.

- `getKeyValueItem` (`GET /v2/key-value/item`) — `200 KeyValueItem` or `404` when absent.
- `setKeyValueItem` (`POST /v2/key-value/item`) — `200 KeyValueItem`; strictly `oneOf` (`ttl: 1..7776000` XOR `expiresAt` future UTC <= 90 days).
- `delKeyValueItem` (`DELETE /v2/key-value/item`) — `204`.
- `getKeyValueItems` (`GET /v2/key-value/items`) — requires `applicationId` and **`key` (prefix)**; no `totalCount`.
- `getKeyValueKeys` (`GET /v2/key-value/keys`) — requires `applicationId`, optional `key` (prefix; omit for all keys); no `totalCount`.
- Limits: `key` 1–200 chars (`^[a-zA-Z0-9а-яА-ЯёЁ_\-:;.#+]+$`); `value` 1–2000 chars.
