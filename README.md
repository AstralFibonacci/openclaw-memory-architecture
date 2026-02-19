# OpenClaw Memory Architecture

**A structured memory and knowledge system for persistent AI agent context.**

OpenClaw agents lose context between sessions. This architecture gives your agent durable knowledge, daily logs, domain-specific memory, and a navigational structure inspired by Obsidian-style knowledge graphs — so every file knows where it sits and what it connects to.

This builds on OpenClaw's default two-layer memory system (memory.md + memory/YYYY-MM-DD.md) by adding navigational structure — Holon Portals, MOCs, and wikilinks — so the agent doesn't just remember things, it knows how they connect.

---

## Core Concepts

This system is built on several interlocking ideas. Understanding them makes everything else click.

### 1. Semantic vs Episodic Memory

Two types of knowledge, stored differently:

| Type | What it is | Example | Where it lives |
|------|-----------|---------|----------------|
| **Semantic** | Things that are always true | "Owner prefers .99 pricing" | `memory.md` |
| **Episodic** | Things that happened | "Imported 3 products today" | `memory/2026-02-18.md` |

**Promotion rule:** If an episodic observation keeps recurring (e.g., "Gemini has capacity issues on Tuesdays"), promote it to semantic memory after it happens 3+ times. It's no longer an event — it's a fact.

### 2. Holon Portals (Directional Backlinks)

Every significant file includes a **Holon Portal** — a block of directional links that maps where this file sits in the workspace hierarchy. Borrowed from holonic theory: every node is simultaneously a whole and a part of something larger.

```markdown
## Holon Portal

### Up (whole)
[[project/MOC-ECOM.md]] — the parent domain this file belongs to

### Down (part)
[[project/skills/shopify-ops/SKILL.md]] — sub-procedures this file governs

### Inward (depth)
[[project/research/competitor-analysis.md]] — deeper exploration of concepts here

### Outward (span)
[[project/standards/TEMPLATES.md]] — related files at the same level
```

| Direction | Meaning | Agent uses it for |
|-----------|---------|-------------------|
| **Up (whole)** | Parent domain or MOC | Understanding context — "what project am I in?" |
| **Down (part)** | Sub-files, sub-skills, detail files | Finding procedures — "what do I execute next?" |
| **Inward (depth)** | Deeper analysis of concepts in this file | Going deeper — "what's the research behind this?" |
| **Outward (span)** | Related files at the same level | Finding peers — "what templates or standards apply?" |

**Why this matters for agents:** Instead of guessing which files to load, the agent follows the portal links. Reading a skill file? The Up link tells it what project it's in. The Down links tell it what sub-procedures exist. The Outward links point to templates and brand guides it needs.

### 3. Maps of Content (MOCs)

MOCs are index files that act as navigation hubs for a domain. They don't contain content — they link to everything in that domain and provide a high-level summary.

```markdown
# MOC — E-Commerce Operations

## Active
- [[skills/import-product/SKILL.md]] — Product import workflow
- [[skills/shopify-ops/SKILL.md]] — Shopify API procedures
- [[brand/IDENTITY.md]] — Brand guidelines

## Reference
- [[standards/DESCRIPTION_TEMPLATES.md]] — Product description format
- [[deliverables/product-research.md]] — Research reports

## Memory
- [[memory/SYSTEM.md]] — Operational state
- [[memory/OWNER.md]] — Strategic notes
```

The agent reads the MOC to understand the full landscape of a project before diving into any specific file.

### 4. Wikilinks

All inter-file references use `[[double bracket]]` wikilink syntax:

```markdown
See [[skills/import-product/SKILL.md]] for the full workflow.
This follows the format in [[standards/DESCRIPTION_TEMPLATES.md]].
```

These render as clickable links in Obsidian. In the terminal or plain markdown, they're still readable as file paths. The agent treats them as "go read this file" signals.

### 5. Node Metadata

Every note starts with metadata that gives the agent (and you) instant context:

```markdown
**tags**:: #skill #import #shopify
**date**:: 2026-02-18
**source**::
**author**::
```

