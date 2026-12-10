# Lever map: Templar (class 19)

- Manifest: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/generated/templar-stack/manifest.json`
- Results: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/verify-all`
- Rotation (.agents/plans/class-spell-audit/stacking-scenarios/c0_base.json to c7_scarlet.json, 2026-11-05): 120 cycles of [cast 807268, wait 1000], auto attack on, drain 3000 ms; damage per second of rotation (120 s); the configurations add talents cumulatively.
- Interval: 99% Student t interval of the mean of the passes; a talent delta is the ratio of the mean non-critical, unblocked hits of its source against the previous configuration, with a Welch interval.

## Configurations

| config | talents added | passes | DPS | 99% interval | change | change % | change 99% interval | decisive | tooltip bonus % | status |
|---|---|---|---|---|---|---|---|---|---|---|
| c0_base | none | 5 | 205.6 | 196.0 to 215.3 |  |  |  |  |  | measured |
| c1_paladin_training | 520009 | 5 | 223.8 | 210.4 to 237.2 | 18.2 | 8.83 | 2.70 to 14.95 | no: half-width 5.63% of the ratio, above 1% | 20.00 | measured |
| c2_divine_strikes | 705255 | 5 | 280.0 | 259.8 to 300.2 | 56.2 | 25.11 | 16.48 to 33.73 | no: half-width 6.90% of the ratio, above 1% |  | measured |
| c3_lights_echo | 520017, 520883 | 5 | 334.8 | 307.2 to 362.5 | 54.8 | 19.58 | 9.98 to 29.19 | no: half-width 8.03% of the ratio, above 1% |  | measured |
| c4_warrior_of_dawn | 560648, 520608 | 5 | 493.1 | 439.8 to 546.5 | 158.3 | 47.29 | 32.38 to 62.19 | no: half-width 10.12% of the ratio, above 1% |  | measured |
| c5_retribution | 707391 | 5 | 527.7 | 443.6 to 611.8 | 34.5 | 7.00 | -8.64 to 22.64 | no: the interval holds 0 |  | measured |
| c6_legacy_purefocus | 806522, 705253, 707852 | 5 | 570.4 | 337.9 to 802.9 | 42.7 | 8.10 | -32.54 to 48.73 | no: the interval holds 0 |  | measured |
| c7_scarlet | 301065, 520812, 806525 | 5 | 644.1 | 527.4 to 760.7 | 73.7 | 12.91 | -29.12 to 54.95 | no: the interval holds 0 |  | measured |

## Damage per second by source

| config | 807268 | 807035 | 801832 | 525028 | melee | unattributed |
|---|---|---|---|---|---|---|
| c0_base | 108.6 | 0.0 | 78.0 | 0.0 | 19.0 | 0.0 |
| c1_paladin_training | 130.4 | 0.0 | 74.4 | 0.0 | 19.0 | 0.0 |
| c2_divine_strikes | 185.0 | 0.0 | 75.9 | 0.0 | 19.0 | 0.0 |
| c3_lights_echo | 225.1 | 0.0 | 90.7 | 0.0 | 19.0 | 0.0 |
| c4_warrior_of_dawn | 372.4 | 0.0 | 101.8 | 0.0 | 19.0 | 0.0 |
| c5_retribution | 378.8 | 0.0 | 97.6 | 32.3 | 19.0 | 0.0 |
| c6_legacy_purefocus | 344.6 | 0.0 | 164.9 | 41.9 | 19.0 | 0.0 |
| c7_scarlet | 375.6 | 14.1 | 189.5 | 45.8 | 19.1 | 0.0 |

## Change by source against the previous configuration

| config | 807268 | 807035 | 801832 | 525028 | melee |
|---|---|---|---|---|---|
| c1_paladin_training | 21.8 | 0.0 | -3.6 | 0.0 | -0.0 |
| c2_divine_strikes | 54.6 | 0.0 | 1.5 | 0.0 | 0.0 |
| c3_lights_echo | 40.0 | 0.0 | 14.8 | 0.0 | -0.0 |
| c4_warrior_of_dawn | 147.3 | 0.0 | 11.1 | 0.0 | -0.1 |
| c5_retribution | 6.4 | 0.0 | -4.2 | 32.3 | 0.0 |
| c6_legacy_purefocus | -34.2 | 0.0 | 67.4 | 9.6 | -0.0 |
| c7_scarlet | 31.0 | 14.1 | 24.5 | 3.9 | 0.1 |

## Talent deltas

Measured change of the per-hit damage of the source, in percent.

