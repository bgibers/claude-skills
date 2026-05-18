# LLM Wiki — pattern reference

The fuller philosophy behind the skill. Load this when you need to explain the pattern to a user, or when you're making a non-obvious design call during bootstrap or operations.

## The core idea

Most LLM-and-documents experiences look like RAG: upload a collection of files, the LLM retrieves chunks at query time, generates an answer. Stateless. The LLM rediscovers knowledge from scratch on every question. Ask a subtle question requiring synthesis across five documents and the LLM has to find and piece together fragments every time. Nothing accumulates. NotebookLM, ChatGPT file uploads, and most RAG systems work this way.

The wiki pattern is different. Instead of just retrieving from raw documents at query time, **the LLM incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files that sits between the user and the raw sources. New source arrives → the LLM doesn't just index it. It reads, extracts key information, integrates it into the existing wiki — updating entity pages, revising topic summaries, flagging where new data contradicts old claims, strengthening or challenging the evolving synthesis. Knowledge is compiled once and kept current, not re-derived per query.

The key difference: **the wiki is a persistent, compounding artifact.** Cross-references are already there. Contradictions have already been flagged. Synthesis already reflects everything that's been read.

The user almost never writes the wiki themselves — the LLM writes and maintains all of it. The user is in charge of sourcing, exploration, and asking the right questions. The LLM does the grunt work — summarizing, cross-referencing, filing, bookkeeping — that makes a knowledge base actually useful over time.

In practice the workflow looks like: agent on one side, a markdown viewer (Obsidian, VSCode, etc.) on the other. The agent makes edits based on conversation; the user browses the results — following links, checking the graph view, reading updated pages. The viewer is the IDE; the LLM is the programmer; the wiki is the codebase.

## Where this pattern fits

- **Personal**: tracking your own goals, health, psychology, self-improvement — journal entries, articles, podcast notes, building up a structured picture of yourself over time
- **Research**: going deep on a topic over weeks or months — reading papers, articles, reports, and incrementally building a comprehensive wiki with an evolving thesis
- **Reading a book**: filing each chapter as you go, building out pages for characters, themes, plot threads. By the end, a rich companion wiki
- **Business/team**: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Wiki stays current because the LLM does the maintenance no one wants to do
- **Competitive analysis, due diligence, trip planning, course notes, hobby deep-dives** — anything where knowledge accumulates over time and benefits from being organized rather than scattered

## Architecture (three layers, strict separation)

**Raw sources** — the user's curated collection. Articles, papers, images, data files. Immutable from the LLM's perspective. This is the source of truth.

**The wiki** — a directory of LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, overviews. The LLM owns this layer entirely. Creates pages, updates them when new sources arrive, maintains cross-references, keeps everything consistent. User reads; LLM writes.

**The schema** (`CLAUDE.md` at the wiki root) — tells the LLM how this specific wiki is structured, what the conventions are, what workflows to follow. This is what makes the LLM a disciplined wiki maintainer rather than a generic chatbot. Co-evolved between user and LLM over time as conventions get figured out for the specific domain.

## Operations (the four verbs)

### Bootstrap

Set up a new wiki. One-time per knowledge base. The skill interviews the user on domain + source types + viewer, then scaffolds the directory and writes the initial `CLAUDE.md`. The user can (and should) revise the schema as they figure out what works.

### Ingest

User drops a new source in `raw/` and tells the LLM to process it. The LLM reads the source, discusses key takeaways with the user, writes a summary page, updates the index, updates affected entity/concept pages, appends to the log. One source might touch 5-15 wiki pages.

Personally curated style: ingest sources one at a time and stay involved — read the summaries, check the updates, guide the LLM on what to emphasize. Batch style: dump many sources at once with less supervision. Either works; pick what fits.

### Query

The user asks a question. The LLM searches the wiki (index first, then relevant pages), synthesizes an answer with citations. Answer formats vary by question: markdown page, comparison table, slide deck (e.g. Marp), chart (matplotlib).

**Key insight:** good answers can be filed back into the wiki as new pages. A comparison the user asked for, an analysis, a connection discovered in conversation — these are valuable and shouldn't disappear into chat history. The exploration compounds in the knowledge base just like ingested sources do.

### Lint

Periodically health-check the wiki. Look for: contradictions between pages, stale claims that newer sources superseded, orphan pages with no inbound links, important concepts mentioned but lacking their own page, missing cross-references, data gaps that could be filled by web search. Lint **flags** — it never auto-edits. The user decides what to act on. The LLM is good at suggesting new questions to investigate and new sources to seek.

