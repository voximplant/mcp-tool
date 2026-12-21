# Catalog for the MCP server

This repository is a file tree that the MCP server reads from a GitLab branch. The server publishes three directories at the root: `skills/`, `rules/`, and `resources/`. Any other path, including this README, is not served to the client. A missing directory is an empty list, not an error.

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
rules/
  <topic>.mdc
resources/
  <entry>.md
  <category>/
    <topic>.md
```

## skills/

A procedure the agent carries out itself: when to take on a task and which steps to follow. Do not put a reference document here just for the sake of having a reference — that belongs in `resources/`.

A skill is a directory with a required `SKILL.md`.

- Frontmatter must include `name` and `description`. Both must be non-empty. `description` is at most 1024 characters and says what the skill does and which words should trigger it.
- `name` matches the skill directory name: lowercase Latin letters, digits, and hyphens only, at most 64 characters.
- Parent path segments (`<group>`) may contain letters, digits, a period, `_`, and `-`. A folder without its own `SKILL.md` only groups the path and is not a skill.
- Files next to `SKILL.md`, including the `references/` subdirectory, belong to that skill (progressive disclosure): `SKILL.md` holds the short algorithm, while tables, matrices, and edge cases go in `references/<topic>.md`. A link from `SKILL.md` points directly to that file, with no chain of nested links.
- A nested directory with its own `SKILL.md` is a separate skill.

## rules/

A short constraint that applies every time the agent touches the API. One file is one topic. The text is self-contained: the server serves the file as-is, without parsing frontmatter.

`.md` and `.mdc` are both accepted. The file name is the rule topic.

## resources/

Reference context without required steps: a contract overview, a cross-cutting entity map, and descriptions of domains and their parameters. The format is free; files are arranged in topical subdirectories (`<category>/...`) so the server can serve them as hierarchical URIs and the agent can read only the domain it needs.

## What goes where

| Question | Directory |
| --- | --- |
| The agent needs to carry out a sequence of actions | `skills/` (step details go in `references/` next to `SKILL.md`) |
| A condition must not be violated in any call | `rules/` |
| You need to understand how an area works, without a step-by-step scenario | `resources/` (in topical subdirectories) |
