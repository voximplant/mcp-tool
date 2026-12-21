# Platform create order (verification-safe)

When executing a full turn through MCP tools, prefer this order (matches VibeVoxing Agent Mode ranks):

1. `addApplication` (at most one new app per turn when policy requires)
2. `addRule` on target application
3. `addScenario` (script body) on target application
4. `bindOrUnbindScenarios` — attach new scenarios to rules; detach before delete when replacing
5. `addUser` on target application (includes verification user when needed)
6. Deletes last: unbind → `delScenario` / `delUser` / `delRule` / `delApplication` for entities marked delete

Search (`getApplications`, `getRules`, `getScenarios`, `getUsers`, `getSecrets`) can run before creates to reconcile
inventory.

**Verification phase** (after scenario is deployed): `startScenarios` when launch is outbound; inbound uses softphone
`call` only. Then `getCallHistory` if you need session proof before declaring success.

Do not buy or bind phone numbers for MVP-style verification unless the user explicitly asked for PSTN routing.