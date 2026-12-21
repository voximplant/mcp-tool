# A2P SMS history

`GET /v2/history/a2p-sms` (`getA2PSmsHistory`) returns one page of A2P SMS history.

## Query

All filters are optional.

| Field | Meaning |
| --- | --- |
| `fromDate` | Start of the range. When omitted, the start of the day one month before today |
| `toDate` | End of the range. When omitted, there is no upper bound |
| `sourceNumber` | Sender |
| `destinationNumber` | Recipient |
| `deliveryStatus` | Delivery status code (`int32`) |
| `messageId` | One message (`string`) |
| `descOrder` | `true` for descending order, `false` for ascending. Default `true` |
| `limit`, `offset` | Page window. Defaults are `20` and `0` |

`fromDate` and `toDate` are RFC 3339 UTC without fractional seconds: `2026-08-01T00:00:00Z` or `2026-08-01T00:00:00+00:00`. When both are set, `toDate` must be strictly later than `fromDate`.

## Response

The body has `data` and `pagination`. `pagination.count` is the length of `data`. `pagination.totalCount` is the size of the full match.

Each item includes `messageId`, `sourceNumber`, `destinationNumber`, `fragments`, `statusId`, and `deliveryStatus`.

These fields appear only when they have a value: `cost`, `errorMessage`, `processingDate`, `deliveredAt`, `transactionId`, `text`. `deliveredAt` is omitted when the message was not delivered.

`processingDate` and `deliveredAt` are UTC timestamps with second precision and a `Z` suffix, for example `2026-08-01T00:00:00Z`.
