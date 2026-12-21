---
name: app-setup
description: >-
  Creates and wires a Voximplant application with scenarios, routing rules,
  users, secrets, or key-value items, then starts a media session or conference.
  Use when setting up an app, binding scenarios to rules, or starting calls/conferences.
---

# Application setup and execution

Follow this dependency order when provisioning or running an application:

1. **Create or locate the application:** call `addApplication(applicationName)` (short name without `.`) →
   `applicationId`, or find an existing one with `getApplications`.
2. **Create or locate scenario(s):** call `addScenario(scenarioName, scenarioScript, applicationId?)` → `scenarioId`.
   Omit `applicationId` for an account-wide scenario, or set it for an app-scoped scenario.
3. **Create a routing rule and bind scenarios:** call
   `addRule(applicationId, ruleName, rulePattern, videoConference?, scenarioId?)` → `ruleId`. Use
   `bindOrUnbindScenarios(ruleId, scenarioId: [id1, id2], bind: true)` for multi-scenario binding or ordering.
4. **Optional app resources:** `addUser` (set `parentAccounting: false` if separate balance is needed), secrets via
   `addSecret` when scenarios call `getSecretValue` (see `secrets-provisioning` in this folder), `setKeyValueItem`
   (strictly one of `ttl` or `expiresAt`).
5. **Start execution:** call `startScenarios(ruleId, userId?, scriptCustomData?)` or
   `startConference(conferenceName, ruleId, userId?, scriptCustomData?)` → `callSessionHistoryId`.
6. **Verify execution:** call `getCallHistory(callSessionHistoryId: "<id>", withCalls: true, withRecords: true)`.

## References

- Open [references/rules-and-scenarios.md](references/rules-and-scenarios.md) for scenario scope rules, positioning
  flags, `addRule.scenarioId` string format, and `startScenarios` / `startConference` preconditions.
