# Lever map: Templar (class 19)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/templar-stack/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Rotation (.agents/plans/class-spell-audit/stacking-scenarios/c0_base.json to c7_scarlet.json, 2026-11-05): 120 cycles of [cast 807268, wait 1000], auto attack on, drain 3000 ms; damage per second of rotation (120 s); the configurations add talents cumulatively.
- Interval: 99% Student t interval of the mean of the passes; a talent delta is the ratio of the mean non-critical, unblocked hits of its source against the previous configuration, with a Welch interval.

## Configurations

| config | talents added | passes | DPS | 99% interval | change | change % | change 99% interval | decisive | tooltip bonus % | status |
|---|---|---|---|---|---|---|---|---|---|---|
| c0_base | none | 5 | 199.4 | 182.8 to 216.0 |  |  |  |  |  | measured |
| c1_paladin_training | 520009 | 5 | 225.2 | 212.2 to 238.1 | 25.7 | 12.90 | 4.26 to 21.53 | no: half-width 7.65% of the ratio, above 1% | 20.00 | measured |
| c2_divine_strikes | 705255 | 5 | 271.8 | 258.6 to 284.9 | 46.6 | 20.70 | 14.04 to 27.37 | no: half-width 5.52% of the ratio, above 1% |  | measured |
| c3_lights_echo | 520017, 520883 | 5 | 332.3 | 289.5 to 375.2 | 60.6 | 22.29 | 7.69 to 36.88 | no: half-width 11.94% of the ratio, above 1% |  | measured |
| c4_warrior_of_dawn | 560648, 520608 | 5 | 469.1 | 357.0 to 581.2 | 136.8 | 41.15 | 10.60 to 71.70 | no: half-width 21.64% of the ratio, above 1% |  | measured |
| c5_retribution | 707391 | 5 | 492.9 | 385.2 to 600.7 | 23.8 | 5.08 | -19.77 to 29.93 | no: the interval holds 0 |  | measured |
| c6_legacy_purefocus | 806522, 705253, 707852 | 5 | 600.6 | 415.4 to 785.8 | 107.6 | 21.83 | -12.82 to 56.49 | no: the interval holds 0 |  | measured |
| c7_scarlet | 301065, 520812, 806525 | 5 | 632.7 | 447.1 to 818.3 | 32.1 | 5.35 | -27.35 to 38.04 | no: the interval holds 0 |  | measured |

## Damage per second by source

| config | 807268 | 807035 | 801832 | 525028 | melee | unattributed |
|---|---|---|---|---|---|---|
| c0_base | 108.6 | 0.0 | 71.9 | 0.0 | 18.9 | 0.0 |
| c1_paladin_training | 130.4 | 0.0 | 75.8 | 0.0 | 19.0 | 0.0 |
| c2_divine_strikes | 183.0 | 0.0 | 69.7 | 0.0 | 19.0 | 0.0 |
| c3_lights_echo | 226.9 | 0.0 | 86.5 | 0.0 | 18.9 | 0.0 |
| c4_warrior_of_dawn | 351.7 | 0.0 | 98.5 | 0.0 | 19.0 | 0.0 |
| c5_retribution | 351.8 | 0.0 | 95.3 | 26.8 | 19.0 | 0.0 |
| c6_legacy_purefocus | 365.1 | 0.0 | 169.5 | 47.0 | 19.0 | 0.0 |
| c7_scarlet | 375.5 | 16.4 | 183.6 | 38.1 | 19.2 | 0.0 |

## Change by source against the previous configuration

| config | 807268 | 807035 | 801832 | 525028 | melee |
|---|---|---|---|---|---|
| c1_paladin_training | 21.7 | 0.0 | 4.0 | 0.0 | 0.0 |
| c2_divine_strikes | 52.6 | 0.0 | -6.1 | 0.0 | 0.1 |
| c3_lights_echo | 43.9 | 0.0 | 16.7 | 0.0 | -0.1 |
| c4_warrior_of_dawn | 124.7 | 0.0 | 12.0 | 0.0 | 0.0 |
| c5_retribution | 0.2 | 0.0 | -3.1 | 26.8 | 0.0 |
| c6_legacy_purefocus | 13.2 | 0.0 | 74.1 | 20.3 | 0.0 |
| c7_scarlet | 10.4 | 16.4 | 14.1 | -8.9 | 0.1 |

## Talent deltas

Measured change of the per-hit damage of the source, in percent.

