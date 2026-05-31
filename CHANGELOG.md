# Changelog

All notable changes to this dataset are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] — 2026-05-31

Edition 1 release with full documentation suite.

### Added

- `CITATION.cff` — machine-readable academic citation (GitHub citation widget reads this)
- `data/sectors.csv` — 17 sector-level aggregates derived from the canonical CSV
- `data/summary.json` — extended summary including counting convention and reconciliation
- `docs/methodology.md` — full methodology, including the "available" counting convention
- `docs/codebook.md` — column-by-column definitions for every field in the canonical CSV

### Notes

- The canonical dataset (`audit-results-100-brands.csv`) is unchanged from the initial release.
- All summary counts reconcile exactly with the published white paper.
- Counting convention: a feature is counted as "available" when its value is `yes` or `login_required`. This is now documented in `docs/methodology.md` and `docs/codebook.md`.

## [0.1.0] — 2026-03-01

Initial release: 100-brand Mode 3/4 readiness audit, March 2026.

### Added

- `audit-results-100-brands.csv` — canonical 100-brand dataset
- `stats.json` — basic aggregate statistics
- `charts/` — visualisations: readiness cliff, sector analysis, Mode 4 ranking, exposure map
- `README.md`
- `LICENSE` (CC BY 4.0)
