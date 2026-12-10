# CoA Conformance Records

Count-of-record long conformance rerun outputs for [Conquest of Azeroth](https://github.com/Conquest-of-AzerothCore/azerothcore-wotlk-coa).

## Why this repository exists

Per `docs/coa/class-conformance.md` (§14.5, ADR 1437, ADR 1438, ADR 1439) and `.agents/rules/verification.md` in the CoA server repository, when a change touches a shared engine file (`ENGINE_FILES` in `tools/check_source.py`), a shared CoA file, or a finished class's own files, `tools/verify_all.py --stages source` prints:

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun --records <count-of-record map>
```

`records.json` at the root of this repository is that count-of-record map. Relative paths in `records.json` resolve against its directory, so contributors only need to clone this repository and point `--records` to its `records.json`.

## Prerequisites and usage

1. Clone this repository anywhere alongside your `azerothcore-wotlk-coa` checkout:

```sh
git clone https://github.com/Conquest-of-AzerothCore/coa-conformance-records.git
```

2. Run from the root of your `azerothcore-wotlk-coa` checkout (with the matching server DBC set installed at `/srv/coa/server-data/dbc`):

- **Full long rerun** (required by rule §14.5 after shared engine/CoA changes):

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun \
  --records /path/to/coa-conformance-records/records.json
```

- **Single-class rerun** (advisory when changing a finished class's own files):

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun \
  --records /path/to/coa-conformance-records/records.json --class <CLASS_ID>
```

- **Short regression screen (`--short`)**:

`rerun --short` refuses to start (exit 2) if any selected finished generation is missing from `records.json`. All 22 finished generations across all 21 Conquest of Azeroth classes (IDs 12–32) are merged on `main` and present in `records.json` on the unified `2026-12-09` DBC set:

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun --short \
  --records /path/to/coa-conformance-records/records.json
```

`--class <CLASS_ID>` still narrows a short rerun to selected finished classes.

## Coverage and provenance (22 / 22 generations)

All verdicts in this snapshot were measured against the 2026-12-09 server `Spell.dbc` set with SHA-256 `e264f6855ee33141ba471904545924720df2636d2fe84830428509b151d7ba39`.

| Class ID | Generation | Directory | Source run | Date (UTC) | Server commit | Base `origin/main` | Worldserver build | Verdicts | Scenarios | Status |
|---:|---|---|---|---|---|---|---|---:|---:|---|
| 12 | `barbarian/all` | `records/barbarian-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,584 | 2,937 | Present |
| 13 | `witch_doctor/all` | `records/witch_doctor-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,956 | 2,323 | Present |
| 14 | `felsworn/all` | `records/felsworn-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,677 | 4,862 | Present |
| 15 | `witch_hunter/all` | `records/witch_hunter-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,027 | 4,905 | Present |
| 16 | `stormbringer/all` | `records/stormbringer-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,747 | 3,350 | Present |
| 17 | `knight_of_xoroth/all` | `records/knight_of_xoroth-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,332 | 2,545 | Present |
| 18 | `guardian/all` | `records/guardian-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,364 | 1,666 | Present |
| 19 | `templar/all` | `records/templar-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,752 | 2,333 | Present |
| 19 | `templar/stack` | `records/templar-stack` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 53 | 40 | Present |
| 20 | `bloodmage/all` | `records/bloodmage-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,434 | 2,022 | Present |
| 21 | `ranger/all` | `records/ranger-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,681 | 2,240 | Present |
| 22 | `chronomancer/all` | `records/chronomancer-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,781 | 1,857 | Present |
| 23 | `necromancer/all` | `records/necromancer-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,646 | 3,735 | Present |
| 24 | `pyromancer/all` | `records/pyromancer-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,204 | 2,351 | Present |
| 25 | `cultist/all` | `records/cultist-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,201 | 1,923 | Present |
| 26 | `starcaller/all` | `records/starcaller-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,771 | 2,065 | Present |
| 27 | `sun_cleric/all` | `records/sun_cleric-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,884 | 3,988 | Present |
| 28 | `tinker/all` | `records/tinker-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,720 | 2,825 | Present |
| 29 | `venomancer/all` | `records/venomancer-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,421 | 4,140 | Present |
| 30 | `reaper/all` | `records/reaper-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,207 | 1,757 | Present |
| 31 | `primalist/all` | `records/primalist-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 3,777 | 2,760 | Present |
| 32 | `runemaster/all` | `records/runemaster-all` | `full-20261210` | 2026-12-09 | `e2142ac04562` | `e2142ac04562` | `1b84b4c478bb` | 2,755 | 4,439 | Present |

### Full provenance hashes

- **`full-20261210`** (started `2026-12-09T23:03:08+00:00`, wall time `12,091.869 s`, `3.17 min / 1,000 cases`, `--gameplay-jobs 2`, 15 lanes, `--gameplay-cpu-spread`; `61,063` scenarios, `0` failed, `0` missing; `60,974` verdicts across all 21 classes / 22 generations):
  - `origin/main` commit: `e2142ac04562374859405391810370f6738355bc` (includes all 21 class conformances through `#15364` Chronomancer, `#15339` Bloodmage + 2026-12-09 DBC snapshots, `#15312`, `#15358`, `#15359`, and `#15366`)
  - Worldserver SHA-256: `1b84b4c478bbc6e92e4a8a374d8306fb2c0703544bd4c6156948feab7083404f`
  - `Spell.dbc` SHA-256: `e264f6855ee33141ba471904545924720df2636d2fe84830428509b151d7ba39`

## Known caveats

- **Single-run baseline (`full-20261210`)**: All 61,063 scenarios passed (0 failed, 0 missing) on a single simulated-clock run (`--gameplay-jobs 2`, 15 lanes, `--gameplay-cpu-spread`); individual single-run probabilistic or timing flakes can appear (for example, the 12 `ok -> alert` and 19 `ok -> unmeasured` transitions observed when diffing against prior per-class records).
- **Byte-identical `verdicts.json` headers**: All `verdicts.json` files are copied verbatim from their original compare outputs. Their header `manifest` and `results` fields still record the original workstation paths (`/home/fab/Projects/coa-wt-full-rerun-20261210/...`) as metadata; `conformance.py rerun` and `diff.py` only read the JSON verdict entries and do not open those paths.

## Adding or updating a generation

1. Obtain the long-run compare directory (`verdicts.json` and, when matching that exact verdict set, `report.md`, `alerts.tsv`, `questions.md`, `levers.md`). Never include `.short-rerun`, `screen.md`, `impact.md`, or anything from `confirm/compare/`.
2. Add or update the entry in `records.json`, keeping keys sorted:

```json
"<class_name>/<generation>": "records/<class_name>-<generation>"
```

3. Validate `records.json` with CoA's own `rerun.check_records` (from an `azerothcore-wotlk-coa` checkout):

```sh
python3 -c '
import sys, pathlib
sys.path.insert(0, "/path/to/azerothcore-wotlk-coa/apps/coa-gameplay-test/conformance")
import rerun
checked = rerun.check_records(rerun.load_records(pathlib.Path("records.json")))
print("OK:", len(checked), sorted(checked))
'
```

4. Regenerate and verify `SHA256SUMS`:

```sh
LC_ALL=C find records.json records -type f | sort | xargs sha256sum > SHA256SUMS
sha256sum -c SHA256SUMS
```

5. Update the coverage table in `README.md` and `CHANGELOG.md`, then commit and push to `main`.
