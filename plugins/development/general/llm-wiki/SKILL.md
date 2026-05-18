---
name: llm-wiki
description: Use when the user wants to bootstrap, ingest into, query, or maintain a persistent personal knowledge wiki. All wikis live as subdirectories under the user's Obsidian vault at ~/Documents/Dev/wikis/. Triggers include "set up a wiki for X", "create a knowledge base for Y", "ingest this into my wiki", "lint the wiki", "what does my wiki say about Z", or being invoked in any path under ~/Documents/Dev/wikis/.
---

# LLM Wiki

## Overview

The user keeps an Obsidian vault at **`~/Documents/Dev/wikis/`**. Each individual wiki is a **subdirectory** of that vault — e.g. `~/Documents/Dev/wikis/forward360/`, `~/Documents/Dev/wikis/philosophy/`. Obsidian sees the whole vault as one graph; subdirectories are topic-bounded areas with their own conventions but sharing the cross-link graph.

Three architectural layers per wiki:
- **`raw/`** — immutable source documents the user curates. Claude reads, never writes.
- **Topic-root `.md` files** — Claude-owned wiki pages. Flat at the topic root for clean Obsidian graph view.
- **`CLAUDE.md`** at the topic root — the per-wiki schema. Conventions live here. This is what makes Claude a disciplined wiki maintainer for THIS specific topic.

See `pattern-reference.md` for the fuller philosophy.

## When to use

**Bootstrap mode** — user wants a new wiki. Triggers: "set up a wiki for X", "create a knowledge base for Y". Goal: create the subdirectory at `~/Documents/Dev/wikis/<slug>/`, scaffold the structure, write the schema.

**Operational mode** — current working directory is under `~/Documents/Dev/wikis/<some-topic>/` AND that topic's `CLAUDE.md` exists. Operations: ingest a new source, query the wiki, lint for health. Always defer to the topic's own `CLAUDE.md` for specifics.

**Don't use for:**
- Production retrieval systems — this is for human-curated knowledge bases
- Code projects — project conventions go in the project's own `CLAUDE.md`, not here

## Bootstrap workflow

