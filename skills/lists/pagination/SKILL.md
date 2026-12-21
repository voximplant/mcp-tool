---
name: pagination
description: >-
  Reads Platform API v2 list pages: limit, offset, count, and totalCount.
  Use when calling a list tool, key-value, withTotalCount, or whenever the
  response contains pagination.
---

# Pagination

The request selects the page. The response describes it in `pagination`.

1. Send `limit` and `offset`. Defaults are `20` and `0`. Allowed `limit` is `1..1000` inclusive (**exception: `getWabPhoneNumbers` allows `1..100` only**).
2. `pagination.count` is the number of elements in `data` on this page (`0` on an empty page).
3. `pagination.totalCount` is the full match count across all pages; it is omitted (not `null`) when not computed.
4. `limit` and `offset` in the response echo the requested window.

For the next page, set `offset = offset + limit`. Stop when `count == 0`, `count < limit`, or (when `totalCount` is present) `offset + count >= totalCount`.

## References

- Open [references/page-fields.md](references/page-fields.md) to check which endpoints include `totalCount`, default sorting (`descOrder` / `orderBy`), and non-paginated list schemas.
