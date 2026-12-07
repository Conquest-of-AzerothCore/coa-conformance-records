# 0001. Conformance records repository layout

- Status: accepted
- Date: 2026-12-07

## Context and Problem Statement

`docs/coa/class-conformance.md` (§14.5, ADR 1437, ADR 1438, ADR 1439) requires contributors whose changes touch shared engine files (`ENGINE_FILES` in `tools/check_source.py`), shared CoA files, or finished class files to run `conformance.py rerun --records <count-of-record map>` against long-run conformance verdicts.

Previously, `records.json` and the compare directories lived only in a non-versioned workstation folder (`~/Projects/coa-conformance-records/`), making them inaccessible to other developers and mixing superseded runs with raw archive tarballs. We need a public, cloneable repository layout that works directly with `conformance.py rerun --records` without bloating `Conquest-of-AzerothCore/azerothcore-wotlk-coa`.

## Considered Options

1. **Commit all count-of-record compare directories inside `azerothcore-wotlk-coa`**: makes `records.json` immediately present in the main repo, but adds ~60+ MB of frequently rewritten JSON blobs to every clone and PR worktree.
2. **Store compressed `.tar.zst` archives in a separate repository**: minimizes git size, but contributors must unpack every archive before `rerun --records` can read `verdicts.json`, and prior CoA experience showed `.gitattributes` text rules can corrupt `.zst` binaries if misconfigured.
3. **Standalone public repository holding `records.json` and unpacked latest `records/<class>-<generation>/` compare directories**: keeps `azerothcore-wotlk-coa` clean, allows contributors to pass `records.json` directly after `git clone`, and preserves older snapshots in Git history whenever a generation is updated.

## Decision Outcome

Chosen option: **3 — Standalone public repository holding `records.json` and unpacked latest `records/<class>-<generation>/` compare outputs**.

Conventions enforced by this layout:

- `records.json` maps `<class_name>/<generation>` keys to relative `records/<class_name>-<generation>` paths resolved against `records.json`.
- Each `records/<class_name>-<generation>/` directory holds only one long-run compare output (`verdicts.json` and matching `report.md`, `alerts.tsv`, `questions.md`, `levers.md` when applicable) and never `.short-rerun`, `screen.md`, `impact.md`, or `confirm/compare/`.
- All `verdicts.json` files are committed byte-for-byte without modification.
- `.gitattributes` defaults to `* -text`, enables `text eol=lf` only for top-level and documentation text extensions (`.json`, `.md`, `.tsv`, `.txt`, `.gitattributes`, `.gitignore`, `SHA256SUMS`), and explicitly sets `records/** -text` so copied compare outputs (including raw DBC tooltip strings that contain CR bytes in some `alerts.tsv` files) are stored byte-for-byte identical to `SHA256SUMS`.
- `SHA256SUMS` tracks checksums for `records.json` and every file under `records/`.

## Consequences

- Contributors clone one ~60 MB repository and immediately run `conformance.py rerun --records /path/to/coa-conformance-records/records.json` with zero unpacking step.
- Git history preserves previous count-of-record snapshots when generations are refreshed without cluttering the working tree.
- Adding a new finished class or refreshing a generation requires updating `records/<class>-<generation>/`, `records.json`, `SHA256SUMS`, `README.md`, and `CHANGELOG.md` in one commit, validated with CoA's `rerun.check_records`.
