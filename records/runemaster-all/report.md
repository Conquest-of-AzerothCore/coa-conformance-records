# Class conformance: Runemaster (class 32)

- Manifest: `.cache/conformance/runemaster-final/manifest.json`
- Results: `.cache/verify-all/20261206-211212`
- Build judged: commit a0e37b8d6a20, worldserver sha256 1f7def36e288f59cee88425b512e7599e8b71fa0af88ab728219961727923bf9
- Scenarios: 3104 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1650 |
| tolerated | 5 |
| alert | 67 |
| unreadable | 198 |
| unmodelled | 314 |
| ambiguous_tooltip | 64 |
| insufficient_trials | 5 |
| unmeasured | 2 |
| measured | 182 |
| closed | 20 |
| not_measured | 68 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887020 | 0 | 341 | 0 | 0.2 | +11% | 3104 of 3104 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 887088 | 0 of 3104 runs |
| 887089 | 0 of 3104 runs |
| 887090 | 0 of 3104 runs |
| 887120 | 3104 of 3104 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92152 | Frost Glyph (Primordial Blast grants it) [gain count] | 7 | 1 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92153 | Fists of Power | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92154 | Riftblade (Smolder restores exactly one Runeblade charge, as the client is told) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300576 | Arcane Student (Glyphic Ruin critical strike chance +100 with Glyphic Overload up) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300578 | Primordial Pulse | 12 | 0 | 18 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300581 | Leystone Springs (the mana restored with Runic Tattoos: Water held) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300582 | Magic Etchings | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300584 | Bursting Pulses | 2 | 0 | 0 | 0 | 4 | 8 | 0 | 0 | 4 | 0 | 0 |
| 300944 | Runic Power 300944 (Primordial Blast makes the target take 2% more spell crits) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301149 | Primordial Strength | 5 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500118 | Frigid Blast | 22 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 500121 | Eye of the Beholder (lasts 15 sec) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500250 | Ley Walker (control: without it the snare stays) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500270 | Echo Rune (heal on reactivation) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500287 | Warpdagger (the reactivation hit at 20000 spell power) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500288 | Runeshroud (movement speed reduced by 30%) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500296 | Power Engraving (the aura reaches at most 5 of 6 players standing in it) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500464 | Guarding Rune | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500476 | Burned Etching | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500501 | Genesis (the brand is gone 8.3 s after the cast) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500639 | Palm Sigil: Water (the next direct Magic hit drains 50% of its damage as mana) | 10 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500671 | Phase Out | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502628 | Smolder (landed hit: weapon damage and the flat Fire Damage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502827 | Primordial Blast (landed hit at 20000 spell power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502834 | Elemental Burst (landed hit at 20000 spell power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520015 | Scroll of Magic (stacks stop at 3) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 520054 | Primordialism | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520074 | Thaumaturgy (landed hit at 20000 spell power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520090 | Frost Glyph (slow lasts 4 sec) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520091 | Flame Glyph (periodic damage per tick at 20000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520092 | Arcane Glyph (unleash damage at 20000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520099 | Glyphic Overload (the overload ends with the next unleash) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520106 | Glyphic Overload (Unleashed Arcane Glyph deals 100% more damage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520107 | Glyphic Overload (Overloaded Flame periodic damage per tick at 20000 spell power) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520108 | Glyphic Overload (Frost root does not break on damage taken) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520138 | Cold Elements (next Frigid Blast is instant) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520145 | Glyphs of Power | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520156 | Glyph God (Glyphic Overload cooldown -15 sec) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 520229 | Granite Resolve (usable while stunned) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520237 | Blade Rift 520237 (control: an unstealthed Warpdagger leaves the magic hit unchanged) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520269 | Leyfeed (steals 2 beneficial magic effects) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520524 | Brandmaster | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 520755 | Ancient Warrior | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520917 | Stone Savant (no extra attacks without Earthen Fists) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 521211 | Echoes of Eternity | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 521219 | Explosive Runes (Firebrand detonates after 2 sec) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 4 | 0 | 0 |
| 524697 | Flowing Rivers | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524930 | Ice Rune (the stun is present just before 4 sec, gone just after) | 6 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524952 | Manuscription (damage per tick at 20000 spell power) | 8 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525609 | Transcribing (each target hit past the initial takes 20% less) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 534803 | Palm Sigil: Fire | 10 | 0 | 0 | 10 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 534807 | Palm Sigil: Fire (lasts 6 sec) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560036 | Runic Tempest | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560037 | Glyph of Disappearance (a third Phase Out is refused with the talent too: one additional use only) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560039 | Frost Spectre 560039 (Primordial Blast critical hits +25% of the critical bonus against Frozen) | 4 | 0 | 0 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 |
| 560040 | Residual Power 560040 (Weapon Engraving: Air replicated damage 30% -> 60%) | 4 | 0 | 0 | 0 | 6 | 12 | 0 | 0 | 4 | 0 | 0 |
| 560050 | Mark of Strength | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 560053 | Sky and Stone (Air damage) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560295 | Etching of the Magi (resource costs reduced by 5%, read on a real cast) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560316 | Homebound Runestone (not usable in combat) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560527 | Runes of Quickness (does not stack with Visions 560526) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560540 | Leyline Disturbance group stack cap (with Elune's Blessing 300876) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560992 | Warpmaster (Warpdagger cooldown -5 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 560995 | Concentrated Magic Rank 1 (Spirit +5% at a higher Spirit) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561236 | Etching of the Leylines (total stats +10% on ally) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561237 | Etching of the Dextrous | 12 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561240 | Etching of the Dextrous (lasts 30 min) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561241 | Greater Etching of the Dextrous (lasts 30 min) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561242 | Greater Etching of the Leylines (total stats +10% on ally) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561243 | Greater Etching of the Magi (resource costs reduced by 5%, read on a real cast) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561260 | Inscription: Leyline | 20 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561263 | Inscription: Leyline (lasts 30 min) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561265 | Leyline Adjustment (the redirect aura lasts 30 sec on the caster, cast at a party member) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 561350 | Frost Spectre 561350 (Primordial Blast critical hits +50% of the critical bonus against Frozen) | 3 | 0 | 0 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 |
| 561351 | Concentrated Magic Rank 2 (Spirit +10% at a higher Spirit) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 563206 | Primordial Pulse (every enemy inside takes the tick, live reads 6-56 per cast) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567233 | Uncovered Engravings | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 572120 | Glyphic Ruin (landed hit at 20000 spell power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572737 | Hoarfrost (the additional damage lasts 21 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573447 | Runeblade (landed hit at 0 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 645435 | Hurricane (80% damage versus players, smallest strike) | 9 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653022 | Weapon Engraving: Fire (the engraving lasts one hour) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 653210 | Weapon Engraving: Fire (additional applications add a stack) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653211 | Weapon Engraving: Fire (Firebrand stacks stop at 100) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653213 | Weapon Engraving: Water (the engraving lasts one hour) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653214 | Water Engraving (the drain takes 2% of the caster's maximum mana from the target) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653218 | Weapon Engraving: Earth (the engraving lasts one hour) | 4 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653219 | Weapon Engraving: Earth (payload hit at 20000 spell power) | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653222 | Weapon Engraving: Air (the engraving lasts one hour) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653223 | Air Engraving (the aura alone raises casting speed by 10%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653264 | Weapon Engraving: Ice (the engraving lasts one hour) | 8 | 0 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 653265 | Weapon Engraving: Arcane (the engraving lasts one hour) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653266 | Weapon Engraving: Ice (payload hit per landed hit at 20000 spell power) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653267 | Weapon Engraving: Arcane (payload hit per landed hit at 20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704139 | Harnessing Leylines (the stacks stop at 10 although twelve ticks have passed) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705540 | Spellblade 705540 (Intellect +5%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705541 | Elemental Assassin 705541 (spell critical strike chance +10% of Agility, read as percent) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705543 | Forbidden Engraving | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705546 | Magic Feeder (Leyfeed steals one more magic effect) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705550 | Runeslinger | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705551 | Terraglyphs | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 |
| 705554 | Speedy Attuner 705554 (control: Elemental Burst cost unchanged) | 6 | 0 | 0 | 0 | 6 | 2 | 0 | 0 | 6 | 2 | 0 |
| 705556 | Primordial Power | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705560 | Runic Obliteration | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 1 |
| 705562 | Ley Constitution | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705563 | Shroudwalker (Warpdagger can be recast at once inside Runeshroud) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705564 | Focusing Crystals Rank 1 (magic damage +3%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705565 | Waveforged 705565 (waveforged duration) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705568 | Windsage (the next 3 Runeblades strike again) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705570 | Unbound Energy 705570 (expertise +4) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 705572 | Primordial Echoes | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705575 | Turbulence (the gust radius edge: struck inside 6 yd, not beyond) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705577 | Freezing Codex 705577 (control: Elemental Burst mana cost unchanged at 12%) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705579 | Surging Slash 803736 (the bounce to the next enemy deals 95% of the first hit) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705580 | Runic Omen 705580 (the Runeblade after the third deals 30% more) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705581 | Prismatic Flow (the +40% speed ends after 2 sec, inside the Phase Out stealth) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705583 | Runic Breakout | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705586 | Sigilist (Ice Rune stuns for 4.8 sec instead of 4 sec after a Palm Sigil) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705592 | Frozen Earth 705592 (Ice Rune lasts 1 sec longer) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705594 | Frostburn 705594 (control: Elemental Burst cast time unchanged at 2000 ms) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705600 | Swift Etching 705600 (swift duration) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705605 | Master Engraver | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705609 | Leyborn (Marked: Runic Brand explodes on three Runeblades) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705613 | Symbols of Power | 1 | 0 | 0 | 0 | 7 | 5 | 0 | 0 | 22 | 0 | 0 |
| 705614 | Symbols of Power | 1 | 0 | 0 | 0 | 7 | 5 | 0 | 0 | 22 | 0 | 0 |
| 705615 | Volcanic Etching | 1 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 15 | 0 | 0 |
| 705618 | Elemental Carvings (Air Carving 653253 is unleashed among the Fist casts) | 16 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705619 | Alteration | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 8 | 0 | 0 |
| 705621 | Runic Affinity (Zenith lasts 6 sec longer) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705625 | Flame Glyph (Primordial Blast with Frost Glyph up) [gain count] | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 705627 | Glyph Seeker (Thaumaturgy +20%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| 705632 | Wizardry (Intellect +10%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705634 | Kirin Tor Agent (Eye of the Beholder grants the aura) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705636 | Primal Rune 705636 (Granite Resolve reduces Physical damage taken by an additional 10%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706422 | Kirin Tor Agent (Phase Out remaining cooldown cut every tick) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706458 | Cinderstorm Runes (Hurricane damage +50% below 20% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706518 | Phaser (Phase Out cooldown -30 sec) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706523 | Decoder | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 3 | 0 |
| 706531 | Earth, Wind, and Fire (Runic Explosion strikes four enemies: no Wild Steam) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706670 | Elements, Heed My Call! 706670 (Hoarfrost direct hit critical hits +15% of the critical bonus) | 23 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 706671 | Elemental Acuity 706671 (Runeblade landed hit at 20000 attack power: 0.30 -> 0.55 of attack power) | 4 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 706672 | Wind Runes (Hurricane aura still present at 2500 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706674 | Battle Engravings (Ley Lock is instant) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706823 | Leyline Magician | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707141 | Runeblade | 0 | 0 | 0 | 11 | 0 | 0 | 1 | 0 | 0 | 0 | 11 |
| 707149 | Elemental Secrets | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707150 | Water Runes (each Hurricane strike casts Weapon Engraving: Ice 653217) | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707157 | Stone Petroglyph (immune to knockbacks) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707413 | Elements of Fury (a Earth Palm Sigil affects 2 instances of damage) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707423 | Runebound Surge | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707460 | Earthen Codex | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707463 | Rift Clones 707463 (Phase Out summons 10 clones that last 5 sec) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707653 | Runic Tattoos swap 707653 (swapping to Runic Tattoos: Air dispels one movement slowing effect) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707654 | Frigid Elements (Frigid Blast cast time +1 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707717 | Branded (Power Overwhelming lasts 6 sec) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707746 | Speedy Attuner 707746 (control: Elemental Burst cost unchanged) | 6 | 0 | 0 | 0 | 6 | 2 | 0 | 0 | 6 | 2 | 0 |
| 707875 | Alteration | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 6 | 0 | 0 |
| 707876 | Power Overwhelming (Runeblade) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 707877 | Unbound Energy 707877 (expertise +8) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707878 | Spellblade 707878 (Intellect +10%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707879 | Focusing Crystals Rank 2 (magic damage +6%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712299 | Runic Brand | 21 | 1 | 10 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712307 | Runic Brand (marks the enemy for 8 sec) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712308 | Leyfrost (a critical Hoarfrost tick gives the 15 sec Frozen-treatment aura) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712323 | Runic Brand (the next Runeblade on the marked enemy causes one Runic Explosion) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712325 | Zenith (+100% chance to trigger Weapon Engravings) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712326 | Fist of the Ancients | 8 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 7 |
| 712334 | Fist of the Ancients (the engraving chance is increased by 20%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712389 | Echoes of Eternity (Zenith 712389: recharge_late) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712490 | Icebound Momentum (present just before 12 sec, gone just after) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800732 | Primordial Blast | 7 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 6 |
| 800736 | Runic Tattoos (resource costs -10%) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800752 | Primordial Salvos (Frost Salvo) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800756 | Protective Warding | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800757 | Mind Wrath (Ley Lock interrupts 2 additional enemies near the target) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800758 | Glyphic Destruction | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800995 | Ley Lock (school lockout after its cast) | 2 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801086 | Convergence (one bonus hit deals the stated amount at 20000 spell power) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 801087 | Smolder | 28 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801094 | Runic Tattoos: Earth | 30 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801096 | Ley Power (a second Harnessed Leylines does not keep it past the first application's 15 seconds) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801103 | Speed Rune (the speed lingers after the runic path ends) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801104 | Hoarfrost | 14 | 0 | 28 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 14 |
| 801106 | Runic Tattoos: Fire | 25 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801107 | Runic Tattoos: Water | 20 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801179 | Glyphic Ruin | 1 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 9 |
| 801511 | Spellfire Runes 801511 (next Smolder damage +20%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 802202 | Elemental Burst | 1 | 0 | 0 | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 12 |
| 802204 | Scroll of Magic (stacks stop at 3) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802630 | Runic Tattoos: Air (snare effects resisted 20% more often) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802631 | Silencing Rune (active 2600 ms after the cast starts) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802669 | Mind Over Matter 802669 (Ley Lock lasts 0.5 sec longer) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803013 | Melting Runes 803013 (control: no bonus on an enemy that is not Frozen) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803018 | Fracture (burns mana of a creature, no resilience) | 4 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803225 | Frigid Fusion (30% with Frigid Elements) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803679 | Resonance Rune (purges 3 beneficial magic effects from enemies) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803748 | Runic Tattoos: Arcane | 25 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803752 | Runic Tattoos: Fire (spell critical damage +15%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803758 | Runic Tattoos: Earth (Nature resistance +30) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803762 | Runic Tattoos: Arcane (harmful magic and curse durations -20%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803785 | Runic Tattoos: Water (Primordial Blast restores 5% of maximum mana, with or without Frost Glyph) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804060 | Permafrost Rune (damage taken ends the effect) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804061 | Magebreaker 804061 (each Hurricane strike dispels a harmful magic effect from the caster) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804094 | Windbreaker 804094 (control: no change without Weapon Engraving: Air) | 3 | 0 | 0 | 0 | 3 | 15 | 0 | 0 | 4 | 0 | 0 |
| 804232 | Warding Rune | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804316 | Harnessed Leylines (10 stacks raise Elemental Burst damage by 30%, landed hit at 20000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804531 | Master of Runes 804531 (Ice Rune cooldown -25%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804550 | Thaumaturgy | 15 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804557 | Advanced Magi (Elemental Burst spell power scaling +25%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804561 | Unleashed Tattoos | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804580 | Ley Magician (spell hit rating 6% of Spirit) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804674 | Scrying Orb (lasts 60 sec) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805380 | Palm Sigil: Arcane | 12 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805381 | Palm Sigil: Frost (the next direct Magic hit slows the enemy by 70%) | 15 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805382 | Palm Sigil: Earth (one_charge) | 10 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805724 | Phase Rush (lasts 5 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805726 | Cryomagi | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805727 | Arcane Glyph (Primordial Blast with Flame Glyph up) [gain count] | 6 | 1 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805743 | Steam Conjurer (Wild Steam once every 3 sec) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805750 | Wind Surge (Air copy does not strike a third additional enemy) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805794 | Runic Obliteration (scales with the Primordial Blast modifier of Glyph Seeker) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805796 | Fists of Power (Earthen Fists stacks stop at 5) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806543 | Primordial Fury 806543 (Runic Tattoos: Air speed doubled) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806698 | Eternal Magic (the client is told all 3 Runeblade charges are back after Primordial Blast) | 5 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 6 | 0 | 0 |
| 806704 | Elemental Strikes | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806708 | Graceful | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806711 | Elemental Mastery | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806718 | Unbound 806718 (curse effect duration -20%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806737 | Elemental Inscription 806737 (Smolder reduces the cooldown of Zenith by 5 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806795 | Mystical Etchings 806795 (Fire, Nature, Frost, Arcane damage taken -8%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806797 | Ancient Teachings (Etching of the Dextrous Agility +77 -> +92) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 806984 | Runelord (Zenith strike at attack power 20239) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806993 | Devastating Flames | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 806996 | Granite Shield (control: no shield with Runic Tattoos: Air instead of Earth) | 3 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807013 | Palm Sigil: Wind (movement speed +20%) | 11 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807172 | Tempo | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807204 | Runic Invocation (Hoarfrost periodic damage can critically strike) | 4 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 807323 | Palm Sigil: Arcane (the damage ticks every 3 sec) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807376 | Wind Walker (the Rune is castable before its nominal cooldown ends) | 4 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807496 | Expansive Engraver (Earth Engraving: the second target takes 10% more than the first) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807504 | Unleashed Power | 3 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 6 | 0 | 0 |
| 807505 | Expert Elementalist (spell hit chance +3%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807822 | Cryobrand (damage below the stock cap does not end the freeze: 1 -> 1 with pre-damage read, M-3-1) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807823 | Whisperwind (the gust reaches an enemy inside 10 yd, not one outside) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807828 | Cinderwake (the Fire Mark lasts 60 sec) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807834 | Runic Tattoos: Frost | 25 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807838 | Runic Tattoos: Frost (the slow lasts 8 sec) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807842 | Glacial Rune (damage below the stock cap does not end the freeze: 1 -> 1 with pre-damage read, M-3-1) | 7 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807921 | Mystical Etchings 807921 (Fire, Nature, Frost, Arcane damage taken -15%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807922 | Graceful | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1257670 | Replenishment (a 5 sec tick restores 5% of the maximum mana) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 66 | 0 | 2 | 0 | 68 | 63 | 0 | 0 | 164 | 4 | 0 |
| P2 | 21 | 0 | 3 | 0 | 5 | 0 | 0 | 0 | 12 | 1 | 0 |
| P3 | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 39 | 0 | 0 | 0 | 0 | 15 | 0 |
| P6 | 0 | 0 | 0 | 0 | 38 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 17 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500270 effect_value 500272e0 #1`
- `500287 effect_value 500495e0 #0`
- `502823 effect_value e0 #0`
- `502824 effect_value e0 #0`
- `502825 effect_value e0 #0`
- `502826 effect_value e0 #0`
- `502827 effect_value e0 #0`
- `502828 effect_value e0 #0`
- `502829 effect_value e0 #0`
- `502830 effect_value e0 #0`
- `502831 effect_value e0 #0`
- `502832 effect_value e0 #0`
- `502833 effect_value e0 #0`
- `502834 effect_value e0 #0`
- `502835 effect_value e0 #0`
- `502836 effect_value e0 #0`
- `502837 effect_value e0 #0`
- `502838 effect_value e0 #0`
- `520067 effect_value e0 #0`
- `520068 effect_value e0 #0`
- `520069 effect_value e0 #0`
- `520070 effect_value e0 #0`
- `572119 effect_value e0 #0`
- `572120 effect_value e0 #0`
- `572121 effect_value e0 #0`
- `572122 effect_value e0 #0`
- `572733 effect_value e1 #0`
- `572733 effect_value e1 #2`
- `572734 effect_value e1 #0`
- `572734 effect_value e1 #2`
- `572735 effect_value e1 #0`
- `572735 effect_value e1 #2`
- `572736 effect_value e1 #0`
- `572736 effect_value e1 #2`
- `572737 effect_value e1 #0`
- `572737 effect_value e1 #2`
- `572738 effect_value e1 #0`
- `572738 effect_value e1 #2`
- `573444 effect_value e0 #0`
- `573445 effect_value e0 #0`
- `573446 effect_value e0 #0`
- `573447 effect_value e0 #0`
- `653022 effect_value 653210e0 #2`
- `705560 effect_value 807014e0 #2`
- `705575 effect_value 707153e0 #6`
- `705625 effect_value 520097e0 #0`
- `705625 effect_value 520097e0 #1`
- `707141 effect_value e0 #0`
- `707143 effect_value e0 #0`
- `707144 effect_value e0 #0`
- `707145 effect_value e0 #0`
- `707146 effect_value e0 #0`
- `707147 effect_value e0 #0`
- `707148 effect_value e0 #0`
- `712326 effect_value e0 #0`
- `712330 effect_value e0 #0`
- `712331 effect_value e0 #0`
- `712332 effect_value e0 #0`
- `712333 effect_value e0 #0`
- `712334 effect_value e0 #0`
- `712335 effect_value e0 #0`
- `800732 effect_value e0 #0`
- `801086 effect_value 560241e0 #1`
- `801104 effect_value e1 #0`
- `801104 effect_value e1 #2`
- `801179 effect_value e0 #0`
- `802202 effect_value e0 #0`
- `803018 effect_value e2 #1`
