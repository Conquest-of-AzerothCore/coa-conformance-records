# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Pending: add `runemaster/all` (class 32, PR `#15180`, merged `2026-12-07`) once retrieved from `coa-resources`.
- Pending: refresh `witch_hunter/all` (class 15) post-`#15173`.

## [2026-12-07]

### Added

- Initial count-of-record repository with `records.json` covering 16 of 17 finished Conquest of Azeroth conformance generations:
  - 15 generations (`cultist/all`, `felsworn/all`, `guardian/all`, `knight_of_xoroth/all`, `necromancer/all`, `primalist/all`, `ranger/all`, `reaper/all`, `starcaller/all`, `sun_cleric/all`, `templar/all`, `templar/stack`, `venomancer/all`, `witch_doctor/all`, `witch_hunter/all`) copied byte-for-byte from the `2026-12-06` long rerun `tinker-class-end-2` (`12b87936af97` on base `716054a1a177`, 41,282 scenarios, 0 failed).
  - `tinker/all` (`records/tinker-all/verdicts.json`) copied byte-for-byte from Tinker's layered class-end record (`layered/170917`, `3346ee7f4d4f` on base `716054a1a177`, build `d5a8e40bd7d1`, 2,720 verdicts).
- `README.md`, `CLAUDE.md`, `SHA256SUMS`, `.gitattributes`, `.gitignore`, and `docs/adr/0001-conformance-records-repository-layout.md`.
