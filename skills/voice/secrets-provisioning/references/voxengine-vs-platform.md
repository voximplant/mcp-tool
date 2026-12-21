# Platform secrets vs other credentials

| Kind                                     | Where it lives                                            | Agent action                                                       |
|------------------------------------------|-----------------------------------------------------------|--------------------------------------------------------------------|
| Provider / API keys for `getSecretValue` | Platform `addSecret` on the application                   | Provision before generate or verify; names only in scenario source |
| SoftPhone / Web SDK user password        | `addUser` `userPassword` (temporary, rotated by operator) | Not stored as `addSecret`; may appear in verification summaries    |
| JWT for Management API                   | MCP `Authorization: Bearer` header                        | Never copy into scenario or secrets                                |

Vendor secret **values** must not appear in chat transcripts, action summaries, or websocket payloads—only secret
**names** and application scope.

When Grok chose “use existing secret” and `getSecrets` already lists a matching name, skip `addSecret` and pass that
name into the generation instruction for `getSecretValue`.