# Catalog for the MCP server

This repository is a file tree that the MCP server reads from a GitHub branch. The branch is set by `vox.github.branch` in `vox-mcp-server`. Catalog content lives in four root directories: `skills/`, `rules/`, `resources/`, and `cli/`. A missing directory is an empty list, not an error.

Files in the repository root, including this README, are not served. The server does not filter directories, so files in any other tracked directory, such as `.cursor/`, are served too. Do not merge such a directory into the published branch until the server limits publication to the four catalog directories.

Agents that edit this repository follow `.cursor/skills/maintaining-mcp-catalog/SKILL.md`. After every edit, run the check, which needs Python 3.9+ and PyYAML:

```bash
python3 .cursor/skills/maintaining-mcp-catalog/scripts/check_catalog.py
```

```text
skills/
  <skill-name>/
    SKILL.md
    references/
      <topic>.md
  <group>/
    <skill-name>/
      SKILL.md
      references/
        <topic>.md
  cli/
    <skill-name>/
      SKILL.md
      references/
        <topic>.md
rules/
  <topic>.mdc
resources/
  <entry>.md
  <category>/
    <topic>.md
cli/
  <id>/
    CLI.md
```

## skills/

A procedure the agent carries out itself: when to take on a task and which steps to follow. Do not put a reference document here just for the sake of having a reference — that belongs in `resources/`. A CLI card in `cli/` also does not replace a skill.

A skill is a directory with a required `SKILL.md`.

- Frontmatter must include `name` and `description`. Both must be non-empty. `description` is at most 1024 characters and says what the skill does and which words should trigger it.
- `name` matches the skill directory name: lowercase Latin letters, digits, and hyphens only, at most 64 characters.
- Parent path segments (`<group>`) may contain letters, digits, a period, `_`, and `-`. A folder without its own `SKILL.md` only groups the path and is not a skill.
- Files next to `SKILL.md`, including the `references/` subdirectory, belong to that skill (progressive disclosure): `SKILL.md` holds the short algorithm, while tables, matrices, and edge cases go in `references/<topic>.md`. A link from `SKILL.md` points directly to that file, with no chain of nested links.
- A nested directory with its own `SKILL.md` is a separate skill.

How to use the catalog tools `cliList` / `getCli` is described once, in `skills/cli/catalog/SKILL.md`; cards do not repeat it. CLI procedures live in `skills/cli/<skill-name>/SKILL.md`. The skill gives the agent a short workflow and points to the card for commands, flags, and troubleshooting. Keep the card usable on its own through `getCli`; neither file needs to repeat the other's full contents. The `skills` field in the card is an optional list of MCP skill URIs of already existing skills. Until the skill is added, leave the field empty and do not point at a URI that does not exist.

## rules/

A short constraint that applies every time the agent touches the API. One file is one topic. The text is self-contained: the server serves the file as-is, without parsing frontmatter.

`.md` and `.mdc` are both accepted. The file name is the rule topic.

## resources/

Reference context without required steps: a contract overview, a cross-cutting entity map, and descriptions of domains and their parameters. The format is free; files are arranged in topical subdirectories (`<category>/...`) so the server can serve them as hierarchical URIs and the agent can read only the domain it needs.

## cli/

A card for an external CLI: how to check for a local installation without downloading, how to install or run it, which commands and scenarios are supported, and how to interpret results. One tool is a directory `cli/<id>/` with a single indexed file `CLI.md`.

- The file is UTF-8 Markdown with YAML frontmatter.
- `id` comes from the folder name and is not duplicated in frontmatter. Only kebab-case ASCII is allowed: `^[a-z0-9]+(?:-[a-z0-9]+)*$`, length up to 64 characters.
- Frontmatter must include integer `schemaVersion: 1` and non-empty strings `title`, `description`, `command`.
- Optional field `skills` is a list of MCP skill URIs. If the field is absent, the catalog treats it as an empty list.
- Markdown after the frontmatter is returned as a whole and is not parsed by section.
- For a CLI published on npm, the body has a line that starts with "Checked against `<package>` <version>." It names the last version the card was compared with. Change it only after such a comparison. The server does not read it; the check script does.

Skeleton example:

```markdown
---
schemaVersion: 1
title: Example CLI
description: Short summary of the command for catalog listing.
command: example-cli
---

# Example CLI

Checked against `@example/cli` 1.0.0.

Body is returned as a whole.
```

First canonical card: [Voximplant WebRTC Call Tester](cli/voximplant-webrtc-test/CLI.md).

### Server contract

Files appearing in `cli/` do not by themselves publish tools. Catalog tools appear only in the neighboring `vox-mcp-server`. These tools do not execute a CLI and do not proxy Platform API. Presence of the server sources does not mean a live deployment.

Read-only MCP tools of the neighboring runtime:

- `cliList` with empty `arguments` returns `structuredContent: { items: [{ id, title, description, command }] }` and the same JSON as text. Items are sorted by `id`. An empty catalog yields `{ items: [] }`.
- `getCli` with `{ id }` returns the same metadata plus `schemaVersion`, `skills` (an empty list if the field is absent), and `markdown` without frontmatter.
- An unknown valid `id` is a call error `CLI_NOT_FOUND`. Invalid input is rejected as `INVALID_ARGUMENTS`.

During sync the server indexes exactly `cli/<id>/CLI.md`. Invalid cards are skipped and logged together with the path. ID lookup goes through an in-memory index, without reloading the archive on every call. If the archive failed to download, the previous catalog snapshot is kept. After a successful sync a deleted card disappears from the index.

The neighboring runtime builds a URI from the file path: for `cli/voximplant-webrtc-test/CLI.md` that is `cli://voximplant-webrtc-test/CLI.md`. Such a URI is a raw MCP resource: `resources/read` returns the file as-is, including YAML. This is not the catalog tools `cliList` / `getCli`, which parse frontmatter, return a list, and look up a card by `id`. A raw URI does not promise live CLI access.

## What goes where

| Question | Directory |
| --- | --- |
| The agent needs to carry out a sequence of actions | `skills/` (step details go in `references/` next to `SKILL.md`) |
| The agent needs a procedure specifically for an external CLI | `skills/cli/<skill-name>/SKILL.md` (a CLI card does not replace the skill) |
| A condition must not be violated in any call | `rules/` |
| You need to understand how an area works, without a step-by-step scenario | `resources/` (in topical subdirectories) |
| You need an external CLI reference: discovery, installation, commands, scenarios, and result interpretation | `cli/<id>/CLI.md` |
