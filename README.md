# Personal Agent Kit

Leon's personal AI agent artifacts — slash-command prompts, behavioral instructions, and Claude Code permissions — packaged as an [APM](https://github.com/microsoft/apm) (Agent Package Manager) module so they deploy consistently across Claude Code, Copilot CLI, and Codex CLI.

This is the **personal/public** package. Microsoft-internal artifacts live in a separate private repo.

## What's in here

| Path | Purpose |
|------|---------|
| `apm.yml` | APM package manifest |
| `*.prompt.md` | Slash-command prompts (commit, create-pr, fix-build, explain, clean-code) |
| `.apm/instructions/*.instructions.md` | Behavioral rules loaded into every conversation (CORE, TypeScript) |
| `.claude/settings.local.json` | Claude Code permission allowlist |
| `CLAUDE.md` | Maintenance guide for agents working in this repo |

## Install

> **Status:** APM integration is exploratory. The structure follows APM conventions but a working `apm install -g` deploy hasn't been validated yet — see "Spike" below.

Once APM is verified:

```bash
apm install -g superliaye/personal-agent-kit
```

This deploys the prompts and instructions into each detected agent's native config directory (`~/.claude/`, `~/.copilot/`, `~/.codex/`).

## Spike (next step)

Before relying on this package, validate APM end-to-end:

1. Install the APM CLI from https://github.com/microsoft/apm
2. From this repo: `apm install -g .`
3. Confirm the prompts/instructions appear in `~/.claude/`, `~/.copilot/`, `~/.codex/` in usable form
4. Test invoking `/my-commit` (or equivalent) in each agent

If APM falls short, the fallback is to extend the existing `sync-claude.sh` pattern with per-agent adapters.

## Conventions

- **Prompt files:** prefix with `my-` to avoid conflicts with built-in or plugin slash commands
- **Instructions:** keep rules terse, with one example per rule (`Avoid: X -> Prefer: Y`)
- **No emojis** in any artifact (per `.apm/instructions/core.instructions.md`)
- **Evergreen docs:** describe current state, not history. Git tracks history.

## Adding new artifacts

**New prompt** (slash command):
1. Create `my-<name>.prompt.md` at repo root
2. Add YAML frontmatter: `description`, `allowed-tools`, optional `argument-hint`
3. Update this README's table

**New instruction** (always-loaded rule):
1. Create `.apm/instructions/<topic>.instructions.md`
2. Lead with the rule, then a brief example

**New skill** (multi-step capability with optional scripts):
1. Create `<skill-name>/SKILL.md` at root following the [open SKILL.md format](https://github.com/anthropics/skills)
2. Add `scripts/`, `references/`, `templates/` subfolders as needed

## Related

- **dotfiles:** https://github.com/superliaye/dotfiles — shell aliases, install scripts (separate concern)
- **work-agent-kit:** Microsoft-internal — ODSP/Rush/SharePoint-specific skills (private)
