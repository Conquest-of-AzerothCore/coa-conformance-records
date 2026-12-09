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

`rerun --short` refuses to start (exit 2) if any selected finished generation is missing from `records.json`. All 22 recorded generations are present. `bloodmage/all` needs the CoA PR `#15339` (adding Bloodmage class 20 to `FINISHED_CLASSES`), and `chronomancer/all` belongs to the unmerged branch `feat/chronomancer-conformance`: until each lands, a checkout without that class refuses this map with `records name no finished generation: ...`, so remove missing keys from a copy of `records.json` or check out the matching records commit:

```sh
python -B apps/coa-gameplay-test/conformance/conformance.py rerun --short \
  --records /path/to/coa-conformance-records/records.json
```

`--class <CLASS_ID>` still narrows a short rerun to selected finished classes.

## Coverage and provenance (22 / 22 generations, `bloodmage/all` waiting on PR `#15339`, `chronomancer/all` on an unmerged branch)

All verdicts in this snapshot were measured against the server `Spell.dbc` set with SHA-256 `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`, except `bloodmage/all`, measured against the 2026-12-09 set (`e264f6855ee33141ba471904545924720df2636d2fe84830428509b151d7ba39`, which differs from the previous set in strings only).

| Class ID | Generation | Directory | Source run | Date (UTC) | Server commit | Base `origin/main` | Worldserver build | Verdicts | Scenarios | Status |
|---:|---|---|---|---|---|---|---|---:|---:|---|
| 12 | `barbarian/all` | `records/barbarian-all` | Barbarian class-end pair run 1 (`20261208-021309`) | 2026-12-08 | `b332246f4682` | `8c9f01a52200` | `21b6612b5773` | 2,577 | 2,846 | Present (pair run 1, see caveats) |
| 13 | `witch_doctor/all` | `records/witch_doctor-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,956 | 2,323 | Present |
| 14 | `felsworn/all` | `records/felsworn-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,677 | 4,862 | Present |
| 15 | `witch_hunter/all` | `records/witch_hunter-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,022 | 4,905 | Present (pre-`#15173`) |
| 16 | `stormbringer/all` | `records/stormbringer-all` | Stormbringer class-end pair P-1, run 1 (`20261208-134500`) | 2026-12-08 | `3d1053246321` | `cc0757507993` | `0e302eb9361b` | 2,739 | 3,100 | Present (P-1, unmerged branch, see caveats) |
| 17 | `knight_of_xoroth/all` | `records/knight_of_xoroth-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,332 | 2,545 | Present |
| 18 | `guardian/all` | `records/guardian-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,364 | 1,666 | Present |
| 19 | `templar/all` | `records/templar-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,752 | 2,333 | Present |
| 19 | `templar/stack` | `records/templar-stack` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 53 | 40 | Present |
| 20 | `bloodmage/all` | `records/bloodmage-all` | Bloodmage long run (`20261209-135551`) | 2026-12-09 | `1d9b7d622361+` | `e9559f6db006` | `86f859fcaada` | 3,434 | 2,022 | Present (single run, see caveats) |
| 21 | `ranger/all` | `records/ranger-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,681 | 2,240 | Present |
| 22 | `chronomancer/all` | `records/chronomancer-all` | Chronomancer final full run (`20261209-145903`) | 2026-12-09 | `11695d65a4d3` | `3138e4bf6715` | `cda7dabc1b23` | 2,781 | 1,857 | Present (unmerged branch, see caveats) |
| 23 | `necromancer/all` | `records/necromancer-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,646 | 3,735 | Present |
| 24 | `pyromancer/all` | `records/pyromancer-all` | Pyromancer final full run (`20261208-090625`) | 2026-12-08 | `78f945bb978c` | `136f2dc7a27e` | `22f70e9b177f` | 3,204 | 2,351 | Present (see caveats) |
| 25 | `cultist/all` | `records/cultist-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,201 | 1,923 | Present |
| 26 | `starcaller/all` | `records/starcaller-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,771 | 2,065 | Present |
| 27 | `sun_cleric/all` | `records/sun_cleric-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,884 | 3,988 | Present |
| 28 | `tinker/all` | `records/tinker-all` | Tinker pair run 1 (`layered/170917`) | 2026-12-06 | `3346ee7f4d4f` | `716054a1a177` | `d5a8e40bd7d1` | 2,720 | 2,821 (pair run 1) | Present |
| 29 | `venomancer/all` | `records/venomancer-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,421 | 4,140 | Present |
| 30 | `reaper/all` | `records/reaper-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 2,207 | 1,757 | Present |
| 31 | `primalist/all` | `records/primalist-all` | `tinker-class-end-2` | 2026-12-06 | `12b87936af97` | `716054a1a177` | `5b9dbc0bf5b6` | 3,777 | 2,760 | Present |
| 32 | `runemaster/all` | `records/runemaster-all` | Runemaster class-end pair P-1, run 1 (`20261206-211212`) | 2026-12-06 | `a0e37b8d6a20` | `91a12e9f5d88` | `1f7def36e288` | 2,575 | 3,104 | Present (P-1, see caveats) |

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
- **`runemaster/all`** (class-end pair P-1, run 1: `verify_all.py` gameplay stamp `20261206-211212`, started `2026-12-06T20:12:12+00:00`, 3,104 scenarios, 0 failed; compare output `compare-run1`, 2,575 verdicts over 2,254 labels):
  - Server commit: `a0e37b8d6a2057f3b9ed21b74925b11496835634` (`feat/runemaster-conformance`, merge of `origin/main` `91a12e9f5d` into the branch; the branch merged to `main` via PR `#15180` as `8245ebb847`)
  - Base `origin/main`: `91a12e9f5d8829c7f6b446c0013bae2d9d43566f`
  - Worldserver SHA-256: `1f7def36e288f59cee88425b512e7599e8b71fa0af88ab728219961727923bf9`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`
  - Source archive: `runemaster-p1-verdict-set.tar.zst` (SHA-256 `1c4f16d96acbf5cf521c983c1916f4c4beba0ab841ce47f1be056525799bd34d`), `runemaster-record/p1/compare-run1/`; byte-identical to `results/253-final_compare-run1/` of `runemaster-final-verdict-set.tar.zst` and to the author's records map entry for `#15180`.

