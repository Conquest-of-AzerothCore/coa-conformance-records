# Class conformance: Ranger (class 21)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/ranger-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 2240 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2036 |
| tolerated | 10 |
| alert | 72 |
| unreadable | 13 |
| unmodelled | 254 |
| ambiguous_tooltip | 49 |
| insufficient_trials | 2 |
| unmeasured | 26 |
| measured | 179 |
| closed | 27 |
| not_measured | 13 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887009 | 0 | 341 | -1 | -0.4 | -20% | 2240 of 2240 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92115 | Skirmisher (25% armor ignored when the dummy is Poisoned in the treatment arm only) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92116 | Ravager (Quick Shot accepted point-blank) | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92117 | Dream Flowers (one flower per second: four critical hits of one cast give one flower) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300460 | Bleeding Edge (Serrated Shot ticks critically strike under forced ranged crit) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300700 | Deadeye (+5 yd, Auto Shot does not hit a dummy 46 yd away) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300706 | Studded Arrows (Quick Shot +10%) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300897 | Hunting Tactics (Skullpiercer +30% against a Poisoned target) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301066 | Nimble (ranged attack time at Agility 430: 20% of the Agility as ranged haste rating) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301146 | Close Quarters rank 1 (Agility +3%) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301248 | Close Quarters rank 2 (Agility +6%) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301249 | Superb Shot (Auto Shot restores Focus) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301359 | Studded Arrows (Quick Shot +20%) | 1 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 301365 | To The Skies! (Bushcraft Glider cooldown 60 s to 30 s) | 11 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 0 |
| 500071 | Neurotoxin Arrow (silence with 3 Advantage stacks held at 3905 to 4000 ms, gone by 4200 ms) | 7 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500073 | Serrated Shot | 22 | 2 | 6 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 6 |
| 500074 | Quick Shot | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500075 | Precision Shot | 14 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500103 | Searing Quiver (Fire Arrows hit all three of three enemies: up to 3 nearby) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500617 | Throatpunch (2 sec school lockout) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501721 | Skullpiercer (damage grows with Advantage: 5 stacks against 1) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501732 | Wild Strike (single weapon: no off-hand hit, Polearm set) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503103 | Assault (damage with +1000 attack power, Polearm set: no dagger factor) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503453 | Snapseed (damage, +1000 ranged attack power) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504008 | Resourceful (Crippling Shot cooldown -20%) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 504329 | Survival Kit (Survival Potion heals 10% of maximum health per tick) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520227 | Deadshot | 10 | 1 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520353 | Guile of the Ranger (Instinct adds 20% of Agility as ranged critical strike rating) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520369 | Blur (parry chance +4) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520492 | Frenzy (the aura on the ally is held to 18.3 s and gone by 20.4 s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520568 | Blackjack (a Humanoid already in combat is refused) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 520574 | Banditry rank 1 (Focus regeneration +15%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 520578 | Adrenaline Rush | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520581 | No Mercy (Flank forced-critical damage, +10% of the critical bonus) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520585 | Natural Disguise (stealth lasts 20 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520586 | Falcon Guide (the 520597 speed aura is held to 2.8 s and gone by 3.4 s) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520615 | Cunning 520615 (Focus regeneration +15%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520621 | Coordination (ten stacks raise critical strike chance by 10%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520628 | Freedom (holders among the caster and five raid allies: all six) | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520753 | Guise (the caster sees a stealthed enemy within its arc) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 520783 | Falcon Diving (one War Falcon per 4 s of kills) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520804 | Bloody Focus (Toxic Dart Focus cost -15) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520834 | Scavenger (Battle Screech lasts 20 sec: held to 18.3 s, gone by 21.7 s) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 520878 | Cunning 520878 (Focus regeneration +30%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520879 | Banditry rank 2 (Focus regeneration +30%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 520925 | Petalkeeper (Red Dream keeps the holder's movement speed at 100% under a slow) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523489 | Footpad's Adaptation | 30 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523493 | Footpad's Adaptation (does not stack with Greater Footpad's Adaptation 523513: melee damage read) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523513 | Greater Footpad's Adaptation (lasts 30 min) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524600 | Command Aura (a grouped ally's direct hit adds 67 Stormstrike damage) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524654 | Stonemason's Secret (an Assault with 5 Advantage keeps Dirty Blades up past its 24 sec) - control without the passive | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524831 | Thread The Needle (stacks at most 3 times) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524864 | Forest Dweller (heal_no_second_before_5850) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524867 | Hunting with Precision (each ricochet +25% damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524870 | Incendiary Shot (strikes an enemy and up to 5 more of 12 within 6 yd) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524873 | Silent, But Deadly (8% chance on direct Physical damage to allow Deadshot) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 525048 | One Shot, One Kill (Deadshot +75%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 532261 | Guidance (+1% Physical damage with one Dragonhawk) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 534605 | Feral Pressure (the caster takes its own threat again after the 4 s window) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 547205 | Hunting Shot (ricochets between three enemies among six) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 557325 | Outmaneuver (Decoy Strike returns the caster to the decoy) | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 557333 | Bushwhack (the caster appears 2 yd behind the target) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 560339 | Sly (Woodland Adept cooldown -10% per Advantage stack: 3 stacks, 180 s to 126 s) | 7 | 0 | 0 | 0 | 3 | 19 | 0 | 0 | 4 | 0 | 0 |
| 560340 | Elusive Character (damage +10% after leaving Elude) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560341 | Rapid Strikes (once per sec: Auto Shot every 1.05 s, the gate does not bite, 25%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560344 | Wild Man (Wild Strike strikes 3 of 5 enemies in reach: the target plus 2 more, 4 damage events counted after the first cast of 1) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560495 | Whats Yours Is Mine (Snatch Focus cost removed) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560531 | Guile of the Cutthroat (damage dealt +3%) | 8 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560688 | Maximum Power (an Assault with 5 Advantage keeps Skirmish up past its 20 sec) - control without the passive | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560698 | Elven Enchantments (ten stacks: Incendiary Shot always critically strikes) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560701 | Elven Tactics (Advantage kept by Skullpiercer) | 2 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 3 | 0 | 0 |
| 560802 | Quel'dorei Poison (the poison ticks every 2 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 560805 | Thalassian Brand (the marked target is always seen, client read) | 24 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560810 | A Quick Demise (an Auto Shot extends Serrated Shot 20% of the time) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560812 | An Arrow for Everything (Hunting Quiver +20% becomes +25% against a Beast) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560814 | Surefooted (Adrenaline Rush cooldown -30 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560959 | Survival Expert (Briar Veil dodge 50 -> 75) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560966 | Quills | 11 | 0 | 1 | 0 | 4 | 0 | 0 | 0 | 1 | 0 | 0 |
| 561005 | Dream Flower pickup (800150) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561106 | Grappling Arrows (Snatch refused beyond the extended range at 25 yd) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 |
| 561110 | Stalker (Cutthroat cooldown -15 sec) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561186 | Quills (strikes 8 enemies at 3 Advantage stacks of 12 in range, Sharpshooter learned) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561315 | Rusty Shiv (lasts 10 s) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 561320 | Heightened Senses (Adrenaline Rush speed +60%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561395 | Falcon Scout (summons a falcon) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562301 | Befriend Beast (the first beast stays befriended after a second cast) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570014 | Brutal Shot (damage, +1000 ranged attack power) | 6 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570015 | Woodland Adept (net movement speed 1.00: the Elude penalty applies with the bonus) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570737 | Pecking (a forced proc strikes its target and the two nearest enemies, never a fourth) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 572113 | Precision Shot (damage with three stacks of Advantage against one stack) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572178 | Uncover Weakness (the target's armor falls by 25%) | 10 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572372 | Corrosive Shot (the extra shot deals double damage to a Poisoned target) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 572732 | Quick Shot (damage, +1000 ranged attack power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573042 | Blow the Horns! (Horn of War cooldown -25%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573043 | Windrunner's Reach (ranged crit chance against Harvest Golem 36, +0) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573044 | Lacerations (Ravage ticks critically strike under forced melee crit) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573056 | Dragonhawk Tamer (Dragonhawk lasts 15 s) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 573057 | Improved Waterskins (the Waterskin drink restores 31 Focus instead of 25) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573059 | Gutpiercer (15% chance per War Falcon damage to cast Gutpiercer 803505 on the enemy) | 4 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 573060 | Falconstrike (control: a Quick Shot at the dummy leaves the War Falcon on area1) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 573069 | Windrunner's Reach (ranged crit chance against Harvest Golem 36, +0) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573074 | Blow the Horns! (Horn of War cooldown -50%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573246 | Deadshot (generates 2 Advantage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575836 | Serrated Shot (gone 24.6 s after the cast with five stacks of Advantage: 24 s) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582530 | Flank (damage, +1000 attack power, Polearm set) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582855 | Sharpshooter (Precision Shot: five stacks of Advantage give 50% per stack instead of 40%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680276 | Dirty Blades (gone 24.6 s after the cast with five stacks of Advantage: 24 s) | 16 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680294 | Greater Woodsman's Adaptation | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680469 | Masterful Archery (no_second_tick_before_3900) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680470 | Sniper's Focus (each Advantage stack spent refunds 20 Focus 20% of the time) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680471 | Masterful Archery buff (Precision Shot +10% per stack) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680931 | Headshots Only (the stacks stop at 10 after 12 or more ticks) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681292 | Light Arrows (Precision Shot near) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681527 | Wild Blessing | 9 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681539 | Wild Blessing (does not stack with Nature Resistance 10596) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704311 | Quick-Witted (704314 reduces enemy attack speed by 20%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704312 | New-Age Archery (Precision Shot +20%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704317 | Boots of Elvenkind (window: snare gone by its reduced end plus 10%, held without the talent) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704320 | Lethal Cunning (no second Focus tick before 9500 ms) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705026 | Camper (control: the Bushcraft cast completes by 1.5 s in both phases) | 4 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 92 | 0 | 0 |
| 705028 | Swiftshot (a Precision Shot hit applies the vulnerability) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705031 | Double The Pace group stack cap | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 705032 | Devastating Shots rank 1 (spell hit chance +1%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 705033 | Pierced (the bleed of a Skullpiercer critical strike totals 15% + 35% of its damage over 4 s) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705034 | Woodland Stalker (critical strike chance +20% after a real Elude cast) | 4 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 2 | 0 | 0 |
| 705039 | Endurance Training | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705044 | Dirty Fighter (root effects resisted 25% more often) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705047 | Beatdown (the passive 705047 still present 12 s after the learn, Daggers set) | 13 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705050 | Serrations (+5% damage against a bleeding target) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 705053 | Ambuscade (Flank +20% and +35% with a polearm, multiplied: x1.62) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 705054 | Elven Enchantments (Poison Quiver damage grants a stack) | 10 | 0 | 0 | 0 | 1 | 6 | 0 | 0 | 4 | 0 | 0 |
| 705055 | Lethal Wounds (Viper's Bite strikes every 250 ms, the talent known) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705061 | Underhanded (Serrated Shot attack power scaling +15%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705067 | War Falconer (Falcon's Call cooldown -30 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705068 | Aerial Assault (control: Falcon's Call slows up to 8 enemies without it) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705070 | Battle Screech | 35 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705071 | Plumes of War (emerald arrow critical strike chance +15%) | 27 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705072 | Razorquills (Enchanted Flare ticks every 1600 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705074 | Phoenix Plumes (Woodland Arrow 806448 with 5 Advantage restores 3% Focus) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705075 | Falcon's Aid (a periodic Serrated Shot tick summons a War Falcon 10% of the time) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705076 | Falcon Charmer (War Falcons last 3 sec longer) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705085 | Rub It In (each Advantage stack spent refunds a stack 20% of the time) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705087 | Pilfering (heals for 50% of Dirty Blades damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705092 | Grace | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705094 | Defense of the Ancients (stack cap with Blood-Cursed Armor 685028) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705098 | Wingman (one War Falcon: 2% less damage taken) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706277 | Outlaw (Footpad's Adaptation: ally Strength +12 -> +14) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706281 | Archery Master (a non-critical Quick Shot generates no additional Advantage) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706282 | Forest Fighter (a critical Falconstrike summons an additional War Falcon) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706284 | Pathfinder (Adrenaline Rush cooldown -90% while Elude is active) | 4 | 0 | 0 | 0 | 0 | 12 | 0 | 0 | 2 | 0 | 0 |
| 706399 | Battle Screech (does not stack with Flourishing Growth 807334: ranged damage read) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706483 | Dastardly (critical damage, dummy at 10% health) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706748 | 'Tactical' Advantage (Knockout applies the damage debuff) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707319 | Instinctual Combatant (no charge left after 3 Skullpiercers) | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707380 | Mortal Shots (Crippling Shot cooldown -4 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707417 | Deft Hands (ranged haste) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707418 | Survivalist (Survival Potion cooldown -25%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707534 | Highlander (a readied Falconstrike reduces the enemy healing received by 40%) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707744 | Highwayman (two attacks from in front end the haste before its 5 s) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707848 | Grace | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707849 | Devastating Shots rank 2 (spell hit chance +2%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707850 | Serrations (+10% damage against a bleeding target) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 707884 | Underhanded (Serrated Shot attack power scaling +30%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707885 | Polearm Craft | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707888 | Improved Serrated Shot (Serrated Shot +30%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 712477 | Grace | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800077 | Barbed Quills (with +1000 ranged attack power the Wild Strike bleed deals 308 Nature damage in 4 ticks over its 9 sec, Ranger ADR 0046) | 14 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 3 | 0 |
| 800083 | Wild Strike | 31 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800084 | Briar Veil (a dodge restores 2% maximum health) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800086 | Horn of War (generates 3 Focus every 1 sec) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800088 | Horn of Perseverance (the aura lasts 30 s: held at 28.6 s, gone by 31.6 s) | 27 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800093 | Hookshot cooldown cut by a pull: an attempt 300 ms before the reduced cooldown is still refused | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800150 | Forest Herald (no green Dreamflower from a Skirmish cast out of combat, 20% in combat) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 800260 | Poison Quiver (one stack ticks 57 with +1000 ranged attack power) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 800261 | Light Quiver (a cast of the sibling is refused after it with the other Quiver 800260) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800262 | Hunting Quiver (shares a cooldown: refused right after another Quiver) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800266 | Woodsman's Adaptation | 28 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800358 | Hawkeye (the arrow hits for 75% Ranged Weapon Damage) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 800359 | Cutthroat (three Advantage stacks: stun held at 3905 to 4000 ms, gone by 4200 ms) | 7 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800360 | Hookshot | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800685 | Backstep (a rooted caster gets no knock-back packet) | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801069 | Skirmisher's Quiver (shares a cooldown: refused right after another Quiver) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801191 | Hunting Shot | 8 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801345 | Elude (control: the same Ranger 20 yd away without Elude is seen) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801434 | Instinct (the cast is accepted in Elude) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801435 | Knockout (removes bleed and poison from the target) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801438 | Dice Games (Assault critical strike chance +10%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 801468 | Pinpoint Accuracy (a critical ability generates 4 Focus) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801951 | Onslaught (the Elude benefits aura is held to 14.3 s and gone by 15.7 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802036 | Skullpiercer | 8 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802039 | Skirmish (lasts 4 sec with one stack of Advantage) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802397 | Hookshot (the reactivation generates 2 Advantage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802839 | Survival Potion (three ticks in 9 s) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803104 | Viper's Bite (strikes on a poisoned target deal Nature damage: armor no longer reduces them) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803108 | Assault | 18 | 0 | 12 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803113 | Trueshot Lodge Training (no bleed bonus without a polearm, Daggers set) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803114 | Bounty Hunter (damage dealt by Rusty Shiv marks the target) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 803115 | Snatch (a disarmed caster gets its weapon back) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803851 | Ravage | 17 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803855 | Trueshot Lodge Training (no bleed bonus without a polearm, Daggers set) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803864 | Ravage (generates 1 Advantage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803871 | Assassin (Instinct attack power +25%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804027 | Snapseed | 18 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 804178 | Strike Where It Hurts (no_crit) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804669 | Sticky Fingers (picking a hostile Humanoid's pocket opens a loot window with its pickpocket item) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804712 | Emerald Arrow | 12 | 1 | 4 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 5 |
| 804715 | Falcon's Call (the slow is 60%: movement speed 0.4 of normal) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804725 | Crippling Shot (mounting) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804939 | Excessive But Necessary (Elude cooldown -4 sec) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804940 | Flank | 18 | 0 | 18 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805888 | Battle Prowess (group stack cap with Clear Skies 500069) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806342 | Whipvine Arrow (hits 5 additional nearby targets with 5 stacks of Advantage) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806359 | Horn of Endurance (the self heal 560808 at +1000 attack power) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806360 | Horn of Alacrity (no second tick by 1900 ms) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806368 | Woodland Arrow | 18 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806448 | Woodland Arrow (damage grows with Advantage: 2 stacks against 1) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806924 | Emerald Arrow (the Enchanted Flare ticks every 2 s) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806957 | Knuckleduster (periodic damage generates 5 Focus) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 806973 | Marked for Death (a critical Quick Shot at 30% health on the Polearm set grants nothing) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806978 | Dirty Fighter (Sucker Punch +1000 attack power: +350 damage) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807023 | Tip of the Spear (no additional strike over 60 Wild Strikes on the Daggers set) | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807206 | Focused Fighter (Blackjack Focus cost -10%, 60 to 54) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 807237 | Toxic Dart | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 0 | 1 | 0 |
| 807330 | Toxic Dart (the dart lasts 18.045 s under Auto Shot haste) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807459 | Venom-Coated Seeds (Snapseed damage applies the hit chance reduction) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807493 | Opportunist (Precision Shot critical share +50 points against a full-health dummy, pooled) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807626 | Assassin (Crippling Shot 5 s to 6 s) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807668 | Jagged Cuts (Ravage tick damage +25%) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 14 | 0 | 0 |
| 807820 | Dust Toss (the dusted attacker misses every swing) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 101 | 0 | 5 | 0 | 30 | 48 | 0 | 1 | 148 | 2 | 0 |
| P2 | 26 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 30 | 0 | 0 |
| P3 | 0 | 0 | 2 | 0 | 7 | 0 | 0 | 2 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 40 | 0 | 0 | 0 | 0 | 18 | 0 |
| P6 | 0 | 0 | 0 | 0 | 28 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500073 effect_value e0 #0`
- `501704 effect_value e0 #0`
- `501705 effect_value e0 #0`
- `501706 effect_value e0 #0`
- `501707 effect_value e0 #0`
- `560802 effect_value 586212e0 #1`
- `575836 effect_value e0 #0`
- `804712 effect_value 801935e0 #1`
- `806359 effect_value 560808e0 #2`
- `806921 effect_value 801935e0 #1`
- `806922 effect_value 801935e0 #2`
- `806923 effect_value 801935e0 #1`
- `806924 effect_value 801935e0 #1`
