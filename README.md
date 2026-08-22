# Atlas

A template for an **Atlas**: a personal knowledge base that an LLM agent builds and maintains as
plain, interlinked markdown — and that you can *query* like a graph.

Atlas = Andrej Karpathy's **LLM wiki** pattern (raw sources → agent-written wiki → schema) **plus a
typed, queryable overlay**: typed-edge frontmatter, dates, and status, governed by a small type
registry. So alongside "what do I know about X?" it answers "what do I owe Theo?", "what's
overdue?", "what's in the Health area?" — while staying plain files in git, with no database or
server.

## Use this template — don't fork

This is a GitHub **template repository**. To start your own Atlas, click
**"Use this template" → Create a new repository** and make it **private** — your knowledge lives
there. That gives a clean, independent repo with none of the fork baggage (forks of a public repo
stay public and keep an upstream link). Forking is for contributing back to *this* scaffold, not
for your private knowledge base.

```bash
gh repo create my-atlas --private --template atlas-survey/atlas
```

You can still pull in template improvements later by copying an updated `CLAUDE.md` /
`Wiki/Legend.md`.

## Pairs with Basemap

An Atlas is just files — any agent can drive it. For a full self-hosted runtime around it —
Claude Code dev/knowledge agents in tmux, a drag&drop Kanban over `Tasks/` where every change
commits through a serial queue, a dashboard of project cards, and a plugin store you install from
— see the companion runtime **[Basemap](https://github.com/atlas-survey/basemap)**. That repo is
private while it settles, so the link 404s unless you have been given access; ask if you want in.

The task schema here (`type: task`, `status: inbox|next|doing|waiting|done`, `due`, `priority`,
`for_project`, `area`) is exactly what its Kanban reads and writes; point Basemap's `VAULT_PATH` at
your Atlas and the board is live.

Your running Basemap instance is called a **Lab**. Its guided setup is the **Surveyor**, and its
plugin store is the **Map Room**.

## What's in here

- **`CLAUDE.md`** — *the Guide*: the canonical operating manual (schema, workflows, write
  discipline). Auto-loaded by coding agents.
- **`Wiki/Legend.md`** — *the Legend*: the registry of node types, edge types, and properties — the
  key to the map's symbols.
- **`Wiki/`** — the knowledge base (synthesis pages), with `index.md` (content catalog) and
  `log.md` (append-only timeline).
- **`Tasks/`** — first-class `type: task` to-dos / obligations.
- **`raw/`** — immutable source documents the wiki is built from.
- **`data/`** — gitignored; an optional machine projection for a dashboard/UI.

## First moves

1. Create your repo from this template (above), clone it, and open it with a coding agent —
   `CLAUDE.md` loads automatically and *is* the operating manual.
2. Drop something into `raw/` — a saved article, a PDF converted to markdown, pasted notes.
3. Ask the agent to ingest it. It writes a `Wiki/Sources/` page, creates or extends the entity and
   concept pages the source touches, adds typed edges, updates `Wiki/index.md`, and appends to
   `Wiki/log.md`.
4. Repeat. The value is in the compounding: page five is cross-linked to pages one through four.

Nothing here is required up front. A page with no typed fields is valid; add a typed key the moment
a query would benefit. That gradual typing is the whole design — see `CLAUDE.md` §0.

## Lineage

- Andrej Karpathy's **LLM wiki** — the raw → wiki → schema pattern.
- Google's **Open Knowledge Format** (<https://github.com/GoogleCloudPlatform/knowledge-catalog>) —
  the same markdown-as-knowledge substrate as an open standard. Atlas stays OKF-compatible and adds
  the typed/temporal overlay OKF deliberately omits.

## License

MIT — see [`LICENSE`](LICENSE).
