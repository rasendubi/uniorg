---
'uniorg': minor
'uniorg-parse': patch
'uniorg-stringify': patch
---

Add optional `affiliated` field to `TableOrg` and `TableTableEl`, and keep affiliated keywords on org tables in `uniorg-parse`.

Previously, `#+NAME:` and other affiliated keywords before an org table were dropped; only `table.el` tables kept them.

`uniorg-stringify` now skips the affiliated keywords of a node when `affiliated` is not set.
