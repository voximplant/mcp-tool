# Phone & WAB number binding matrix

## Phone numbers (`PATCH /v2/phone-numbers/binding`)

| Desired state | `bind` | `applicationId` | `ruleId` | Result |
| --- | --- | --- | --- | --- |
| Bind to app + rule | `true` | required | required (must belong to `applicationId`) | `applicationId` and `ruleId` both set |
| Bind to app only / **unbind rule only** | `true` | required | **omit** | `applicationId` set, `ruleId` reset to `null` |
| Unbind from both app and rule | `false` | required (by v2 schema) | optional | `applicationId = null`, `ruleId = null` |

Always supply `phoneIds` or `phoneNumbers` (`anyOf`, unique elements).

## WAB numbers (`POST` / `PATCH /v2/wab-numbers`)

- `addWabPhoneNumber`: if both `applicationId` and `ruleId` are passed, `ruleId` must belong to `applicationId`. If only `ruleId` is passed, `applicationId` is resolved automatically.
- `setWabPhoneNumberInfo`: changing `applicationId` **without** passing `ruleId` automatically resets `ruleId = null`. Passing `voicePassword: ""` is rejected.
