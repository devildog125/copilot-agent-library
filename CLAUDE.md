# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A library of Claude Code sub-agents. There is no application code: the product is the Markdown files in `agents/<category>/<name>.agent.md`. The repo is also a Claude Code plugin (`.claude-plugin/plugin.json`, name `agent-library`); the plugin picks up `agents/` by default.

It was converted from GitHub Copilot agents. Any leftover Copilot syntax or wording in an agent file is a bug.

## Commands

Validate every agent (the only automated check; CI runs the same script):

```bash
bash scripts/validate-agents.sh
```

Validate a single agent: point `AGENTS_DIR` at a directory holding only that file.

```bash
d=$(mktemp -d) && cp agents/coding/python-expert.agent.md "$d" && AGENTS_DIR="$d" bash scripts/validate-agents.sh
```

Load the library as a plugin for one session, or check the manifest:

```bash
claude --plugin-dir .
```

```bash
claude plugin validate .
```

Live-test one agent headless (manual scenarios live in `TESTING.md`):

```bash
claude --agent python-expert "Add type hints to utils.py"
```

## Agent file contract

`scripts/validate-agents.sh` enforces these; `templates/agent-template.md` is the starting point.

- **Frontmatter on line 1.** `name` must equal the filename stem (`foo.agent.md` → `name: foo`) and match `^[a-z0-9-]+$`.
- **`description`** says when to delegate ("Use for …" / "Use when …") and points to the neighbouring agent for adjacent jobs. Claude auto-delegates on this text, so overlap between agents matters.
- **`model`**: `sonnet|opus|haiku|fable|inherit` or a `claude-*` id. Optional `effort`: `low|medium|high|xhigh|max`. Optional `memory`, `mcpServers`.
- **`tools`**: only `Read Glob Grep Edit Write Bash WebFetch WebSearch TodoWrite Agent Skill NotebookEdit` or `mcp__*`. Read-only agents (reviewers, auditors, debug-detective, performance-optimizer, research-agent) omit `Edit`/`Write`.
- **Forbidden**: `agents:` and `handoffs:` keys (Copilot-only) and the word "copilot" anywhere in the file.
- **Body sections, in order**: intro paragraph, `## Core Capabilities`, `## Workflow` (inspect → act → verify), `<rules>` block, `## Delegation` (only if `Agent` is in `tools`, naming which sub-agents to spawn and when), `## Report back` (required heading), `## Usage` (one `@name` and one `claude --agent name` example).
- No claims an agent can't back with its tools (e.g. Figma access without a Figma MCP).

## Adding or removing an agent touches several files

1. The agent file in one of the category dirs: `orchestration fullstack coding testing design productivity devops automation debugging`.
2. A row in the matching `README.md` table.
3. A section in `docs/agent-guide.md` and a scenario in `TESTING.md`.
4. **The agent count is hardcoded** in: `README.md` (heading, badge, category headings), `.claude-plugin/plugin.json` description, and the `-lt 37` floor in `.github/workflows/validate.yml`. Update all of them together.

## Gotchas

- `.github/workflows/validate.yml` triggers on `main`, but the default branch is `master`, so CI does not run on push/PR to `master` (only via manual dispatch).
- Agents reference each other by name in `description` and `## Delegation`. Renaming an agent means grepping for the old name across `agents/`, `docs/` and `README.md`.
- `docs/marketing.md`, `docs/community-engagement.md` and `docs/github-setup.md` are repo-promotion notes, not agent documentation.
