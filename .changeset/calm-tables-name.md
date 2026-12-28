---
"uniorg": minor
"uniorg-parse": patch
---

Add `WithAffiliatedKeywords` to `TableOrg` and `TableTableEl`, and keep affiliated keywords on org tables in `uniorg-parse`.

Previously, `#+NAME:` and other affiliated keywords before an org table were dropped; only `table.el` tables kept them.
