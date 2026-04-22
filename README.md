# 🧠 Krang — Personal Second Brain

> A persistent, compounding knowledge base built on [Obsidian](https://obsidian.md) + [Claude Code](https://claude.ai/code), based on [Andrej Karpathy's LLM Wiki pattern](https://x.com/karpathy).

---

## What is this?

Krang is a personal second brain — a structured vault where goals, learning, projects, and personal context live in one place, get richer over time, and are always accessible to Claude as an AI assistant.

The key difference from notes apps or RAG systems: **the wiki is the artifact**. Cross-references are already there. Synthesis already reflects everything added. Knowledge compounds like interest.

---

## Structure

```
Krang/
├── CLAUDE.md              # Instructions for Claude — read this first each session
│
├── wiki/
│   ├── goals/             # Personal and professional goals with progress tracking
│   ├── learning/          # Concepts being mastered, skill development
│   ├── people/            # Relationships, shared context, follow-ups
│   ├── areas/             # Life areas: health, finances, career, creativity
│   └── resources/         # Books, courses, tools worth referencing
│
├── _meta/
│   ├── index.md           # Master catalog of all pages
│   ├── log.md             # Chronological record of all operations (append-only)
│   ├── hot-cache.md       # ~500-word recent context summary for fast Claude boot
│   └── overview.md        # Executive summary of the whole vault
│
├── _templates/            # Note templates for each type
│   ├── goal.md
│   ├── concept.md
│   ├── person.md
│   ├── area.md
│   ├── resource.md
│   ├── source.md
│   └── reflection.md
│
└── .raw/                  # Drop source documents here (PDFs, articles, transcripts)
                           # Never modify — these are immutable originals
```

---

## Powered by

| Tool | Role |
|------|------|
| [Obsidian](https://obsidian.md) | Vault viewer, graph view, visual navigation |
| [Claude Code](https://claude.ai/code) | AI assistant — ingests, queries, maintains the wiki |
| [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | Plugin that powers `/wiki`, `/save`, `/autoresearch`, `/canvas` |

---

## How to use

### Start a session
Open Claude Code in this directory. Claude will read `CLAUDE.md` automatically.

For fast context loading, ask Claude:
```
Read _meta/hot-cache.md and tell me where we left off.
```

### Add a source
Drop any file (PDF, markdown, article export) into `.raw/`, then tell Claude:
```
ingest research-paper.pdf
```
Claude will extract key concepts, create wiki pages, and update the index.

### Query the vault
```
What do I know about [topic]?
```

### Save a conversation
```
/save
```
Files the current conversation as a note in the vault.

### Research a topic
```
/autoresearch [topic]
```
Claude runs a full research loop and files structured pages.

### Visual map
```
/canvas
```
Generates an Obsidian canvas from the current topic or conversation.

### Health check
```
lint the wiki
```
Scans for orphan pages, dead links, stale claims, and missing cross-references.

---

## Conventions

- All notes use **YAML frontmatter**: `type`, `status`, `created`, `updated`, `tags` (minimum)
- **Wikilinks** use `[[Note Name]]` format — filenames are unique, no paths needed
- `.raw/` is immutable — Claude never modifies source documents
- `_meta/log.md` is append-only — new entries go at the top
- `_meta/hot-cache.md` is overwritten each session — it's a cache, not a journal

---

## Visual setup (Obsidian)

After opening the vault in Obsidian:

1. **Settings → Appearance → CSS Snippets** → enable `vault-colors`
   - Colors folders by type in the file explorer
2. **Settings → Community Plugins** → install **Minimal Theme** for best results
3. **Graph View** → set group colors by folder path (see `.obsidian/snippets/vault-colors.css`)

---

## License

Private repository — personal use only.