| config | talent | source | measured % | 99% interval | tooltip % | status | explanation |
|---|---|---|---|---|---|---|---|
| c1_paladin_training | 520009 | 807268 | 20.02 | 19.85 to 20.18 | 20.00 | ambiguous_tooltip | the composition readings disagree; multiplies (the bonus scales the per-hit damage of the previous configuration, known modifiers and earlier bonuses included): expected 20%: ok; adds (the bonus adds to the other percents of the hit, known aura 887007 effect 0 aura 341 -20%: 100 x 20 / (100 -20)): expected 25%: alert; per-hit means of 807268 in 5 and 5 passes: 651.833, 651.417, 652.667, 652.083, 651.917 against 543.125, 543.333, 543.375, 542.792, 543.583; 99% Welch interval of the ratio of the means, half-width 0.14% of the expected ratio; ratio: 520009 multiplies the non-critical, unblocked hits of 807268 by 1 + $s1/100 against the previous configuration; tooltip "Increases the damage ... of Argent Blade by $s1%"; Spell.dbc 520009 effect 0: aura 108, misc 0, class mask [8, 0, 32] matching the SpellFamilyFlags [0, 0, 32] of 807268, aura 108 SPELL_AURA_ADD_PCT_MODIFIER with misc 0 SPELLMOD_DAMAGE, a percent of the damage of the spell; failed casts 807268: 960 x SPELL_FAILED_NOT_READY (67); bonus +20.02% (99% interval +19.85% to +20.18%, 5 trials per arm) against the stated +20%, which passes inside +-2 points (the larger of 5% of it and 2 points); excludes a bonus below +17.84% or above +22.16% |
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

