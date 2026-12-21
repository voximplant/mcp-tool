# Cascading Delete & Unbind Behavior

Before deleting or deactivating resources, account for backend side effects:

| Operation | Deleted / deactivated | Unbound (kept) | Preserved |
| --- | --- | --- | --- |
| `delApplication` | Soft-deletes application (`deleted = true`); **deletes** all its `Users` (clearing OAuth/push tokens), `Rules` and `dialplan_scenarios` links, app-scoped `Scenarios` (`domain_id = applicationId`), `Secrets`, and SmartQueue queues/skills | `PhoneNumbers`, `WabNumbers`, SIP registrations, ACD queues | Account-wide `Scenarios` (`applicationId == null`) |
| `delRule` | Deletes rule and `dialplan_scenarios` links | Sets `ruleId = null` on bound `PhoneNumbers`, `WabNumbers`, and SIP registrations | `applicationId` bindings and `Scenarios` |
| `delScenario` | Deletes scenario and removes it from all rules | — | Rules and applications |
| `deactivatePhoneNumber` | Initiates deactivation / subscription cancellation (affects billing and number availability) | — | Historical transactions and call records |
| `deleteRecordingFiles` | Deletes call recording and associated transcription | — | Call session history metadata |