| config | talent | source | measured % | 99% interval | tooltip % | status | explanation |
|---|---|---|---|---|---|---|---|
| c1_paladin_training | 520009 | 807268 | 20.02 | 19.69 to 20.36 | 20.00 | ambiguous_tooltip | the composition readings disagree; multiplies (the bonus scales the per-hit damage of the previous configuration, known modifiers and earlier bonuses included): expected 20%: ok; adds (the bonus adds to the other percents of the hit, known aura 887007 effect 0 aura 341 -20%: 100 x 20 / (100 -20)): expected 25%: alert; per-hit means of 807268 in 5 and 5 passes: 652.417, 652.583, 650.25, 652.25, 652.167 against 543.208, 543.292, 542.708, 543.167, 543.5; 99% Welch interval of the ratio of the means, half-width 0.28% of the expected ratio; ratio: 520009 multiplies the non-critical, unblocked hits of 807268 by 1 + $s1/100 against the previous configuration; tooltip "Increases the damage ... of Argent Blade by $s1%"; Spell.dbc 520009 effect 0: aura 108, misc 0, class mask [8, 0, 32] matching the SpellFamilyFlags [0, 0, 32] of 807268, aura 108 SPELL_AURA_ADD_PCT_MODIFIER with misc 0 SPELLMOD_DAMAGE, a percent of the damage of the spell; failed casts 807268: 960 x SPELL_FAILED_NOT_READY (67); bonus +20.02% (99% interval +19.69% to +20.36%, 5 trials per arm) against the stated +20%, which passes inside +-2 points (the larger of 5% of it and 2 points); excludes a bonus below +17.66% or above +22.34% |
| c2_divine_strikes | 705255 | 807268 |  |  |  | unmodelled | unmodelled: the bonus is $803372s2% per stack of a buff that Scourgebane damage refreshes, and the stacks held by each Argent Blade hit over the rotation are not given by the tooltip |
| c4_warrior_of_dawn | 520608 | 807268 |  |  |  | unmodelled | unmodelled: the bonus applies to the Argent Blade casts that follow a Warrior of Dawn proc, whose share of the casts the tooltip does not give |
| c6_legacy_purefocus | 806522 | 801832 |  |  |  | ambiguous_tooltip | ambiguous_tooltip: 'Increases the critical damage of Scourgebane by $s2%' does not say whether the percent applies to the whole critical hit or to its critical bonus |
| c7_scarlet | 806525 | 807035 |  |  |  | unmodelled | unmodelled: the rotation casts Scarlet Hammer only once Scarlet Training is learned in the same configuration, so no earlier configuration measures it without the talent |

## Known modifiers

Measured on the character in the stack runs; values from Spell.dbc.

| aura | effect | aura type | value | measured present |
|---|---|---|---|---|
| 887007 | 0 | 341 | -20% | 40 of 40 runs |
| 887007 | 2 | 136 | -20% | 40 of 40 runs |
| 92111 (probe) | | | | 0 of 40 runs |

## Passes