- **`barbarian/all`** (class-end pair run 1: `verify_all.py` gameplay stamp `20261208-021309`, 2,846 scenarios, 2,845 passed; compare output `barbarian-all/`, 2,577 verdicts over 2,227 labels):
  - Generation commit: `37409a60d89cc82b7dd2cf74e2d5aec99ab14acc` (`feat/barbarian-conformance`, PR `#15261`), server commit `b332246f4682ca28f8b3c41915f41c95d9a18fa8`
  - Base `origin/main`: `8c9f01a5220d32d1463235122a04dff7c4be5f73`
  - Worldserver SHA-256: `21b6612b5773b3ca184544d0cc112086d445e6509b4ab3dd5e4919adeabb25d8`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`
  - Source archive: the workstation re-audit set `barbarian-20261208-37409a60d8/barbarian-all/` (`SHA256SUMS`, `MANIFEST.md`).

- **`pyromancer/all`** (final full run of the class: `verify_all.py` gameplay stamp `20261208-090625`, 2,351 scenarios, 2,351 passed, 0 failed; compare output `compare/`, 3,204 verdicts over 2,863 labels):
  - Generation commit: `7feb33a2f69921e4dfe9912062ba8b81a064c38d` (`feat/pyromancer-conformance`), server commit `78f945bb978c2d78664718dc72a6bbed05dc24c9` (no `src` change between the two)
  - Base `origin/main`: `136f2dc7a27e04696988997018df2f619e22241f`
  - Worldserver SHA-256: `22f70e9b177f7ad2f67f5879cad1a0fba83584d933629685d6ef3e8ed1227315`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`
  - Source archive: the workstation re-audit set `pyromancer-20261208-7feb33a2f6/pyromancer-all/` (`SHA256SUMS`, `MANIFEST.md`).

