# personal-agent-kit - Agent Context

Personal AI agent artifacts packaged for cross-agent deployment via [APM](https://github.com/microsoft/apm).

## File Map

| File | Purpose | When to modify |
|------|---------|----------------|
| `apm.yml` | Package manifest (name, version, dependencies) | Adding APM/MCP dependencies, version bumps |
| `*.prompt.md` | Slash-command prompts at repo root | Adding/updating slash commands |
| `.apm/instructions/*.instructions.md` | Always-loaded behavioral rules | Adding/refining global rules |
| `.claude/settings.local.json` | Claude Code permission allowlist | Whitelisting new bash command patterns |
| `README.md` | User-facing docs | Structural changes |
| `CHANGELOG.md` | Change tracking | Each notable change |

## Quick Decision Tree

**Adding a slash command?**
1. Create `my-<name>.prompt.md` at repo root with YAML frontmatter (`description`, `allowed-tools`)
2. Prefix with `my-` to avoid conflicts with built-ins/plugins
3. Update [README.md](README.md) and [CHANGELOG.md](CHANGELOG.md)

**Adding a behavioral rule?**
- Generic, all-language -> append to `.apm/instructions/core.instructions.md`
- Language-specific -> new file `.apm/instructions/<lang>.instructions.md`
- High bar: rule must prevent recurring mistakes, not be obvious, apply broadly

**Expanding Claude Code permissions?**
- Use wildcards: `Bash(tool:*)` not specific commands
- Never allow: `rm`, `sudo`, `chmod`, `curl`

**Adding a skill (multi-step capability)?**
- Create `<name>/SKILL.md` at root following the open SKILL.md format
- Skills are heavier than prompts: include `scripts/`, `references/`, `templates/` if useful
- For complex flows that warrant their own context window when invoked

## APM Conventions (from microsoft/apm hello-world template)

- Prompts live at repo root as `*.prompt.md`
- Instructions live in `.apm/instructions/` as `*.instructions.md`
- Chat modes live in `.apm/chatmodes/` as `*.chatmode.md` (none yet)
- Context primitives live in `.apm/context/` as `*.context.md` (none yet)
- Skills live as `<name>/SKILL.md` folders at root (none yet)

## Principles

1. **Cross-agent first** - Don't write Claude-Code-only artifacts unless necessary. Deploy targets: Claude Code, Copilot CLI, Codex CLI.
2. **Personal scope only** - Microsoft-internal/work-specific stuff goes in the separate `work-agent-kit` repo, not here.
3. **Evergreen docs** - Rewrite, don't append. Git tracks history.
4. **No secrets** - Reference env vars (`${GITHUB_TOKEN}`) never literals.

## Common Tasks

**Add a new slash command:**

```bash
# 1. Create the prompt file
cat > my-review.prompt.md <<'EOF'
---
description: Review staged changes for code quality
allowed-tools: Bash(git:*), Read, Grep
---

Review the staged changes...
EOF

# 2. Update README + CHANGELOG, commit
```

**Bump version after a release-worthy change:**
1. Update `version` in `apm.yml`
2. Move `[Unreleased]` to a new version section in `CHANGELOG.md` with today's date
3. Tag the commit: `git tag v0.2.0 && git push --tags`

## What this repo is NOT

- Not a runtime/harness (Claude Code, Copilot, Codex are runtimes; this is the *artifacts* they consume)
- Not for shell aliases - those live in [superliaye/dotfiles](https://github.com/superliaye/dotfiles)
- Not for Microsoft-internal content - that lives in `work-agent-kit` (private)