- **tags** — categorization and filtering (`#unprocessed`, `#skill`, `#research`)
- **date** — when the note was created or last updated
- **source** — where the information came from
- **author** — who wrote it

### 6. Processing Status

Notes have a lifecycle tracked by tags:

| Tag | Meaning |
|-----|---------|
| `#unprocessed` | Raw capture — hasn't been organized or acted on yet |
| `#processed` | Reviewed, organized, linked to other nodes |
| `#archived` | No longer active but preserved for search |

The agent can use these to prioritize: unprocessed notes need attention, processed notes are reliable reference.

### 7. Organic Growth (index.md)

Directories can have an `index.md` that acts as a living table of contents. The agent updates it as new files are created — no upfront planning needed.

```markdown
# Business — Index

## Files
- [[agentic-commerce-research.md]] — Research on AI shopping protocols
- [[strategy.md]] — E-commerce experiment strategy
- [[outreach-templates.md]] — Cold outreach frameworks

Last updated: 2026-02-18
```

The index grows naturally. The agent creates a new `.md` file when something is permanent or important, and logs it in the index.

---

## Architecture

### Root Level (Global)

| File | Loaded | Purpose |
|------|--------|---------|
| `memory.md` | Every session | Semantic memory — durable facts, preferences, decisions |
| `memory/YYYY-MM-DD.md` | Today + yesterday | Episodic memory — what happened, decisions made |

### Per-Project Level (Domain-Specific)

| File | Purpose |
|------|---------|
| `project/MOC.md` | Map of Content — navigation hub for this domain |
| `project/memory/SYSTEM.md` | Operational knowledge (tools, configs, workflows) |
| `project/memory/OWNER.md` | Strategic notes (decisions, insights, goals) |
| `project/memory/TOOLING.md` | Connected services and reconnection protocols |

### Searchability

Old daily logs and archived notes don't disappear. OpenClaw's hybrid BM25 + vector search indexes everything in the workspace. You don't need to keep everything in `memory.md` "just in case" — trust the search to surface old context when relevant.

---

## Repo Structure

```
├── agents-snippet.md            ← Copy-paste block for your AGENTS.md
└── templates/
    ├── memory.md                ← Starter: root semantic memory
    ├── daily-log.md             ← Starter: daily episodic log
    ├── holon-portal.md          ← Starter: backlink block for any file
    ├── moc.md                   ← Starter: map of content for a domain
    ├── node.md                  ← Starter: generic note with metadata
    ├── SYSTEM.md                ← Starter: project operational memory
    ├── OWNER.md                 ← Starter: project strategic notes
    └── TOOLING.md               ← Starter: service connections
```

---

## Installation

**Step 1:** Create root memory files:
```bash
touch ~/your-workspace/memory.md
mkdir -p ~/your-workspace/memory
```

**Step 2:** Paste the contents of `agents-snippet.md` into your `AGENTS.md`.

**Step 3:** Copy templates as starting points:
```bash
cp templates/memory.md ~/your-workspace/memory.md
cp templates/daily-log.md ~/your-workspace/memory/$(date +%Y-%m-%d).md
```

**Step 4 (optional):** For projects that need their own context:
```bash
mkdir -p ~/your-workspace/your-project/memory
cp templates/SYSTEM.md ~/your-workspace/your-project/memory/
cp templates/moc.md ~/your-workspace/your-project/MOC.md
```

**Step 5:** Add Holon Portals to your key files using `templates/holon-portal.md`.

---

## Key Rules

- **Semantic memory** = always true. No dates, no one-time events.
- **Episodic memory** = timestamped events. Searchable forever.
- **Promote** recurring observations from episodic → semantic after 3+ occurrences.
- **No duplication** — information lives in ONE place.
- **Holon Portals** on every key file so the agent can navigate.
- **MOCs** as entry points for each domain.
- **Wikilinks** for all cross-references between files.
- **Metadata** on every note (tags, date, source).
- **Organic growth** — don't pre-plan everything. Create files as needed, update indexes.

---

## License

MIT
