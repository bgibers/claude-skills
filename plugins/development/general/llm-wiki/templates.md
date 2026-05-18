# Bootstrap templates

All wikis live under `~/Documents/Dev/wikis/<topic-slug>/`. Three files get created during bootstrap. Customize each per the interview answers.

---

## `CLAUDE.md` (per-topic schema — lives at `~/Documents/Dev/wikis/<slug>/CLAUDE.md`)

```markdown
---
type: llm-wiki
domain: <FILL IN — e.g. "Forward 360 internal knowledge", "philosophy reading", "competitive analysis on X">
created: <YYYY-MM-DD>
viewer: obsidian
vault_path: ~/Documents/Dev/wikis/<slug>
---

# <Domain> — LLM Wiki

This directory is an LLM-maintained knowledge wiki, a subdirectory of my Obsidian vault at `~/Documents/Dev/wikis/`. Claude reads `raw/` (immutable, user-curated) and writes/maintains all other markdown files at this topic root. I read and edit in Obsidian; Claude does the maintenance.

## Layers

- `raw/` — source documents. Immutable. **Claude never edits files here**, only reads.
- Topic root `.md` files — Claude-owned wiki pages. Flat structure for clean Obsidian graph view.
- This file — the schema. Conventions live here. Co-evolved between me and Claude.

## Source types in this wiki

<FILL IN per interview — examples:>
- **Web articles** clipped via Obsidian Web Clipper to `raw/articles/<slug>.md`
- **Meeting transcripts** dropped as `raw/meetings/YYYY-MM-DD-<topic>.md`
- **Books** as a directory per book: `raw/books/<book-slug>/notes.md` (+ optional `quotes.md`, `meta.md`)
- **Customer interview notes** under `raw/interviews/YYYY-MM-DD-<customer>.md`

## Page categories (at topic root, NOT subdirectories)

Wiki pages live flat at the topic root. Categorization is via YAML `category:` frontmatter, NOT directory nesting. v1 starts narrow; new categories require a design conversation.

<FILL IN per domain — examples for business knowledge wiki:>
- `category: source` — per-source summaries; one page per ingested source
- `category: entity` — people, products, organizations
- `category: concept` — topics, themes, recurring ideas
- `category: decision` — append-only record of decisions (filename: `YYYY-MM-DD-decision-slug.md`)

## Page conventions

Every wiki page has:
- YAML frontmatter: `slug`, `category`, `created`, `last_updated`, optional `sources: [<source-slug>, ...]`
- A top-level heading (H1) matching the title
- A "Sources" or "Related" section at the bottom with `[[wikilink]]` back-references

**Cross-references use `[[page-slug]]`** — this is an Obsidian vault. Never use `[text](relative/path.md)`. If linking to a page in another topic of the vault: `[[../<other-topic>/<page>]]`, but prefer to keep links within this topic.

## Operations

The `llm-wiki` skill defines the default ingest / query / lint workflows. Topic-specific overrides go here:

### Ingest
<FILL IN any domain-specific ingest rules. Examples:>
- For meeting transcripts: also extract any decisions into their own `YYYY-MM-DD-<slug>.md` pages with `category: decision`
- For customer interviews: update relevant `category: theme` pages
- Always update `index.md` and append to `log.md`

### Query
<FILL IN domain-specific overrides.>
- Default: read index → find relevant pages → synthesize with `[[wikilink]]` citations
- For "status of X" questions: prefer recent log entries + most-recently-updated decision pages

### Lint
<FILL IN domain-specific overrides.>
- Default: contradictions, stale claims, orphan pages, missing cross-refs
- For this domain: also flag any `category: decision` pages older than 90 days that haven't been revisited

## Style guidance

<FILL IN voice / tone preferences. Examples:>
- Third person on entity pages; first-person reserved for my own reflections
- Prefer compact bullet points over flowing prose for scannability
- Cite specific source slugs inline as `[[<source-slug>]]`, not "the article"

## What this wiki is NOT

- Not a production retrieval system. Production code retrieves from `raw/` directly, not from the LLM-generated wiki.
- Not a place to store secrets or PII without consent.
- Not a replacement for code documentation — project conventions belong in the project's own `CLAUDE.md`.
```

---

## `index.md` (catalog — at topic root)

**Important:** the category headers below are placeholders. **Rename them to fit the domain.** The right categories depend on what the wiki is about:

- Business / team knowledge: Sources / People / Concepts / Decisions / Themes
- Reading (books): Sources / Authors / Concepts / Arguments / Traditions
- Research deep-dive: Sources / Methods / Findings / Open questions / Threads
- Personal knowledge: Sources / Reflections / Habits / Goals / Themes
- Competitive analysis: Sources / Competitors / Capabilities / Pricing / Themes

Pick 3-6 categories that fit. Add new categories later as patterns emerge — don't pre-create empty ones for hypothetical content.

```markdown
# Index

The catalog of every page in this wiki. Updated on every ingest. Pages link via `[[wikilinks]]`.

## Sources

<empty — will fill as sources are ingested>

## <Category 2 — RENAME PER DOMAIN, e.g. "Authors", "People", "Competitors">

<empty>

## <Category 3 — RENAME>

<empty>

<add 1-3 more categories as appropriate; remove this comment block when done>

---

*This index is maintained by Claude. Read [[CLAUDE]] for conventions.*
```

---

## `log.md` (chronological event log — at topic root)

```markdown
# Log

Append-only record of wiki events. Format: `## [YYYY-MM-DD] <op> | <one-line summary>`.

Useful invocations:
- `grep "^## \[" log.md | tail -20` — last 20 events
- `grep "^## \[.*\] ingest" log.md` — all ingests

## [<YYYY-MM-DD>] bootstrap | wiki created for <domain>
```

---

## `raw/` structure

Per the per-source-layout interview answer:

```
raw/
  .gitkeep
  <source-type-subdir>/   # one per source type from the interview
    .gitkeep
```

Examples:
- Mixed sources: `raw/articles/`, `raw/meetings/`, `raw/interviews/`
- Just books: `raw/books/`
- With images: also `raw/_assets/` (underscore prefix keeps it at the top of the Obsidian sidebar)

---

## After bootstrap

Once `CLAUDE.md`, `index.md`, `log.md`, and the `raw/` skeleton exist, the wiki is bootstrapped.

1. Check if the vault is a git repo: `git -C ~/Documents/Dev/wikis status`. If it is, stage and commit the new subdirectory. If not, do NOT init one — the user may be using Obsidian Sync, iCloud, or another sync method. Ask if unclear.
2. Tell the user: "Bootstrapped at `~/Documents/Dev/wikis/<slug>/`. The new wiki should appear in your Obsidian sidebar. Drop a source into `raw/<subdir>/` and tell me to ingest it. Conventions are in `CLAUDE.md` — first ingest will validate whether the page conventions feel right."