- **`stormbringer/all`** (class-end pair P-1, run 1: `verify_all.py` gameplay stamp `20261208-134500`, 3,100 scenarios, 0 failed; compare output `compare-run1`, 2,739 verdicts over 2,391 labels):
  - Server commit: `3d1053246321bbe790411bee43639299304ebc0e` (`feat/stormbringer-conformance`, after the merge of `origin/main` `cc07575079`; PR `#15293`, open)
  - Base `origin/main`: `cc075750799c308bb5a85165558f925cc1248140`
  - Worldserver SHA-256: `0e302eb9361b18479c10487681c62bf4ca6a76e369d639d4be1f679a72ea18ce`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`
  - Source archive: `stormbringer-final-verdict-set.tar.zst` (SHA-256 `8642579dbef54b45621d9bfc145e65d494a705f509abd44ee59832eb80ae169b`), `stormbringer-record/p1/compare-run1/`.

- **`bloodmage/all`** (single long run of class 20: `verify_all.py` gameplay stamp `20261209-135551`, 2,022 scenarios, 2,022 passed, 0 failed; compare output `compare/`, 3,434 verdicts):
  - Server commit: `1d9b7d622361` (`chore/conformance-snapshots-dbc-20261209`, PR `#15339`) with `snapshots.py` listing Bloodmage, no `src` change from base
  - Base `origin/main`: `e9559f6db0067d457b6e7190179ccb1de3fd9b17`
  - Worldserver SHA-256: `86f859fcaadaabe6f3ddb0fad731144a15f6a3d4919188b70bb953834a2167d5`
  - `Spell.dbc` SHA-256: `e264f6855ee33141ba471904545924720df2636d2fe84830428509b151d7ba39`

- **`chronomancer/all`** (final full run of class 22: `verify_all.py` gameplay stamp `20261209-145903`, 1,857 scenarios, 1,857 passed, 0 failed; compare output `compare/`, 2,781 verdicts over 2,466 labels):
  - Generation & server commit: `11695d65a4d30e6d1bf0e3b30430d43d57d5d93d` (`feat/chronomancer-conformance`; finishing head `65200caa6040d2ac89d84eecc9eac8a28b2fad5c`, no `src` or `chronomancer.json` change after `11695d65a4d3`)
  - Base `origin/main`: `3138e4bf6715d89e5c640ad3e79389992002bb8a`
  - Worldserver SHA-256: `cda7dabc1b23a1316e9442b807446ff0a4b52b7ba812d9aa2824634a3e2bf3c1`
  - `Spell.dbc` SHA-256: `4e4ed9ba1c2e10089b543182da6836b2298fdeafd61f8602dc25f79fe5facfa7`

## Known caveats

- **`chronomancer/all` is one full run on the final build** (owner choice, 2026-12-09): 392 claims, 392 behaviour, 0 data, 0 unproven (`ok=2278`, `alert=13`, `insufficient_trials=0`). None of the 13 `alert` labels is cited by any claim. The run's `VERIFY ALL` line is `INCOMPLETE` (exploratory scenarios only), with all 1,857 scenarios passed. Recorded on `feat/chronomancer-conformance` (`11695d65a4d3`, finishing commit `65200caa6040`) before the branch was pushed.

