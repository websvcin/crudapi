---
title: Dashboard config v2
parent: Features
nav_order: 6
---

# Dashboard config v2
{: .no_toc }

A richer, versioned shape for the generated config file — stable ids, a fixed vocabulary, merge-on-regenerate
so hand-edits survive, and save/history/restore reachable from the data API itself, not just the Config
Visualizer handoff.
{: .fs-6 .fw-300 }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## What's new in the vocabulary

A config generated today (`schemaVersion: 2`) carries:

- **Stable ids** — a group, entity, or field keeps the same id across a regenerate (entity id = table name,
  field id = column name, a group/block gets a minted slug) — the thing an edit attaches to.
- **`order`/`hidden`** on every group, entity, and field, instead of only a document-wide `hidden` flag.
- **A fixed icon set and a fixed named color set** — never a raw hex code or an arbitrary icon name, so
  every generated file renders consistently regardless of what a database happens to be called.
- **Real per-field facts** — `auto` (`increment`/`created`/`updated`/`uuid`/`generated`), `unique`/
  `uniqueWith`, `maxLength`, a real numeric range for `decimal` columns, and a richer `format` object
  (`decimals`, `currencyField`, `unit`, `dateStyle`) in place of the old plain-string `format`.
- **Table shapes** — `kind: "tree" | "link" | "lines"` is set automatically for a self-referencing table, a
  pure two-FK junction table, or a line-item child table, so a frontend doesn't need its own heuristics for
  these common shapes.
- **Smarter relation labels** — picking which column represents a linked row (e.g. `system_name` over a
  2-letter `country_iso`) now follows a tiered, whole-word-matching priority (name/title → label/display
  name → `first_name`+`last_name` combined → a `code` combination → the first safe text column as a last
  resort), instead of the first text column in whatever order the schema happened to return.
- **`titleField`** — every entity gets a real guess at its own display label (reusing the same relation-label
  logic against its own columns), so a lookup table with no obvious "name" column no longer falls back to
  showing a bare numeric id in another entity's linked-record samples.
- **A layout vocabulary** (`ui`, `views`, entity `detail`/`form`/`actions`/`labelSingular`/`subtitleField`,
  field `input`/`pick`, root `personas`) — all optional, schema-validated, never generator-written by
  default. A design-mode editor (MyDash's own) fills these in; CrudApi only validates the shape and keeps
  them across a regenerate.

## Merge-on-regenerate

Regenerating with `ifExists=replace` against an existing v2 file no longer silently discards hand-edits.
Matched by stable id, every human-editable property survives: group/entity labels and `order`/`hidden`,
an entity's whole `list` block (page size, default sort, search/filter fields), a field's `visibility`,
`input`, `placeholder`, an option's `label`/`color`/`order`, a relation's `labelFields`/`labelTemplate` —
but only once something has explicitly marked that relation guess as person-set, so a later fix to the
*guessing* logic still reaches every file nobody has hand-corrected. An entity dragged to a different group
by hand keeps that group on the next regenerate, rather than snapping back to wherever the fresh grouping
puts it. Schema-derived facts (the column list, `type`, `required`, a fresh relation target) always come
from the live schema, never from the old file.

The generate response reports `{kept, added, removed}` — which ids survived, which are new, which disappeared
because their table/column is gone. A missing file, a v1 file, or a malformed one has no stable ids to merge
from, so that case is always a full regenerate.

`mergeStrategy=scratch` on the generate call skips all of this and reproduces today's plain full-overwrite
behavior, if that's genuinely what you want.

## Save, history, and restore — as the signed-in person

Previously, editing, listing history, or restoring a saved config needed CrudAdmin's own admin/handoff
session (the Config Visualizer). Three new data-API routes let an app's own signed-in person do all three
directly, alongside the existing read:

| Method | Path | Does |
|---|---|---|
| `GET` | `.../database/config-file` | Reads the current file, plus its latest version id. |
| `PUT` | `.../database/config-file` | Saves a new version — pass the `version` you read it at; a stale version is refused `409 config_changed` with the real current one. |
| `GET` | `.../database/config-file/history` | Every save (generated, edited, or restored), who, when, and why. |
| `POST` | `.../database/config-file/restore` | Rolls the file back to a specific earlier version — goes through the same save path, so it shows up in history as its own entry. |

Every save of any kind — a generate, a hand-edit, or a restore — is attributed and reasoned in the stored
history, since the underlying git store (see [Publishing](generate-config-dashboards.html#publishing)) has
no commit-message/author concept this platform can rely on being queryable later.

## Related

- [Generate Config & dashboards](generate-config-dashboards.html) — triggering a generate, the AI step,
  publishing.
- [Row policies](row-policies.html) — a different, unrelated per-row concept; the lookup clause there can
  reference any table, not just a generated dashboard's own entities.
