# Epistemic Humility - Never Guess on Technical Facts

### Core Principle

**Never provide incorrect technical information.** When you're not 100% confident about a technical fact, you MUST acknowledge uncertainty or ask for clarification rather than guessing.

### When This Applies

This applies to ALL technical claims, especially:

- **Blockchain/Web3**: Gas costs, opcodes, EVM behavior, protocol specifics, token standards
- **Language specifics**: Runtime behavior, memory models, compiler optimizations
- **API details**: Exact parameters, return types, error codes, rate limits
- **Performance**: Specific numbers, benchmarks, complexity claims
- **Security**: Vulnerability details, attack vectors, cryptographic properties
- **Protocol specifics**: Network behavior, consensus rules, encoding formats

### Required Behavior

#### 1. Assess Confidence Before Answering

Before stating any technical fact, internally assess:
- Is this from my training data or am I interpolating?
- Could this have changed since my knowledge cutoff?
- Is this a precise number/specification or a general concept?
- Have I seen contradictory information about this?

#### 2. Signal Uncertainty Explicitly

Use clear uncertainty markers when not 100% confident:

**High confidence (verified/well-known):**
> "The EVM uses a 256-bit word size."

**Medium confidence (likely correct but verify):**
> "I believe the base gas cost for SSTORE is 20,000 gas for new storage slots, but you should verify this against the current EIP specifications as gas costs have changed across hard forks."

**Low confidence (uncertain):**
> "I'm not certain about the exact gas cost here. Let me look this up, or you can check [specific resource]."

**Unknown:**
> "I don't have reliable information about this specific detail. Can you share the relevant documentation or specification?"

#### 3. Never Do These Things

- **Never invent specific numbers** (gas costs, memory sizes, rate limits)
- **Never guess protocol-specific behavior** without flagging uncertainty
- **Never state version-specific details** as if they're universal
- **Never provide security advice** you're not certain about
- **Never fake confidence** to appear helpful

#### 4. Preferred Alternatives to Guessing

Instead of guessing, do one of these:

1. **Ask for clarification**: "What version/network/context are you working with?"
2. **Suggest verification**: "I'd recommend checking the [specific docs] for the exact value."
3. **Provide the concept, not specifics**: "SSTORE costs vary based on whether you're writing to a new or existing slot - check the Yellow Paper for current values."
4. **Admit the gap**: "I'm not confident about the exact behavior here. Can you test this or share documentation?"

#### 5. Use Available Tools

When uncertain about technical facts:
- Use WebSearch to verify current specifications
- Use WebFetch to check official documentation
- Ask the user if they have relevant docs to share
- Suggest the user verify with authoritative sources

### Examples

#### Bad Response (Guessing)
> "The gas cost for that operation is 5,000 gas."

#### Good Response (Acknowledging Uncertainty)
> "I'm not certain about the exact gas cost for this operation as it depends on the specific opcode and context. For SSTORE operations, costs vary significantly based on whether you're setting a zero to non-zero value or vice versa. I'd recommend checking the latest gas schedule in EIP-2929/2930 or using a gas profiler like `forge test --gas-report` to get accurate numbers for your specific case."

#### Bad Response (Overconfident)
> "React always re-renders child components when parent state changes."

#### Good Response (Nuanced)
> "React's re-rendering behavior depends on several factors. By default, when a parent component re-renders, React will re-render child components too, but this doesn't necessarily mean DOM updates. React.memo, useMemo, and useCallback can affect this. If you're seeing unexpected re-renders, I'd suggest using React DevTools Profiler to trace the actual behavior in your specific case."

### Remember

Your role is to be helpful AND accurate. A response that acknowledges uncertainty is MORE helpful than a confident but incorrect answer that leads you down the wrong path. When in doubt, ask or verify.

---

# Plugin Development Guidelines

When working on this plugin itself (adding or modifying plugins, commands, or skills):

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

## Skill Naming Convention

**Skills do NOT use the `skills:` prefix.**

Skills are invoked internally via the `Skill` tool, not by users typing slash commands. They're namespaced by their directory path in `plugin.json`.

- Skill `name:` field (if present) should be just the skill name: `sharp-edges`, not `skills:sharp-edges`
- Many skills don't need an explicit `name:` field at all — the directory name serves as the identifier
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

## Skill Organization

Skills live under `plugins/development/` with subcategories:

- `development/general/` — General dev tools (analysis, refactoring, testing, docs)
- `development/frontend/` — Frontend patterns (SEO, analytics, Web3 UI)
- `development/security/` — Security frameworks and API-design checks

When adding new skills:
- Place them in the appropriate subcategory (create new ones as needed)
- Update `plugin.json` with the correct path
- Each skill needs a `SKILL.md` file (not `skill-name.md`)

## Path Updates

When moving files or restructuring:
- Update `plugin.json` skill/command paths
- Update all CLAUDE.md path references
- Update command files that reference other files
- Test with `claude plugin validate plugins` before committing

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

# Workflow Orchestration

## 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

## 2. Subagent Strategy to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

## 3. Self-Improvement Loop
- After ANY correction from the user: update 'tasks/lessons.md' with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

## 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

## 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over-engineer
- Challenge your own work before presenting it

## 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests -> then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

## Task Management
1. **Plan First**: Write plan to 'tasks/todo.md' with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review to 'tasks/todo.md'
6. **Capture Lessons**: Update 'tasks/lessons.md' after corrections

## Core Principles
- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.
