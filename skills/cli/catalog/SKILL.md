---
name: cli-catalog
description: >-
  Finds and reads external CLI cards with cliList and getCli. Use when a task
  needs a Voximplant CLI, a CLI card, or the skill linked from a card.
---

# CLI catalog

The catalog tools return documentation only. They do not run a CLI, check PATH, or call Platform API.

1. Call `cliList` with empty arguments. Pick the card by `description` and `command`; take its `id` from the response, do not hard-code it.
2. Call `getCli` with `{ "id": "<id>" }`. Use `markdown` as the CLI reference.
3. If the card lists `skills`, read the needed `SKILL.md` with `resources/read` and follow it.
4. Run the CLI in a shell on the execution host, as the card describes.

`CLI_NOT_FOUND` means the id is stale: call `cliList` again. If the catalog tools are unavailable, `resources/read` of `cli://<id>/CLI.md` returns the raw card, including YAML frontmatter.
