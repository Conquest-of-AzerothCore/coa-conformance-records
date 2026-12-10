# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `chronomancer/all` (class 22, unmerged branch `feat/chronomancer-conformance` `65200caa60`): `records/chronomancer-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from the final full run's compare output (`20261209-145903`, `11695d65a4d3` on base `3138e4bf67`, build `cda7dabc1b23`, 2,781 verdicts, 1,857 scenarios, 392/392 claims). `records.json` now covers 22 generations.
- `bloodmage/all` (class 20, conformance merged via `#13970`; listed as finished by PR `#15339`, open): `records/bloodmage-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from a single long run's compare output (`20261209-135551`, base `e9559f6db0`, build `86f859fcaada`, 3,434 verdicts, 2,022 scenarios) on the 2026-12-09 server DBC set. `records.json` now covers 21 generations.
- `pyromancer/all` (class 24, PR `#15263`, merged `2026-12-08` as `36eb9b46b5`): `records/pyromancer-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from the final full run's compare output (`20261208-090625`, `7feb33a2f6` on base `136f2dc7a2`, build `22f70e9b177f`, 3,204 verdicts, 2,351 scenarios). `records.json` now covers 20 generations.
- `stormbringer/all` (class 16, PR `#15293`, open): `records/stormbringer-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from the class-end pair P-1 run 1 compare output (`20261208-134500`, `3d1053246321` on base `cc0757507993`, build `0e302eb9361b`, 2,739 verdicts, 3,100 scenarios) in `stormbringer-final-verdict-set.tar.zst`. `records.json` covers 19 of the 20 finished generations the Stormbringer branch knows (`pyromancer/all` added afterwards).
- `barbarian/all` (class 12, PR `#15261`, merged `2026-12-08` as `32d7c77673`): `records/barbarian-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from the class-end pair run 1 compare output (`20261208-021309`, `37409a60d8` on base `8c9f01a522`, build `21b6612b5773`, 2,577 verdicts, 2,846 scenarios). `records.json` now covers all 18 finished generations.
- `runemaster/all` (class 32, PR `#15180`, merged `2026-12-07` as `8245ebb847`): `records/runemaster-all/` (`verdicts.json`, `report.md`, `alerts.tsv`, `questions.md`) copied byte-for-byte from the class-end pair P-1 run 1 compare output (`20261206-211212`, `a0e37b8d6a20` on base `91a12e9f5d88`, build `1f7def36e288`, 2,575 verdicts, 3,104 scenarios) in `runemaster-p1-verdict-set.tar.zst`. `records.json` now covers all 17 finished generations, so `rerun --short` no longer needs `--class` filters.

### Changed

- Unified refresh of all 22 generations across all 21 Conquest of Azeroth classes (IDs 12–32) copied byte-for-byte from the overnight full rerun `full-20261210` (`origin/main` `e2142ac04562`, build `1b84b4c478bb`, 2026-12-09 `Spell.dbc` `e264f6855ee3`, `61,063` scenarios passed / `0` failed, `60,974` verdicts). `tinker/all` now includes matching companion outputs (`report.md`, `alerts.tsv`, `questions.md`), and `witch_hunter/all` (post-`#15173`/`#15292`), `runemaster/all` (post-`#15180`), `barbarian/all`, `stormbringer/all`, `bloodmage/all`, and `chronomancer/all` are all refreshed on the same merged `main` build.
- `README.md`: coverage table, provenance hashes, and caveats updated for `full-20261210`.
- `README.md`: coverage table at 22 / 22 with `chronomancer/all`, its provenance hashes and its caveat.
- `README.md`: coverage table at 21 / 21 with `bloodmage/all`, its provenance hashes, its DBC set and its caveat.
- `README.md`: coverage table at 20 / 20, `pyromancer/all` provenance hashes and caveat.
- `README.md`: coverage table at 19 / 20 with `stormbringer/all`, its provenance hashes and its P-1 caveat.
- `barbarian/all`: PR `#15261` is merged (`32d7c77673`, `2026-12-08`); README and CHANGELOG no longer call it open.
- `README.md`: coverage table at 18 / 18, `barbarian/all` provenance hashes and its pair-run caveat.
- `README.md`: coverage table at 17 / 17, `runemaster/all` provenance hashes, `--short` usage without `--class` filters, and a caveat that the Runemaster record predates the D-1 data-claim lots, fixes F-22 to F-26 and the round 13 review fixes.

## [2026-12-07]

### Added

- Initial count-of-record repository with `records.json` covering 16 of 17 finished Conquest of Azeroth conformance generations:
  - 15 generations (`cultist/all`, `felsworn/all`, `guardian/all`, `knight_of_xoroth/all`, `necromancer/all`, `primalist/all`, `ranger/all`, `reaper/all`, `starcaller/all`, `sun_cleric/all`, `templar/all`, `templar/stack`, `venomancer/all`, `witch_doctor/all`, `witch_hunter/all`) copied byte-for-byte from the `2026-12-06` long rerun `tinker-class-end-2` (`12b87936af97` on base `716054a1a177`, 41,282 scenarios, 0 failed).
  - `tinker/all` (`records/tinker-all/verdicts.json`) copied byte-for-byte from Tinker's layered class-end record (`layered/170917`, `3346ee7f4d4f` on base `716054a1a177`, build `d5a8e40bd7d1`, 2,720 verdicts).
- `README.md`, `CLAUDE.md`, `SHA256SUMS`, `.gitattributes`, `.gitignore`, and `docs/adr/0001-conformance-records-repository-layout.md`.