- stack c0_base dps: measured: 5 of 5 passes: 202.117, 196.992, 200.367, 209.942, 187.792; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c0_base source 807268: measured: 5 of 5 passes: 108.625, 108.667, 108.675, 108.558, 108.717; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c0_base source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c0_base source 801832: measured: 5 of 5 passes: 74.525, 69.3417, 72.7583, 82.525, 60.15; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 34, 31, 34, 38, 28
- stack c0_base source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c0_base source 0: measured: 5 of 5 passes: 18.9667, 18.9833, 18.9333, 18.8583, 18.925; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c1_paladin_training dps: measured: 5 of 5 passes: 235.55, 220.917, 219.9, 226.175, 223.283; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c1_paladin_training source 807268: measured: 5 of 5 passes: 130.367, 130.283, 130.533, 130.417, 130.383; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c1_paladin_training source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c1_paladin_training source 801832: measured: 5 of 5 passes: 86.3, 71.6333, 70.4583, 76.7417, 73.9333; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 40, 34, 33, 35, 33
- stack c1_paladin_training source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c1_paladin_training source 0: measured: 5 of 5 passes: 18.8833, 19, 18.9083, 19.0167, 18.9667; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c2_divine_strikes dps: measured: 5 of 5 passes: 276, 266.692, 265.15, 270.675, 280.383; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c2_divine_strikes source 807268: measured: 5 of 5 passes: 182.617, 182.183, 180.783, 183.892, 185.592; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 24, 24, 24, 24, 24; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c2_divine_strikes source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c2_divine_strikes source 801832: measured: 5 of 5 passes: 74.275, 65.5333, 65.45, 67.675, 75.8; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 34, 30, 31, 32, 35
- stack c2_divine_strikes source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c2_divine_strikes source 0: measured: 5 of 5 passes: 19.1083, 18.975, 18.9167, 19.1083, 18.9917; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c3_lights_echo dps: measured: 5 of 5 passes: 329.592, 327.108, 317.708, 368.433, 318.892; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c3_lights_echo source 807268: measured: 5 of 5 passes: 226.55, 218.983, 215.833, 258.083, 215.167; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 29, 28, 28, 33, 28; failed casts 807268: 480 x SPELL_FAILED_NOT_READY (67)
- stack c3_lights_echo source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c3_lights_echo source 801832: measured: 5 of 5 passes: 84.225, 89.1833, 82.9417, 91.275, 84.775; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 39, 42, 39, 43, 39
- stack c3_lights_echo source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c3_lights_echo source 0: measured: 5 of 5 passes: 18.8167, 18.9417, 18.9333, 19.075, 18.95; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c4_warrior_of_dawn dps: measured: 5 of 5 passes: 428.467, 530.475, 424.6, 435.342, 526.617; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 456 x SPELL_FAILED_NOT_READY (67)
- stack c4_warrior_of_dawn source 807268: measured: 5 of 5 passes: 318.875, 406.642, 313.392, 324.85, 394.5; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 34, 37, 33, 32, 40; failed casts 807268: 456 x SPELL_FAILED_NOT_READY (67)
- stack c4_warrior_of_dawn source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c4_warrior_of_dawn source 801832: measured: 5 of 5 passes: 90.5833, 104.783, 92.2917, 91.475, 113.25; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 43, 48, 42, 42, 52
- stack c4_warrior_of_dawn source 525028: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c4_warrior_of_dawn source 0: measured: 5 of 5 passes: 19.0083, 19.05, 18.9167, 19.0167, 18.8667; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c5_retribution dps: measured: 5 of 5 passes: 462.525, 519.783, 447.933, 572.458, 462.042; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 460 x SPELL_FAILED_NOT_READY (67)
- stack c5_retribution source 807268: measured: 5 of 5 passes: 325.008, 385.108, 308.075, 432.442, 308.575; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 31, 35, 32, 34, 34; failed casts 807268: 460 x SPELL_FAILED_NOT_READY (67)
- stack c5_retribution source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c5_retribution source 801832: measured: 5 of 5 passes: 88.7417, 87.7167, 99, 103.033, 98.2; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 39, 41, 45, 47, 45
- stack c5_retribution source 525028: measured: 5 of 5 passes: 29.7667, 28.1083, 21.825, 17.9333, 36.25; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 30, 32, 28, 22, 38
- stack c5_retribution source 0: measured: 5 of 5 passes: 19.0083, 18.85, 19.0333, 19.05, 19.0167; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c6_legacy_purefocus dps: measured: 5 of 5 passes: 685.842, 477.95, 612.958, 682.308, 543.833; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 449 x SPELL_FAILED_NOT_READY (67), 1 x SPELL_FAILED_NO_POWER (85)
- stack c6_legacy_purefocus source 807268: measured: 5 of 5 passes: 450.558, 273.942, 369.6, 438.5, 292.7; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 40, 31, 35, 37, 30; failed casts 807268: 449 x SPELL_FAILED_NOT_READY (67), 1 x SPELL_FAILED_NO_POWER (85)
- stack c6_legacy_purefocus source 807035: measured: 5 of 5 passes: 0, 0, 0, 0, 0; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 0, 0, 0, 0, 0
- stack c6_legacy_purefocus source 801832: measured: 5 of 5 passes: 170.642, 147.575, 187.292, 181.258, 160.517; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 50, 44, 55, 53, 49
- stack c6_legacy_purefocus source 525028: measured: 5 of 5 passes: 45.5417, 37.5083, 36.9667, 43.5833, 71.5917; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 42, 38, 26, 36, 56
- stack c6_legacy_purefocus source 0: measured: 5 of 5 passes: 19.1, 18.925, 19.1, 18.9667, 19.025; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
- stack c7_scarlet dps: measured: 5 of 5 passes: 534.525, 650.125, 733.758, 700.4, 544.592; 99% Student t interval of the mean of the passes; measured: health the target lost from the start of the rotation to the end of the drain, per second of rotation; failed casts 807268: 409 x SPELL_FAILED_NOT_READY (67)
- stack c7_scarlet source 807268: measured: 5 of 5 passes: 304.567, 377.292, 447.642, 440.917, 306.958; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 32, 35, 38, 37, 31; failed casts 807268: 409 x SPELL_FAILED_NOT_READY (67)
- stack c7_scarlet source 807035: measured: 5 of 5 passes: 9.425, 20.5333, 18.3167, 18.4917, 15.0417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 5, 11, 10, 10, 8
- stack c7_scarlet source 801832: measured: 5 of 5 passes: 155.117, 202, 211.583, 178.225, 171.042; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 47, 60, 63, 53, 52
- stack c7_scarlet source 525028: measured: 5 of 5 passes: 46.1667, 31.1917, 36.9917, 43.8, 32.3083; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 30, 44, 38, 48, 28
- stack c7_scarlet source 0: measured: 5 of 5 passes: 19.25, 19.1083, 19.225, 18.9667, 19.2417; 99% Student t interval of the mean of the passes; measured: damage of the source on the target (every direct and periodic hit), per second of rotation; hits per pass: 49, 49, 49, 49, 49
