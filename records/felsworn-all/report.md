# Class conformance: Felsworn (class 14)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/felsworn-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 4862 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2107 |
| tolerated | 4 |
| alert | 51 |
| unreadable | 15 |
| unmodelled | 255 |
| ambiguous_tooltip | 4 |
| insufficient_trials | 2 |
| unmeasured | 5 |
| measured | 138 |
| closed | 35 |
| not_measured | 61 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92087 | Dancing Blades (control: no critical strike, no trigger) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92088 | Fel Apprentice (Felstrike on the target) (gone, gone 6380 ms after its application) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92089 | Burning Commander (Arcane resistance gain rises with attack power) | 14 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300465 | Cunning (root duration) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300466 | Unholy Endurance (Carve threat) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300467 | Infernal Armor (Hateforged Barrier cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300468 | Illidari Barrier (the absorb follows Stamina) | 8 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300470 | Dark Lord (damage dealt above 75% health) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300474 | Expose (aura on the target) (gone, gone 8540 ms after its application) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300476 | Betrayer (off-hand Weapon Damage of the strike back) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 300477 | Nether Spirit (Spirit read under the fixture buff) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300478 | Cursed Flames (can occur only once every 5 seconds) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300480 | Infernal Summoner (Infernal swing reset rate) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300483 | Chaotic Intuition (stacks cap at 10) | 9 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300484 | Fel Blades (debuff lasts 10 s, absent at 10400 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300485 | Consumed By Fel (Immolation Aura tick interval) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300489 | Archimonde's Wrath (Assault critical strike share rises by 5 points at 50 Energy) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300490 | Felforged (earned: 3 reduced Fel Fireballs, the 4th full) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301287 | Felheart (spell haste per Felfury) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500028 | Chaos Rush | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500067 | Fel Monstrosity (size) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500423 | Chaos Rush (dashes forward while rooted, D-4 regression) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500610 | Fel Torpedo (threat per damage above a control hit) | 27 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501288 | Fel Fireball (usable while moving) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501298 | Ruin (Inner Demon DoT gone after $805748d) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501321 | Sargeron Smite (Inner Demon 803467 matches 501321 damage 1:1) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501329 | Illidari Intuition (cross-class Agility exclusivity group 2110001) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520236 | Felwrath | 23 | 0 | 7 | 0 | 0 | 0 | 0 | 1 | 5 | 0 | 0 |
| 520240 | Nether Strength (Demonic Will cooldown after Sargeron Smite, behaviour) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520244 | Perpetual Fury (Fury Unleashed cooldown) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520246 | Illidari Smiter (control: no critical strike) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520249 | Cruelty (critical strike chance against a non-Demon) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 520251 | Dark Teachings (Illidari Intuition Agility) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520252 | Demon Hide (control: no gain without Inner Demon) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520253 | Demon Hide (rank 2) (control: no gain without Inner Demon) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520254 | Quick Carving (Carve no longer channelled at 1575 ms) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520257 | Demonic Embrace (Inner Demon with five Felfury restores no Energy) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520591 | Fel Finesse (reduces damage from falling) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520592 | Illidan's Favor (control: Manaburn without 520592 strikes no additional enemy) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520693 | Felwrath (control: no Inner Demon aura 804216, no Inner Demon damage) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520805 | Scars of the Past (Fel Torpedo Energy cost: a Chaos Rush modifier carried by Fel Torpedo) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520817 | Vengeance | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520831 | Annihilan Rituals (full Carve channel refunds 1 Felfury) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520833 | Doomsayer (damage at 74% of their maximum health, below the 75% edge) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520853 | Fel Torpedo (Chaos Rush is cast as Fel Torpedo once the talent is learned) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520885 | Burning Legionnaire (Sunder cost) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 523478 | Man'ari Intuition | 28 | 3 | 0 | 0 | 7 | 0 | 0 | 0 | 5 | 0 | 0 |
| 523483 | Man'ari Intuition (per-caster exclusivity with Greater Illidari Intuition 680308, D-6) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523495 | Greater Man'ari Intuition (per-caster exclusivity with Greater Illidari Intuition 680308, D-6) | 12 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 524947 | Mark of Chaos (granted aura amount 25) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 524950 | Black Magic (Bane of Chaos damage) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 525001 | Felbane (the cursed enemy's next spell is reflected onto it) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525079 | Black Magic (Bane of Chaos periodic damage) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 532229 | Twisted Sight (demonic eye is very fragile, HealthModifier 0.33) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535595 | Fel Rift: Stormwind (ungrouped bystander refused teleport) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535596 | Fel Rift: Ironforge (grouped ally teleports to Z 501.564) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535597 | Fel Rift: Darnassus (grouped ally teleports to Z 1341.4) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535598 | Fel Rift: Orgrimmar (grouped ally teleports to Z 31.5573) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535599 | Fel Rift: Thunder Bluff (grouped ally teleports to Z 131.287) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535600 | Fel Rift: Undercity (grouped ally teleports to Z -52.1534) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535601 | Fel Rift: Theramore (grouped ally teleports to Z 8.35467) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535602 | Fel Rift: Stonard (ungrouped bystander refused teleport) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535603 | Fel Rift: Altar of Storms (grouped ally teleports to Z 190.288) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535604 | Fel Rift: Mannoroc Coven (grouped ally teleports to Z 70.474) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 535605 | Fel Rift: Dark Whisper Gorge (grouped ally teleports to Z 857.268) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 547211 | Twin Slice (requires both weapons: refused when weapon destroyed) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 552210 | Manafeed | 8 | 0 | 4 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 4 |
| 552213 | Manafeed (usable while moving) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 555277 | Sculptor of Doom (Ruin is instant cast, read of the live cast) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 555738 | Fury Unleashed (a strike every second) | 36 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 560057 | Chaos Soldier (Sargeron Smite critical strike chance) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560284 | Infernal (Inner Demon: Infernal gone 16100 ms) | 13 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560503 | Straight to the Nether (carve_heal) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560533 | Fel Infusion (personal critical strike chance) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560542 | Felguard (Inner Demon: the heal is 15% of the swing damage) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560549 | Eye of the Tyrant (attack power) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560573 | Felgorged 560573 (Fel Fireball energy cost, outside the mask) | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 2 | 0 |
| 560576 | Nether Disciple 560576 (parry chance) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560578 | Glaiving (Fury Unleashed damage) | 7 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 560637 | Dark Magician (control: Ruin without Inner Demon, no refund) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560639 | Illidari Magi | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560641 | Warlock Training (a Crippled enemy cannot critically strike with a melee attack) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560645 | Fel Instincts (haste duration, absent at 5400 ms, excludes 5500 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560822 | Anti-Magic (the aura lasts 8 seconds, stamped) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560836 | Felfire Adept (Sargeron Smite critical strike chance) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560838 | The True Blessing (Sculptor of Doom gone 8400 ms after the cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560840 | Infernal Ruin (Infernal lifetime) (gone, gone 16100 ms after its application) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561201 | Oppressive Ruin (heal absorbed on the target, rank 7) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561216 | Fury of the Illidari (an assault every half second) | 73 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561343 | Nether Disciple 561343 (parry chance) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561345 | Felfire Adept 561345 (Sargeron Smite critical strike chance) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 563268 | Felrend (main-hand hits of ten enemies at +20000 attack power) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570077 | Blighted Strikes (stacking 2 times) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570158 | Scars of Suffering (off-hand Azzinoth's Assault strike against the scarred target) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572617 | Immolation Aura (the aura lasts 60 seconds, held and gone) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572804 | Annihilan Strike (off-hand hit at +20000 attack power) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572889 | Oblivion (aura gone at 8640 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574140 | True Self (control: no critical damage gain without Inner Demon) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574143 | Chaotic (control: critical Carve without Inner Demon, no refund) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574145 | Felcaked Blades (Twin Slice Agility term direction) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 574146 | Felblade (Twin Slice Agility term direction) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 574153 | Unbound (spell hit rating) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578345 | Blur (aura gone at 6400 ms) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680308 | Greater Illidari Intuition (per-caster exclusivity with Greater Man'ari Intuition 523495, D-6) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681376 | Chaotic (stacks cap at 3) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 685321 | Doomscarring (scar on the target) (gone, gone 12860 ms after its application) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704360 | Felguard (aura gone 5400 ms after the Rush) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704361 | Slice & Dice (off-hand swing) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704368 | Bane of Chaos | 28 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704370 | Curse of Argus (stacks cap at 20) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704371 | Cripple (aura gone at 12800 ms) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704374 | Felwracked (casts 15.6 s apart lose the count) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704378 | Gul'dan's Prodigy 704378 (Felbreak energy cost, outside the mask) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 6 | 3 | 0 |
| 704602 | Whirling Vengeance (the debuffed dummy takes 100% more damage from Sunder) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704606 | Focused Hatred (control: critical physical Carve, no Energy) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704607 | Elemental Bane (critical damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704610 | A Thousand Cuts | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704611 | Battle Finesse (dodge near the end of the channel: capped at 10%) | 2 | 0 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704612 | Pact Hunter (Vengeful Pact cast without and with the talent: ally Shadow resistance 65 -> 97) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704613 | Magic Fiend 704613 (Consume Magic steals 2 effects) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705102 | Demonborn (Energy regeneration) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705105 | Fel Communion 705105 (maximum Energy) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705108 | Demonic Evasion (dodge) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705109 | Cruelty (control: critical share against a non-Demon) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 705121 | Sunder (Inner Demon 803477 gone at 21500 ms) | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 705122 | Bulwark of Azzinoth (aura amount, diagnostic) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705123 | Outland Slaver (Twin Slice damage unchanged) | 21 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 8 | 4 | 0 |
| 705125 | Warden's End (illidans guile cd) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705127 | You Cheat, Gul'dan! (no gain at 60% health, control) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705129 | Hateforged Barrier | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 12 |
| 705131 | Fel Daze (enemy chance to hit) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705135 | Reachwalker (Felhoof Charge cooldown after Chaos Rush, beyond arm) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705137 | Azzinoth's Battery | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705141 | Pit Lord's Rage (a fixed Physical hit after Chaos Rush) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705145 | Nether Champion (five stacks raise Sargeron Smite damage by 40%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705150 | Man'ari Teachings (critical damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706266 | Armaments of the Legion (damage Hateforged Barrier absorbs from one strike, +10%) | 5 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706267 | Felspill (leech damage at +20000 attack power) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706420 | Bane of Chaos (direct spell crit under the same forcing) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706425 | Fury of Archimonde (damage per hit of Sargeron Smite after the real grant) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707416 | Withering (control: no gain without Felforged) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707444 | Hellfire Carver (a full Carve channel: each further Fel Fireball target struck takes less damage, 9 targets) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707513 | Felstrider (Energy regeneration aura absent at 5400 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707527 | Hateforged Barrier (control: the same strike without the barrier) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707842 | Demonborn (Energy regeneration) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707844 | Armaments of the Legion (damage Hateforged Barrier absorbs from one strike, +20%) | 5 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707845 | Slice & Dice (main-hand strike control) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707846 | Outland Slaver (Twin Slice damage unchanged) | 21 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 8 | 4 | 0 |
| 707901 | Bane of Fire (1 Bane per target: replaces Bane of Power) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707902 | Bane of Power (1 Bane per target: replaces Bane of Fire) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 707903 | Bane of Frailty (1 Bane per target: replaces Bane of Fire) | 18 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707907 | Burning Rage (Immolation Aura health cost) | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 712483 | Bane of Betrayal (1 Bane per target: replaces Bane of Chaos) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800029 | Vengeful Pact | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 12 |
| 800031 | Demonfire Pact (1 Pact per caster: replaces Legionfel Pact) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 800188 | Spite (Agility held for the dodge contrast) | 6 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800203 | Felbreak (a higher Spirit drains more mana) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800204 | Felhoof Charge (damage, attack power contrast) | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800206 | Carve (end slash with both weapons, damage rising with the channel length) | 20 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 800207 | Immolation Aura | 27 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 800209 | Demonic Will (Holy damage taken) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800210 | Felrend | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800212 | Illidari Intuition | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800214 | Malice of Gul'dan (critical Bane of Chaos ticks never trigger Felstrike) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 800220 | Taskmaster's Army (Infernal Whipcrack enrages all ten raid players at 34.6 yd, the caster alone without it) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 24 | 0 | 0 |
| 800225 | Skull of Gul'dan (aura gone 10600 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800239 | Malice of Gul'dan (Fragment of Malice raises the critical strike chance, melee_crit_chance_refreshed) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800352 | Embracing Evil (Bane of Fire duration) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800353 | Consume Magic (806062 AP scaling +0.22) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800355 | Sargeras Embrace (drain_2) | 26 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 801235 | Sculptor of Doom (2 critical strikes do not) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801312 | Fel Fireball | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 801892 | Twin Fury (Annihilan Strike critical strikes) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801895 | Ruin | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 6 | 0 | 0 |
| 801899 | Legionfall (the cost reduction lasts $801902d) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 801901 | Twin Slice | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801903 | Annihilan Strike | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801904 | Azzinoth's Assault | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802058 | Reckoning (Fel Fireball instant cast, read of the live cast) | 23 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802060 | Sargeron Smite | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802075 | Blood of Mannoroth (lasts 20 sec) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802076 | Pit Lord's Strength 802076 (Physical damage hit) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802108 | Hidden Power (Inner Demon adds spell critical strike rating from Spirit) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802110 | Pit Lord's Strength 802110 (Physical damage hit) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802180 | Fel Cannon (Ruin critical strike chance control: at or below 75% health) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802678 | Felstrike (damage per tick with +10000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803343 | Slayer's Pact (1 Pact per caster: replaces Vengeful Pact) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803475 | Azzinoth's Assault (off-hand strike at +20000 attack power) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803478 | Pure Hatred (Hateforged Barrier maximum health term direction) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803645 | Unphased (spell penetration, level 40) | 5 | 0 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 803840 | Spite (dodge chance) | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803885 | Vengeful Pact (1 Pact per caster: replaces Demonfire Pact, Q-fs-ex-5) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803903 | Fel Haze (no armor left to ignore: zero-armor control) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803904 | Annihilation (the guaranteed hit consumes 5% of the maximum health) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803905 | Shadow Magi (Sunder cooldown) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804052 | Eye of Archimonde (reveals invisible enemies within 30 yd, leaves 36 yd hidden) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804216 | Inner Demon (scales to 30 sec at 6 Felfury) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 804219 | Infernal Doom (Felfury kept by Ruin) | 2 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 1 | 0 | 0 |
| 804220 | Betray (Inner Demon 804349 AP scaling +0.50) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804609 | Gul'dan's Gift (Skull of Gul'dan cooldown) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804610 | Reckless Assault (Twin Slice damage control: not slowed) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804611 | Azzinoth's Rage 804611 (armor penetration 10%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804613 | Doomstride (the resist occurs at most once every 10 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804758 | Betrayer's Inclinations (Betrayer's Blow stuns Demon target for 2 sec) | 10 | 0 | 0 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 |
| 804764 | Legionfel Pact (1 Pact per caster: replaces Slayer's Pact, Q-fs-ex-5) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 804822 | Vengeance Is Mine (Twin Slice damage under the aura earned by dodged swings) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 804823 | Tyrannical Resolve (the closing Felfire Blast deals more after more hits) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805235 | Whispers of the Pit (control: without damage the effect stays) | 9 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805236 | Grommash's Folly (fixture check: no critical swing under 64481 with Inner Demon) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805239 | Burning Hatred (leech heal is 50% of the swing damage) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805240 | Tyrant's Gaze (generates 1 Felfury) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805243 | Infernal Whipcrack (radius: an ally at 23.7 yd enraged, one at 25.5 yd not, without 800220) | 16 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805244 | Legion March (Fel Torpedo critical strike chance) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805245 | Demonic Fortitude (damage taken) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805246 | Hulking Demon (spell hit rating) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805248 | Manaburn (damage follows the mana burnt) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805249 | Illidari Training (energy per dodge) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805255 | Mannoroth's Rage (Burning Hatred cooldown, behaviour) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805256 | Infernal Constitution (off-hand weapon damage) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805998 | Fel Flamecasting (Cripple spreads to 2 nearby enemies) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806103 | Wrath of Sargeras 806103 (Magic damage hit) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806109 | Illidan's Guile (Fel Torpedo dash 20 yd farther) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806111 | Demonic Machinations (a non-critical Smite causes no bleed) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806235 | Hellfire Command (Felshock 572792: +3% chance to be hit by spells, pooled) | 22 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807430 | Suffering (Skull of Gul'dan aura absent at 15400 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807431 | Abyssal Conditioning (stacks cap at 4) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807438 | Evolving Hellfire (Inner Demon absent at 5510 ms) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807461 | Herald of the Legion (50% of the damage to a nearby enemy) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807727 | Agonizing Presence (staggered 25% paid out over 5 seconds) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807901 | Azzinoth's Rage 807901 (armor penetration 20%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807902 | Wrath of Sargeras (Magic damage) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807914 | Azzinoth's Rage 807914 (armor penetration 30%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807942 | Fel Bargain (51 odd Energy -> 1 restores 25% max health) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 954534 | Enslave Elemental (only one target can be enslaved at a time: second target refused with ALREADY_HAVE_CHARM) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 163 | 0 | 25 | 0 | 18 | 3 | 0 | 1 | 90 | 14 | 0 |
| P2 | 25 | 0 | 3 | 0 | 5 | 0 | 0 | 0 | 18 | 0 | 0 |
| P3 | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 51 | 0 | 0 | 0 | 0 | 20 | 0 |
| P6 | 0 | 0 | 0 | 0 | 26 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 18 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `300478 effect_value 300486e0 #1`
- `301287 effect_value e0 #0`
- `520252 effect_value e0 #0`
- `520253 effect_value e0 #0`
- `524947 effect_value 525027e0 #1`
- `552210 effect_value e0 #0`
- `552211 effect_value e0 #0`
- `552212 effect_value e0 #0`
- `552213 effect_value e0 #0`
- `555738 effect_value e1 #1`
- `560284 effect_value 807421e2 #3`
- `574145 effect_value e1 #0`
- `704371 effect_value e0 #0`
- `704611 effect_value e0 #0`
- `705121 effect_value 807428e2 #4`
- `705129 effect_value e0 #0`
- `705129 effect_value e1 #2`
- `705145 effect_value 705146e0 #0`
- `706425 effect_value 706269e0 #1`
- `707523 effect_value e0 #0`
- `707523 effect_value e1 #2`
- `707524 effect_value e0 #0`
- `707524 effect_value e1 #2`
- `707525 effect_value e0 #0`
- `707525 effect_value e1 #2`
- `707526 effect_value e0 #0`
- `707526 effect_value e1 #2`
- `707527 effect_value e0 #0`
- `707527 effect_value e1 #2`
- `707901 effect_value e1 #0`
- `707902 effect_value e0 #0`
- `707902 effect_value e1 #1`
- `707903 effect_value e0 #0`
- `800029 effect_value e0 #0`
- `800029 effect_value e1 #1`
- `800031 effect_value e0 #0`
- `800031 effect_value e1 #1`
- `800355 effect_value e1 #2`
- `801899 effect_value 801902e0 #2`
- `802058 effect_value e1 #1`
- `802108 effect_value e0 #0`
- `803343 effect_value e0 #0`
- `803881 effect_value e0 #0`
- `803881 effect_value e1 #1`
- `803882 effect_value e0 #0`
- `803882 effect_value e1 #1`
- `803883 effect_value e0 #0`
- `803883 effect_value e1 #1`
- `803884 effect_value e0 #0`
- `803884 effect_value e1 #1`
- `803885 effect_value e0 #0`
- `803885 effect_value e1 #1`
- `804216 effect_value 803465e0 #1`
- `804216 effect_value e1 #0`
- `804610 effect_value e0 #0`
- `804764 effect_value e0 #0`
- `804764 effect_value e1 #1`
- `804822 effect_value 807163e0 #1`
- `805236 effect_value 807426e0 #1`
- `805236 effect_value e1 #0`
- `807727 effect_value e0 #0`
