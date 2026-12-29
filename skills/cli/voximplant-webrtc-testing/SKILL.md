---
name: voximplant-webrtc-testing
description: >-
  Runs local voximplant-test discovery, environment checks, outbound or inbound
  WebRTC calls, scripted voice conversations with local speech synthesis and
  recognition, and session verification. Use when testing a Voximplant scenario,
  IVR, Voice AI bot, multi-turn dialog, bot transcript, listen/callUser flow,
  doctor/devices/setup, or verify by session id.
---

# Voximplant WebRTC testing

Run `voximplant-test` locally on the execution host.

## 1. Load the command reference

1. Load the card `voximplant-webrtc-test` as `skill://cli/catalog/SKILL.md` describes.
2. If no card is available, try `cli/voximplant-webrtc-test/CLI.md` in a local catalog checkout, then the installed CLI's help. Use a known flag or report the missing prerequisite instead of guessing.

## 2. Select the local launcher

Follow the card's "Selecting the launcher" section; in short:

1. PATH: `command -v voximplant-test` (POSIX) or `Get-Command voximplant-test` (PowerShell). If found, use `voximplant-test`.
2. Otherwise use the public npm package: read the version with `npm view @voximplant/test-client version`, then use `npx --yes @voximplant/test-client@<version>` for every command. Skip this if the host cannot reach the registry or the user does not want packages installed.
3. Otherwise use a local client checkout: `node <checkout>/dist/cli.js` if built and not older than the registry version; to build, run `COREPACK_ENABLE_DOWNLOAD_PROMPT=0 corepack yarn install`, then `corepack yarn build`.
4. If none works, report which step failed rather than guessing a package or release.

Do not run `npx` only to check whether the CLI is installed. With the chosen launcher run `--version`, `--help`, and the selected subcommand's `--help` without `--json`. Use the same launcher below; the examples give only the arguments.

Run each CLI command as one plain command, without `| tail`, `| head`, or other filters that hide prompts and the exit code. Redirect `--json` stdout to a file and parse it in a separate step.

## 3. Run the requested check

- For diagnostics or before a WebRTC call, run `doctor --json` (`doctor --mic --json` for a live mic, `doctor --mediapipe --json` for `--say`, `--transcribe`, `--classify-audio`, or a script). Run `setup --json` only if `doctor` returned `error.code: BROWSER_NOT_FOUND` and Chrome/Edge are absent, then rerun the same `doctor` check. For audio inventory or before selecting a specific mic or speaker, run `devices --json`.
- For outbound, use `call --to <target> --json` with options for the requested audio or IVR flow. For inbound, start `listen --json` and keep it running before launching any external trigger (see below). Use the configured Web SDK user for either; use a service-account JSON path for `--wait-log` or `verify`. Do not print passwords or key contents.
- For a finished session, run `verify --session-id <id> --json` or `verify --trace-id <trace> --json`; it is not a listing command and needs a known identifier.

### Voice AI and speech

Choose how the client speaks:

- A conversation with several turns or checks of the bot's replies: a voice script in a file, `--script <file.json>`.
- One phrase: `--say "<text>"`, with `--transcribe` to get the reply as text.
- An exact recording, or a language the synthesis models do not support: `--audio-in <file.wav>`.
- A person talks to the bot: `--mic`.

The first two need downloaded models. `doctor --mediapipe` exits `0` even without them, so check `mediapipe.cachedModels`. If a model is missing, tell the user its size from the card and get consent, then run `setup --skip-browser --models <list> --json`. Take the step format, model names, and limits from the card's "Local speech features" section.

### Inbound trigger

`listen` does not launch a scenario. If an external trigger is needed, use the stderr `Listening for incoming call as …` line only as a progress cue before triggering while the listener is still running. It precedes registration and can race; the final JSON `Listening` event is too late to use as a live signal. If the task requires confirmed readiness before triggering, report that this CLI does not expose it.

For Platform API `startScenarios`, follow `skill://platform/SKILL.md`: sign a fresh USER JWT with `vox-jwt sign` immediately before each Platform API call. Do not read credential files. Consult `skill://voice/app-setup/SKILL.md` and `skill://voice/verification-wiring/SKILL.md` if the test also needs application or call routing setup.

## 4. Check the result

Parse stdout JSON and the exit code together; read progress from stderr. For calls, exit `0` confirms a connection without a detected failure, not audible media, a saved WAV, or a fetched log. Check the evidence requested: `turns` for a script, `media.transcript` for recognition (an empty transcript alone does not prove the bot was silent), media metrics, returned recording paths and the files, or `history.found` and the log result. `history.logTail` is only the last 32 KiB of the log: if the lines you need (for example ASR results) are not there, say the log was truncated rather than that they are missing. If history or the log is still unavailable, use `verify` later with the returned `sessionId` or `traceId` when available. Report what was confirmed and any missing evidence.
