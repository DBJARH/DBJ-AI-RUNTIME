---
title: "DBJ statuses"
version: 0.1
# statuses live here, not only in the body text, so tooling can read them
# directly from the front matter: validate a document's status values,
# build a kanban view, or check conformance, without scraping markdown/HTML.
statuses:
  - tbd
  - doing
  - done
  - none
---

Also available as: https://method.dbj.org/dbj_statuses.md

# Ubiquotus DBJ statuses

Reusable status markup and CSS, shared by domain's requirements/deliverables documents, and other. Copy this whole file's content where statuses are needed.


Statuses live in the gray matter, not only in the body text, so tooling can read them
directly from the front matter : validate a document's status values,
build a kanban view, or check conformance, without scraping markdown/HTML.

```html
---
statuses:
  - tbd
  - doing
  - done
  - none
---
```

status markup, copy verbatim into the status column:

```html
<b class="dbj_tbd"></b>
<b class="dbj_doing"></b>
<b class="dbj_done"></b>
<b class="dbj_none"></b>
```

<style>
b.dbj_tbd, b.dbj_doing, b.dbj_done, b.dbj_none { display:inline-block; border:none; font-weight:bold; color:#000; padding:1px 6px; border-radius:3px; white-space:nowrap; }
b.dbj_tbd { background:#f4a6a6; } b.dbj_doing { background:#f7e27a; } b.dbj_done { background:#a8dca8; } b.dbj_none { background:#fff; }
b.dbj_tbd::before { content:"t.b.d."; } b.dbj_doing::before { content:"doing"; } b.dbj_done::before { content:"done"; } b.dbj_none::before { content:"none"; }
</style>

**Example**

```html
| UID_TIMESTAMP | status | comments |
|---|---|---|
| 002-2026-DEC-06 | <b class="dbj_tbd"></b> | example row |
| 001-2026-DEC-06 | <b class="dbj_doing"></b> | example row |
| 000-2026-DEC-06 | <b class="dbj_done"></b> | example row |
| 000-2026-DEC-05 | <b class="dbj_none"></b> | example row |
```

| UID_TIMESTAMP | status | comments |
|---|---|---|
| 002-2026-DEC-06 | <b class="dbj_tbd"></b> | example row |
| 001-2026-DEC-06 | <b class="dbj_doing"></b> | example row |
| 000-2026-DEC-06 | <b class="dbj_done"></b> | example row |
| 000-2026-DEC-05 | <b class="dbj_none"></b> | example row |