- **`bloodmage/all` is a single long run recorded after the class merged** (owner request, 2026-12-09): Bloodmage's conformance merged via `#13970`, but the class was never listed in `FINISHED_CLASSES` and had no record. This run regenerates the class from `origin/main` `e9559f6db0` on the 2026-12-09 DBC set: 2,222 `ok`, 68 `alert`, 17 `insufficient_trials`. The run's `VERIFY ALL` line is `INCOMPLETE` (exploratory scenarios only), with every scenario passed. The commit carries a `+` because `snapshots.py` already listed Bloodmage when the worldserver was built; no server source differed from the base.
- **`pyromancer/all` is one full run on the final head** (owner choice, 2026-12-08): 404 claims, 404 behaviour. It holds 30 `alert` verdicts that no claim cites, and the run's `VERIFY ALL` line is `INCOMPLETE` (exploratory scenarios only), with every scenario passed. Recorded before the class branch was pushed; PR `#15263` merged on `2026-12-08` as `36eb9b46b5`.
- **`stormbringer/all` is the P-1 run 1 record** (owner rule O-e: one full Stormbringer run is kept here): `records/stormbringer-all/` holds the class-end pair P-1 run 1 compare output (build `0e302eb9361b`, commit `3d1053246321`). The count of record (418/418 behaviour) merges P-1 with the focused reruns R-1 (five runs of 662 scenarios) and F-1 step 0 (five runs of 390 scenarios) on the same build; those reruns added seven `*_sp` entries (`501395`, `501428`, `567520`, `582304`, `807259`, `532751` zap, `570141` `damage_sp`), resized `800699 ascendance_surge`, `807884 wrath_hit`, `300610 rooted_dmg` and `unrooted_ctl`, `707220 volt_bonus`, `806414 brine_hit`, `807716 sp_slope_*`, `705663 above_20_no_bonus` and `low_health_crit_30`, `707796 burst_crit_50`, `705666 burst_crit_25`, and changed the Blind fixture of `705675 disorient_held` and `disorient_ends`. Those verdicts are not in this record: the seven `*_sp` labels have no verdict here, and the resized labels were recorded at their P-1 sizes. In this run, `300610 rooted_dmg` is `insufficient_trials`. Recorded before the branch was pushed; PR `#15293` is open.
- **`barbarian/all` is the pair run 1 record** (owner choice, 2026-12-08): `records/barbarian-all/` holds the class-end pair run 1 compare output (build `21b6612b5773`, generation commit `37409a60d8`). It predates the lot Z re-timings, fix F-bb-23 (Mak'Gora challenges by current health states, Barbarian ADR 0026), the lot Y split of Brutal Spirit into six declared claims and the resize of `707760 brutal_swing_crit` and `712468 bloodshed_low` (Barbarian ADR 0027). Those ran as focused proves layered on the pair (count of record 384/384) and are not in this record, so diffs after `#15261` can list the Mak'Gora family and the resized labels as intended changes. The run's one failed scenario is a `573228` Decapitate timing entry. Recorded while PR `#15261` was open, at the owner's request; it merged on `2026-12-08` as `32d7c77673`.
- **`runemaster/all` is the P-1 record**: `records/runemaster-all/` holds the class-end pair P-1 run 1 compare output (build `1f7def36e288`, commit `a0e37b8d6a20`), as named in PR `#15180`. P-1 predates the D-1 data-claim lots (and passes 2, 2b and 3), fixes F-22 to F-26 (Runemaster ADR 0005), the later `origin/main` merge of `8c9f01a522` (monster resistance), and the round 13 review fixes (Runemaster ADR 0006). Those later verdicts ran as counted pairs on their own lot or lane builds and are not in this record; no long rerun of class 32 on the final build (`4fbd3a994c32`) exists. Diffs against `origin/main` after `#15180` can therefore list the intended changes from those later fixes, and labels added after P-1 have no verdict here (the `#15180` short-rerun screen reported 7 such proc-rate families as `one_side`). Refresh this record with a long rerun of class 32 when one is available.
- **`witch_hunter/all` pre-`#15173`**: Captured on `2026-12-06` before PR `#15173` (`a7dea17f4f`, merged `2026-12-07`, Shadowstorm heal cap rework and Noctis 80% restore). Diffs against `origin/main` after `#15173` will list those intended Witch Hunter changes until this record is refreshed.
- **Single-run baseline (`tinker-class-end-2`)**: The 15 generations from `tinker-class-end-2` passed all 41,282 scenarios (0 failed, 0 missing) and were reviewed with zero server regressions against prior records, with the following known findings recorded in that run:
  - `primalist/all` `704099` (`extra_strike_ratio`, `dual_wield_both_weapons_ratio`): `alert` caused by a test-expectation edit on `main` from `#14940` (`0.4` -> `0.375`).
  - `sun_cleric/all` `804057` (`shooter_ranged`): `unmeasured` caused by a stale Witch Hunter `attack_time_ms` fixture after `#14940` (`2434.78` vs `2105.26`).
  - Single-run timing or probabilistic flakes present in that run: `felsworn` (`707903`, `300483`), `witch_doctor` (`705906`), `reaper` (`573071`, `805198`), `witch_hunter` (`570726`), plus recurring random single-read/roll noise (such as `necromancer` `707006` and `707881`).
- **`records/tinker-all/` scope**: Holds only the layered `verdicts.json` from `layered/170917` (pair run 1 compare with focused prove layers substituted). Entries added after the pair (such as `803074 mine_targets` after ADR 1610) have no verdict in `layered/170917` and are absent here. Companion markdown/TSV outputs from `tinker-all/` are intentionally omitted because they predate the layered prove substitutions.
- **Byte-identical `verdicts.json` headers**: All `verdicts.json` files are copied verbatim from their original compare outputs. Their header `manifest` and `results` fields still record the original workstation paths as metadata; `conformance.py rerun` and `diff.py` only read the JSON verdict entries and do not open those paths.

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
