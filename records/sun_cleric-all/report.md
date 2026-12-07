# Class conformance: Sun Cleric (class 27)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/sun_cleric-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 3988 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2967 |
| tolerated | 2 |
| alert | 7 |
| unreadable | 287 |
| unmodelled | 386 |
| ambiguous_tooltip | 18 |
| insufficient_trials | 0 |
| unmeasured | 2 |
| measured | 112 |
| closed | 23 |
| not_measured | 80 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887015 | 2 | 136 | -1 | -0.4 | -20% | 3988 of 3988 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 49152 | 0 of 3988 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92135 | Sunrise and Sunset (the Fire cast after the next Dawn lands) | 18 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 3 |
| 92136 | Sunlight (ally at 42.5 yd healed, ally at 43.5 yd not: 40 yd plus both combat reaches) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92137 | Angelic Presence (Illumination is no longer instant 16.4 s after the buff) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300314 | Pure Light (helper absent at 70% health) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300315 | Judgement of the Valkyrie (Judgement Day cooldown gate) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300318 | Light's Blessing (Pendant of the Sun cooldown) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300321 | Solar Conduit (Dawn modifier amount) | 9 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 300322 | Swift Justice (melee haste) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300323 | Holy Fervor (Sunset critical strike chance) | 4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 6 | 0 | 0 |
| 300324 | Guiding Glow (Dawn is gone after the 13th cast) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300325 | Radiant Fury (tick on a target at 37% health) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300327 | Swift Justice (ranged haste) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300329 | Guiding Glow rank 2 (Dawn is gone after the 15th casts) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300331 | Taking Vows (Vow of Light heals an additional 5%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300334 | Blessed Armor (spell power per 125 armor, from an armor gain) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300336 | Light The Way (D-255 ally heal arm) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300339 | The Redeemer (D-255 ally heal arm) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300341 | Exorcism (Sanctify dispels one more effect of each type) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300343 | Savior (no bonus above 20% health) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300344 | Sanctified (control: no refund without Bless) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300347 | Battle Cleric (Gavel is ready again at once under Paragon) (unfulfilled arm alone) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300348 | Sun Shield (attackers' spells hit 3 points less often) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300349 | Hope (D-255 ally heal arm) | 19 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300351 | Ancient Rites 300351 (maximum mana) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300353 | Heaven's Appraisal (control: the striker parries a non-Gavel melee strike, Justicar's Wrath) | 14 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300355 | Stalwart (the immunity is gone just after 4 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300357 | Bless (health per tick doubled by Lead Me Not Astray) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300360 | Learning Light (the aura is gone after the third cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300361 | Day Cycles (control: Rapture in Sunrise 500477, no cut) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300363 | Photosynthetic (additional spell haste during the day) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 300365 | Sunburn (Rapture cast time read) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300367 | Piety (Rapture cooldown reset rate) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300369 | Fire from the Heavens (Solar Flare lasts 10 s) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300371 | Censure (chain to a nearby enemy, with a control arm before the learn) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300621 | Photosynthetic (additional spell haste during the day) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 300626 | Photosynthetic (additional spell haste during the day) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 300723 | Struck by the Sun (Fire damage +30%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300865 | Devotion of Grace (one Devotion per Sun Cleric on target ally) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300943 | Pious (D-245 ally heal arm) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301011 | Holy Knight (each ally heal is 100% of the Gavel of Light self heal) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301239 | City of Light (control: no mana without it) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301256 | Hot Spot (Daybreak aura gone by 10850 ms) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 301266 | Solar Concord (Solar Flare damage from Rapture in Sunset at +5000 spell power) | 22 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301267 | Wrath of God (Horusath Blast, outside the mask critical strike chance) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 301295 | Leap of the Valkyrie (Sun Stride cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 301313 | Arbiter of Grace (control: Glorious Execution mana without Vow of Grace) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 301343 | Wrath of God (Horusath Blast, outside the mask critical strike chance) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 301345 | Ancient Rites (maximum mana) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 301817 | Ancient Rites 301817 (maximum mana) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 302914 | Arbiter of Light (Vow of Light aura is up in the Vow arm) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500141 | Radiant Cascade | 0 | 0 | 0 | 18 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500143 | Illumination | 0 | 0 | 0 | 24 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500146 | Dawnsear | 5 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 500147 | Daybreak | 0 | 0 | 0 | 12 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500152 | Solar Invocation: Ascension | 8 | 0 | 4 | 4 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500154 | Horusath Blast | 24 | 0 | 0 | 9 | 0 | 9 | 0 | 0 | 4 | 0 | 0 |
| 502396 | Sunflare (0% SP scaling: still 554..581 Holy damage at +2000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502411 | Radiant Cascade (diminishing bounce heal: 0.90x then 0.81x) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502429 | Illumination (heal amount on ally at +2000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502455 | Shine (heal scaling at +2000 spell power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502476 | Gavel of Light (a cast of Gavel of Grace is refused after it) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503505 | Blessing of Absolution (cone: the cast with the dummy behind the ally goes through) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503625 | Daybreak (rank 503625, heal amount at +2000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503651 | Solar Invocation: Revelation (the speed aura is held to 3.65 s and gone by 4.35 s) | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503690 | Dawn's Arrival (control, talent unlearned, no 503691 grant per Dawnbreak 800654 cast) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 504070 | Grace (Dawnsear damage at 20000 spell power) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 504248 | Holy Conquest (Paragon mana spent) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 504580 | Shield Radiance (no shield equipped: the cast is refused with the equipped item class failure) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504734 | Solar Champion (threat slope control, Sun Down without the talent) | 28 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504848 | Mercy (abolishes 2 of 3 disease effects per pulse) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520024 | Valkyr's Calling (charge-back damage with no selection, on the stored victim) | 26 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520359 | Justice | 25 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520639 | Nysoni's Blessing (Power of the Val'kyr, specialization 680627) | 1 | 0 | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520647 | Circle of Valor (circle lasts 15 sec) | 20 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 524968 | Sanctify (dispels 1 magic, 1 poison, and 1 disease effect; preserves curse) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 534267 | Heat Wave (D-255 ally heal arm) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 547214 | Luminary Mendicant (mana restored by Vow of Grace) | 8 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 554406 | Dawnsear (damage at 20000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560094 | Angelic Light (Glare cooldown) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560095 | Seraphic Bulwark (2 charges, 25 second recharge) | 7 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560111 | Blessed Magic (Horusath Blast resets Glorious Execution) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560113 | Zealous (Radiance cooldown) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560123 | Sunwell (lasts 30 sec) | 12 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560276 | Sun's Hope (the crit debuff lasts 8 sec) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560492 | Protector of the Flame (once per sec) | 4 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560534 | March of the Valkyr (parry chance) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560547 | Sun Disc (control: Tree of Life alone raises the ally's healing) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560857 | Burn The Heretics (Magic damage aura gone at 8.4 s) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560859 | Burning Cascade (Sunflare mana spent) | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 3 | 0 |
| 560861 | The Coming Dawn (Dawnfall cooldown cut by Radiant Flame under Dawn) | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560867 | Radiant Flame (aura lasts 4 s) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561023 | Sun-Touched Armor (health from the shield) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 561159 | Holy Strength (spell power from Strength) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561204 | Hegemony (Dawn-extended Radiance ends 6 s later) (control: without the passive) | 23 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561327 | Blessing of Kings (Solar Prayer cooldown read after its own cast alone, forced spell crit, no Daybreak) | 18 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561328 | Fortuitous (off inside the band from below: Glare cast time at 79% entered from 50%) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561329 | Burning Cascade (Radiant Cascade mana cost, outside the mask) | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 3 | 0 |
| 570027 | A Pious Life 570027 (Rapture damage) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570120 | Solar Might (Intellect) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570223 | A Pious Life (Rapture damage) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572035 | Daybreak (heal amount at +2000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572157 | Solar Invocation: Ascension (a cast of Revelation is refused after it) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572384 | Devotion of Dawn | 12 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 6 |
| 572389 | Devotion of Dawn (one Devotion per Sun Cleric on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572390 | Greater Devotion of Dawn (one Devotion per Sun Cleric on ally) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 572552 | Devotion of Emperors (one Devotion per Sun Cleric on ally) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 572553 | Greater Devotion of Emperors (one Devotion per Sun Cleric on ally) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 572752 | Sun Down (Solar Flare every 3 s) | 19 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 572801 | Horusath Blast (damage at 10000 spell power) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572848 | Justice (off-hand strike hit at 20000 spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572885 | Touch of Light (control: Horusath Blast outside the Gavel mask) | 12 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 6 | 0 | 0 |
| 575040 | Devotion of Radiance | 8 | 0 | 0 | 4 | 5 | 0 | 0 | 0 | 0 | 0 | 4 |
| 575043 | Devotion of Radiance (one Devotion per Sun Cleric on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575045 | Greater Devotion of Radiance (one Devotion per Sun Cleric on ally) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 582832 | Pure Heart (aura gone at 10.5 s) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680618 | Gift of the Sun (no bonus at or below 80% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680619 | Atone, Or Else (Fervor of the Sun cap raised to 8) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680620 | By The Light (control: Horusath Blast critical strike chance outside the mask) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680621 | Solar Nova | 12 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680622 | Fervor of the Sun (gone at 65.4 s) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680624 | Divine Retribution (unleashes 25% of the damage dealt) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680630 | Pendant of the Sun (control: Illumination in place of Pendant, Dawn gone past its original end) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680631 | Divine Right 680631 (spell hit chance) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 680634 | Glorious Defender with Battle Cleric (Gavel of Wrath rank 5 under Paragon, talents add) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680637 | Hope (explosion, +1000 attack power) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680639 | Paragon (requires Dawn to be active) | 17 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 680641 | Sun Strider (critical Gavel of Light: the self heal never crits, one stack from the strike) | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680643 | Valiance (melee attack speed) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680645 | Judgement (Gavel of Wrath critical strike chance is not guaranteed against a Humanoid (control)) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680646 | Scroll of Hope (the five hits of the second-fall check landed) | 21 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680647 | Paying The Tithe (Dawnbreak critical strike chance) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680648 | Sacred Vessel (healing done after Illumination consumes Angelic Presence) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680650 | Grace | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680652 | Enveloped in Light (Shadow damage taken) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680656 | Sun's Gift (Horusath Blast attack power term direction) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680663 | Blessed Bulwark | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680670 | Blessed One (block chance) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680700 | Sun Stride (aura lasts 2 s) | 20 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 681064 | An'she's Guidance rank 1 (Holy critical strike chance) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681066 | Devoted to the Sun (Ascension cooldown left after its cast) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681160 | Greater Devotion of Grace (one Devotion per Sun Cleric on ally) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 681252 | Radiant Halberd (a direct Physical hit cuts the cooldown of Champion of the Sun by 1 s) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681253 | Together In Conquest (Illumination cuts Resplendence by 1 s, cast refused then accepted) | 26 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681337 | Holy Giant (Vow of the Valkyr auto attack damage) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681433 | Solar Nova (Solar Invocation: Resplendence cooldown cut by 1 s for the target struck) | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681436 | Devoted to the Light (control, Dawnsear cost read at use time) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681448 | Last Call (Valkyr's Calling aura gone by 3310 ms) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681467 | Enveloped in Light (Shadow damage taken) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681468 | Paying The Tithe (Dawnbreak critical strike chance) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 681469 | Divine Right (spell hit chance) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 681470 | An'she's Guidance (Holy critical strike chance) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704562 | Dawnguard (control: the Vow is fulfilled without the talent) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704563 | Warmth (D-255 ally heal arm) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704565 | Everglow (Radiant Cascade heals two more allies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704568 | Gleaming Light (Shine (control: not in the mask) healing) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704579 | Twilight (Fulfillment of Vow of the Eclipse copies twice the damage) | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704581 | Solar Guardian 704581 (window: stun gone by its reduced end plus 10%, held without the talent) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704582 | Angelic (Illumination cast finished) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704585 | Gleaming Vigil (helper present at 81% health after rising from 70%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 704586 | Shining Shield (aura present then gone around 60 sec) (control: without the passive) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704903 | Adjudicator (two enemies in range: the caster is healed for 10% of each hit) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704908 | Burning Heat (Radiant Flame gone by 2.15 s) | 18 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 704909 | Sintorcher (control: no bonus against a Humanoid) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704910 | Sun Worship (control: the same heal without the passive) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704916 | Solar Might (intellect) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704920 | Cultivate Divinity (rate per effective Radiant Cascade 500141 heal, ally, hasted, pooled) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 2 |
| 704928 | Bastion of Hope (D-245 ally heal arm) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704929 | Solar Eclipse (no burst at 950 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704932 | Heat Death (control: the Solar Eclipse leaves no debuff without 704932) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704934 | Sunwalker (stacks after nine Gavel hits) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704935 | Clarity of the Heavens (block value from Intellect) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704936 | Illumination shield (D-255 ally heal arm) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704938 | Vindicator (no armor ignored without Vow of the Valkyr) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704941 | Light of the Sun (without a further attack the +30% parry is gone just after 5 s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704942 | Impartial (expertise) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704945 | Unbreakable Focus (Horusath Blast cooldown) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 704947 | Radiant Marks (Sunslam channel over by 3.07 s) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706735 | Divine Vision (healing) | 4 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 707072 | Valkyr's Grip (dual wield and two-handers in each hand) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707077 | Direct healing armor (D-255 ally heal arm) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707078 | Stand Against Darkness (control: direct damage taken from the same school) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707079 | Chosen King (Anointed lasts 10 s) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707081 | Solar Empowerment (primary strike damage at +20000 attack power) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707414 | It's Always Sunny (Sunslam cooldown) | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707433 | Blightbreaker (Mercy mana spent) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 707517 | Sun Strength (control: an ally without Bless) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707528 | Final Vows (control: the same fulfilment without 707528) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707613 | Radiant Power (3 stacks of Sunwalker, Shine critical strike chance) | 5 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 2 | 0 | 0 |
| 707629 | Sunflare Aegis (no extension on unblocked hits) | 9 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707767 | Devotee (Devotion of Radiance spell power) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707770 | Divine Vision (healing) | 4 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 707771 | Angelic (Illumination cast finished by 1530 ms) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707772 | Impartial rank 2 (expertise) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707773 | Vindicator (armor ignored) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 760379 | Sunstorm (disarm is not refused) | 40 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800039 | Sun Warrior's Guidance (Dawnsear is not raised (control)) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 800054 | Radiance (the aura ends 10 s after a real cast) | 12 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800231 | Sunflare | 27 | 0 | 0 | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800357 | Shine | 10 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800600 | New Day (Chosen of the Light cooldown reset, cast attempt) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800602 | Empowered Holy Form (Holy Form threat control, 800602 never learned) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800611 | Gavel of Light | 53 | 0 | 0 | 14 | 13 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800612 | Champion of the Sun (Holy strike amount is 100% of the auto attack damage) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800614 | Gavel of Grace | 41 | 0 | 0 | 1 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800617 | Gavel of Wrath | 21 | 0 | 0 | 6 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800622 | Chosen of the Light (reactive heal 706442 can only occur once per application) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800624 | Injunction (taunt aura lasts 3 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800626 | Glorious Execution | 18 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800654 | Dawnbreak | 15 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800764 | Solar Invocation: Conquest (a cast of Ascension is refused after it) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800852 | Devotion of Grace | 21 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 14 |
| 801428 | Ray of Illumination (area lasts 15 sec) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801524 | Chains of Light (debuff 806697 lasts 15 sec) | 14 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801790 | Revivify | 8 | 0 | 0 | 16 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802161 | Sun Gate (an ally can use a gate only every 90 s) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802561 | Gavel of Wrath (a cast of Gavel of Light is refused after it) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802935 | Sunsworn (Physical damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 803489 | Vow of Radiance (Fulfillment under Dawn doubles heal copy to 50%) | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803491 | Vow of Dawn (Fulfillment under Dawn bounces to +4 targets = 5 total; Q-sc-ex-6) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803592 | Revivify (resurrects dead ally with 820 health and 130 mana; refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803719 | Vow of Grace (Fulfillment halves live mana spent on cast; Q-sc-ex-8) | 12 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803913 | Glorious Execution (mana restored is 5% of the damage of both strikes) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804032 | Blessed Hammer (Ascension cooldown left after its cast) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804057 | Calm (an enemy player's weapon ability is refused, positive control) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 804058 | An'she's Blessing (lasts 10 sec) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804247 | Bless (health per tick on the ally) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804249 | Blessing of Absolution | 24 | 0 | 0 | 24 | 13 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804250 | Blessing of Triumph (ally at 38% is not healed: the above-35% bracket from the ally health set) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 3 |
| 804253 | Blessing of Purity (immune to all damage) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804254 | Blessing of Retribution (deflect aura lasts 60 s) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804257 | Glaring Rays (does not stack with Runes of Quickness) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804269 | Solemn Priest (Gavel of Light heals twice as much) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804339 | Valorous Champion (spell hit rating from Strength) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804584 | Dawn (blocks Solar Power generation while active) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804625 | Harsh Lessons (control: Radiant Flame ticks every 1 s without the passive) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 804628 | Suncharged release (by the end of the duration) | 9 | 2 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804629 | Spears of Glory (the instant Dawnsear lasts its 10 s) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804630 | Herald of Dawn (attackers swing under the Solar Flare) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804632 | Flames of Absolution (radius edge around the struck target: 5 yd plus both object sizes, 10% bracket) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 804751 | Hammer of Kings (first tick at +20000 spell power) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805267 | Gleaming Armor (spell damage taken at 100% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 805301 | Holy Form (control without the form: no extra heal 807994, no Redeemer) | 14 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805581 | Trial of Valor recast (Vow cast, no Dawn, nothing fulfilled: Horusath Blast refused at 23.2 s) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805583 | Glare | 16 | 0 | 0 | 5 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805628 | Fanaticism (Gavel of Light effectiveness, out-of-sample: attack power 280, armor 3750) | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 1 | 0 |
| 805629 | Sunslam | 36 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805647 | Knight of Dawn | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805816 | Valkyrie's Watch (control: damage that stays above 35% health) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806021 | Searing Light (Scorch Marks present then gone around 10 sec) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 806024 | Purgation (stacks cap at eight) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806058 | Herald of Purity (Justice cooldown reset rate) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806060 | Radiant Flame | 8 | 0 | 0 | 14 | 1 | 0 | 0 | 0 | 13 | 0 | 0 |
| 806116 | Duality of Light (Sun Power stacks cap at 10) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 806118 | Dawnfall (Solar Flare debuff lasts 10 sec after last strike) | 20 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806121 | Judgement Day (affected enemy takes +50% damage from caster's next hit) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806123 | Solar Invigoration (Illumination heal at +2000 spell power) | 10 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806159 | Solar Invocation: Resplendence (control: Radiant Cascade cost unchanged) | 17 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806458 | Flames of the Father (Dawnsear against a target that is not Burning) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806477 | Rapture | 12 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 806479 | Solar Prayer (control: Daybreak 503624 while stunned heals nothing) | 9 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806699 | Odyn's Vanguard (Glorious Execution swing reset rate) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806980 | Justicar's Wrath | 15 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807240 | Rejuvenating Rays (does not work on allies in combat) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807343 | Lights of Absolution (Mana restore on a mana ally, partly empty pool) | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807372 | Rapture (contrast: the same fire spell without the shield damages the dummy) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807435 | Vow of the Eclipse (Fulfillment under Dawn deals +10% on marked target, 0% on unmarked) | 14 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807507 | Valkyr's Grip (off-hand swing) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807547 | Vow of Light (Fulfillment under Dawn doubles incoming-damage heal to 20% and suppresses Solar Power; Q-sc-ex-7) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807654 | Solar Discernment (expertise rating) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807732 | Sol Invictus (Fire threat_per_damage under real stance is 5.50) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807749 | Vow of the Valkyr (1 Solar Power per auto attack landed) | 17 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807870 | Glare (stun present then gone around 5 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807873 | Valkyr's Grip (rank 2) (off-hand swing) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807874 | Sunbeams (Radiant Cascade cast time) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807963 | Improved Radiant Cascade (mana cost) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807964 | Soul of Light (Vow of Light value doubled) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807973 | Sunslam (aura lasts 4 s) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807987 | Gavel of Grace (a cast of Gavel of Light is refused after it) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 99 | 0 | 0 | 0 | 42 | 7 | 0 | 0 | 75 | 7 | 0 |
| P2 | 32 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 13 | 1 | 0 |
| P3 | 5 | 0 | 0 | 0 | 8 | 2 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 57 | 0 | 0 | 0 | 0 | 14 | 0 |
| P6 | 0 | 0 | 0 | 0 | 26 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 41 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `300351 effect_value e1 #0`
- `300360 effect_value 301265e0 #0`
- `300363 effect_value e0 #0`
- `300363 effect_value e1 #1`
- `300621 effect_value e0 #0`
- `300621 effect_value e1 #1`
- `300626 effect_value e0 #0`
- `300626 effect_value e1 #1`
- `300858 effect_value e0 #0`
- `300858 effect_value e1 #1`
- `300859 effect_value e0 #0`
- `300859 effect_value e1 #1`
- `300862 effect_value e0 #0`
- `300862 effect_value e1 #1`
- `300863 effect_value e0 #0`
- `300863 effect_value e1 #1`
- `300864 effect_value e0 #0`
- `300864 effect_value e1 #1`
- `300865 effect_value e0 #0`
- `300865 effect_value e1 #1`
- `301256 effect_value 301242e0 #1`
- `301313 effect_value 807446e2 #0`
- `301345 effect_value e1 #0`
- `301817 effect_value e1 #0`
- `520647 effect_value 560347e0 #2`
- `560095 effect_value e0 #0`
- `561023 effect_value e1 #0`
- `572384 effect_value e0 #0`
- `572385 effect_value e0 #0`
- `572386 effect_value e0 #0`
- `572387 effect_value e0 #0`
- `572388 effect_value e0 #0`
- `572389 effect_value e0 #0`
- `572390 effect_value e0 #0`
- `572552 effect_value e0 #0`
- `572553 effect_value e0 #0`
- `572752 effect_value 572754e1 #3`
- `575040 effect_value e0 #0`
- `575041 effect_value e0 #0`
- `575042 effect_value e0 #0`
- `575043 effect_value e0 #0`
- `575045 effect_value e0 #0`
- `680639 effect_value e0 #1`
- `680639 effect_value e2 #2`
- `680641 effect_value 680642e0 #1`
- `680648 effect_value 681254e0 #0`
- `680700 effect_value e1 #0`
- `681160 effect_value e0 #0`
- `681160 effect_value e1 #1`
- `704585 effect_value e0 #0`
- `704585 effect_value e1 #1`
- `704908 effect_value 807059e0 #3`
- `704908 effect_value 807059e1 #2`
- `704920 effect_value 300354e0 #3`
- `704920 effect_value 301293e0 #1`
- `704934 effect_value 800601e0 #0`
- `800852 effect_value e0 #0`
- `800852 effect_value e1 #1`
- `803489 effect_value e1 #0`
- `803491 effect_value 803492e0 #0`
- `804250 effect_value 680911e0 #1`
- `804250 effect_value 680911e2 #2`
- `804250 effect_value 680911e2 #3`
- `804625 effect_value 807059e0 #1`
- `804625 effect_value 807059e1 #0`
- `804629 effect_value 807299e1 #2`
- `805267 effect_value e0 #0`
- `805301 effect_value e0 #0`
- `805301 effect_value e2 #1`
- `806021 effect_value 807059e0 #3`
- `806021 effect_value 807059e1 #2`
- `806116 effect_value 807061e0 #1`
- `806116 effect_value 807077e0 #4`
- `806121 effect_value 570125e1 #1`
- `807435 effect_value e0 #0`
- `807547 effect_value 807750e0 #0`
- `807749 effect_value e1 #0`
- `92135 effect_value 500477e0 #0`
- `92135 effect_value 500511e0 #2`
- `92135 effect_value 500511e1 #3`
