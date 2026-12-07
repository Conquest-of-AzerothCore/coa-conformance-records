# Class conformance: Templar (class 19)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/templar-stack/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 40 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 0 |
| tolerated | 0 |
| alert | 0 |
| unreadable | 0 |
| unmodelled | 3 |
| ambiguous_tooltip | 2 |
| insufficient_trials | 0 |
| unmeasured | 0 |
| measured | 48 |
| closed | 0 |
| not_measured | 0 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887007 | 0 | 341 | -1 | -0.4 | -20% | 40 of 40 runs |
| 887007 | 2 | 136 | -1 | -0.4 | -20% | 40 of 40 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 92111 | 0 of 40 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | c7_scarlet | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 16 | 0 | 0 |
| 520009 |  | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 520608 |  | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525028 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 705255 |  | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801832 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 806522 |  | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 |
| 806525 |  | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807035 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 807268 |  | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |

## Player observations

A player report of production-server behaviour; it corroborates or contradicts a verdict, never sets an expected value or settles one on its own.

| spell | name | citation | claim | corroborates | current status |
|---|---|---|---|---|---|
| 92108 | Zealotry | player report 2026-11-07 | In the combat log, only off-hand auto attacks trigger Zealotry; Vindication, which should trigger it, does not. | 92108 trigger_count | label not in this run |
| 92111 | Scourgebane | player report 2026-11-07 | Scourgebane does not proc off itself. | 92111 proc_rate | label not in this run |
| 92111 | Scourgebane | player report 2026-11-07 | Argent Blade procs Scourgebane. | 92111 proc_rate 804929 | label not in this run |
| 520608 | Scourge-Defense Training | player report 2026-11-07 | The Warrior of Dawn tooltip shows 20% increased critical strike chance, not the 50% Scourge-Defense Training's own tooltip promises on that clause. | 520608 e1 | label not in this run |
| 520883 | Light's Echo | player report 2026-11-07 | No proc seen after about 30 Argent Blade casts. | 520883 proc_rate | label not in this run |
| 572547 | Holy Upheaval | player report 2026-11-07 | Zealotry's tooltip still shows 20% per stack after learning Holy Upheaval (which should raise it to 40%); whether the underlying damage is actually boosted is not stated. | 572547 e0 spell_modifier 92108 | label not in this run |
| 706325 | Condemnation | player report 2026-11-07 | Zealotry can proc back to back on each damage tick of Blade of Faith (per-tick, not once per cast); a screenshot shows one Blade of Faith tick followed by one Zealotry hit between ticks. | 706325 proc_rate | label not in this run |

## Player tooltip readings

A tooltip number the client showed a player at a stated attack power and spell power; corroborates or contradicts the DBC-derived expected value measured at the reference caster, never sets it.

| spell | token | player value | ap | sp | band at ap/sp | measured | status |
|---|---|---|---|---|---|---|---|
| 500694 | ${$803153m1+$803153ppl1+$AP*0.25+$sph*.25} | 672 | 916 | 493, 204 |  |  | label not in this run |
| 524739 | ${$524740m1+$524740ppl1+$sph*1+$AP*1} | 2953 | 916 | 493, 204 |  |  | label not in this run |
| 527023 | ${$527270m3+$527270ppl3+$AP*.2+$sph*.4} | 384 | 916 | 204 |  |  | label not in this run |
| 705300 | ${$707111m3+$707111ppl3+$AP*.12} | 251 | 916 | n/a |  |  | label not in this run |
| 801441 | ${$804148m1+$804148ppl1} | 188 | 916 | n/a |  |  | label not in this run |
| 801465 | ${$m1+$ppl1+$AP*2} | 2208 | 916 | n/a |  |  | label not in this run |
| 804930 | ${$801546m1+$801546ppl1+$AP*0.2+$sph*0.5} | 644 | 916 | 493, 204 |  |  | label not in this run |
