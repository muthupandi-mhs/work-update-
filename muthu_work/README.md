# Muthu — Work Log

Continuous work log, one file per working day. Starts 24 Aug 2026, runs for as long as this role does.

## How to use this folder

- One file per working day: `YYYY-MM-DD.md`. Filenames sort chronologically on their own — no index needed.
- Inside each file: a table with **Project**, **Type** and **Assigned by** columns, so a day spanning multiple projects, kinds of work and requesters stays sortable/filterable at a glance:

  | Project | Type | Assigned by | Notes |
  |---|---|---|---|
  | e.g. hrms, NADI, Infra | Feature / Fix / Chore | Who asked for it | What got done — one row per distinct, concrete piece of work. |

  - **Assigned by** is the person who requested the work. Use `—` when it was self-directed or the requester isn't known.
  - **Type** is one of: **Feature** (new capability), **Fix** (bug/issue resolved), **Chore** (setup, maintenance, config — work that isn't a feature or fix but still real). Use whichever fits; don't force something into Feature/Fix if it's really just a Chore.
  - **Log actual work done, not decisions on their own.** A decision only earns a row if it's tied to concrete work in the same row — not a standalone note about something merely decided.
  - **Don't log documentation updates on their own.** Writing/updating a doc as a byproduct of real work isn't a row by itself — only the underlying feature/fix/infra work is.
  - Specific enough to be useful months later, light enough to keep up daily.
- Link to real files/docs/PRs touched instead of re-describing them.
- No file for a day with nothing notable — no filler entries.
