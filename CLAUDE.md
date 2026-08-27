# CLAUDE.md

Guidance for Claude Code (or any AI assistant) working in this repository.

## What this repository is

This is the **public companion repo** for Claude Code — it is *not* the source
of the `claude` CLI itself (that's closed-source and distributed via npm/curl
installers/Homebrew/WinGet). This repo holds:

- **`plugins/`** — official Claude Code plugins (commands, agents, skills, hooks)
- **`examples/`** — reference configs for settings, MDM deployment, hooks, and
  LLM gateway setups
- **`scripts/`** — Bun/bash automation that runs GitHub issue triage/lifecycle
  workflows for this repo
- **`.github/workflows/`** — CI/automation, including the `@claude` tagging
  bot and issue lifecycle management
- **`CHANGELOG.md`** — the actual Claude Code CLI's release notes (auto-updated)
- **`README.md`**, **`SECURITY.md`** — top-level project docs

There is no application build, test suite, or package.json at the repo root —
don't look for one. Treat each subdirectory (`plugins/*`, `scripts/`,
`examples/*`) as its own small, mostly independent unit.

## Repository layout

```
.
├── plugins/                 # Official Claude Code plugins (see plugins/README.md)
│   ├── agent-sdk-dev/
│   ├── claude-opus-4-5-migration/
│   ├── code-review/
│   ├── commit-commands/
│   ├── explanatory-output-style/
│   ├── feature-dev/
│   ├── frontend-design/
│   ├── hookify/
│   ├── learning-output-style/
│   ├── plugin-dev/
│   ├── pr-review-toolkit/
│   ├── ralph-wiggum/
│   └── security-guidance/
├── .claude-plugin/marketplace.json   # Marketplace manifest listing all plugins
├── .claude/commands/         # Slash commands for working *in this repo*
├── examples/
│   ├── gateway/{aws,gcp}     # LLM gateway (Bedrock/Vertex) reference configs
│   ├── hooks/                # Example hook scripts (e.g. bash command validator)
│   ├── mdm/                  # Jamf/Kandji/Intune/GPO managed-settings templates
│   └── settings/             # settings.json examples (lax/strict/sandboxed)
├── scripts/                  # Bun (.ts) + bash automation for issue triage
├── .github/workflows/        # CI: @claude bot, issue lifecycle, dedupe, sweep
├── .devcontainer/             # Devcontainer + firewall setup for sandboxed dev
├── CHANGELOG.md               # Claude Code CLI release notes (auto-generated)
└── README.md
```

## Plugin structure

Every plugin under `plugins/<name>/` follows this shape:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata (name, version, author, description)
├── commands/                 # Slash commands (optional)
├── agents/                   # Specialized subagents (optional)
├── skills/                   # Agent Skills (optional)
├── hooks/                    # Event handlers, e.g. SessionStart, PreToolUse (optional)
├── .mcp.json                 # External MCP tool config (optional)
└── README.md                 # Plugin-specific docs
```

All plugins are registered in `.claude-plugin/marketplace.json` (schema:
`https://json.schemastore.org/claude-code-marketplace.json`). **When adding or
renaming a plugin, update both the plugin's own directory and its entry in
`marketplace.json`, and add a row to `plugins/README.md`'s table.**

Current plugins at a glance (see `plugins/README.md` for full detail):
- `commit-commands` — `/commit`, `/commit-push-pr`, `/clean_gone`
- `code-review` / `pr-review-toolkit` — multi-agent PR review workflows
- `feature-dev` — structured 7-phase feature development workflow
- `plugin-dev` — toolkit for building new Claude Code plugins
- `agent-sdk-dev` — scaffolding/validation for Claude Agent SDK apps
- `hookify` — generates hooks from described behaviors/conversation patterns
- `security-guidance` — PreToolUse hook flagging risky patterns (command
  injection, XSS, eval, pickle, os.system, etc.)
- `frontend-design`, `explanatory-output-style`, `learning-output-style`,
  `ralph-wiggum`, `claude-opus-4-5-migration` — see their own READMEs

## Repo-local slash commands (`.claude/commands/`)

These are for working *on this repository itself* (issue triage, dedup, PR
workflow), not shipped to end users:
- `dedupe.md` — find duplicate GitHub issues
- `triage-issue.md` — analyze and label incoming issues
- `commit-push-pr.md` — commit, push, and open a PR in one pass (branch off
  `main` first if currently on it; uses `gh pr create`)

## `scripts/` — issue automation

Bun-executed TypeScript (`#!/usr/bin/env bun`) plus a few bash wrappers that
back the GitHub Actions workflows in `.github/workflows/`:
- `issue-lifecycle.ts` — **single source of truth** for lifecycle labels,
  timeouts, and nudge messages (e.g. `invalid` → 3 days, `needs-repro` → 7
  days). Edit here, not in the workflow YAML, when changing triage policy.
