# 2026-12-05 — Repo setup and standing rules

## What was done
- Cloned the private GitHub repo `ekjog/ekjog` into `Project Ekjog\ekjog`.
- Added `.gitignore` so secrets (`.env`, recovery codes, keys) and private files (PDFs, `LOGO/`) can never be committed.
- Moved `plan.md` and `phase-0-spec.md` into `docs/` (content unchanged).
- Added the owner's standing rules to `CLAUDE.md` and renamed "Phase 0 status" to a general "Status" section.

## Why
- One place for project documents (`docs/`) keeps the repo root clean before app code arrives.
- The standing rules make every task end the same way: tested, committed, pushed, status updated, reported in Bangla.
- The tenant-isolation test rule protects the most important promise to shops: one shop never sees another shop's data.

## Known limit
GitHub Free cannot block merges on a private repo (branch protection needs a paid plan). Until then the rule is followed by discipline: a failing tenant-isolation test stops all other work until fixed.
