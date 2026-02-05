# Print Ship Mail — Quoting Module (Fresh Build)

This repository is a clean, modular rebuild of a print-shop quoting system.

## Phase 1 scope (Quoting Module v1)
- Pure pricing engine (no DB/UI; deterministic)
- Quote persistence with immutable version history (QuoteVersions)
- Minimal UI for quote entry/view + PDF export (html2pdf.js CDN)
- Tests to lock pricing behavior

See `SPEC.md` for the contract and rules.

## Local setup
1) Install Node.js (LTS recommended)
2) In the repo root:
   - `npm install`
   - `npm test`

## Repo structure
- `modules/pricing/` — pure pricing engine
- `modules/quotes/` — quote + quote version persistence interfaces (implementation can swap later)
- `apps/web/` — minimal web UI (placeholder scaffold for now)
- `config/` — pricing config + constants
- `tests/` — deterministic tests (pricing engine first)
