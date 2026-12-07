# Class conformance: Cultist (class 25)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/cultist-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 1923 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2456 |
| tolerated | 1 |
| alert | 72 |
| unreadable | 83 |
| unmodelled | 349 |
| ambiguous_tooltip | 13 |
| insufficient_trials | 0 |
| unmeasured | 0 |
| measured | 163 |
| closed | 9 |
| not_measured | 55 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887013 | 0 | 341 | -1 | 0.25 | +12% | 1923 of 1923 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92129 | Obliteration (Gaze of C'Thun base healing +177) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 92130 | Corrupting Whispers (damage dealt procs 706725 at 15%) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92131 | Herald of the Depths (teaches active spell 520326) | 13 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 2 |
| 255275 | Hour of Twilight (early channel cancel does not apply Corrupt Mind) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300264 | Prophetic Compulsion (no bonus without Black Blood on ally) | 7 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| 300265 | Devourer (Devour Magic affects 2 nearby allies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 300268 | Adaptive Combatant 300268 (dodge chance) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300270 | Mind Leak (no reduction at 60 Insanity threshold) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300272 | Everpresent (Presence of C'Thun proc chance 20% + 10% = 30%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300275 | Hysterical Momentum (300274 caps at 3 stacks on 4th cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300278 | Bulwark of Horror (charge restore on avoided swing) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300280 | Encroaching Presence (Rift still on CD at 41800 ms after melee crit) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300284 | Dark Reservoir (Eldritch Shock 0 SP contrast, unchanged) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300286 | Void-Touched (Gaze of CThun heal scales at 5 stacks, 0 SP) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300287 | Forbidden Resilience (+25% offensive dispel resist while Herald of the Depths is active) | 4 | 0 | 14 | 0 | 2 | 0 | 0 | 0 | 4 | 0 | 2 |
| 300290 | Dark Rites (Herald gate: slowed to 50% without Herald, floored at 100% with Herald) | 2 | 0 | 6 | 0 | 3 | 0 | 0 | 0 | 2 | 0 | 1 |
| 300291 | Void Barrier (control: Herald does not grant 301259 without 300291) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300296 | Servant of C'Thun (803340 lasts 6 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300298 | Misery (Grasp of Zek'voz still on CD at 4920 ms after Gaze of C'Thun) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300300 | Mind Rot (debuff 560943 lasts 10 sec on target) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300302 | Feeding Darkness (Horrorbolt critical strike chance) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300304 | Terror (Wrath of the Black Empire spell damage bonus +20%) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300305 | Occultism (Wrath of the Black Empire critical strike chance) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300306 | Call of N'Zoth (Darkwither aura gone at 24500 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300307 | Embrace the Void (Physical melee excluded: Magic-only +10%; Q-cu-21) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300308 | Abyssal Destruction (casting Obliteration Beam consumes 10 stacks of 300605) | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300309 | Absolute Horror (Wrath of the Black Empire cast done at 2715 ms) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300313 | Dark Revelation (Gaze of C'Thun cooldown reset at 6%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 300753 | Blade of the Depths (Herald of the Depths gate: no early readiness without Herald active) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301008 | Dark Channeler (Eldritch Devastation expires by 6400 ms) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301010 | Rapid Hunger (Devour Magic instant cast) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301068 | Sunderer of Realities (each void portal casts once from the three spells and disappears) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301180 | Twilight's Call (Hammer of Twilight non-crit refunds 0 Insanity) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301181 | Rapid Incantations (helper aura 572859 absent at 60 Insanity) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301182 | Bulwark of Shadow (control without talent at 81 Insanity) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301183 | Malevolent Power (next Eldritch Mending costs 20% less mana) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 301200 | Apocalyptic Skies (each void portal casts once from the three spells and disappears) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301209 | Dark Prophet (Black Blood periodic healing can now critically strike) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301241 | Ungodly Blessing (curse duration) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301255 | Blessing of C'Thun (Darkwither ticks can critically strike) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301258 | Forbidden Strength (no crit bonus without Herald of the Depths) | 3 | 0 | 7 | 0 | 3 | 0 | 0 | 0 | 2 | 0 | 0 |
| 301262 | Saronite Blessing (ends on 10th melee auto-attack before 15 sec duration) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 2 |
| 301315 | Dread (Eldritch Shock damage +15%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 301317 | Call of C'Thun (Darkwither ticks every 2250 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301347 | Feeding Darkness r2 (Horrorbolt critical strike chance) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301348 | Adaptive Combatant 301348 (dodge chance) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301984 | Yogg-Saron's Embrace (maximum mana +10%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302015 | Eldritch Command (Tentacle blast 573311 Shadow damage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 302072 | Persistent Prayers R1 (Forbidden Ritual absorb +25%) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302919 | Persistent Prayers R2 (Forbidden Ritual absorb +50%) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500110 | Gaze of C'Thun | 26 | 0 | 0 | 10 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 500704 | Empire's Grasp (4 sec slow duration) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500711 | Eldritch Mending | 11 | 0 | 0 | 11 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500712 | Ancient Curse (delayed 354191 timing) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500714 | Malevolence | 41 | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500715 | Void Shield | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 8 |
| 500719 | Glimpse of Madness R1 (Madness caps at 5 stacks after 6 casts) | 12 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| 500720 | Blade of the Empire | 14 | 0 | 0 | 12 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500721 | Dark Infusion | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500723 | Horrifying Presence (500717 threat buff lasts $500717d = 5000 ms) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500751 | Abyssal Covenant (control: no 500862 heal on ally without Abyssal Covenant) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500767 | Glimpse of Madness R2 (Madness caps at 5 stacks after 6 casts) | 12 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| 502122 | Blade of the Empire (Shadow damage at +20000 spell power with Presence of C'Thun) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502141 | Gaze of C'Thun (with Eyes of Eternity 706188: reveal expires by 8600 ms) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502182 | Horrorbolt (Shadow damage at +2000 SP) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502220 | Darkwither (Withered caps at 7 stacks with Call of C'Thun 301317; Q-cu-26) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502241 | Malevolence (control: Horrorbolt refused while moving) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502273 | Forbidden Ritual (ungrouped nearby player is not shielded) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504642 | As The Prophecy Foretold (non-critical melee hit restores 0 mana) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504904 | Wrath of the Black Empire (refused at 19 Insanity without 680601) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520151 | Devour Magic (heals caster for 524 at +2000 SP upon dispel) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520345 | Dark Veil (does not teleport when caster shield is broken before expiry) | 19 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520388 | Vision of Doom (520497 healing: 0/20 crits at 0% spell crit control, >=1/20 crits at >=100% spell crit) | 17 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520405 | Twilight Domination (+25% Eldritch Obelisk effectiveness: ally speed +40% -> +50%) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520682 | Tales of Woe (Dark Veil duration contrast at 2.8 sec: 1 without vs 0 with) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 | 0 | 0 |
| 520810 | Corrupt Fate (Dark Veil cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 |
| 524804 | Seething Void (Empire's Grasp cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524876 | Twilight Shieldtoss | 22 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 7 |
| 524877 | Horrific Revelations (Horrific Revelation heal does not scale with Insanity; Q-cu-20) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524879 | Void Hunger (Satiate channel matches un-channeled damage taken) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524887 | Blade of Yogg-Saron Rank 1 (healing scaling at +20000 AP) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525019 | Stare Into The Abyss (Corrupt Mind instant cast) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525049 | Eldritch Screams (Mind Rot 560943 increases Nature spell hit chance taken by 3%) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525060 | Crystalline Reflection (+50% Void Shield dispel resist on allies) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525065 | Twisted Seal (deflected melee ability does not silence attacker) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525078 | Blade of Yogg-Saron Rank 2 (healing scaling at +20000 AP) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525307 | Shadow Pennant r2 (lowest_ally_b: heals ally2 at 30% over ally at 70% and non-Black-Blood ally3 at 10%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 527268 | Instilling Fear (helper aura 573272 absent at 60 Insanity) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560002 | Voidwarding (arcane resistance +14 at level 50) | 17 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560080 | Boon of Y'shaarj R1 (health per Intellect at +300 Int = 371 Int = 0.75/Int) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560091 | Eldritch Bastion R1 (5% chance on Shadow damage to reset Twilight Shieldtoss CD) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560109 | Corrupt Mind (damage dealt below stock cap does not end the effect: 1 -> 1 with pre-damage read, D-38) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560301 | Hallucination (3 copies run in random directions) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560320 | Voidseeker (561288 allows the next Netherstrike at full health and is consumed after one use) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560321 | Eldritch Obelisk (+40% ally movement speed within 15 yd, not at 20 yd) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560502 | Wavering Hope (Gaze of C'Thun CD unchanged at 60 Insanity boundary) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560526 | Visions (Shadow damage +3%) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560715 | Dark Calling (2 min ICD reopens by 124 sec) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560977 | Twilight Horror (Eldritch Shock can be cast while channeling Satiate without interrupting it) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561035 | Teachings of Mythrax (Presence of Y'Shaarj duration 12s -> 15s) | 4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 5 | 0 | 0 |
| 561288 |  | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561335 | Boon of Y'shaarj R2 (health per Intellect at +300 Int = 371 Int = 1.25/Int) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561336 | Eldritch Bastion R2 (10% chance on Shadow damage to reset Twilight Shieldtoss CD) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 561386 | Whispers of N'Zoth (duration 30 min on ally) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 561387 | Greater Whispers of N'zoth (duration 30 min on ally) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 561389 | Whispers of Y'shaarj | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 3 |
| 561391 | Whispers of Y'shaarj (one Whisper per Cultist on target ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561392 | Greater Whispers of Y'shaarj (one Whisper per Cultist on nearby ally) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 563123 | Dark Magician (spell power at elevated Intellect +300) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570249 | Dark Infusion (secondary infusions heal and expand to three allies each) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572064 | Split Mind (killing a non-XP critter keeps Wracked Mind) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572103 | Tentacle of N'Zoth (killing the tentacle ends Thoughtseize silence early) | 18 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572141 | Twilight Shieldtoss (+50% damage at 50 Insanity stacks) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572637 | Whispers of Yogg-Saron (-5% healing taken on targeted ally) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 572791 | Whispers of C'thun | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 3 |
| 572846 | Entropic Slam (8x +20000 AP casts: 130% normalized weapon damage plus 98 Shadow damage) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572905 | Whispers of C'thun (duration 30 min on ally) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573028 | Grasp of Zek'voz (10 sec duration) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573067 | Greater Whispers of C'thun (duration 30 min on ally) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 574147 | Void Power (healing power rises with main-hand weapon damage) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574318 | Shadow of the Void (300277 lasts $d = 8000 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 574325 | Eldritch Mending (ally healing at +2000 AP) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578115 | Void Shield (Wracked Mind 805801 lasts 15 sec on ally) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578263 | Netherstrike | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582307 | Deep Secrets (50 Insanity casted Horrorbolt control: 0% mana cost reduction) | 5 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 582308 | In And Out of Insanity (Void Shield absorbed damage +20%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582589 | Mind Games (Hallucination mana cost) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582591 | Embrace the Void (ends above 100% of 2850 max health: 102.8%) | 11 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 582836 | Abyssal Edge (Blade of the Empire mana cost) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582856 | Abyssal Edge (Blade of the Empire mana cost) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 620610 | Sermon of Dread | 25 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 620614 | Sermon of Dread (debuff lasts $d = 30000 ms) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680377 | God Blade (only the next Hammer crits; second Hammer does not) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680487 | Shadow Fiend (Voidborne cooldown beyond) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680500 | Oblivion's Embrace (Eldritch Shock +25% crit bonus -> 1.0833x) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 22 | 0 | 0 |
| 680508 | Touch of the Void (572046 lasts 15 sec) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680555 | Void-Enhanced Shield (+50% doubled block value at 61 Insanity) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680557 | Strength of the Black Empire (control: unreduced 1100 strike during Dreadnought without 680557) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680558 | Bulwark of Y'shaarj (+15% block chance at 41 Insanity with 680608 helper) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680569 | Malignant Armor (1 AP per 50 armor at +5000 armor = 5182; slope proof, Q-cu-4) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680570 | Void Tolerance (680571 critical block buff lasts 10 sec) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680574 | Shadowy Symbiosis (40% doubled critical block rate at 61 Insanity) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680575 | Void Augmentation (Eldritch Shock strikes 2 additional nearby enemies) | 7 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 680579 | Dreadful (critical strike rating rises with dodge rating) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680581 | General of Y'shaarj (heals caster for 10% of Twilight Shieldtoss damage at +20000 SP) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680600 | Eldritch Strength (control: Entropic Slam threat without talent is 1x) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 10 | 0 | 0 |
| 680607 | Bouncing Thoughts (100 Insanity with Dreadnought form adds +5 targets) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680609 | Void Strikes (Entropic Slam defense rating direction) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680750 | Dreadnought (teaches active spell 567524) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 681087 | Twilight Incarnate (Twilight Shieldtoss damage generates 3 Insanity) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681088 | Embodiment of Y'shaarj (AP buff 681067 lasts 8 sec) | 12 | 0 | 12 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681102 | Void Rage (Shadow of the Void +5% Shadow damage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 681104 | Voidborne (every 0.5 sec Insanity period) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 681106 | Who Needs Sanity? (Insanity aura Effect[2] amount reads 50 at 50 stacks) | 5 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681107 | Blessing of N'Zoth (AP at elevated Intellect +300) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681326 | Glory to N'Zoth (-15% damage taken under Shadow of the Void) | 2 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681389 | Residual Energy (Shadow of the Void 300277 lasts 16000 ms) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681425 | Eldritch Entities (Manifestation attacks enemy and heals caster for 5% base health per hit) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681474 | Eldritch Force (680576 24-degree 8 yd cone hits inside, spares outside and behind) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704434 | Protection From Light (Holy damage taken -10%; Q-cu-8) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704476 | Hand of Yogg-Saron (with 524877: generates 5 Insanity per sec) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704527 | Unrelenting Void (706908 unlearned vs learned at 14300 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704869 | Hand of N'Zoth (Gaze of C'Thun refreshes a charge of Blade of the Empire) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704871 | Voidforged Edge Rank 1 (auto attacks deal +10% damage as Shadow via 707750) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704878 | Eternal Grasp rank 1 (Tentacle of Y'shaarj 30 sec -> 37.5 sec) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704879 | Eternal Grasp rank 2 (Tentacle of Y'shaarj 30 sec -> 45 sec) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704880 | Doomsayer (Eldritch Shock damaged-target heal -> +100% next damage, supporting evidence) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704881 | Lost in the Void (Embrace the Void cooldown -60 sec) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 704884 | Lead the Covenant (replicates 50% of Abyssal Covenant healing to caster) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704885 | Dismay (Grasp of Zek'voz +20% slow) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704887 | Empire Commander 704887 (spirit) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704889 | Twilight Guardian (a second Shieldtoss 4000 ms later does not refresh the shield) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704895 | Empire's Blessing (Void Shield mana cost) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704897 | Dark Protection (+20% healing taken from caster on Abyssal Covenant ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706177 | Improved Sermon of Dread (Sermon of Dread attack power debuff) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706179 | Moment of Clarity r1 (Sanity Tap mana +5%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706181 | Darkward (Dreadnought absorbed damage +20%) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706182 | Inner Darkness (Black Ward scales with Void Tolerance 680570) | 14 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 706187 | Twisted Sanity (control: no heal for ally without Black Blood) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706188 | Eyes of Eternity (reveal expires by 8600 ms) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706189 | Gift of C'Thun (healing done +4%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706190 | Wicked Thoughts (mounted movement speed +15%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706245 | Dark Revelation (Horrorbolt resets Gaze CD at 20%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706722 | Inner Turmoil (Wrath of the Black Empire damage +25%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 706909 | Yawning Decay (706910 DoT gone past 3000 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706911 | Depths of Madness (each void portal casts once from the three spells and disappears) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706915 | Cunning Nature 706915 (Shadow threat with passive) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706917 | Worrysome Idol (periodic trigger fires by 10300 ms) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706921 | Foul Play (Corrupting Whispers damage bonus +20% -> +25%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706926 | Shadow Pennant r1 (lowest_ally_b: heals ally2 at 30% over ally at 70% and non-Black-Blood ally3 at 10%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706928 | Shadow Words (Whispers of C'Thun spell power effectiveness +25%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707429 | Overwhelming Void (no CD reduction at 79 Insanity threshold) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707604 | Abyssal Cleave r1 (Gaze of C'Thun strikes 1 additional enemy) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707640 | Shadow Strikes (each 805113 proc adds exactly 1 extra main-hand auto-attack) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707747 | Disdain (Grasp of Zek'voz +25% mana cost) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707748 | Abyssal Cleave r2 (Gaze of C'Thun strikes 2 additional enemies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 707749 | Voidforged Edge Rank 2 (auto attacks deal +20% damage as Shadow via 707750) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707753 | Horrific Visions (condition boundary: exact 40 Insanity vs 41 Insanity) | 3 | 0 | 8 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707781 | Empire Commander 707781 (spirit) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707783 | Moment of Clarity r2 (Sanity Tap mana +10%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707784 | Cunning Nature (Shadow threat with passive) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707785 | Voidforged Edge Rank 3 (auto attacks deal +30% damage as Shadow via 707750) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712470 | Empire Commander 712470 (spirit) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712471 | Dark Chants (Black Blood stacks up to 2) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800105 | Forbidden Ritual | 20 | 0 | 0 | 10 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800368 | Isolate (aura lasts $d = 10000 ms) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800402 | Devour Curse (self heal at +20000 SP) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800413 | Wrath of the Black Empire | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 800416 | Horrorbolt | 21 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| 800430 | Entropic Singularity (monotonic gradient step 2: 5 yd vs 2 yd from center, D-38) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800432 | Psychic Suppression (803746 debuff present while channeling and removed on end) | 15 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800446 | Darkwither | 45 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800463 | Void Reaver (next Blade of the Empire costs 0 mana under earned 502133) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 801153 | Tentacle of C'Thun (replaces existing Tentacle of Y'shaarj) | 12 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801157 | Restore Sanity (refused without Madness 803061) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801539 | Netherborne (Netherstrike critical damage +25% bonus -> x1.125) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801791 | Ritual of Awakening | 16 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801968 | Blessing of Y'Shaarj (no damage bonus when not transformed) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802042 | Tentacle of Yogg-Saron (replaces existing Tentacle of Y'shaarj) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802043 | Entropic Retaliation (caps at 5 stacks after 6 dodged strikes) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802044 | Tentacle of Y'shaarj (replaces existing Tentacle of N'Zoth) | 8 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802047 | Warrior of the Old Gods (Entropic Slam +20% weapon damage) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 20 | 0 | 0 |
| 802048 | Corruptor's Gaze (+20% Tentacle damage) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802049 | Eldritch Eye (Eldritch Mending guaranteed critical strike) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802575 | Sanity Tap (usable while channeling Satiate without interrupting it) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802727 | Eldritch Devastation | 10 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802728 | Eye of N'zoth (Tentacle critical damage +10%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803035 | Presence of Y'Shaarj / N'Zoth (1 Presence active at a time) | 11 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803037 | Presence of N'Zoth (Eldritch Tentacle 500707 lasts 8 sec) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803082 | Presence of Yogg-Saron / C'Thun (1 Presence active at a time) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803236 | Y'Shaarj's Enforcer (Twilight Shieldtoss no longer bounces) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 803283 | Embodied Presences (Presence of C'Thun proc chance 20% + 5% = 25%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803339 | Presence of C'Thun (803340 lasts 6 sec) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803398 | Eldritch Devastation (no chain falloff: 1.00x on first chain target; Q-cu-17) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803599 | Ritual of Awakening (resurrects dead ally with 820 health and 1030 mana; refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804056 | Crushing Dissonance (school lockout 3 sec) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804152 | Entropic Slam | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804275 | Satiate (increases damage taken by 20% during channel) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804286 | Strength of the Sha (spell hit rating at elevated Intellect +300) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804412 | Test of Pride (taunt aura lasts 3 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804633 | Void-Enchanted Armor (+20% offensive dispel resist) | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804670 | Abyssal Ward (usable while stunned) | 12 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 2 |
| 804777 | Eldritch Ritual (10 channelers destroy Ritual Stone 50298 and summon Faceless Destroyer 50263) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805110 | Black Prayer (520418 reduces enemy attack speed by 20%) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 805114 | Mass Nightmare (non-player interrupt 3 sec) | 6 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805115 | End Times (lasts 15000 ms) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805116 | Hammer of Twilight | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805117 | Nutcase (Shadow of the Void +10% critical damage) | 2 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 805121 | Void Strength (spell hit rating at elevated Strength +300) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805126 | Shroud of Pride (Abyssal Ward +3 stacks: 5 to 8) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 805572 | Obliteration Beam | 28 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805607 | Shadow Training (cannot miss, be parried or dodged) | 7 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 806175 | Dreadfall (charges forward toward enemy dummy at 15 yd) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806222 | Netherstrike | 31 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806250 | Rift (807216 field aura lasts 10 sec) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 806264 | Power of Yogg-Saron (spell crit rating attribution read) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806266 | Saronite Mind (5th Malevolence not instant) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806382 | Dark Matter (3 allies in radius each healed once per tick, 4th outside not healed) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806384 | Visions of the Empire (+10% Abyssal Covenant damage-to-heal conversion) | 2 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 806768 | Book of N'Zoth (Shadow of the Void max stacks 1 -> 2) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 806830 | Hammer of Twilight (with Hand of N'Zoth 704869: refreshes a charge of Blade of the Empire) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806897 | Obliteration Beam (control: no +20% bonus at 60 Insanity threshold) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807128 | Blessing of Yogg-Saron (polymorph lands again after Herald expires) | 18 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807307 | Saronite Cube (does not reach ally 34 yd away outside 33.0 yd effective radius) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807512 | Whispers of C'Thun (Gaze of C'Thun generates 10 Insanity) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807725 | Twilight Domain (Shadow threat_per_damage under real stance is 9.20) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807877 | Ancient Rituals (Dark Infusion bounces an extra time after third infusion) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807879 | Saronite Mind (6th Malevolence not instant) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808036 | Eldritch Shock | 8 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 808038 | Eldritch Shock (refused at 19 Insanity without 680601) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1119881 | Void Resilience | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1119892 | Void Resilience (does not stack with Shadow Protection 25433) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1200011 | Summoning Obelisk (direct 1-stage 2-participant summoning ritual) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 109 | 0 | 67 | 0 | 54 | 12 | 0 | 0 | 142 | 0 | 0 |
| P2 | 40 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 2 | 0 |
| P3 | 5 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 63 | 0 | 0 | 0 | 0 | 7 | 0 |
| P6 | 0 | 0 | 0 | 0 | 22 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 33 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `300287 effect_value e0 #1`
- `300287 effect_value e1 #0`
- `300290 effect_value e1 #0`
- `300291 effect_value 301259e0 #1`
- `301183 effect_value 301186e1 #0`
- `301262 effect_value 600327e0 #1`
- `301262 effect_value 600327e1 #0`
- `500715 effect_value e0 #0`
- `500751 effect_value e2 #1`
- `502244 effect_value e0 #0`
- `502245 effect_value e0 #0`
- `502246 effect_value e0 #0`
- `502247 effect_value e0 #0`
- `503487 effect_value 500706e0 #1`
- `503488 effect_value 500706e0 #1`
- `520388 effect_value e0 #1`
- `524876 effect_value 500706e0 #1`
- `561386 effect_value e0 #0`
- `561387 effect_value e0 #0`
- `561389 effect_value e0 #0`
- `561390 effect_value e0 #0`
- `561391 effect_value e0 #0`
- `561392 effect_value e0 #0`
- `572140 effect_value 500706e0 #1`
- `572141 effect_value 500706e0 #1`
- `572637 effect_value e0 #0`
- `572637 effect_value e1 #1`
- `572715 effect_value 500706e0 #1`
- `572791 effect_value e0 #0`
- `572819 effect_value e0 #0`
- `572905 effect_value e0 #0`
- `573067 effect_value e0 #0`
- `574318 effect_value 300277e0 #1`
- `578114 effect_value e0 #0`
- `578115 effect_value e0 #0`
- `582591 effect_value e0 #1`
- `680557 effect_value 680556e2 #0`
- `680574 effect_value e1 #0`
- `680750 effect_value 567524e1 #0`
- `681104 effect_value e0 #0`
- `704476 effect_value e2 #1`
- `706182 effect_value 804711e1 #0`
- `706182 effect_value 804711e1 #3`
- `800432 effect_value e0 #0`
- `800463 effect_value 502133e1 #1`
- `804208 effect_value 500706e0 #1`
- `804670 effect_value e1 #0`
- `804670 effect_value e1 #3`
- `805110 effect_value 806039e0 #2`
- `806250 effect_value 807216e1 #3`
- `806250 effect_value e0 #1`
- `806745 effect_value e0 #0`
- `807128 effect_value 806769e1 #0`
- `92131 effect_value 520326e1 #2`
- `92131 effect_value 520326e2 #1`
