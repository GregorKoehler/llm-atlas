---
type: index
tags: [meta, registry, legend]
created: 2026-06-15
updated: 2026-06-15
---

# Legend — the type & edge registry

The **Legend** is the key to the Atlas's symbols: the current set of node types, edge keys, and
properties. It is **descriptive, not enforced** — a page with an unregistered key is still valid;
the Legend simply records what exists so the next writer reuses a key instead of coining a synonym.

**Look up before you coin.** Before adding a typed key, check this file and reuse one that fits. If
a new key is genuinely needed, append it here *in the same edit* that introduces it. **Fixed core**
keys (★) are used verbatim — no synonyms; snake_case; direction encoded in the key name (subject's
perspective: `owes` = I owe). Everything beyond the core is freeform-but-registered.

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
| ★ `stakeholders` | `[[Person]]` list | people involved in a project |
| `mentor` | `[[Person]]` | mentor relationship |
| `works_with` | `[[Person]]` list | collaborators |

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

## Log
- 2026-06-15 — seeded with the fixed core from the LLM Atlas template.
