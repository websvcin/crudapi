---
title: Row policies
parent: Features
nav_order: 2
---

# Row policies
{: .no_toc }

Limiting a role to *some rows* of a table, not just some tables — e.g. "Reader on `invoices`, but only
rows where `owner_id` is the signed-in caller."
{: .fs-6 .fw-300 }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

Created from a database's **Row policy** button on the [Databases](../tenant-console/databases.html) tab,
through a three-step builder.

## Step 1 — who, where, what

- **Which role** — the policy only affects keys/tokens using this *exact* role; every other role is
  unaffected. Pick from built-in or custom roles already defined on the
  [Roles](../tenant-console/roles.html) tab — a new role can't be created from inside this dialog.
- **Database** — fixed to whichever database's button you opened this from (so the table/column pickers
  can read its real schema). An **"Also apply this to every database in your workspace"** checkbox extends
  the same rule to every other database — but **only where a table and column of the exact same name
  exist**; it silently does nothing on a database that doesn't match, without any warning at save time.
- **Table** — read live from that database's real schema.
- **Action** — See rows / Add rows / Change rows / Delete rows. A role can be freely readable but still
  restricted on deletes (or vice versa) — each action needs its own policy if you want more than one
  constrained.

## Step 2 — which rows

Build one or more conditions (column + comparison + value), joined by **AND** (default) or **OR** — click
the small tag between two conditions to flip it. Conditions are read strictly in the order you built them.
Each condition's value is one of three things:

1. **A value I type** — an exact match, or "is one of" a list you build.
2. **Whoever is signed in right now** — the caller's own identity (see below), or a named field on their
   token.
3. **Look it up in another table** — the value comes from a row in a different table, found by matching
   one or more of *its* columns (optionally also against whoever is signed in).

{: .warning }
> **"Whoever is signed in right now" only means something for an app-login token (issuance-key JWT or
> LoginLink token).** An API key or Basic Auth login *is* the identity itself — there's no separate person
> behind it to match against, so this particular condition type has no effect for those credential types.
> An ordinary value condition (e.g. "status is Shipped") still applies to every credential type equally.

### A named field on the caller's token

By default, "whoever is signed in right now" means the JWT's subject (app login) or the Basic Auth
username — the only identity field those two methods have. Tick **"use a different field instead"** to
match against any other claim your own backend pushed onto that person's token (a Token Attribute) instead
— for example `region`, to limit a Reader to only the rows for their own territory. If that attribute is
missing from a given token, the rule matches **no rows** for that call — never every row.

### Looking the value up in another table

"Priya sees only the customers in her region" when *her* region lives in a different table (`employees`),
found by her email — not carried on her token at all. Pick the table to look in, add one or more **match**
columns (each itself either a fixed value or "whoever is signed in right now" — every match must hold at
once, there's no OR here), and the column to **take** the value from once a row matches.

```json
{ "region": { "lookup": { "table": "employees", "match": { "email": "caller.email" }, "take": "region" } } }
```

Resolved fresh on every request (never cached longer than a couple of minutes), as the system — never as
the caller, so it can read a table the caller itself has no access to. Several matching rows become "is one
of" those values; **no** matching row means the rule matches no rows at all, the same safe default as a
missing token attribute. Because the lookup table only exists in one schema, a policy using this must be
scoped to one specific database (not "every database in your workspace") — this builder enforces that for
you, and the table/columns you type are checked against that database's real schema when you save.

## Step 3 — review

A plain-language summary of exactly what the rule will do, with an optional "show the technical JSON"
toggle for the literal filter expression it compiles to, an optional note for your own team's reference,
and a required "I've read this and confirm it's correct" checkbox before saving.

## How it's enforced

The policy's condition is merged directly into the `filter` every matching request already builds — at the
exact same point [filtering](../api-reference/filtering-odata.html) is applied — so it can't be bypassed by
calling a different endpoint or omitting your own filter. On write actions (create/update/delete), a row
outside the policy's scope is refused with `403 row_policy_forbidden`, distinct from a plain `404`, so it's
clear the row exists but is off-limits rather than missing.

See [API reference → CRUD endpoints](../api-reference/crud-endpoints.html#errors) for exact error shapes,
and [Concepts → Authentication & credentials](../concepts/authentication-and-credentials.html#row-policies-restricting-which-rows-not-just-which-tables)
for how this fits into the broader permission model.
