# Class conformance: Pyromancer (class 24)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-715406b8-d5d04b672435f5e2/.cache/conformance/pyromancer-final/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-715406b8-d5d04b672435f5e2/.cache/verify-all/20261208-090625`
- Build judged: commit 78f945bb978c, worldserver sha256 22f70e9b177f7ad2f67f5879cad1a0fba83584d933629685d6ef3e8ed1227315
- Scenarios: 2351 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2460 |
| tolerated | 2 |
| alert | 30 |
| unreadable | 67 |
| unmodelled | 311 |
| ambiguous_tooltip | 41 |
| insufficient_trials | 1 |
| unmeasured | 7 |
| measured | 218 |
| closed | 2 |
| not_measured | 65 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887012 | 0 | 341 | -1 | -0.4 | -20% | 2351 of 2351 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 887059 | 0 of 2351 runs |
| 887060 | 0 of 2351 runs |
| 887061 | 0 of 2351 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92124 | 92124 flare_none | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92126 | Rebirth when the transformation ends before its 15 s | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 92128 | Draconic Aspect teaches 802117 | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300751 | Residual Power: no cut at 0 Embers | 5 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300755 | Dragon's Edge: +300 Intellect from 300 critical strike rating | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300757 | Melting Point: the debuff is still there at 11 s | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300759 | Bright Flames: retaliation +15% | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 300921 | Al Dente fire_taken | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300932 | Ally's melee swings deal the extra Fire hit | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300956 | Alexstrasza's Gift: Kindle (no Ember spender) unchanged | 10 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 3 | 0 | 0 |
| 300970 | Fire Safety 300970: healing +2% | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300975 | To Ashes: a critical heal restores nothing | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301286 | Arsonist noncrit_firestorm | 11 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 16 | 0 | 0 |
| 301350 | Fire Safety 301350: healing +4% | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301351 | Bright Flames: retaliation +30% | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 301974 | Chilling Presence does not add to Inner Flame | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 500135 | Meteor | 34 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 1 | 0 | 0 |
| 500166 | 500166 flare_unchanged | 4 | 0 | 0 | 0 | 1 | 6 | 0 | 0 | 14 | 0 | 0 |
| 500167 | Spirit of Fire: Inferno Barrier on an ally +20% | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500644 | Spirit of Fire: Inferno Barrier on an ally +40% | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502018 | Flare Bolt hit in [908, 959] | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502029 | 502029 moving_control | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502052 | 502052 amount_spirit: heal in [2456, 2579] | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502056 | Meteor with no enemy hit still generates 50 Heat | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502112 | Destroyer's Maw generates 30 Heat | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503237 | Lava Shard: 1000 spell power adds 950 to the hit | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503636 | 503636 infernus_unchanged | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503803 | Searing Speed gone | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503804 | Heat Wave: Flamecasting alone adds no damage | 8 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 2 | 0 | 0 |
| 503806 | Hot Headed (Circle of Fire cooldown 120 s cut by 30 s) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 503863 | Searing Flames: Flare Bolt scaling unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 503913 | Fiery Faith: spell crit rating +15% of Spirit | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503915 | Sageweaving buff off_at_13s | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504380 | Inferno Barrier | 30 | 0 | 12 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504394 | Rapid Incineration: five spent Embers make Lava Shard ready at half time | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504397 | Blessing of the Firelands: 10 Heat raises Dragon Leap by 60% | 4 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 |
| 504707 | 504707 Skin is removed by 681314 | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 504720 | Ashen Skin: a direct hit restores no mana | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504733 | Burning Passion: a damage crit gives no Heat | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504750 | Aspect of Time: Echo of Nozdormu damage triggers the extra cast | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504754 | Heated: Dragon Leap damage generates 10 Heat (2 enemies hit: 2 damage events, 20 Heat) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 511109 | Breath of Neltharion: the disarm lasts 6 s | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520019 | 520019 copy_damage_done_once | 14 | 0 | 0 | 1 | 3 | 0 | 0 | 1 | 0 | 0 | 0 |
| 520149 | Burn Impurities: one magic and one disease removed together | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520218 | Cataclysm landing daze lasts 6 s from the landing | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520381 | Black Magic: three Heat gains 1100 ms apart | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520402 | Death From Above: a tick deals 1372 at 1000 spell power | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520485 | 520485 explode_unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 520488 | Neltharion's Resolve: the ally's refused fear uses up the caster's ward | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520546 | Flamer 520546: spell haste +8% | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520770 | Aspect of Eternity: 20% on Aspect of Time damage | 13 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 2 |
| 520823 | Legacy lasts 10 s | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520873 | 520873 explode_unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 520884 | 520884 neltharion_unchanged | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520937 | Echo of Nozdormu replaces Explode | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 524818 | Dragonscales: 20% less damage while stunned | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524875 | Pyroclastic Flow: six Explodes stop at 5 stacks | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525018 | Fiery Intent (Cataclysm cooldown 90 s cut by 30 s) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525059 | Fiery Demeanor: Descension of Thaurissan's pushback resistance raised to all of it | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535508 | 535508 break_direct_large | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 538441 | 538441 periodic tick rate | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560525 | Fiery Passion: chained Neltharion still spreads once | 13 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560561 | From The Ashes at 36% health | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560749 | Cauterize removes 1 bleed from an ally | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567590 | Echo of Nozdormu removes 5% of the full cooldown at half time | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570001 | Cauterizing Wounds: Kindle grants no Flamecasting | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 570121 | Conjure Campfire: cooking 31 s after the cast | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570170 | Greater Seal of Alysrazor: an ally outside the group gets nothing | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570207 | Brilliance: Flamecasting 6 -> 7 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 1 |
| 570750 | Explode is refused at 0 Embers | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572160 | Blaze is refused at 0 Embers | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572582 | 572582 physical_none | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572622 | Flames of Neltharion is refused at 0 Embers | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572626 | 572626 direct_unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572890 | Firefall: an enemy 35 yd from the target: 1 hit(s) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572894 | 572894 amount_spirit: heal in [1903, 1957] | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573283 | Invoke buff off_at_11s | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582764 | Inferno Barrier on a Barbarian ally: caster Spirit 1430 | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680369 | Ignis Ultimatus ends on the same client cancel | 30 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680378 | Without Emberheart the ally's hit adds nothing | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 680387 | Magma Skin answers ranged strikes | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 680836 | Flamer 680836: spell haste +4% | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680959 | Searing Power: Explode unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680970 | Dark Iron Legacy: Explode uses the bonus, the next Lava Shard gets none | 6 | 0 | 0 | 0 | 3 | 4 | 0 | 0 | 2 | 0 | 0 |
| 680977 | Flames of Focus off_at_22s | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 681145 | Cleansing Flames | 14 | 0 | 0 | 0 | 15 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681196 | Superheated: 10% on generating an Ember | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681314 | Dragon Skin: Fire resistance +10 more | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 3 |
| 681334 | Aspect of Magic critical stacks 5 -> 5 | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681374 | Cleansing Flames totals at 1000 spell power | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704273 | Tender Touch 704273: full-health target gives no copy | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704275 | Shielded by Flames: the shield absorbs 30% of the heal plus the level and Spirit terms | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704278 | Roaring Pyre Spirit bonus stops outside | 23 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704800 | Searing Speed direct_heal | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704801 | 704801 periodic_crit_none | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704804 | Critical Pressure 704804: crit chance +3 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 704807 | 707483 periodic tick rate | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704809 | Invocation of Flames: Flamecasting gone after 22 s | 11 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 6 | 0 | 0 |
| 704812 | Timed Attacks 704812: spell haste +4% | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704813 | Overwhelming Flames: no spread past 8 yd | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704814 | Expediting Power: Aspect's Blessing ready at 55.5 s | 7 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 3 | 0 | 0 |
| 704815 | 704815 primary_none | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704816 | Soul of the Dragon (forced roll): the additional Flare Bolt costs nothing | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704818 | Molten Fury: Eruption gone after 8.5 s | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704820 | Ysera's Blessing: 10% of large hits leave Gaze of Ysera on | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704823 | Fired Up! cast_time_firestorm | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704824 | Legacy of Ragnaros off_at_13s | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704831 | Pyromancy: spell crit chance unchanged | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704845 | 704845 infernus_period | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704848 | Touched by Fire 704848: slope_ember_touch | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704849 | Draconic Invocation at 5 Embers gives no 707480 stack | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704851 | Living Flame: crit chance of 803825 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704853 | Touched by Fire 704853: slope_ember_touch | 4 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704855 | Soothing Flames: 3 ticks over 3 s | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704856 | 704856 blaze_not_extended | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704861 | Ember Charm: Flare Bolt cast time unchanged | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704862 | Draconic Invocation at 5 Embers gives no 680367 stack | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704863 | Another Pyromancer's Phoenix gives no Heat | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704864 | Concentrated Fire does not raise Cinderheart | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705559 | Wild Magic: 50% on Dragon's Wrath damage | 7 | 0 | 2 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706238 | Flames of Execution: Blaze tick at 34% over 36% = 1.0 | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706239 | Earthwarder buff off_at_9s | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706464 | Warmth: direct damage heals nobody | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706650 | Lava-Drenched: helpful spells resist dispel 30% | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706854 | Phoenix Shield gone after 31 s | 15 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706858 | Flame Bonding: casting on an ally reduces the running cooldown | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706859 | Veins of Fire spirit_five_stacks | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 706860 | Scepter of Fire explosion every 5 s: 2 by 11500 ms | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706862 | 706862 cast time | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706867 | Phoenix Rebirth | 12 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706872 | Magma Guardian on 681314 | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706875 | Cinderstorm: Firefall threat per damage 0.75 | 21 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706877 | Dragon's Bane: Cinderheart crit +6% on a Burning ally | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706878 | Flaming Finesse on Seal of Alysrazor | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706886 | Hellscape: Blaze ends at 19 s | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706889 | 706889 flare_unchanged | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706893 | Ignis Fatalis: Ignis Ultimatus no longer channelled at 1800 ms | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706894 | Obliteration lasts 10 s | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706896 | Mad Aspect's Scepter 706896: Destroyer's Maw x1.2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707126 | Constant Burning: Spellburn's school lockout lasts 6 s | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707217 | Legacy of Deathwing: 30% per Ember consumed | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707325 | Flames of Fate: mana cost +50% | 10 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 2 | 1 | 0 |
| 707432 | Ashen Priest: melee swings give no Replenishment | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707451 | Blessing of the Inferno: end_less | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707479 | Lifebringer's Blessing: Flames of Neltharion alone heals nothing | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707482 | Fired Up! refund rate refund_rate | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707493 | Flames of the Aspects: Destroyer's Maw grants 2 Flamecasting | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707494 | Blackrock Mountaineer: Eruption is still cooling down at 87 s | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707503 | Perpetual Burning: Blaze at 3 Embers gone after 19 s | 8 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| 707645 | Phoenix Rebirth: 820 health, 1030 mana, refused in combat | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707786 | Tender Touch 707786: full-health target gives no copy | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707787 | 707787 infernus_period | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707789 | Critical Pressure 707789: crit chance +6 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707790 | Mad Aspect's Scepter 707790: Destroyer's Maw x1.4 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707803 | Timed Attacks 707803: spell haste +8% | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 800103 | Eruption: healing +20% | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800196 | Seal of Alysrazor | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800791 | Ignite | 27 | 0 | 0 | 0 | 14 | 0 | 0 | 0 | 24 | 0 | 25 |
| 800792 | Explode | 15 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 800796 | Phoenix Egg: the period follows the owner's spell haste | 14 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800806 | Cinderheart | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800807 | Circle of Fire enter_disorient | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800808 | Spellburn stops the channel | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800811 | Sizzle: one bolt on each burning enemy, none on the clean one | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 800816 | Kael's Command: the Phoenix Egg heal keeps its period while dormant | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 800818 | Ember Touch | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801905 | Firefall | 27 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 801911 | Flame Step hits an enemy inside its cone, beside the walked line | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801915 | Flames of Neltharion | 23 | 0 | 0 | 12 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802068 | 802068 periodic tick rate | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802107 | Destroyer's Maw | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 802117 | Draconic Aspect: Blaze ticks inflict no Dragon's Wrath | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802119 | Draconic Invocation from 3 Embers ends at the cap of 5 | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802120 | Essence of Malygos: on yourself the effect is doubled | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802164 | Draconic Rage: 25% on consuming an Ember | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802167 | Grace: a snare 1 s later fails | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802168 | Aspect's Blessing: the additional cast chains at most 3 more times | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802169 | Hasty Incantation: Flame Step dashes 30 yd | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802170 | Draconic Tempest: the hit debuff lasts 10 s | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802173 | Dragon's Wrath pierces an absorb shield | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802780 | Aspect of Earth: the real third cast leads to a volcano | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802791 | Firestorm is refused at 0 Embers | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802822 | 802822 lasts 30 min on the ally | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803452 | Agonizing Burns: 6 Blaze ticks in 13 s at 20% spell haste | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803546 | Supernova stays after a client cancel | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803649 | Seal of Al'ar | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803819 | Kindle | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803825 | 803825 amount_spirit: heal in [1128, 1164] | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803950 | Lava Shard | 26 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| 804230 | Sunstrider Array: 803825 Heat 20 | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804231 | Reborn from Ash | 10 | 0 | 0 | 5 | 1 | 0 | 0 | 5 | 0 | 0 | 0 |
| 804300 | Flamecasting: 25% per Heat gain | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 1 |
| 804301 | 804301 wreath_second_held | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804617 | 804617 three | 9 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 16 | 0 | 0 |
| 804662 | Melt Lock opens a locked chest | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804868 | Flame Seeker: tracks elementals | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805378 | Crescendo and 25% spell haste: three heals by 9.6 s | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 805448 | Rekindle: 2 stacks give +10% on the Ignis Ultimatus heal | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805468 | Flamespiller: one critical Explode adds 500 ms | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805476 | Cindergrip | 11 | 0 | 0 | 0 | 11 | 0 | 0 | 0 | 4 | 0 | 0 |
| 805477 | Volcanic Shell | 35 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805483 | Molten Storm: Flare Bolt unchanged | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 805496 | Pillar of Flame | 17 | 0 | 0 | 7 | 0 | 0 | 1 | 0 | 7 | 0 | 0 |
| 805500 | Blaze | 38 | 2 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 8 |
| 805552 | 805552 Spirit | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805587 | Blackflight Resurgence: Legacy cast of 572890 +50% | 5 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| 806148 | Gaze of Ysera: the sleep lasts 8 s on an enemy player | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806611 | Dragon Leap | 16 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 4 | 0 | 0 |
| 806736 | Inferno: 50% per direct healing critical strike | 8 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806747 | A holder fuels nothing on a non-holder's pyre | 18 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806779 | A replaced Phoenix does not die | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807126 | Shazzrah's Boon: consuming an Ember regenerates 2% of maximum mana | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807146 | 807146 direct_crit_none | 20 | 0 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 3 |
| 807159 | Purifying Flames: the Essence is still on at 8 s and gone at 10 s | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807224 | 807224 extend_duration | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807319 | Ascender: second Dragon Leap 28500 ms after the first | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807400 | Volcano: one eruption restores 2% of the missing mana | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807404 | Unfathomably Hot!: 15 Heat at the first tick | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807410 | 807410 splash_far_none | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807509 | 807509 crit_rating | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807510 | Incinerator: 45 spell penetration at level 60 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 807619 | 807619 amount_sp1000: hit in [422, 445] at 1000 Fire spell power | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807622 | Volcanic Shell | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807679 | Reborn from Ash | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807686 | Binding Flames: nothing on yourself | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807882 | 807882 three | 9 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 16 | 0 | 0 |
| 807912 | 807912 three | 9 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 16 | 0 | 0 |
| 807935 | 807935 Spirit | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807944 | The end heal reaches every near party member | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808012 | 808012 restores 33 mana every 5 sec | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808060 | 808060 restores 33 mana every 5 sec | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1119751 | Descension of Thaurissan: 35% less pushback | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 1119754 | Descension of Executus | 10 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 5 |
| 1119758 | Descension of Executus shield_damage: the dummy strikes a grouped ally | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1119901 | Descension of Ragnaros | 9 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 3 |
| 1119953 | 1119953 does not reach a player outside the group | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1257670 | Replenishment: 5% of maximum mana per 5 s for 15 s | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 123 | 0 | 13 | 0 | 31 | 40 | 0 | 0 | 140 | 1 | 0 |
| P2 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 24 | 0 | 0 |
| P3 | 1 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 58 | 0 | 0 | 0 | 0 | 1 | 0 |
| P6 | 0 | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 23 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `1119751 effect_value e2 #1`
- `1119754 effect_value e0 #0`
- `1119755 effect_value e0 #0`
- `1119756 effect_value e0 #0`
- `1119757 effect_value e0 #0`
- `1119758 effect_value e0 #0`
- `1119901 effect_value e0 #1`
- `1119944 effect_value e0 #1`
- `1119953 effect_value e0 #1`
- `502020 effect_value e0 #0`
- `502020 effect_value e0 #1`
- `502021 effect_value e0 #0`
- `502021 effect_value e0 #1`
- `502022 effect_value e0 #0`
- `502022 effect_value e0 #1`
- `502023 effect_value e0 #0`
- `502023 effect_value e0 #1`
- `502024 effect_value e0 #0`
- `502024 effect_value e0 #1`
- `502025 effect_value e0 #0`
- `502025 effect_value e0 #1`
- `502026 effect_value e0 #0`
- `502026 effect_value e0 #1`
- `502027 effect_value e0 #0`
- `502027 effect_value e0 #1`
- `502028 effect_value e0 #0`
- `502028 effect_value e0 #1`
- `502029 effect_value e0 #0`
- `502029 effect_value e0 #1`
- `502030 effect_value e0 #0`
- `502030 effect_value e0 #1`
- `502031 effect_value e0 #0`
- `502031 effect_value e0 #1`
- `503915 effect_value 806783e0 #0`
- `504707 effect_value e0 #1`
- `504707 effect_value e2 #0`
- `504720 effect_value e0 #0`
- `520770 effect_value 520927e1 #2`
- `520770 effect_value 520927e2 #3`
- `534600 effect_value e0 #0`
- `534601 effect_value e0 #0`
- `534602 effect_value e0 #0`
- `534603 effect_value e0 #0`
- `534604 effect_value e0 #0`
- `570001 effect_value 804301e1 #0`
- `570207 effect_value 804301e1 #1`
- `572159 effect_value e0 #0`
- `572160 effect_value e0 #0`
- `680378 effect_value 804301e1 #3`
- `680378 effect_value e0 #0`
- `680387 effect_value e0 #0`
- `680387 effect_value e1 #1`
- `681314 effect_value e0 #1`
- `681314 effect_value e1 #2`
- `681314 effect_value e2 #0`
- `707493 effect_value 804301e1 #0`
- `800791 effect_value e0 #0`
- `802068 effect_value 804301e1 #1`
- `802120 effect_value e0 #0`
- `804300 effect_value 804301e1 #1`
- `805500 effect_value e0 #0`
- `807146 effect_value 807147e0 #1`
- `807146 effect_value e0 #0`
- `807146 effect_value e1 #2`
- `92126 effect_value 573220e0 #1`
