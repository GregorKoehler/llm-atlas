---
type: index
tags: [meta, registry, legend]
created: 2026-06-15
updated: 2026-08-22
---

# Legend — the type & edge registry

The **Legend** is the key to the Atlas's symbols: the current set of node types, edge keys, and
properties. It is **descriptive, not enforced** — a page with an unregistered key is still valid;
the Legend simply records what exists so the next writer reuses a key instead of coining a synonym.

**Look up before you coin.** Before adding a typed key, check this file and reuse one that fits. If
a new key is genuinely needed, append it here *in the same edit* that introduces it. **Fixed core**
keys (★) are used verbatim — no synonyms; snake_case; direction encoded in the key name (subject's
perspective: `owes` = I owe). Everything beyond the core is freeform-but-registered.

**Casing — why it differs by column:** edge/property **keys are snake_case** because they are
query-field *identifiers* (in most query dialects a hyphen reads as subtraction); node `type`
**values are kebab**
(`project-idea`) because they are quoted string *literals*. A dashboard can render this registry
live — scanning node/edge/property names actually used in frontmatter and diffing them against
this file (unregistered = drift/duplicate candidate; unused = count 0).

## Node types (`type`)

| Type | Means |
|---|---|
| `person` | a person — public-figure knowledge page, or a personal contact (`relationship: personal`) |
| `org` | an organization |
| `project` | committed work |
| `project-idea` | an exploratory idea hub (not yet committed) |
| `concept` | a synthesis page for an idea / topic |
| `topic` | a Map of Content hub linking related pages |
| `source` | a summary of a `raw/` source, linking back to it |
| `research` | a multi-source deep-research synthesis (no single original URL; preserves a References list) |
| `correspondence` | one conversation with a person over a channel — an email thread, or a rolling per-person chat (Teams/WhatsApp) page; lives in `Wiki/Correspondence/`, body is an append-only dated `## Thread` distillate |
| `task` | a to-do / obligation (lives in `Tasks/`) |
| `index` | a navigational catalog (`index.md`, this Legend) |
| `log` | an append-only timeline (`log.md`) |

## Edge types (typed links — value is one or more `[[wikilinks]]`)

| Key | Value | Means |
|---|---|---|
| ★ `owes` | `[[Person]]` | I owe them (obligation / task) |
| ★ `owed_by` | `[[Person]]` | they owe me |
| ★ `area` | `[[Area]]` | PARA area this belongs to |
| ★ `depends_on` | `[[Page]]` | prerequisite / blocker |
| ★ `for_project` | `[[Project]]` | task → its project |
| `for_project_idea` | `[[Project-Idea]]` | task → its `project-idea` hub (exploratory; parallels `for_project`) |
| ★ `stakeholders` | `[[Person]]` list | people involved in a project |
| `mentor` | `[[Person]]` | mentor relationship |
| `partner` | `[[Person]]` | romantic partner / significant other (symmetric personal relationship) |
| `works_with` | `[[Person]]` list | collaborators |
| `employer` | `[[Org]]` | person → their current employer |
| `past_employer` | `[[Org]]` list | person → a former employer (kept as a typed edge, since "who did I work with at X" is a queryable join) |
| `studied_at` | `[[Org]]` | person → a school/university they attended |
| `founder_of` | `[[Org]]`/`[[Project]]` | person → an organization/venture they founded (person-side complement of `created_by`) |
| `related` | `[[Page]]` list | symmetric sibling / cross-reference (not a prerequisite — use `depends_on` for that) |
| `extends` | `[[Page]]` | directed builds-on/superset relation (e.g. a protocol extension); not a blocker — use `depends_on` for that |
| `authored_by` | `[[Person]]` | a `source`/`research` page → the person who wrote/created it |
| `created_by` | `[[Person]]` | a thing → its creator/inventor (e.g. a tool → its principal author) |
| `cites` | `[[Page]]` list | intellectual reference / quoted source (not collaboration — use `works_with` for that) |
| `used_by` | `[[Project]]` list | a technique/tool → the project(s) that consume it (consumer direction; complements `depends_on`) |
| `parent_of` | `[[Org]]` | org → a division/subsidiary it owns |
| `subsidiary_of` | `[[Org]]` | org → its parent company (inverse of `parent_of`) |
| `acquired_by` | `[[Org]]` | org → the company that acquired it |
| `participants` | `[[Person]]` list | correspondence → the other part(ies) in the conversation (you are implicit) — THE join for "pull conversations with X" |

## Properties

| Key | Value | Means |
|---|---|---|
| ★ `relationship` | enum (`personal`) | marks a real contact vs. a public-figure page |
| ★ `status` | enum (`inbox`/`next`/`doing`/`waiting`/`done`) | task lifecycle |
| ★ `last_contact` | date | last interaction with a person |
| ★ `cadence_days` | int | desired contact interval |
| ★ `due` | date | deadline |
| ★ `created` / `started` / `done` | date | milestone transitions |
| `tags` | list | freeform categorization |
| `sources` | int | count of sources informing a synthesis page |
| `priority` | enum (`urgent`/`high`/`medium`/`low`) | task / card priority (surfaces on a Kanban; `urgent` = time-critical top tier above `high`) |
| `resolution` | enum (`obsolete` …) | why a `done` task closed *without* being carried out — distinguishes a cancelled task from a completed one. Pairs with `status: done`. |
| `channel` | enum (`email`/`teams`/`telegram`/`whatsapp`/`phone`/`in-person` …) | correspondence → the medium the conversation runs over |
| `thread_id` | string (list ok) | correspondence → channel-native pointer to the verbatim source, scheme-prefixed (`gmail:<threadId>`, `teams:<link>`) — the distilled→verbatim jump |
| `last_message` | date | correspondence → date of the newest message (live state, overwritten; enables "recent conversations" without parsing bodies). Sibling of `last_contact` (person-level) — bump both. |

## Log
- 2026-06-15 — seeded with the fixed core from the LLM Atlas template.
- 2026-07-06 — synced the generic key families that proved out in a year-scale reference Atlas:
  `research` node type; task edges `for_project_idea`; person edges `partner`, `employer`,
  `past_employer`, `studied_at`, `founder_of`; cross-reference edges `related`, `extends`;
  authorship/citation edges `authored_by`, `created_by`, `cites`, `used_by`; org-ownership edges
  `parent_of`, `subsidiary_of`, `acquired_by`; properties `priority`, `resolution`. Plus the
  snake_case-vs-kebab casing rationale. All optional — coin nothing until a query needs it.
- 2026-08-22 — caught the Legend up to Guide §6 *Correspondence is first-class*: `correspondence`
  node type, `participants` edge, `channel` / `thread_id` / `last_message` properties. `started` was
  already covered by the milestone row.
