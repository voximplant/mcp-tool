---
name: verification-wiring
description: >-
  Wires rules, scenarios, and users so automated softphone verification can place
  or answer a call leg. Use when testing inbound CallAlerting, outbound StartScenarios,
  verification user, or rulePattern as dial destination.
---

# Verification wiring (softphone / ADR 012)

After `app-setup` creates the graph, verification needs a **callable destination** and usually a **dedicated user** on
the same application.

## 1. Rule as dial destination

Set `ruleName` and `rulePattern` to the **same** pipeline name (see `entity-naming` skill). The verification client
dials that pattern as the destination inside the platform (not a purchased PSTN number in MVP flows).

## 2. Verification user

When the plan creates an application or scenario but no explicit user, allocate one user on that application (pipeline
name `user-<conversationId>-N`). That user is the **verification user**: temporary password from run config, used for
Web SDK `signIn` during verify.

If the plan already includes a user, do not add a second verification user.

## 3. Bind scenarios

Pair new scenarios to rules per plan (single open rule → bind the new scenario). `startScenarios` / softphone `call`
require at least one bound scenario (`SCENARIO_NOT_BOUND` otherwise).

## 4. Launch mode

| Mode                        | Scenario entry                                        | Who moves first                                       |
|-----------------------------|-------------------------------------------------------|-------------------------------------------------------|
| Inbound (`inbound_call`)    | `AppEvents.CallAlerting`                              | Softphone `call` to `rulePattern`                     |
| Outbound (`no_inbound_leg`) | `AppEvents.Started` + `callUser` to verification user | `startScenarios` on the rule, then softphone `answer` |

Optional: `getCallHistory` with `callSessionHistoryId` from `startScenarios` to confirm legs and logs after the call.

## References

- Open [references/attach-order.md](references/attach-order.md) for create/delete ordering aligned with VibeVoxing rank
  map (ADR 019).