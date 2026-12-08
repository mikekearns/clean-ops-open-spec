# Clean Ops Open Spec

![Clean Ops Open Spec](clean_ops_open_spec_hero.jpeg)

A vendor-neutral, machine-readable JSON-LD format for cleaning plans, updates, and verification — so a turnover note, a dilution ratio, and a photo-proof requirement survive a switch between a PMS, a turnover app, a CMMS, and a spreadsheet without being rebuilt by hand every time.

**Current version: v2.5** (2026-11-24) — see [CHANGELOG.md](CHANGELOG.md) for the full history.

- [SPEC.md](SPEC.md) — the specification, chapter by chapter
- [context.jsonld](context.jsonld) — the canonical JSON-LD `@context` every `.cleanops` document points at
- Canonical home, live examples, and a visual tour: https://cleanopsopenspec.org

## Why this exists

Today a cleaning plan lives inside whichever tool wrote it down last — a booking platform's free-text turnover note, a dispatch app's proprietary checklist, a CMMS work order, a spreadsheet, a chat thread. None of those formats talk to each other, so the same plan gets rebuilt from scratch at every handoff. Clean Ops Open Spec gives that plan one portable, versioned shape instead.

It doesn't invent safety rules — it carries the ones that already apply (EPA disinfectant directions, OSHA PPE/hazard communication, CDC surface-order guidance, FEMA Public Assistance audit requirements, the ANSI/ISSA cleaning management standard) in machine-readable fields like `chemicals.dilution`, `chemicals.dwell_sec`, `chemicals.ppe`, and `order_rank`.

## Tags in this repository

Each git tag below corresponds to an entry in the live changelog. `v2.4` and `v2.5` reflect the fields those releases actually added, per the specification's own inline version notes. `v2.0`, `v2.2`, and `v2.3` predate the per-field version annotations in the source documentation, so those tags carry the same baseline specification text, distinguished by the changelog entry and date each one shipped — they are not separately archived historical snapshots.

## License

CC BY 4.0 — see [LICENSE](LICENSE). This project is not endorsed by, and does not certify compliance with, the standards bodies it references.
