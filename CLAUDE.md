# Claude Skills - Plugin Development Guidelines

A personal Claude Code plugin repo containing skills, agents, and commands for general development, frontend, and security work.

**For runtime standards that apply during development work, see:**
`plugins/CLAUDE.md` (loaded automatically when the plugin is active)

## Quick Reference

```bash
# Add this marketplace (one-time setup)
claude plugin marketplace add bgibers/claude-skills

# Install the plugin
claude plugin install skills@claude-skills

# Update after pulling new changes
git pull
claude plugin update skills@claude-skills

# Validate plugin structure
claude plugin validate plugins

# Force reinstall (when version hasn't changed)
rm -rf ~/.claude/plugins/cache/claude-skills/skills/* && claude plugin install skills@claude-skills

# Test in a fresh conversation
cd /tmp && claude
```

---

## Plugin Versioning

The `skills` plugin uses **manual semantic versioning** (major.minor.patch) in `plugins/.claude-plugin/plugin.json`.

### When to Bump Version

**Bump the version when:**
- Adding or removing skills/commands (minor version bump)
- Changing skill/command structure or behavior (patch version bump)
- Breaking changes to plugin API or structure (major version bump)
- Major refactoring of plugin organization (minor/major depending on scope)

**Don't bump version for:**
- Documentation updates in README or CLAUDE.md files
- Small bug fixes that don't affect plugin structure

### Version Bump Process

**Bump once per commit — not once per change.** If a session involves multiple plugin changes (e.g. adding agents AND updating a skill), bump the version a single time before committing. Never bump mid-session and then bump again.

```bash
# 1. Make all your changes (add skills, agents, commands, etc.)
# 2. Update version in plugin.json ONCE before committing
vim plugins/.claude-plugin/plugin.json  # Update "version" field

# 3. Commit and push
git add .
git commit -m "feat(plugin): add new skill - bump to v1.1.0"
git push origin main

# 4. Reinstall plugin
claude plugin update skills@claude-skills
```

---

## Command Naming Convention

**ALL commands must use the `skills:` namespace prefix.**

When creating or modifying command files in `plugins/commands/`:

1. The command file's frontmatter MUST include `name: skills:command-name`
2. The filename itself is just `command-name.md` (without the prefix)
3. Users will invoke it as `/skills:command-name`

Example:
```markdown
---
name: skills:my-new-command
description: Does something useful
---
```

**Why this matters:**
- Ensures consistent namespacing across all commands
- Prevents naming conflicts with other plugins
- Makes it clear to users which plugin provides the command

---

## Skill Naming Convention

**Skills do NOT use the `skills:` prefix.**

Skills are invoked internally via the `Skill` tool, not by users typing slash commands. They're namespaced by their directory path in `plugin.json`.

- Skill `name:` field (if present) should be just the skill name: `sharp-edges`, not `skills:sharp-edges`
- Many skills don't need an explicit `name:` field at all - the directory name serves as the identifier
- The plugin system automatically namespaces them via the directory structure

Example with name:
```markdown
---
name: my-skill-name
description: What this skill does
---
```

Example without name (preferred for simplicity):
```markdown
---
description: What this skill does
---
```

---

## Skill Organization

Skills are organized under `plugins/development/`:

- `development/general/` — General dev tools (analysis, refactoring, testing, docs)
- `development/frontend/` — Frontend patterns (SEO, analytics, Web3 UI)
- `development/security/` — Security frameworks and API-design checks

When adding new skills:
- Place them in the appropriate subcategory (create new ones if needed)
- Update `plugin.json` with the correct path
- Each skill needs a `SKILL.md` file (not `skill-name.md`)

---

## Path Updates

When moving files or restructuring:
- Update `plugin.json` skill/command paths
- Update all CLAUDE.md path references
- Update command files that reference other files
- Test with `claude plugin validate plugins` before committing

---

## Managing External Dependencies

This kit is compatible with external plugins from other marketplaces. There are **two different installation systems**:

### 1. Claude Marketplace Plugins

For plugins that use the official Claude Code plugin format:

```bash
# Add marketplace
claude plugin marketplace add <owner>/<marketplace-repo>

# Install plugin
claude plugin install <plugin-name>@<marketplace-name>
```

**Example: Superpowers**
```bash
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
```

**When to use:**
- Plugin has `.claude-plugin/plugin.json` structure
- Plugin is distributed via GitHub as a Claude Code marketplace
- Updates managed through Claude's plugin system

### 2. NPX-based Skills (e.g., Vercel)

For plugins that use the agent-skills format:

```bash
npx add-skill <owner>/<repo> --skill <skill-name> -g -a claude-code -y
```

**Example: Vercel React Best Practices**
```bash
npx add-skill vercel-labs/agent-skills --skill vercel-react-best-practices -g -a claude-code -y
```

**When to use:**
- Plugin uses the agent-skills format (not Claude-specific)
- Designed for multiple AI coding assistants
- Installs to `~/.agents/skills/` directory
- Requires Node.js/npm on system

---

## Plugin Development Workflow

### Testing Plugin Changes Locally

After making changes to the plugin:

```bash
# 1. Navigate to your cloned repo
cd ~/Documents/Dev/claude-skills

# 2. Commit your changes
git add .
git commit -m "feat: your change description"

# 3. For structural changes, bump version in plugin.json
vim plugins/.claude-plugin/plugin.json

# 4. Reinstall the plugin to test
claude plugin update skills@claude-skills

# If update doesn't detect changes (version number unchanged):
rm -rf ~/.claude/plugins/cache/claude-skills/skills/*
claude plugin install skills@claude-skills
```

### Testing in Fresh Conversations

Auto-trigger skills load when their triggers match. To properly test:

1. **Open a completely new Claude Code conversation** (not in this repo)
2. **Test in a different directory** to avoid loading project-specific CLAUDE.md
3. **Ask a question that would trigger the content** to verify it loaded

### Plugin Cache Behavior

Claude Code caches plugins by git commit SHA. The cache location is:
```
~/.claude/plugins/cache/claude-skills/skills/<version>/
```

**When the cache updates:**
- Version number changes in `plugin.json`
- Git commit SHA changes (tracked in `~/.claude/plugins/installed_plugins.json`)
- Manual cache deletion + reinstall

**Why updates might not appear:**
- Version number didn't change → `claude plugin update` says "already at latest"
- Working directory has uncommitted changes → SHA doesn't update
- Solution: Commit changes AND bump version, or manually clear cache

---

## Common Development Tasks

### Adding a New Skill

```bash
# 1. Create skill directory and SKILL.md
mkdir -p plugins/development/my-category
vim plugins/development/my-category/SKILL.md

# 2. Add to plugin.json
vim plugins/.claude-plugin/plugin.json
# Add: "./development/my-category" to skills array

# 3. Bump version (minor for new skills)
# Change version from "1.0.0" to "1.1.0"

# 4. Commit and test
git add .
git commit -m "feat(skills): add my-category skill - bump to v1.6.0"
claude plugin update skills@claude-skills
```

### Adding a New Agent

```bash
# 1. Create agent file in plugins/agents/
vim plugins/agents/my-agent.md
# Frontmatter: name: my-agent, description: what it does

# 2. Add to plugin.json
vim plugins/.claude-plugin/plugin.json
# Add: "./agents/my-agent.md" to agents array

# 3. Bump version (minor for new agents)
# 4. Commit and test
```

### Adding a New Command

```bash
# 1. Create command file with skills: prefix in name field
vim plugins/commands/my-command.md
# Frontmatter: name: skills:my-command

# 2. Add to plugin.json
vim plugins/.claude-plugin/plugin.json
# Add: "./commands/my-command.md" to commands array

# 3. Bump version (minor for new commands)

# 4. Commit and test
git add .
git commit -m "feat(commands): add /skills:my-command"
claude plugin update skills@claude-skills
```

### Updating Documentation

```bash
# Update README or CLAUDE.md files
vim README.md
vim CLAUDE.md
vim plugins/CLAUDE.md

# NO version bump needed for docs-only changes
git add .
git commit -m "docs: update installation instructions"
git push origin main
```

---

## Troubleshooting

### Plugin not updating after changes

**Problem:** Made changes to plugin but `claude plugin update` says "already at latest version"

**Solutions:**
1. Bump version number in `plugin.json`
2. OR manually clear cache:
   ```bash
   rm -rf ~/.claude/plugins/cache/claude-skills/skills/*
   claude plugin install skills@claude-skills
   ```

### Skills not triggering

**Problem:** Auto-trigger skill doesn't invoke when expected

Auto-trigger skills only invoke when the user's question matches the skill description. Try invoking the skill explicitly via the `Skill` tool or by mentioning its purpose more directly in your prompt.

### External dependencies fail to install

**Problem:** Superpowers or Vercel skills installation fails

**Solutions:**
- Superpowers: Ensure `claude` CLI works, marketplace is added
- Vercel: Ensure Node.js/npm installed, `npx` available
- Both are optional — the core plugin works without them