- `lifecycle-comment.ts` — posts a heads-up comment when a lifecycle label is
  applied; supports `--dry-run`
- `sweep.ts` — closes stale issues per the lifecycle policy; supports
  `--dry-run`
- `auto-close-duplicates.ts`, `backfill-duplicate-comments.ts`,
  `comment-on-duplicates.sh` — duplicate-issue handling
- `edit-issue-labels.sh`, `gh.sh` — thin, deliberately-restricted wrappers
  around `gh` (label edits; `gh.sh` only allow-lists specific subcommands and
  scopes every call to the current repo via `GH_REPO`)

Scripts read issue/PR context from `GITHUB_EVENT_PATH` (the Action's event
payload), falling back to `workflow_dispatch` inputs for manual runs — not
from free-form argv — so a script's issue number is always bound to the
triggering event.

## `.github/workflows/` — automation you should know about

- `claude.yml` — the `@claude` mention bot. Triggers on issue comments, PR
  review comments, PR reviews, and newly opened/assigned issues that mention
  `@claude`. Runs `anthropics/claude-code-action@v1`, authenticating via
  Workload Identity Federation (OIDC token exchange), not a static API key.
- `claude-issue-triage.yml`, `claude-dedupe-issues.yml` — automated triage/dedup
- `issue-lifecycle-comment.yml`, `sweep.yml`, `auto-close-duplicates.yml`,
  `backfill-duplicate-comments.yml`, `remove-autoclose-label.yml`,
  `lock-closed-issues.yml` — issue lifecycle management, driven by
  `scripts/issue-lifecycle.ts`
- `non-write-users-check.yml`, `log-issue-events.yml`,
  `issue-opened-dispatch.yml` — supporting infra for the above

If you're asked to change issue-bot behavior, check whether the change
belongs in `scripts/issue-lifecycle.ts` (policy) vs. the workflow YAML
(trigger/wiring) — prefer the former.

## `examples/` conventions

- **`examples/settings/`** — three tiers (`settings-lax.json`,
  `settings-strict.json`, `settings-bash-sandbox.json`) demonstrating
  progressively locked-down `permissions`/`sandbox` configuration. These are
  community-maintained references, explicitly marked "may be unsupported or
  incorrect" — don't treat them as validated defaults.
- **`examples/mdm/`** — enterprise deployment templates (Jamf/Kandji
  `.plist`/`.mobileconfig`, Intune `Set-ClaudeCodePolicy.ps1`, GPO
  `.admx`/`.adml`) all encoding the same minimal example
  (`permissions.disableBypassPermissionsMode`). Keep all platform variants in
  sync if you change what's being demonstrated.
- **`examples/gateway/{aws,gcp}`** — reference configs for routing Claude Code
  through Bedrock/Vertex-style gateways.
- **`examples/hooks/`** — standalone example hook scripts (e.g.
  `bash_command_validator_example.py`), meant to be copied and adapted, not
  imported.

## Devcontainer / sandboxed dev environment

`.devcontainer/` provides a sandboxed container (`Dockerfile`,
`devcontainer.json`, `init-firewall.sh`) for running Claude Code itself in an
isolated, network-restricted environment. `Script/run_devcontainer_claude_code.ps1`
is the Windows/PowerShell entry point for the same. Don't loosen
`init-firewall.sh`'s allow-list without understanding why an entry was
excluded — it exists to constrain outbound network access from the sandbox.

## Working conventions

- **CHANGELOG.md and feed.xml are auto-generated** for the actual CLI's
  releases — recent commit history is almost entirely
  `chore: Update CHANGELOG.md and feed.xml`. Don't hand-edit these as part of
  an unrelated change; they're maintained by a release process outside this
  repo's normal PR flow.
- There's no root-level lint/test/build command — validate changes at the
  level of the thing you touched (e.g. a plugin's own README/examples, a
  script's `--dry-run` mode, JSON validity of a settings/marketplace file).
- When adding a plugin: update `plugins/<name>/`, `.claude-plugin/marketplace.json`,
  and `plugins/README.md` together (see "Plugin structure" above).
- When changing issue-bot policy: prefer editing
  `scripts/issue-lifecycle.ts` over duplicating logic in workflow YAML.
- Follow the PR flow modeled by `.claude/commands/commit-push-pr.md`: branch
  off `main` if on it, one focused commit, push, open the PR via `gh pr
  create` — don't bundle unrelated changes (e.g. plugin work + changelog
  churn) into one PR.
- Security reports go through HackerOne (see `SECURITY.md`), not GitHub
  issues — don't file or fix "vulnerabilities" reported via issues without
  routing them appropriately.
