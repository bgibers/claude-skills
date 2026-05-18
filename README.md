# Claude Skills

A personal Claude Code plugin with skills, agents, and commands for general development, frontend, and security work — plus a recommended workflow I've found effective.

---

## Start Here (Before Installing Anything)

If you're new to Claude Code, read/watch these first. The tooling below matters a lot less than how you actually *work* with the model.

1. **Claude Courses** — https://claude.com/resources/courses
   Official walkthroughs covering Claude and Claude Code fundamentals.
2. **[How Boris Uses Claude Code](https://howborisusesclaudecode.com/)** — quick read, worth every minute. This is the foundational mental model for configuring a repo well.
3. **[Superpowers](https://github.com/obra/superpowers)** — the single best skills pack I've found. Install this *first*. Everything in my recommended workflow below assumes you have it.

---

## Installation

### 1. Install Superpowers (required for the workflow below)

```bash
claude plugin marketplace add obra/superpowers-marketplace
claude plugin install superpowers@superpowers-marketplace
```

### 2. Install this kit

**Option A: Interactive UI (inside Claude Code)**

1. Run `/plugin` in any Claude Code session
2. Choose **Browse marketplaces → Add a marketplace**
3. Paste `bgibers/claude-skills` (or the full `https://github.com/bgibers/claude-skills` URL)
4. Browse the `claude-skills` marketplace and install the `skills` plugin

**Option B: CLI**

```bash
claude plugin marketplace add bgibers/claude-skills
claude plugin install skills@claude-skills
```

### 3. (Optional) Vercel React Best Practices

```bash
npx add-skill vercel-labs/agent-skills --skill vercel-react-best-practices -g -a claude-code -y
```

### Updating

Via UI: `/plugin` → select `skills` → **Update**.

Via CLI:
```bash
git pull
claude plugin update skills@claude-skills
```

---

## Make Your Own Skills Repo

I'd suggest forking this (or starting fresh) and building your own. Skills are for **specialized knowledge you want Claude to have on tap** — you can hand Claude URLs to codebases, links to docs, or reference material and it'll bake them into a skill you can reuse forever.

Example: I made [`seal-framework`](plugins/development/security/seal-framework) by pointing Claude at <https://frameworks.securityalliance.org/intro/introduction>. Now any repo I touch can pull in that entire security framework on demand.

Once Superpowers is installed, open your own repo, tell Claude *"I want to make a skill for X — here's a URL to the docs"*, and it'll scaffold it.

**Agents and hooks, on the other hand, belong in each individual repo** — not in a shared skills pack. They're for per-repo specialization: E2E test runners, a validator that knows this repo's build commands, a hook that reads something hyper-specific from a particular website, etc. Use the `setup-repository` skill (included here) to scaffold them per project.

---

## Recommended Workflow

My prompting loop, built on top of Superpowers:

```
1. UNDERSTAND  →  2. DESIGN  →  3. IMPLEMENT  →  4. COMPLETE
```

### Step 1 — Brainstorm (UNDERSTAND)

Fire off a prompt with as much high-level context as you can dump in. Example:

> "I want to plan an MVP for a CRM app. The company is `<X>`, we need to be able to `<Y>`, you can get inspiration from `<this site>`, and security is our highest priority. `<add high-level overview>`."

The `superpowers:brainstorming` skill should trigger and start asking you questions. **Be very detailed and critical here** — this is where the project gets shaped.

### Step 2 — Plan (DESIGN)

Once brainstorming finishes, `superpowers:writing-plans` kicks in. **Review the plan thoroughly and actually think about it.** This is really important — don't just let Claude do what it wants. Design the system as thoroughly as you can. Ask questions if you're curious about an approach. Fill in the gaps. *Be the engineer.* Claude's ideas are good but still not perfect.

### Step 3 — Audit the Plan

Before writing any code, ask Claude to audit its own plan:

> "Go through your plan and see if there are any gaps or unknowns."

Running this a few times catches a surprising amount.

### Step 4 — Implement

> "Let's start implementing this. You can break it up into smaller parts so I can test through each thing separately."

Break large plans into smaller manageable chunks. Test as you go.

### Step 5 — Test Thoroughly

Claude should invoke `superpowers:test-driven-development` automatically; if not, tell it to. Define behaviors *exactly as they should happen.* Thorough specs = good tests.

### Step 6 — Full Audit When "Done"

My favorite prompt once a feature feels complete:

> "Fully audit this project. Spin up an agent to review the architecture, one to clean the code, one to review backend best practices, one for frontend best practices."

The agents in this kit (`code-explainer`, `refactorer`, `style-enforcer`, `security-analyzer`, etc.) are designed to be orchestrated exactly like this.

### Step 7 — Security Pass

With the `seal-framework` skill:

> "Give me a full security audit of our codebase, and let's fix the issues."

Has been working really well.

---

This works for me. I suggest finding what works for *you* — the fun thing about engineering is everyone finds different solutions.

> *"At this point, humans are not the limiting factor because AI can't code. Humans are the limiting factor because they fail to define the system properly."*

---

## First Time in a New Repo

Before the workflow above, run the setup wizard in any new repository:

```
setup-repository
```

This is the [Boris Cherny workflow](https://howborisusesclaudecode.com/) applied to your repo. It walks through five areas and creates files in `.claude/` tailored to this specific project:

| What | Where | Purpose |
|---|---|---|
| `CLAUDE.md` | project root | Project context Claude reads every session — build commands, conventions, learnings |
| Slash commands | `.claude/commands/` | Workflow shortcuts: `commit-push-pr`, `test-and-fix`, `review-changes` |
| Agents | `.claude/agents/` | Repo-specific assistants: `verify-app`, `code-simplifier`, `build-validator` |
| Hooks | `.claude/settings.local.json` | Auto-formatting on edit, pre-approval of safe commands |
| Permissions | `.claude/settings.local.json` | Pre-approved commands so Claude doesn't prompt for routine operations |

Once set up, also run `/skills:claude-init-plus` to generate `CLAUDE.md` files at every package node in a monorepo workspace.

---

## What's Included

### Plugin Structure

```
plugins/
├── .claude-plugin/
│   └── plugin.json
├── CLAUDE.md                      # Runtime standards (epistemic humility, workflow)
├── agents/                        # 10 specialized agents
├── commands/                      # 2 slash commands
├── hooks/                         # Session hooks
└── development/                   # Skills
    ├── general/                   # 12 skills — code analysis, refactoring, tests, docs, wiki
    ├── frontend/                  # 3 skills — SEO, analytics, Web3 UI
    └── security/                  # 2 skills — SEAL framework, API sharp-edges
```

### Skills

**General Development (12)**
- `analyze-code` — Comprehensive code explanation and analysis
- `analyze-tech-debt` — Technical debt assessment and remediation plans
- `diagram-excalidraw` — Generate Excalidraw architecture diagrams
- `explore-codebase` — Understand how a codebase works
- `generate-tests` — Comprehensive test generation
- `llm-wiki` — Bootstrap, ingest into, and maintain persistent Obsidian knowledge wikis
- `optimize-prompt` — Prompt engineering optimization
- `refactor-code` — Safe refactoring with pattern application
- `research-topic` — External documentation and best practices
- `setup-repository` — Interactive Claude Code setup wizard
- `spec-interview` — Interview-driven spec creation
- `update-claude-docs` — Sync CLAUDE.md files after code changes

**Frontend (3)**
- `ga4-analytics` — GA4 event taxonomy, UTM hygiene, debugging
- `nextjs-seo` — Next.js SEO (metadata, sitemaps, Open Graph, structured data)
- `web3-frontend` — Wagmi/Viem/Starknet.js/Privy patterns

**Security (2)**
- `seal-framework` — Security Alliance organizational/protocol assessment
- `sharp-edges` — Error-prone APIs and dangerous configurations

### Agents

10 specialized agents in `plugins/agents/`:

- `agent-orchestrator` — Coordinates other agents for complex workflows
- `code-explainer` — Deep code analysis with pattern recognition
- `context-loader` — Codebase understanding and cross-agent context sharing
- `performance-analyzer` — Bottleneck identification and optimization
- `prompt-engineer` — Prompt optimization and testing
- `refactorer` — Safe incremental refactoring
- `researcher` — Architectural patterns, technology comparison, security
- `security-analyzer` — Vulnerability assessment and threat modeling
- `style-enforcer` — Multi-language style/convention enforcement
- `test-writer` — Comprehensive, deterministic test generation

### Commands

- `/skills:claude-init-plus` — Generate `CLAUDE.md` files at every package node in a workspace
- `/skills:update-claude-md` — Fast `CLAUDE.md` sync based on staged git changes

### How the skills plug into the workflow

| Phase | Superpowers skill | Skills from this kit |
|---|---|---|
| 1. Understand | `brainstorming` | `explore-codebase`, `research-topic`, `analyze-code`, `analyze-tech-debt` |
| 2. Design | `writing-plans` | `diagram-excalidraw`, `sharp-edges` |
| 3. Implement | `executing-plans`, `test-driven-development` | `web3-frontend`, `nextjs-seo`, `ga4-analytics`, `refactor-code` |
| 4. Complete | `finishing-a-development-branch` | `generate-tests`, `update-claude-docs`, `seal-framework` |

---

## License

MIT — see individual skill directories for specific attributions.