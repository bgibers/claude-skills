---
description: Sync CLAUDE.md files for currently staged git changes. Invoke during the commit workflow — after git add, before git commit — so documentation changes land in the same commit as the code. For manual user-triggered sync, the /skills:update-claude-md command does the same thing.
allowed-tools: Read, Write, Edit, Bash(git diff:*), Bash(git status:*), Bash(git add:*), Glob
model: opus
---

# CLAUDE.md Updater

Synchronize CLAUDE.md files for staged git changes, as part of the commit workflow.

> **When to invoke:** During the commit flow — after `git add`, before `git commit`. This is baked into the `/commit-push-pr` command template. Run `/skills:update-claude-md` to trigger manually at any time.

## When to Activate

- During the commit workflow, after staging code changes
- New files were added that need to be documented
- Dependencies or commands changed and aren't reflected in CLAUDE.md yet
- User explicitly asks to update or sync the CLAUDE.md

## Quick Process

1. **Check Git**: Verify in git repository
2. **Get Staged Files**: `git diff --cached --name-status`
3. **Group by CLAUDE.md**: Find nearest CLAUDE.md for each file
4. **Analyze Changes**: Determine if updates needed
5. **Show Summary**: Preview what will be updated
6. **Apply Updates**: Write changes with user confirmation

## Update Triggers

Updates triggered when:

- New files added (status 'A')
- package.json modified
- project.json modified
- Significant changes (>50 lines)
- New exports added

## Update Strategies

### New Files

```markdown
- `path/to/file.ts` - [TODO: Add description]
```

### Dependencies (package.json)

```markdown
- **package-name** (version)
```

### Commands (project.json)

```markdown
- `nx command project` - [description]
```

### Significant Changes

```markdown
- Modified `path/to/file.ts` (N lines changed)
```

## Performance

- Single git command for detection
- No external tools required
- Simple file operations
- 1-3 seconds typical

## Safety

- Git provides rollback (`git restore CLAUDE.md`)
- Single confirmation prompt
- Non-destructive (adds, doesn't remove)
- Review with `git diff` before commit

## Usage Modes

**Auto-detect** (recommended):
Analyzes staged changes automatically

**Explicit**:
Update specific path's CLAUDE.md

## Best Practices

1. Stage changes first (`git add`)
2. Review updates (`git diff **/*CLAUDE.md`)
3. Commit together with related code
4. Run frequently after significant changes
