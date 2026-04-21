---
description: Explore and understand how the codebase works. Use when user asks "how does the authentication work", "where is the API endpoint defined", "show me how data flows through the system", "explain this module's architecture", "trace the request from controller to database", or "I need to understand this feature before making changes".
allowed-tools: Bash(git ls-files:*), Bash(find:*), Bash(git log:*), Bash(git show:*), Bash(npx nx graph:*), Glob, Grep, Read, WebFetch, Task(subagent_type:context-loader)
model: opus
---

# Codebase Explorer

Build comprehensive understanding of codebase areas before implementation or to answer questions about how things work.

## When to Activate

- User asks "how does X work?"
- User wants to understand existing code
- User asks where something is implemented
- Before planning any feature (preparation step)
- User asks about architecture or patterns
- User wants to trace data flow or execution

## Quick Process

1. **Identify the topic** from user's natural language
2. **Map relevant files** using Glob and Grep
3. **Trace dependencies** and integration points
4. **Identify patterns** and conventions
5. **Document findings** for implementation work

## Input Parsing

Extract from user's request:

- `topic`: Main area/feature/component to explore
- `files`: Specific files mentioned (optional)
- `focus`: Particular aspects to emphasize (optional)

## Delegation

Invoke the **context-loader** agent with extracted parameters for comprehensive analysis.

## Output Format

Return structured analysis:

- **Summary**: Executive overview of the area
- **Key Components**: Core files and responsibilities
- **Patterns**: Conventions to follow
- **Dependencies**: External integrations
- **Data Flow**: How data moves through the system
- **Gotchas**: Non-obvious behaviors and pitfalls
- **Implementation Notes**: Key considerations for new work

## Workflow Integration

Use during the **context-gathering phase** of the `superpowers:brainstorming` workflow — invoke this to map the codebase before proposing a design or answering architecture questions.

This skill adds depth to Superpowers' built-in "Explore context" step. Once exploration is complete, continue with `superpowers:brainstorming` to propose alternatives and get user approval before any implementation begins.

## Detailed Reference

For exploration strategies and patterns, see [exploration-guide.md](exploration-guide.md).
