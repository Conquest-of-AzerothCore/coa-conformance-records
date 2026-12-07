# Class conformance: Starcaller (class 26)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/starcaller-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 2065 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1944 |
| tolerated | 0 |
| alert | 178 |
| unreadable | 141 |
| unmodelled | 337 |
| ambiguous_tooltip | 3 |
| insufficient_trials | 3 |
| unmeasured | 12 |
| measured | 146 |
| closed | 7 |
| not_measured | 0 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92132 | Moon Guard (maximum mana, reading for the maximum health scale) | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92133 | Huntress Training (spell haste rating) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92134 | Moon Priest (Huntress Shot has no Lunar Eclipse effect without the passive) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300237 | Elune's Favor (Touch of Moonlight heals 50 percent more over 10 seconds) | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300249 | Rapid Cycle (Lunar Phase gives 4% ranged haste per stack) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300250 | Moonstone Hilt 300250 (block value) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300251 | The Stars Align | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300252 | Second Moon (an enemy 4 yd from the target takes Effect[2] only, no spell power: 204 at 20000 spell power) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300255 | Celestial Mind | 15 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300256 | Moonwalk (movement speed by day (hour 12, control)) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300258 | Protected by the Stars (disarm duration -25%) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300259 | Constellation Barrier (Physical damage taken unchanged) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300262 | Universal Power (Aspect of the Cosmos slow stacks 3 times) | 0 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300772 | Cosmic Strides (the speed lasts 4 sec) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300876 | Elune's Blessing group stack cap (with Monster Hunting 300872) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300989 | Lunar Anomaly (Lunar Lance deals 50% increased damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300992 | Nebula (a blocked attack applies a Scattered Star to the attacker) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300994 | Astral Projection (Moon Arrow energy cost -10) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300995 | Phase Guider (Moonwell Splash gains 20% more bonus healing scaling) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301225 | Celestial Mind (an ally gains 31 Intellect) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301236 | Moon Runner (the Cosmos slow stacks 25 percent each instead of 20) | 6 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 13 | 0 | 0 |
| 302569 | Starcall (control: no star consumed, the cooldown runs its 12 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500205 | Lo'sho Amplification (the burn has ended after 6 sec) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500206 | Cycle of the Moon (Full Moon is gone 13 seconds after learning) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500582 | Goddess Watch Over (Aspect of the Goddess is 25% more effective) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500608 | Star-Charged (Aspect of the Warden cooldown -5 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502292 | Celestial Strike (precondition of flat_after_percent: 107 attack power on the Warden fixed fixture) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502297 | Shooting Star (movement speed +90%) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502339 | Lunar Lance (restores 8% maximum mana per star, energize events) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503027 | Moonwell Splash (Lunar Eclipse: no longer casting 600 ms after the cast start) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503583 | Moonlight Ripple (Celestial Aegis mana cost -10%) | 2 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503584 | Continual Starfall (one stack grants 3% melee haste) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503637 | Dance In The Starlight (Blanket of Stars cooldown -10 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 503639 | Starcovered Night (Blanket of Stars lasts 4 sec longer) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 503779 | Lunar Swiftness (Hand of Elune cast time -20%) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504001 | Elune's Grace (the armor aura lasts 15 seconds) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504003 | Enchanted Stream (Moonflow critical heal +15%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504004 | Exemplary Draw (the spell damage debuff lasts 12 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 504006 | On The Hunt (the Huntress Shot damage-taken debuff lasts 8 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504628 | Cosmic Duality (three damage events 1.1 sec apart give three) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504694 | Pouch of Stardust (consumed Scattered Star critical strike chance +10%) | 4 | 0 | 3 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 0 |
| 504786 | Moon Gazing (control: two critical Huntress Shots 1.6 s apart give two stacks) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520481 | Arrows In The Night (the explosion gains 0.03 per ranged attack power) | 14 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520482 | Omnipresent Moon (Lunar Lance strikes one additional enemy) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520590 | Trueshot | 8 | 0 | 12 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520739 | Trueshot (restores 8% maximum mana per star, energize events) | 14 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520869 | 520869 purify | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524638 | Ishnu-alah (Moon Arrow restores an additional 4% of maximum mana, energize events) | 12 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524642 | Star-Guided Arrows (Trueshot charge rate) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524643 | Huntress Saber (control: an ordinary mount refuses the same cast) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524781 | Lunar Phase (the driver is granted by Lunar Eclipse 800386) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 536216 | Mooncharged Blades (Starsunder costs 14% instead of 20%) | 4 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 4 | 0 | 0 |
| 560319 | Celestial Divination (dodge chance) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560440 | Enduring Moon (a critical strike raises the target's spell damage taken) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560501 | Moonflares (three parries 1.1 s apart) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560539 | Flow of Waters (a normal Moon Arrow sends no Owl) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560662 | Moonlit Lancer (Lunar Lance burns the target for 20 sec) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560721 | Starcrash (consumed Scattered Star damage +15%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 560896 | Tear Drops (the Aspect of the Goddess aura lasts 10 sec) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560951 | Moonwell Tides (Vial of Moonwell Water heals 25% of current mana) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560956 | Rampaging Waters (4 stacks: critical strike chance +4%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561022 | Hunter's Sight (Aspect of the Huntress: melee hit chance) | 5 | 0 | 3 | 0 | 9 | 0 | 0 | 0 | 13 | 0 | 0 |
| 561062 | Lunar Splinters (a critical Lunar Lance on a Burning target deals 25% more) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561206 | Celestial Prowess (crit_starfire) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 561222 | Moonlit Impaler 561222 (melee hit chance) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561344 | Celestial Prowess (crit_starfire) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 563725 | Arrow of the Goddess (control: without Lunar Combatant the same spell power adds nothing to the hit) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570124 | Grace of the Moon (lasts 30 minutes) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570217 | Eclipse of Fury | 20 | 0 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570221 | Eclipse of Fury (enemy attack power -142) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570231 | Reverse Magic (the aura lasts 3 sec) | 5 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572221 | Enduring Hunt (30%) Trueshot damage +30% | 7 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 572416 | Aspect Mastery (20% effectiveness of the Aspect of the Stars strike, DBC masks as the engine applies them, G-44 text-align) | 7 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572784 | Eclipse Arrows (the mark lasts 20 seconds) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573343 | Arcane Protection | 9 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573345 | Arcane Protection (Arcane resistance +60) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573348 | Greater Arcane Protection (Arcane resistance +60) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573711 | Starcaller Auto Shot Range (Auto Shot at 40 yd) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574328 | Touch of Moonlight (Lunar Eclipse: refunds 1 stack of Lunar Phase) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574348 | Celestial Shot (consuming a star restores 40% more mana, energize events) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 2 | 0 | 0 |
| 574349 | Asteroid Belt (grants the Asteroid Belt aura) | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574350 | Starlit Finesse (critical strike chance) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 574351 | Celestial Guard (a hit under 20% of maximum health is not converted) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574360 | Aspect of the Moonwell (doubles the mana gained per Scattered Star) | 8 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575030 | Moonflow | 27 | 0 | 9 | 18 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575038 | Moonflow (Lunar Eclipse consumes the Scattered Star of an enemy 46 yd away) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575039 | Silverstream | 5 | 0 | 0 | 10 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575051 | Silverstream (Lunar Eclipse: no longer casting 600 ms after the cast start) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575334 | 575334 prayer_dispel | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680212 | Warden's Precision (the blades with 20000 spell power) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680215 | Lunar Charge (precondition of charge_distance_20: 804996 holds 100 stacks after the hit) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680220 | Huntress Shot | 20 | 0 | 10 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680223 | Enduring Hunt (15%) Trueshot damage +15% | 7 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 680233 | Maiev's Discipline (expertise rating) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680301 | Greater Celestial Mind (nearby allies gain 31 Intellect) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680589 | Huntress Shot (a real hit gains 0.0385 per point of maximum mana) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680703 | Fan of Knives | 36 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680704 | Umbral Blade rank 1 (damage with 20000 attack power, control of the rank 5 coefficient) | 6 | 0 | 5 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680705 | Bonds of Justice (the grip back with 20000 spell power) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680708 | Pierce The Night (Fan of Knives applies 2 Scattered Stars) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680709 | Vigil of the Watchers (group stack cap with Chilling Presence) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 680711 | Spirit of Vengeance (Astral Blade reaches a marked enemy 7 yd away) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680725 | Warden Training (the applied Scattered Stars) (gone 31.6 s after the cast) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680737 | Glaive Tossing (Warden's Blade at 36 yd stays out of range) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680738 | Guided Blades (Warden's Blade cooldown -5 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680742 | Font of Magic (3 Celestial Aegis casts spend 90% of the maximum mana) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680748 | Crystal Shield (spell damage from attack power) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680755 | Chosen of the Moon (taunts every enemy within 8 yd) | 7 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680757 | Moonstone Hilt 680757 (block value) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680758 | Flow of Mana (strength +10%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680770 | Fan of Knives (cooldown -5 sec) | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680771 | Highest Order (Warden's Blade trigger chance +60%) | 10 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| 680773 | Celestial Surge (consumed Scattered Star damage +10%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680774 | Elune's Presence (precondition: ally2 stands 46 yd from the caster) | 9 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680775 | Wrath of the Moon (Arcane critical damage +20%) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680777 | Moontouched Weapons (without the passive the copies do not gain) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680779 | Moonveil Screen (Moonflare damage +20%) | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680784 | Vengeful Inspiration (a melee critical strike applies a Scattered Star) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680786 | Coalesced Resilience (absorbs 1.5% of max mana per hit) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680788 | Will of Elune (Aspect of the Stars damage strikes 2 additional enemies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680789 | Nightborne Armaments (damage taken unchanged at 60% health) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680791 | Lunar Knight (Moonblade damage +50%) | 7 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 680801 | Tyrande's Vigilance (Starfire Shot cast time -0.5 sec) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 |
| 680805 | Healing Prayers (Prayer of Elune gains 20% more of the bonus healing) | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680809 | Moonwell Acuity (the Lunar Eclipse Moonwell Splash affects 3 targets) | 7 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 680810 | Moonmancer (Starcall cooldown -50%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680812 | 680812 cooldown of 801134 reduced by 60000 ms | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680813 | Lunar Amplification (Trueshot deals 25% more damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680820 | Enchanted Well (Moonwell Splash has finished by 2310 ms, excluding -190 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680822 | Avatar of Vengeance (Astral Blade teleports the caster to its target) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681330 | Astral Archer (control: without the passive the energize generates threat) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681407 | Elune's Blessing (Hand of Elune gains 30% more of the bonus healing) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681521 | Lunar Revelation (Moon Arrow critical share +10 points, pooled) | 2 | 0 | 7 | 0 | 0 | 0 | 0 | 1 | 4 | 0 | 0 |
| 681545 | Fan of Knives (Consuming a Scattered Star cuts its cooldown by 2 s: open 250 ms after the cut end) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681565 | Umbral Blade (each further enemy takes 20% less than the one before) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704343 | Full Cycle (control: Full Moon 800393 on the caster leaves the cost unchanged) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704389 | Aspect Mastery (10% effectiveness of the Aspect of the Stars strike, DBC masks as the engine applies them, G-44 text-align) | 7 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704603 | Fury of the Stars 704603 (Warden's Blade damage +15%) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704604 | Flow of Mana (strength +5%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704605 | Fury of the Stars 704605 (Warden's Blade damage +30%) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704725 | Lunar Cascade (the mark lasts 20 seconds) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704732 | 704732 cooldown of 572784 reduced by 30000 ms | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 704739 | Starfire Barrage (the extra damage applies a Scattered Star on each of its 6 ticks) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704740 | Sentinel's Focus (Starfire Shot fires a free Huntress Shot 50% of the time) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704741 | Blessed By The Stars (Silverstream applies Scattered Stars on up to 5 enemies around the healed ally) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704745 | 704745 extra_dispel | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704755 | 704755 pushback reduced by 35 percent | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704756 | Lunar Blessing (an additional 3% on a poisoned target) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704757 | Lunar Blessing (an additional 6% on a poisoned target) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704759 | Teachings of Elune (Moonflow heals 10% more) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704764 | 704764 cooldown of 801231 reduced by 2000 ms | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704765 | Cascade (the next Starcall deals 50% more) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704766 | Starcrash (consumed Scattered Star damage +30%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704769 | Huntress of Elune (no change within 30 yd) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704770 | Huntress of Elune (no change within 30 yd) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704771 | Shattered Stars (a dummy 42 yd away (beyond the extra explosion, 35 + 4 = 39 yd) gets no star with or without the talent) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704774 | Mu'sha's Resilience (Holy damage taken unchanged) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704775 | Twinkle Toes (Shooting Star movement speed +20%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704776 | Star Citizen (Celestial Mind Intellect +20%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704777 | Infused Aegis (drains 30% maximum mana) | 10 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704778 | Starbarian (melee haste +4%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704783 | Eye of Elune (spell critical strike chance, Arcane) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 704784 | Rally The Sentinels (Sentinel Glaive restores 20% maximum mana) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704785 | Shrouded Stars (does not stack with Voidwarding 560002) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704786 | Sentinel Glaive (cooldown -5 sec) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 704787 | Starbound (healing received +10%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704788 | Tyrande's Guidance (no crit gain on Starsweep) | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704789 | Astral Blade duration +7 sec (the debuff) (gone 12.7 s after the cast) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704790 | Warden's Blade (cooldown -25%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704792 | Starburst Invigoration (Energy regeneration +15%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704793 | Improved Eclipse of Fury (+40% effectiveness) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704794 | Pulsar Explosion rank 1 (Celestial Cleave damage +10%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704795 | Enchanted Aegis (50% critical block rate) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704798 | Warrior of Elune (the movement speed stacks with Moonwalk at night) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706229 | Starbarian (melee haste +6%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706230 | Unleashed Wisps (the Wisp gains 0.135 per spell power) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706232 | Moonblessed Aspects (Aspect of the Moonwell star damage bonus +15% effective) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706235 | Moonlit Impaler 706235 (melee hit chance) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706572 | Tyrande's Guidance (the critical damage bonus reaches Starfire Barrage) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706574 | Astral Combatant (the star damage debuff is gone 10.6 sec after the cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706575 | Star Pupil (Lunar Eclipse keeps the Star Pupil stack) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707554 | Teachings of Elune (Moonflow heals 20% more) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707635 | Maiev's Guard (the two extra strikes together deal 60% of the critical Astral Blade damage) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707636 | Astral Blade (cooldown -4 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707637 | Last Prayer (Stellar Convergence resets Prayer of Elune) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707638 | Celestial Mind (the Lunar Phase driver ticks 1 sec faster) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707639 | Starfire Power (Huntress Shot at 55 yd stays out of range with Drawstring of Elune) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707751 | Tyrande's Training (Starfire Shot crit chance +25% on Burning targets) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707893 | 707893 pushback reduced by 70 percent | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707894 | Pulsar Explosion rank 2 (Celestial Cleave damage +20%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800292 | Mu'sha's Blessing (swimming speed +50%) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800370 | Moonwell Splash | 21 | 0 | 0 | 12 | 0 | 0 | 1 | 0 | 3 | 0 | 0 |
| 800386 | Lunar Eclipse (the next Lunar Phase spell triggers its Lunar effect) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 800393 | Cycle of the Moon (Full Moon: critical strike chance +10%) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800394 | New Moon (damage dealt applies a Scattered Star 25% of the time) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800474 | Explosive Moonlight (ranged attack power from Intellect) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800496 | Celestial Strike | 30 | 0 | 10 | 0 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800497 | Starcall | 25 | 0 | 0 | 5 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 800501 | Stellar Drift (the enemy ends up far from the caster) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800504 | Eclipsing Arrows (the mark lasts 20 seconds) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800505 | Shooting Star | 28 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800506 | Sentinel Glaive (the cost debuff) (gone 8.6 s after the cast) | 9 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800508 | Galaxy (Scattered Stars stack 6 times) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 800510 | Aspect of the Stars | 9 | 0 | 6 | 3 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801123 | Aspect of the Cosmos (melee and ranged damage slows the target 40% of the time) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801126 | Celestial Aegis (cast refused after the other Aegis) | 9 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801127 | Starsunder | 25 | 0 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801128 | Aspect of the Warden (a proc applies one Scattered Star) | 13 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801132 | Lunar Lance | 27 | 0 | 9 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 801134 | Cosmic Shift (the stealth lasts 10 seconds) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801135 | Starshatter (the stun lasts 5 sec: gone 6 s after the cast) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801143 | Stellar Amplification (a successful roll resets the cooldown of Astral Blade) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801145 | Astral Blessing (a damaging critical strike modifies the cooldown of Warden's Blade once) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801146 | Night Hunter (Huntress Saber cooldown -60 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 801155 | Astral Reconstitution (30% of damage taken restored as mana) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801181 | Celestial Cleave | 12 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801226 | Bright Moon (Lunar Phase stacks 4 additional times) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801231 | Celestial Form (a critical strike cuts the remaining cooldown of Prayer of Elune by 10 percent) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801793 | Tidal Rebirth | 10 | 0 | 0 | 10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801795 | Celestial Awakening | 16 | 0 | 8 | 16 | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801972 | Moon Arrow | 31 | 0 | 6 | 1 | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801975 | Drawstring of Elune (Huntress Shot applies 2 Scattered Stars) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801976 | Way of the Goddess (harmful magic effect duration -25%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801978 | Starfire Shot | 24 | 0 | 16 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801987 | Prayer of Elune | 23 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 1 | 0 | 0 |
| 801989 | Lunar Resplendence (control: no bonus on an ally at 50% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801990 | Hand of Elune (drains 20% maximum mana) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801996 | Starburst (a hit gains 0.5 per point of block value) | 13 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 802203 | Aspect of the Goddess (the consume heals up to 5 allies) | 10 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802437 | Celestial Cleave (one mana energize per enemy struck: 3 events for 3 enemies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802473 | Starsunder (damage with 40000 spell power) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802680 | Blade of the Moon (Intellect precondition: 3105 with the aura amount raised) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802797 | Vigil of the Moon (the area aura is off the enemy 15.85 s after the cast) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803617 | Celestial Awakening (the aura it applies triples the target's mana regeneration) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803635 | Tidal Rebirth (revive with 820 health and 1030 mana) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803888 | Aspect of the Stars (a proc applies one Scattered Star) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803925 | Moon Arrow (restores a flat 81 mana, energize events) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804378 | Scattered Stars (a star is consumed by a Lunar Lance for additional Arcane damage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804381 | Blanket of Stars (the aura lasts 8 sec) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804385 | Cosmic Crown (Aegis spells last 3 sec longer) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804386 | Command (an enemy player cannot stop moving for 3 sec) (gone 3.6 s after the cast) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804469 | Starfire Shot (the Arcane part is added after the 200% weapon percent: +900 for +10000 maximum mana) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804652 | Vial of Moonwell Water (the immunity lasts 3 sec) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804733 | Rippling Moonwater (stacks up to 5 times) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804735 | Rippling Moonwater (Moonwater control: no damage dealt, no heal) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804739 | Moonwell (control: Full Moon does not carry New Moon Hidden 800385) | 15 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805356 | Aspect of the Huntress (a proc applies one Scattered Star) | 17 | 0 | 1 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805433 | Moonlit Bulwark (usable while stunned) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805437 | Pulverizing Blade (a stack applied at 300 more Intellect adds 10% of it to the Starsunder hit) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805439 | Shadowsong's Mandate (critical strikes trigger Warden's Blade 40% of the time) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805503 | Moonstone (Lunar Lance damage +20%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805505 | Starlight Duelist (block grants the damage aura) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805508 | Warden's Blade | 60 | 0 | 0 | 6 | 13 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805510 | Star Sear (Lunar Lance deals 25% increased damage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805512 | Warden's Blade (Aspect of the Moonwell regenerates the mana once) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805524 | Celestial Glaives (Scattered Stars stack no seventh star) | 8 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 3 | 0 | 0 |
| 805527 | Starcaller Range Passive (Moon Arrow at 52 yd stays out of range) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805546 | Moonlit Slumber (the sleep lasts 30 seconds) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805550 | Starsweep | 15 | 0 | 13 | 7 | 0 | 0 | 0 | 8 | 0 | 0 | 0 |
| 805563 | Astral Blade (damage with 20000 attack power) | 14 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805828 | Lunar Combatant (each auto attack gains the spell power after armor: 20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806155 | Astral Aegis (the attacker takes Arcane damage with 20000 spell power) | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806738 | Scattering Blades (Aspect of the Warden procs 20% of the time with the aura) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806811 | Starsweep (restores mana for each consumed star: two energize events for two stars) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806816 | Warden's Blade (precondition: armor 528 of the creature dummy) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807160 | Infused Blades (a successful roll refunds the maximum mana cost) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807195 | Warden's Blade (the net trap roots for 40 sec: gone 42.5 s after the cast) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807659 | Dancing in the Moonlight (a consumed star hits 1.5x) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 807731 | Lunar Authority (threat, arcane doubled) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807741 | Halt (the silence is gone 4.6 s after the cast) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807816 | Warden's Blade (Aspect of the Huntress gives the caster the drained mana once) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807936 | Cosmic Crown rank 2 (Aegis spells last 6 sec longer) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 126 | 0 | 46 | 0 | 44 | 3 | 0 | 2 | 118 | 0 | 0 |
| P2 | 30 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 24 | 0 | 0 |
| P3 | 5 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 56 | 0 | 0 | 0 | 0 | 5 | 0 |
| P6 | 0 | 0 | 0 | 0 | 26 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 21 | 0 | 0 | 0 | 0 | 0 | 0 |
