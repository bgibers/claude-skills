---
description: Interview user in-depth to create a detailed spec. Use when user says "spec out this feature", "help me think through this implementation", "interview me about this project", "create a detailed spec for X", "I have an idea I want to flesh out", or when $ARGUMENTS contains interview instructions. Explores codebase first, conducts collaborative multi-phase interview, then writes spec to docs/plans/.
argument-hint: [topic or instructions]
allowed-tools: AskUserQuestion, Bash(git ls-files:*), Glob, Grep, Read, Write, Task(subagent_type:Explore)
---

# Spec Interview

Conduct in-depth collaborative interviews to create detailed, actionable specifications.

## Process Overview

**Phase 1: Context Gathering** → Explore codebase for relevant patterns
**Phase 2: Discovery** → Understand the core idea and goals
**Phase 3: Details** → Deep dive into requirements and design
**Phase 4: Stress Test** → Practical edge cases and error scenarios
**Phase 5: Review & Write** → Quick confirmation, then write spec

Show current phase at start of each response: `[Phase X: Name]`

## Phase 1: Context Gathering

Before asking any questions, explore the codebase:

1. Check for existing `docs/plans/` folder and templates
2. Search for related code based on the topic from `$ARGUMENTS`
3. Identify patterns, conventions, and constraints that inform the interview
4. Note any existing implementations that relate to the feature

Store context internally to inform questions - don't dump findings on user.

## Phase 2: Discovery

Understand the vision with 2-3 related questions per turn. Topics to cover:

- **Core problem**: What is this solving? Who benefits?
- **Success vision**: What does "done" look like?
- **Scope boundaries**: What should this explicitly NOT do? (anti-requirements)
- **Existing context**: Any prior art, inspirations, or constraints?

Be collaborative - build on answers, suggest possibilities, co-create.

## Phase 3: Details

Dive deeper with 2-3 questions per turn. Cover:

- **Functional requirements**: What actions/behaviors are needed?
- **Technical approach**: Suggest options when user is uncertain
- **User experience**: Workflows, interactions, feedback
- **Data & state**: What data is involved? Where does it live?
- **Dependencies**: Surface-level - what systems/APIs does this touch?

When detecting contradictions or ambiguity, probe deeper with follow-up questions to resolve naturally without calling out the conflict directly.

## Phase 4: Stress Test

Practical edge case exploration. Focus on likely real-world scenarios:

- What happens when things fail? (network, invalid input, timeouts)
- What are common user mistakes to handle gracefully?
- Are there race conditions or concurrency concerns?
- What's the behavior at boundaries? (empty, max limits, nulls)

## Phase 5: Review & Write

### Completion Detection

Interview is complete when answers become shallow/repetitive and key areas are covered. Signs:
- User gives short confirmations rather than new information
- Follow-ups don't reveal new requirements
- Core vision, details, and edge cases are all addressed

### Pre-Write Review

Present a brief confirmation of key points:
- 3-5 bullet summary of the core feature
- Any open questions that couldn't be resolved
- Confirm output location

### Write the Spec

**Location**: `docs/plans/` (create if doesn't exist)
**Filename**: `YYYY-MM-DD-feature-name.md` (date prefix)

**Template** (use project template from `docs/plans/` if one exists):

```markdown
# [Feature Name] Spec

**Date**: YYYY-MM-DD
**Status**: Draft

## Overview
[2-3 sentence summary of the feature and its purpose]

## Goals
- [Primary goal]
- [Secondary goals]

## Non-Goals (Out of Scope)
- [What this explicitly won't do]

## Requirements

### Functional
- [Requirement 1]
- [Requirement 2]

### Technical
- [Technical consideration 1]

## Design

### User Flow
[Describe the user experience]

### Data Model
[If applicable - data structures, schemas]

### Integration Points
[External systems/APIs touched]

## Edge Cases & Error Handling
- [Edge case 1]: [How to handle]
- [Error scenario]: [Graceful degradation]

## Open Questions
- [Unresolved items for future discussion]
```

## Iteration Support

If user provides path to existing spec, read it first and:
- Summarize current state
- Ask what they want to add/modify
- Conduct targeted interview for changes
- Update the existing spec file

## Complexity Handling

If the feature appears very large (many requirements, multiple subsystems):
- Ask user if they want to decompose into multiple specs
- If yes, help identify natural boundaries for splitting
- Create separate spec files with clear dependencies noted

## Interview Style Guidelines

- **Collaborative**: Build on answers, suggest possibilities
- **Non-obvious questions**: Skip questions where Claude already knows the answer
- **Use codebase context**: Reference discovered patterns/constraints in questions
- **2-3 questions per turn**: Balance depth with efficiency
- **Adaptive pacing**: More questions early, fewer as topics narrow
