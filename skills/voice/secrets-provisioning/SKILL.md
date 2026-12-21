---
name: secrets-provisioning
description: >-
  Ensures application secrets exist before deploying or running a scenario that
  calls VoxEngine.getSecretValue. Use when a plan needs API keys, actions.required,
  missing secret names, or getSecretValue in scenario code.
---

# Application secrets before scenario run

Secrets are **application-scoped**. Scenario code must call `VoxEngine.getSecretValue` with a **name** that already
exists on the app; never hard-code secret values in the script.

## Workflow

1. **Resolve the application** with `getApplications` (or use `applicationId` / `applicationName` from the plan). Follow
   `app-setup` (`skills/voice/app-setup/SKILL.md`) if the app does not exist yet.
2. **List metadata:** `getSecrets` with that `applicationId` or `applicationName` (values are not returned).
3. **Compare** required names (from the user request, solution template, or planned scenario) with `secretName` entries
   already on the app.
4. **Create missing names:** `addSecret` per missing name (`secretName` + `secretValue` + `applicationId`). Use
   `setSecretInfo` only to change metadata, not the value, after creation.
5. **Confirm** with `getSecretValue` only when you must verify a single name; prefer `getSecrets` for inventory during
   planning.
6. **Pause vs continue:** If the operator must supply values out-of-band, stop after reporting `applicationName` and the
   missing `secretName` list; resume platform work after secrets exist (VibeVoxing: next user message, not a special
   “ready” frame).

## Naming

- `secretName`: `^[A-Za-z][A-Za-z0-9_]{0,63}$` (e.g. `scenario_api_key`, `openai_api_key`).
- One logical provider key per name; split env-specific names when templates require it.

## References

- Open [references/voxengine-vs-platform.md](references/voxengine-vs-platform.md) for what belongs in Platform secrets
  vs temporary user passwords.