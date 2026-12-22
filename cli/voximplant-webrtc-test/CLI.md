---
schemaVersion: 1
title: Voximplant WebRTC Call Tester
description: Tests inbound and outbound Voximplant WebRTC calls, checks audio, and verifies VoxEngine session logs.
command: voximplant-test
skills:
  - skill://cli/voximplant-webrtc-testing/SKILL.md
---

# Voximplant WebRTC Call Tester

Cross-platform CLI and TypeScript library. The command starts the official `@voximplant/websdk` v5 inside Chromium through `playwright-core` and either checks the local environment without a call or places a live WebRTC call.

This card holds what `--help` does not: installation, defaults, credentials, result semantics, exit codes, and caveats. For the flags of a subcommand, run `<launcher> <subcommand> --help`.

## How the agent chooses an action

1. Select the launcher in the order given below: PATH, then pinned `npx`, then a local checkout.
2. Before a live call, check browser and media with `doctor --json`; use `doctor --mic --json` for live microphone input. Choose the command for the goal: `doctor` checks the environment, `devices` lists audio devices, `setup` installs a missing browser (see its conditions below), `call` dials out, `listen` answers inbound, and `verify` checks a known finished session. These are all the supported subcommands.
3. Use the matching scenario and check the JSON and exit code against the requested result: connection, media, recordings, or history and log.

## Selecting the launcher

The package `@voximplant/test-client` provides the `voximplant-test` binary and is published on the public npm registry (`https://registry.npmjs.org/`). Take the first launcher that works and use it for every command below, including the version and help checks.

1. **PATH.** `command -v voximplant-test` (POSIX) or `Get-Command voximplant-test` (PowerShell). If found, the launcher is `voximplant-test`.
2. **Pinned `npx`.** Read the current version with `npm view @voximplant/test-client version`; this reads registry metadata only and installs nothing. The launcher is then `npx --yes @voximplant/test-client@<version>`. Pin the version so every command runs the same copy. The first run downloads the package and its npm dependencies (including `playwright-core`) into the npx cache, but no browser. Skip this step if the host cannot reach the registry or the user does not want packages installed.
3. **Local client checkout.** If it already has `dist/cli.js`, the launcher is `node <checkout>/dist/cli.js`. Compare the checkout's `package.json` version with the registry version: when the checkout is older, prefer step 2 unless the user asked for the checkout. If the sources are not built, use Node.js 20+ and run `COREPACK_ENABLE_DOWNLOAD_PROMPT=0 corepack yarn install`, then `corepack yarn build`. This downloads the Yarn version named in `packageManager` and all npm dependencies; without the variable, corepack waits silently for a `[Y/n]` answer on first use.
4. If none of these works, report which step failed instead of guessing another package or release.

Do not run `npx` just to check whether the CLI is installed: it is a launcher, not a probe.

With the chosen launcher, run `--version`, `--help`, and the selected subcommand's `--help` without `--json`; with `--json` their text goes to stderr and is not JSON.

Run each CLI command as one plain command. Do not pipe it through `tail`, `head`, or similar filters: a pipe hides interactive prompts and replaces the exit code. Redirect `--json` stdout to a file and parse it in a separate step; progress goes to stderr.

## Environment requirements

- Node.js 20 or newer.
- An explicit browser path (`--browser-path` or `VOX_BROWSER_PATH`) overrides discovery. Otherwise the CLI tries Chrome, Edge, then installed Playwright Chromium.
- `--mic` needs a microphone, speakers, and OS permission.

## Subcommand notes

- `doctor` does not log in to Web SDK, does not check the user password, and does not install Chromium. With a service-account path it checks that the JSON has `account_id`, `key_id`, and `private_key`, without printing them.
- `devices` requests microphone access if needed so device labels appear.
- `setup` downloads Playwright Chromium. Run it only if `doctor` returned `error.code: BROWSER_NOT_FOUND` and Chrome/Edge are absent, then repeat `doctor`. If an installed browser fails to launch, inspect the launch details instead. A repeated run is safe.
- `verify` always needs a service account. Without `--from-utc`/`--to-utc` it searches `[now - 1h, now + 5m]`. It needs a known `--session-id` or `--trace-id`; it is not a listing command.

## `call` and `listen`: defaults and constraints

| Flag | Default or constraint |
|---|---|
| `--duration-ms` | `15000`, or `120000` with `--mic`. `0` disables auto hang-up |
| `--timeout-ms` | `call`: `45000`, or `150000` with `--mic`; `listen`: `30000`. `0` disables it. If not set explicitly, it is cleared after `Connected` for `listen` and for `--duration-ms 0` |
| `--dtmf-delay-ms` | `1500`, measured from `Connected`. Digits: `0-9`, `*`, `#`, `A-D` |
| `--answer-delay-ms` (`listen`) | `250` |
| `--log-wait-ms` | `15000`. `--wait-log` requires a service account |
| `--headed` / `--headless` | Headless by default, headed with `--mic`. Mutually exclusive |
| `--audio-in` | Uncompressed `.wav`, non-empty. Compressed formats yield code `2` / `INVALID_WAV`. Plays once (Chromium `%noloop`), then the fake mic is silent. Without it the fake mic sends a synthetic signal |
| `--mic-device`, `--speaker-device`, `--mic-out` | Only with `--mic`, otherwise code `2` / `MIC_ONLY_OPTION` |
| `--custom-data` | If omitted, the CLI generates `vxtest_<8 hex>`; the value is returned as `traceId` |
| `--header` | Name `X-` plus ASCII letters, digits, hyphen; each header and their sum at most 200 UTF-8 bytes |

