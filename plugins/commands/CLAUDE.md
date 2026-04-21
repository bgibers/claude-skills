# plugins/commands/

## Overview
Slash commands for the `skills` plugin, invoked as `/skills:<name>` in Claude Code.

## Commands
- `claude-init-plus.md` → `/skills:claude-init-plus` - Scans workspace for core nodes, generates/updates CLAUDE.md files at each
- `update-claude-md.md` → `/skills:update-claude-md` - Fast sync of CLAUDE.md based on staged git changes

## Conventions
- Frontmatter `name:` must use `skills:` prefix (e.g., `name: skills:my-command`)
- Filename is just the command name without prefix (e.g., `my-command.md`)
- Must be registered in `../.claude-plugin/plugin.json` under `commands`
- Use `allowed-tools:` in frontmatter to restrict tool access

## Adding a New Command
1. Create `<name>.md` with `name: skills:<name>` in frontmatter
2. Add `"./commands/<name>.md"` to `commands` array in `../.claude-plugin/plugin.json`
3. Bump minor version in `plugin.json`

## Auto-Update Instructions
After changes to commands in this directory, run `/skills:update-claude-md`
