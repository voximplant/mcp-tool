# Users (`/v2/users`)

Every user belongs to exactly one `applicationId`. `userName` is unique within `applicationId`.

## Operations

- `getUsers` (`GET /v2/users`) — `200` paginated list (always includes `totalCount`).
- `addUser` (`POST /v2/users`) — `200 { userId }`.
- `setUserInfo` (`PATCH /v2/users`) — `204`.
- `delUser` (`DELETE /v2/users`) — `204` (`userId: int32[]`, non-empty, unique).
- `sendSMS` (`POST /v2/users/send-sms`) — `204`.
- `transferMoneyBetweenAccountAndUsers` (`POST /v2/users/transfer-money`) — `204`.

## Constraints and quirks

- **`getUsers` locator:** requires at least one of `userId`, `applicationId`, or `applicationName`.
- **`getUsers` output modes:** `briefOutput=true` (only `userId`) and `mediumOutput=true` (only `userId`, `userName`, `userDisplayName`) suppress `skills`, `acdQueues`, `deleted`, balances, and `acdStatus`.
- **`getUsers.orderBy`:** `userId | userName | userDisplayName` (ASC only; default `userName`).
- **`addUser` limits:** `userPassword` 6–256 chars, `userDisplayName` <= 256, `userCustomData` <= 8192; `userActive` and `parentAccounting` default to `true`.
- **`transferMoneyBetweenAccountAndUsers`:** `amount != 0` (`> 0` account→user, `< 0` refund, truncated down to 5 decimals). Requires user `parentAccounting == false` (else `422` / `573 USER_WITHOUT_SEPARATE_BILLING_ACCOUNT`).
- **`sendSMS`:** literal `"user_mobile_phone"` in `fromNumber` or `toNumber` substitutes `user.mobilePhone` for the given `userId`.