`--mic` or `--duration-ms 0` enables hang-up by Enter or `q` when stdin is a TTY; the headed HUD has a Hang Up button.

## Credentials

Two different secrets. Pass only a path or the fact that a variable is set, never a password or key contents.

1. **Web SDK user**, for `call` and `listen`: FQDN `user@application.account.voximplant.com` or `user` + `app` + `account`, the password, and node `NODE_1` … `NODE_13` (not part of the FQDN). Environment: `VOX_FQDN`, `VOX_USER`, `VOX_APP`, `VOX_ACCOUNT`, `VOX_PASSWORD`, `VOX_NODE`.
2. **Platform service account**, for `verify` and `--wait-log`: a path to JSON with `account_id`, `key_id`, `private_key`, from `--credentials` or `VOXIMPLANT_CREDENTIALS`. This is not the MCP server USER JWT. If an external scenario is started through Platform API, the `platform` skill rules apply: a fresh `vox-jwt sign` before every call, without reading the key file.

Priority: CLI flags, then environment variables, then `./.voximplant-test.json`, then `~/.voximplant-test/config.json`. The profile is selected with `--profile` or `VOX_PROFILE`.

## User scenarios

- **Outbound call:** `call --to <target> --json`. For an application scenario, `<target>` is usually the `rulePattern` of the bound rule.
- **DTMF / IVR:** add `--dtmf "1#"`; raise `--dtmf-delay-ms` if the menu needs time.
- **Trace a call:** `--custom-data` becomes `traceId`. Keep the `sessionId` and `traceId` from the call JSON for a later `verify`.
- **Recordings:** `--audio-out remote.wav` for remote audio, `--mic --mic-out local.wav` for the local microphone. Local recordings do not need a service account.
- **Speech recognition (ASR) or Voice AI:** prepare an uncompressed `.wav` with speech in the scenario's language and a pause after each phrase so the recognizer can return a final result. Run `call --to <target> --audio-in speech.wav --audio-out reply.wav --wait-log --json` with `--duration-ms` long enough for the speech and the bot reply. Recognition results appear in the log only if the scenario writes them (for example with `Logger.write`); mind the log size limit below.
- **Live microphone:** `doctor --mic --json`, then `call --to <target> --mic --json`; pick devices from `devices --json`. With `--duration-ms 0` the call lasts until hang-up through the HUD, TTY, or the remote side.
- **Inbound `listen`:** start `listen --json` before any external trigger and keep it running. `listen` does not start a scenario. The stderr line `Listening for incoming call as <fqdn> on <node>...` comes just before registration: a progress cue, not a readiness guarantee. The `Listening` event reaches stdout JSON only after the process ends. The CLI exposes no confirmed live readiness signal.
- **Finished session:** `verify --session-id <id> --json`, or `verify --trace-id <trace> --json` if only the trace is known. Skip it if `--wait-log` already confirmed what you needed.

There is no `status`, `history`, or `list-runs` command. Use OS tools for live `call`/`listen` processes.

## Output, processes, and side effects

`call` and `listen` start Chromium and a local HTTP server on `127.0.0.1`, log in, and dial or answer a real call. On completion, `SIGINT`, or `SIGTERM` they hang up and close the browser and server.

Exit `0` means no failure was detected. For `call`/`listen` it confirms `Connected`, no timeout, and no detected fatal error. It does not prove audible media, saved recordings, or a VoxEngine log. Check separately:

- Media: `media.remoteAudioDetected`, `media.peakRms`, `media.activeAudioMs`, and `MediaEstablished` in `events`.
- Local recordings: `media.audioOutPath` / `media.micOutPath` (set only if the file was saved) and the files themselves. `history.recordUrls` refers to platform recordings.
- History and log: `history` is `null` when history was not checked. Even with `--wait-log`, `history.found` can be `false` on exit `0`. Check `found`, then `logFileUrl`, `logTail`, `logErrors`, and `warnings`. A URL alone does not confirm that the log was retrieved.
- Log size: `logTail` holds only the last 32 KiB of the session log, while `logErrors` is parsed from the whole log. `logFileUrl` requires authorization, so a plain download returns `401`, and the CLI has no option to save the full log. If the lines you need are not in `logTail`, report that the log was truncated instead of treating them as absent.
- `verify` exit `0` means the session was found and no fatal scenario error was detected; it does not guarantee the log was available.

## Errors and timeouts

- Code `1`: call, login, scenario, or verification error (for example `CALL_FAILED`, `AUTH_OR_CONNECT_FAILED`, `CALL_NOT_CONNECTED`, `SCENARIO_RUNTIME_ERROR`, `SESSION_NOT_FOUND`).
- Code `2`: invalid input or config: incompatible flags, bad WAV, missing `--to`, incomplete FQDN, empty password, invalid node, missing service account for history, missing `verify` identifier. From `doctor`: Node.js too old or an invalid service-account file while the other checks passed.
- Code `3`: browser or media environment failure. Check `error.code` and the failed `doctor` checks: use `setup` only for the missing-browser case, fix a bad browser path (`BROWSER_PATH_NOT_FOUND`), or resolve fake-media and microphone errors on the host. Microphone denial needs OS permission, not a repeated call.
- Code `4`: `--timeout-ms` expired. For `listen`, check whether the inbound call arrived in time and targeted the listener's Web SDK user.

## What to read next

- Agent procedure: `skill://cli/voximplant-webrtc-testing/SKILL.md`
- Application and user setup: `skill://voice/app-setup/SKILL.md`, `skill://voice/verification-wiring/SKILL.md`
- Platform API calls: `skill://platform/SKILL.md`
