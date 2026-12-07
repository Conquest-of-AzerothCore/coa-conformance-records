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

`rerun --short` refuses to start (exit 2) if any selected finished generation is missing from `records.json`. While `runemaster/all` (class `32`) is still pending (16 of 17 generations currently present), pass explicit `--class` flags for the 15 covered finished classes:

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun --short \
  --records /path/to/coa-conformance-records/records.json \
  --class 13 --class 14 --class 15 --class 17 --class 18 --class 19 \
  --class 21 --class 23 --class 25 --class 26 --class 27 --class 28 \
  --class 29 --class 30 --class 31
```

Once `runemaster/all` is committed, `--class` filters can be omitted for `--short`.

## Coverage and provenance (16 / 17 finished generations)

All verdicts in this snapshot were measured against the server `Spell.dbc` set with SHA-256 `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`.

| Class ID | Generation | Directory | Source run | Date (UTC) | Server commit | Base `origin/main` | Worldserver build | Verdicts | Scenarios | Status |
|---:|---|---|---|---|---|---|---|---:|---:|---|
| 13 | `witch_doctor/all` | `records/witch_doctor-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,956 | 2,323 | Present |
| 14 | `felsworn/all` | `records/felsworn-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,677 | 4,862 | Present |
| 15 | `witch_hunter/all` | `records/witch_hunter-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,022 | 4,905 | Present (pre-`#15173`) |
| 17 | `knight_of_xoroth/all` | `records/knight_of_xoroth-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,332 | 2,545 | Present |
| 18 | `guardian/all` | `records/guardian-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,364 | 1,666 | Present |
| 19 | `templar/all` | `records/templar-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,752 | 2,333 | Present |
| 19 | `templar/stack` | `records/templar-stack` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 53 | 40 | Present |
| 21 | `ranger/all` | `records/ranger-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,681 | 2,240 | Present |
| 23 | `necromancer/all` | `records/necromancer-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,646 | 3,735 | Present |
| 25 | `cultist/all` | `records/cultist-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,201 | 1,923 | Present |
| 26 | `starcaller/all` | `records/starcaller-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,771 | 2,065 | Present |
| 27 | `sun_cleric/all` | `records/sun_cleric-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,884 | 3,988 | Present |
| 28 | `tinker/all` | `records/tinker-all` | Tinker pair run 1 (`layered/170917`) | 2026-12-06 | `3346ee7f4d4f` | `716054a1a177` | `d5a8e40bd7d1` | 2,720 | 2,821 (pair run 1) | Present |
| 29 | `venomancer/all` | `records/venomancer-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,421 | 4,140 | Present |
| 30 | `reaper/all` | `records/reaper-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,207 | 1,757 | Present |
| 31 | `primalist/all` | `records/primalist-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,777 | 2,760 | Present |
| 32 | `runemaster/all` | — | — | — | — | — | — | — | — | **Pending** (PR `#15180` merged 2026-12-07 as `8245ebb847`; archive on separate workstation / USB `coa-resources` drive) |

### Full provenance hashes

- **`tinker-class-end-2`** (started `2026-12-06T19:20:05+00:00`, 41,282 scenarios, 0 failed, 0 missing):
  - Branch head: `12b87936af97d8443e1e3d90afbf5e884f787945` (`feat/tinker-conformance`, merged to `main` via PR `#15170` as `8c9f01a522`)
  - Base `origin/main`: `716054a1a17774e8ff939f7ee2501fc8485f8348`
  - Worldserver SHA-256: `5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`
- **`tinker/all`** (`layered/170917`, final count of record 444/444: 441 status 1, 2 status 2, 1 status 3):
  - Pair generation commit: `3346ee7f4d4fcd854a2d52b81a264c6f569a5f33` (base `716054a1a17774e8ff939f7ee2501fc8485f8348`)
  - Layered prove verdict substitutions on the same build (`500249`, `803074`, `704449`, plus L-END7)
  - Worldserver SHA-256: `d5a8e40bd7d135a3cc4366100e6eeec346fcd6ad84199c03460fa2d219f5e1f4`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`

## Known caveats

- **Missing generation (`runemaster/all`)**: Class 32 (PR `#15180`, merged `2026-12-07` as `8245ebb847`) is not yet in `records.json`. Its verdict archive (`runemaster-final-verdict-set.tar.zst`) lives on another workstation / the `coa-resources` USB drive. Until it is added, a full long rerun prints `runemaster/all: no_record` and `--short` requires excluding `--class 32`.
- **`witch_hunter/all` pre-`#15173`**: Captured on `2026-12-06` before PR `#15173` (`a7dea17f4f`, merged `2026-12-07`, Shadowstorm heal cap rework and Noctis 80% restore). Diffs against `origin/main` after `#15173` will list those intended Witch Hunter changes until this record is refreshed.
- **Single-run baseline (`tinker-class-end-2`)**: The 15 generations from `tinker-class-end-2` passed all 41,282 scenarios (0 failed, 0 missing) and were reviewed with zero server regressions against prior records, with the following known findings recorded in that run:
  - `primalist/all` `704099` (`extra_strike_ratio`, `dual_wield_both_weapons_ratio`): `alert` caused by a test-expectation edit on `main` from `#14940` (`0.4` -> `0.375`).
  - `sun_cleric/all` `804057` (`shooter_ranged`): `unmeasured` caused by a stale Witch Hunter `attack_time_ms` fixture after `#14940` (`2434.78` vs `2105.26`).
  - Single-run timing or probabilistic flakes present in that run: `felsworn` (`707903`, `300483`), `witch_doctor` (`705906`), `reaper` (`573071`, `805198`), `witch_hunter` (`570726`), plus recurring random single-read/roll noise (such as `necromancer` `707006` and `707881`).
- **`records/tinker-all/` scope**: Holds only the layered `verdicts.json` from `layered/170917` (pair run 1 compare with focused prove layers substituted). Entries added after the pair (such as `803074 mine_targets` after ADR 1610) have no verdict in `layered/170917` and are absent here. Companion markdown/TSV outputs from `tinker-all/` are intentionally omitted because they predate the layered prove substitutions.
- **Byte-identical `verdicts.json` headers**: All `verdicts.json` files are copied verbatim from their original compare outputs. Their header `manifest` and `results` fields still record the original workstation paths as metadata; `conformance.py rerun` and `diff.py` only read the JSON verdict entries and do not open those paths.

## Adding or updating a generation (including `runemaster/all`)

1. Obtain the long-run compare directory (`verdicts.json` and, when matching that exact verdict set, `report.md`, `alerts.tsv`, `questions.md`, `levers.md`). Never include `.short-rerun`, `screen.md`, `impact.md`, or anything from `confirm/compare/`.
   - For `runemaster/all`, unpack the P-1 or final compare directory from `runemaster-final-verdict-set.tar.zst` (archived under `conformance-archives/runemaster/` on `coa-resources`) into `records/runemaster-all/`.
2. Add or update the entry in `records.json`, keeping keys sorted:

```json
"runemaster/all": "records/runemaster-all"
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
