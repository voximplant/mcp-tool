---
name: entity-naming
description: >-
  Generates consistent Platform entity names for a conversation-scoped pipeline
  (application, rule, scenario, user). Use when VibeVoxing or Planning Mode
  creates entities, fills Create* fields, or must keep names within API length limits.
---

# Pipeline entity names (VibeVoxing ADR 023)

Use this pattern when the agent performs creates on behalf of a single conversation or plan, not for arbitrary
human-chosen marketing names.

## Name format

```text
{entityType}-{conversationId}-{counter}
```

- `entityType`: `application`, `rule`, `scenario`, or `user`.
- `conversationId`: 16 lowercase hex characters (stable for the whole conversation).
- `counter`: decimal integer from `1` upward, **no zero-padding**, **per entity type** (application sequence is
  independent of rule sequence).

Example conversation `a1b2c3d4e5f67890`: first application `application-a1b2c3d4e5f67890-1`, first rule
`rule-a1b2c3d4e5f67890-1`, first scenario `scenario-a1b2c3d4e5f67890-1`.

## Map names to Platform API fields

| Create intent         | Set on the API                                                                                                |
|-----------------------|---------------------------------------------------------------------------------------------------------------|
| Application           | `applicationName` = generated name                                                                            |
| Rule                  | `ruleName` and `rulePattern` = **the same string** as the generated rule name                                 |
| Scenario (app-scoped) | `scenarioName` = generated name; `applicationId` = target app                                                 |
| User                  | `userName` and `userDisplayName` = generated name; temporary password from run config (not a platform secret) |

Counters stop at `999` per type. Do not reuse a name after it was allocated in the same conversation (gaps are allowed).

## References

- Open [references/length-and-validation.md](references/length-and-validation.md) for field length limits and why
  `conversationId` is 16 hex chars.