Default vault: `~/Documents/Dev/wikis/` (do not ask where; this is the user's Obsidian vault).

You need answers to the questions below. **Accept anything the user pre-answered in their opening message; only ask the rest, one question at a time.** Never re-ask what was just stated.

1. **Topic slug** — short, kebab-case directory name. E.g. `forward360`, `philosophy`, `reading-2026`, `competitive-analysis-q3`. Suggest one based on the user's stated domain; confirm.
2. **Domain** — what is this wiki about? Shapes the schema. (One sentence answer is fine.)
3. **Source types** — web articles? PDFs? podcasts? meeting transcripts? books? Determines per-source-type conventions.
4. **Per-source layout** — single-file sources (one `.md` per source under `raw/<type>/<slug>.md`) OR directory-per-source (when a source has multiple files: notes + quotes + meta). Mixed is fine; document it.
5. **Image handling** — will sources have images? Obsidian Web Clipper + the download-locally hotkey is the standard answer. If yes, also create `raw/_assets/`.

Then scaffold at `~/Documents/Dev/wikis/<slug>/`:

```
~/Documents/Dev/wikis/<slug>/
  CLAUDE.md         # schema for this topic
  index.md          # catalog (visible at topic root in Obsidian)
  log.md            # chronological event log
  raw/              # immutable sources
    .gitkeep
    <source-type-subdirs>/  # per source-types answer
      .gitkeep
```

Wiki pages (entity / concept / theme pages) live as flat `.md` files at the topic root alongside `index.md` and `log.md`. Obsidian's graph view works best with flat structure; categorization is via YAML frontmatter and the `index.md` catalog, not directory nesting.

Use `templates.md` for the starting content of `CLAUDE.md`, `index.md`, and `log.md`. **Customize aggressively per the interview answers** — domain name in H1 + frontmatter, source-types section reflects reality, and `index.md` categories renamed per domain (not generic).

**Obsidian conventions are the default:**
- Cross-references use `[[page-slug]]` (NOT `[text](path.md)`)
- YAML frontmatter on every wiki page
- Page slugs are lowercase kebab-case

The user's vault is one shared graph. Pages in this topic CAN link to pages in other topics via `[[../<other-topic>/<page>]]` if relevant — but in practice, keep links within the topic unless there's a strong reason to cross.

After scaffolding:
1. `cd` into the new topic directory.
2. The vault is already a git repo OR isn't (check `git -C ~/Documents/Dev/wikis status` first). If it isn't, do NOT init one without asking — the user may be using a different sync strategy (Obsidian Sync, iCloud, etc.). If it IS a repo, stage and commit the bootstrap.
3. Tell the user: "Bootstrapped at `~/Documents/Dev/wikis/<slug>/`. Drop a source into `raw/<subdir>/` and tell me to ingest it. Conventions are in `CLAUDE.md` — we'll evolve them as we go. Obsidian should see the new subdirectory in your vault sidebar."

## Operational workflows

When `cwd` is under `~/Documents/Dev/wikis/<topic>/` and that topic has a `CLAUDE.md` identifying it as an LLM-maintained wiki: **load and follow that `CLAUDE.md`** before each operation. The topic's schema may override anything below.

### Ingest

1. Read the source from `raw/`.
2. Discuss key takeaways with the user (1-3 bullets). Confirm direction before mass page edits.
3. Write a per-source summary page at the topic root: `<source-slug>.md` with YAML frontmatter (`category: source`, `sources: []`, etc.).
4. Identify which existing wiki pages need updates (entities, concepts, themes). Touch 5-15 pages, not 50.
5. Add `[[wikilinks]]` cross-references where natural.
6. Update `index.md` — add the new source page + any new pages created.
7. Append `log.md`: `## [YYYY-MM-DD] ingest | <Source Title> — <one-line takeaway>`

### Query

1. Read `index.md` first to locate relevant pages.
2. Read the pages (not raw sources unless wiki content is insufficient).
3. Synthesize an answer with `[[wikilink]]` citations to wiki pages.
4. **Offer to file the answer back** as a new wiki page if it surfaced useful synthesis. Don't let good answers die in chat history.
5. Append `log.md`: `## [YYYY-MM-DD] query | <one-line question summary>`

### Lint

1. Sample claims across pages; flag potential contradictions.
2. Find pages whose claims may be stale (newer sources superseded them).
3. Find orphan pages (no `[[wikilink]]` inbound from any other page).
4. Find missing pages (entities/concepts mentioned but not yet given their own page).
5. Suggest cross-references to add.
6. Suggest questions to investigate next, or sources to look for.
7. Append `log.md`: `## [YYYY-MM-DD] lint | <N findings>` plus a structured list.

Lint **flags**; never auto-edits. The user decides what to act on.

## Common mistakes

- **Mixing raw and wiki content** — `raw/` is immutable; everything else is Claude-owned. Don't summarize inside a `raw/` file.
- **Bootstrapping outside the vault** — wikis go under `~/Documents/Dev/wikis/<slug>/`. Don't create one elsewhere.
- **Inventing your own viewer conventions** — the vault is Obsidian. Always use `[[wikilinks]]`, never `[text](path.md)`.
- **Skipping the log** — append every operation. Use the consistent prefix `## [YYYY-MM-DD] <op> | <summary>` so `grep "^## \[" log.md | tail -10` works.
- **Ingesting + querying + linting in one breath** — these are different mental modes. Do one at a time.
- **Touching too many pages per ingest** — 5-15 is healthy; 50 is wrong.
- **Not respecting the topic's `CLAUDE.md`** — it defines that wiki's conventions; this skill's defaults are starting points the schema may override.
- **`git init`ing the vault without asking** — the user may sync via Obsidian Sync, iCloud, or something else. Check, ask if unclear, default to "don't touch git config."

## Quick reference

| Operation | Reads | Writes | Logs |
|---|---|---|---|
| Bootstrap | nothing | `~/Documents/Dev/wikis/<slug>/` scaffold + schema | first log entry |
| Ingest | one source + relevant wiki pages | source page + updated wiki pages + index | ingest entry |
| Query | index + relevant pages | (optional) new synthesis page | query entry |
| Lint | all wiki pages | nothing (flags only) | lint entry with findings |