## Indexing and logging

Two special files help navigation as the wiki grows. Different purposes.

**`wiki/index.md`** is content-oriented. A catalog of every page — link, one-line summary, optional metadata (date, source count). Organized by category. LLM updates it on every ingest. When answering a query, the LLM reads the index FIRST to find relevant pages, then drills in. Works surprisingly well at moderate scale (~100 sources, hundreds of pages) — avoids embedding-based RAG infrastructure.

**`wiki/log.md`** is chronological. Append-only record of what happened when. Useful tip: if entries start with a consistent prefix (e.g. `## [2026-05-17] ingest | Article Title`), the log is parseable with unix tools — `grep "^## \[" log.md | tail -5` gives the last 5 entries. Gives a timeline of the wiki's evolution and helps the LLM understand recent activity.

## Optional: search at scale

At small scale the index file is enough. As the wiki grows past ~100-200 pages, proper search starts to matter. Options:

- **qmd** — a local search engine for markdown files with hybrid BM25/vector search and LLM re-ranking, all on-device. Has both a CLI (LLM shells out) and an MCP server (LLM uses as native tool).
- **Naive grep-based search** — for narrow domains, `rg` over the wiki is often fine. The LLM can vibe-code a small wrapper.
- **Custom embeddings index** — only worth it past several hundred pages.

Don't reach for search until you actually need it.

## Tips and tricks

- **Obsidian Web Clipper** is a browser extension that converts web articles to markdown. Drops them directly into the configured directory. Very useful for quick source capture.
- **Download images locally** in Obsidian: Settings → Files and links → "Attachment folder path" set to `raw/assets/`. Then Settings → Hotkeys → "Download attachments for current file" → bind a hotkey. After clipping, hit the hotkey; images land on disk. Lets the LLM view and reference images directly. Note: LLMs can't natively read markdown with inline images in one pass — workaround is to read text first, then view referenced images separately.
- **Obsidian's graph view** is the best way to see the shape of the wiki — what's connected, which pages are hubs, which are orphans.
- **Marp** is a markdown-based slide deck format. Obsidian has a plugin. Generate slides directly from wiki content.
- **Dataview** (Obsidian plugin) runs queries over page frontmatter. If the LLM adds YAML frontmatter (tags, dates, source counts), Dataview generates dynamic tables and lists.
- The wiki is just a git repo of markdown files. Version history, branching, collaboration — all free.

## Why this works

The tedious part of maintaining a knowledge base is not the reading or thinking — it's the bookkeeping. Updating cross-references. Keeping summaries current. Noting when new data contradicts old claims. Maintaining consistency across dozens of pages. Humans abandon wikis because maintenance grows faster than value. LLMs don't get bored, don't forget to update cross-references, and can touch 15 files in one pass. The wiki stays maintained because the cost of maintenance is near zero.

The human's job: curate sources, direct analysis, ask good questions, think about what it all means.
The LLM's job: everything else.

The idea is related in spirit to Vannevar Bush's Memex (1945) — a personal, curated knowledge store with associative trails between documents. Bush's vision was closer to this than to what the web became: private, actively curated, with the connections between documents as valuable as the documents themselves. The part he couldn't solve was who does the maintenance. The LLM handles that.

## Honest caveats

- **The overhead is real.** Disciplined ingest matters. A wiki that goes stale because the user stops capturing sources becomes worse than no wiki — it gives a false sense of completeness while missing the last six months.
- **Voice drift.** LLM-written wiki content sounds like LLM-written content unless the schema enforces a voice. Spend bootstrap effort getting the style guidance right.
- **The pattern is for KNOWLEDGE BASES, not production retrieval.** If a production system needs to retrieve content at runtime, it should retrieve from the raw sources via a proper retrieval architecture (chunk-RAG, vector DBs, etc.). The wiki is a human-readable, LLM-maintained synthesis layer for a person to use. The two patterns can coexist — production system retrieves chunks for chat; LLM wiki captures organizational knowledge for the team — but they are distinct.
- **`CLAUDE.md` co-evolves.** Don't expect the initial bootstrap to be the final version. Plan to revise the schema as the user discovers what conventions actually work for their domain.

## Note on adaptation

This pattern is intentionally abstract about specifics. The exact directory structure, schema conventions, page formats, tooling — all depend on the user's domain, preferences, and LLM. Everything mentioned is optional and modular. Pick what's useful, ignore what isn't. The bootstrap interview surfaces the relevant choices; the `CLAUDE.md` captures them; the wiki evolves from there.