- stack c0_base dps: measured: 5 of 5 passes: 200.025, 201.675, 210.9, 206.392, 209.233; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c0_base source 807268: measured: 5 of 5 passes: 108.642, 108.658, 108.542, 108.633, 108.7; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c0_base source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c0_base source 801832: measured: 5 of 5 passes: 72.35, 74.0083, 83.5333, 78.6167, 81.525; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 33, 33, 39, 34, 37
- stack c0_base source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c0_base source 0: measured: 5 of 5 passes: 19.0333, 19.0083, 18.825, 19.1417, 19.0083; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c1_paladin_training dps: measured: 5 of 5 passes: 218.492, 223.558, 216.358, 230.583, 230.017; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c1_paladin_training source 807268: measured: 5 of 5 passes: 130.483, 130.517, 130.05, 130.45, 130.433; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c1_paladin_training source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c1_paladin_training source 801832: measured: 5 of 5 passes: 69.0167, 74.0417, 67.4417, 81.1583, 80.4583; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 32, 35, 31, 38, 37
- stack c1_paladin_training source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c1_paladin_training source 0: measured: 5 of 5 passes: 18.9917, 19, 18.8667, 18.975, 19.125; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c2_divine_strikes dps: measured: 5 of 5 passes: 272.667, 278.167, 289.808, 268.9, 290.425; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c2_divine_strikes source 807268: measured: 5 of 5 passes: 184.908, 185.533, 184.625, 181.425, 188.658; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c2_divine_strikes source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c2_divine_strikes source 801832: measured: 5 of 5 passes: 68.6667, 73.5, 86.2167, 68.6333, 82.6833; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 32, 33, 39, 31, 36
- stack c2_divine_strikes source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c2_divine_strikes source 0: measured: 5 of 5 passes: 19.0917, 19.1333, 18.9667, 18.8417, 19.0833; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c3_lights_echo dps: measured: 5 of 5 passes: 321.342, 353.108, 333.992, 322.933, 342.733; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c3_lights_echo source 807268: measured: 5 of 5 passes: 215.892, 231.483, 227.475, 223.208, 227.3; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 28, 30, 29, 29, 29; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c3_lights_echo source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c3_lights_echo source 801832: measured: 5 of 5 passes: 86.4583, 102.467, 87.45, 80.8083, 96.4583; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 40, 47, 41, 37, 43
- stack c3_lights_echo source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c3_lights_echo source 0: measured: 5 of 5 passes: 18.9917, 19.1583, 19.0667, 18.9167, 18.975; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c4_warrior_of_dawn dps: measured: 5 of 5 passes: 501.408, 478.408, 484.883, 533.842, 467.2; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 451 x SPELL_FAILED_NOT_READY (67)
- stack c4_warrior_of_dawn source 807268: measured: 5 of 5 passes: 381.175, 366.092, 362.692, 393.6, 358.383; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 38, 35, 35, 41, 33; failed casts 807268: 451 x SPELL_FAILED_NOT_READY (67)
- stack c4_warrior_of_dawn source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c4_warrior_of_dawn source 801832: measured: 5 of 5 passes: 101.283, 93.3333, 103.275, 121.242, 89.875; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 47, 43, 47, 55, 41
- stack c4_warrior_of_dawn source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c4_warrior_of_dawn source 0: measured: 5 of 5 passes: 18.95, 18.9833, 18.9167, 19, 18.9417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c5_retribution dps: measured: 5 of 5 passes: 593.383, 494.117, 496.942, 538.992, 514.975; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 458 x SPELL_FAILED_NOT_READY (67)
- stack c5_retribution source 807268: measured: 5 of 5 passes: 441.642, 331.175, 362.175, 386.958, 372.133; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 39, 35, 34, 34, 36; failed casts 807268: 458 x SPELL_FAILED_NOT_READY (67)
- stack c5_retribution source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c5_retribution source 801832: measured: 5 of 5 passes: 97.8417, 92.9417, 91.2833, 103.833, 102.008; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 46, 41, 42, 48, 48
- stack c5_retribution source 525028: measured: 5 of 5 passes: 34.9, 50.9833, 24.5583, 29.2, 21.7917; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 22, 38, 38, 32, 26
- stack c5_retribution source 0: measured: 5 of 5 passes: 19, 19.0167, 18.925, 19, 19.0417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c6_legacy_purefocus dps: measured: 5 of 5 passes: 725.917, 446.308, 510.167, 524.158, 645.467; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 457 x SPELL_FAILED_NOT_READY (67)
- stack c6_legacy_purefocus source 807268: measured: 5 of 5 passes: 469.858, 246.95, 299.217, 325.692, 381.225; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 38, 29, 32, 33, 33; failed casts 807268: 457 x SPELL_FAILED_NOT_READY (67)
- stack c6_legacy_purefocus source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c6_legacy_purefocus source 801832: measured: 5 of 5 passes: 178.683, 153, 156.533, 149.533, 186.908; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 53, 45, 47, 45, 56
- stack c6_legacy_purefocus source 525028: measured: 5 of 5 passes: 58.4, 27.3917, 35.35, 30, 58.3417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 40, 34, 32, 32, 36
- stack c6_legacy_purefocus source 0: measured: 5 of 5 passes: 18.975, 18.9667, 19.0667, 18.9333, 18.9917; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c7_scarlet dps: measured: 5 of 5 passes: 668.85, 719.183, 635.95, 564.275, 632.042; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 420 x SPELL_FAILED_NOT_READY (67)
- stack c7_scarlet source 807268: measured: 5 of 5 passes: 401.717, 433.417, 354.875, 332.892, 355.25; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 35, 38, 33, 34, 34; failed casts 807268: 420 x SPELL_FAILED_NOT_READY (67)
- stack c7_scarlet source 807035: measured: 5 of 5 passes: 16.625, 18.6583, 11.1417, 12.975, 10.925; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 9, 10, 6, 7, 6
- stack c7_scarlet source 801832: measured: 5 of 5 passes: 186.342, 207.075, 179.95, 178.492, 195.417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 55, 62, 54, 53, 58
- stack c7_scarlet source 525028: measured: 5 of 5 passes: 44.9667, 40.9083, 70.9333, 20.825, 51.45; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 32, 34, 42, 32, 42
- stack c7_scarlet source 0: measured: 5 of 5 passes: 19.2, 19.125, 19.05, 19.0917, 19; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
