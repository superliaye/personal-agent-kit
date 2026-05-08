# Changelog

All notable changes to this package.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Removed
- `.claude/settings.local.json` permission allowlist. Claude Code Auto mode supersedes the need to maintain a per-machine bash allowlist; the file and all docs/conventions referencing it are gone.

## [0.1.0] - 2026-05-07

### Added
- Initial APM package layout following microsoft/apm hello-world template conventions
- Six slash-command prompts migrated from `superliaye/dotfiles`:
  - `my-commit`, `my-commit-and-push`, `my-create-pr`, `my-explain`, `my-fix-build`, `my-clean-code`
- Two instruction files:
  - `core.instructions.md` (no emojis, evergreen docs, ask before git mutations)
  - `typescript.instructions.md` (no `any`, no `as any`)
- README with install/spike instructions and file map
- CLAUDE.md maintenance guide
