# Class conformance: Necromancer (class 23)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/necromancer-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 3735 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1825 |
| tolerated | 2 |
| alert | 50 |
| unreadable | 165 |
| unmodelled | 362 |
| ambiguous_tooltip | 28 |
| insufficient_trials | 2 |
| unmeasured | 47 |
| measured | 75 |
| closed | 25 |
| not_measured | 65 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92121 | Crypt Plague (stack cap) | 5 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 92122 | Tundra Warriors (on the minions) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92123 | Summoning Adept | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300233 | Dead Man Walking (slow held) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300234 | Icecrown Scriptures (Frost damage on a Humanoid) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300235 | Death Commander (caster haste) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300236 | Expediting Death (Plague of Undeath under two Expunge stacks) | 8 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 5 | 0 | 0 |
| 300240 | Curse of the Lich (Lichfrost lands beyond its base range) | 14 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300241 | Vampiric Aura | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300580 | Deadly Defense (two summons) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300748 | Hulking Hordes 300748 (your health) | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300940 | Refreshing Chill (window_ends) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300941 | Fleshcrafting (Command cooldown) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 300945 | Cobalt-Plated Armor (Ghoul armor) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300958 | Chilling Presence (Ice Barrage crit against Frozen, pooled) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300960 | Creeping Crypt (no extra crit above 35%, pooled) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300965 | Foul Contagion (extension ends) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301198 | Game of Bones (Champion cooldown) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301207 | Flesh Symbiosis (armor with two Abominations) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301250 | Withering (new cap holds) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301303 | Frozen Power | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301304 | Rotting Flesh (ticks scale with spell haste) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301325 | Icecrown Scriptures (no bonus for Frost damage to Beasts) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301326 | Hulking Hordes 301326 (your health) | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301333 | Winds of Northrend (Lichfrost slow) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302518 | Skeletal Artillery 302518 (archers) | 2 | 0 | 0 | 0 | 1 | 12 | 0 | 0 | 7 | 0 | 0 |
| 302519 | Lich's Prodigy (Glacial Tap cost) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302888 | Living Dead (Blight dispelled, control) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302920 | Living Dead (no refund when Blight is dispelled) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302921 | Skeletal Artillery 302921 (archers) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302923 | Putrifier (Mass Grave ends) | 5 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 500217 | Blight | 6 | 0 | 0 | 5 | 16 | 0 | 0 | 0 | 0 | 0 | 10 |
| 500329 | Raise: Gargoyle (Command damage) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500331 | Raise: Skeletal Mage (Command damage with spell power) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500335 | Raise: Abomination (no disease cloud in combat while not attacked) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 500338 | Flesh to Worms (natural tick crit rate) | 24 | 0 | 0 | 8 | 9 | 0 | 0 | 0 | 1 | 0 | 8 |
| 500341 | Entomb (immune to Physical damage, enemy player) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500342 | Mutation (running disease keeps its period) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500459 | Blight (initial hit with spell power) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500572 | Crypt Explosion (control: no talent, no spread) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500933 | Phylactery (death) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 500965 | Crypt Swarm | 10 | 0 | 0 | 10 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500967 | Razorice | 28 | 0 | 2 | 10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500968 | Harvest Plague | 11 | 0 | 2 | 6 | 1 | 0 | 0 | 0 | 5 | 0 | 6 |
| 500969 | Raise: Skeletal Rogue (Command strikes) | 13 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500970 | Raise: Lesser Skeletal Warrior | 5 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500971 | Raise: Ghoul (auto attack heal) | 8 | 0 | 4 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500981 | Lich Form | 22 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 500982 | Undead: Assault (one stance) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500983 | Undead: Pacify (without Putrid Summoner) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500985 | Undead: Protect (refused 1000 ms after another stance) | 11 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500989 | Raise: Decaying Colossus (in combat) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500991 | Grave March (focus) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501861 | Flesh to Worms (tick damage with spell power) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501886 | Crypt Swarm (slow remaining after the last hit) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501965 | Razorice (damage shield spell) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501978 | Lichfrost (spell power coefficient) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501997 | Ice Barrage (entomb) | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503640 | Plague of Undeath (spell power) | 15 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 503738 | Corpse Wagon (Corpse Explosion damage) | 8 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 503740 | Ghoul Mastery (snare lands on a Ghoul without the talent, control) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503757 | Graverobber (Raise cast time, running at 950 ms) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504050 | Command: Blight (ground ends) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504316 | Command: Hook (duration) | 7 | 0 | 1 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 504357 | Frigid Winds | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 504431 | Master Animator (Life Force cap: Ghouls kept) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504439 | Grave Mastery (Animate: Tomb King cost) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504489 | Command: Bonefreeze (ends without damage) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 504859 | Raise: Crypt Fiend (Command damage with Crown's Call 807924) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504861 | Raise: Banshee (drain cap: the player's maximum mana) | 15 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504866 | Anti-Magic Shell (the same strike without the talent, control) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504868 | Command: Undead (no Skeletal Archer command cast) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504901 | Raise: Greater Skeletal Warrior (Pierced stacks) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524687 | Piercing Icicles (Ice Barrage damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 525600 | Army of the Dead (two Abominations held) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 531126 | Scourge Disciple (Ice Barrage cast done at 1775 ms) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 531128 | Overwhelming Force | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 531130 | Animate: Bone Construct (damage) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 531135 | Icecrown (no stack from Shadow damage) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 533236 | Corpse Explosion | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 533239 | Corpse Explosion (radius edge around the corpse) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 537208 | Dominion of Frost (one cut per second, swing intervals 5% around the gate) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560012 | Death and Ice (applied aura) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560034 | Resilient Constitution | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560045 | Ice Mastery (spell power from Intellect) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560537 | Apothecary's Cauldron (Dark Prophecy alone) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560595 | Putrid Summoner (Protect threat from damage without the talent) | 11 | 0 | 10 | 0 | 1 | 0 | 0 | 0 | 5 | 0 | 0 |
| 560596 | Crypt Keeper (reduced value per enemy struck) | 2 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560613 | Improved Mandates (Foul Mandate Stamina) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560615 | Disciple of Kelthuzad 560615 (spell haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560616 | Disciple of Kelthuzad 560616 (spell haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560620 | Frigid Power (Ice Barrage spell power scaling) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560622 | Naxxramas Prodigy (frost resistance) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560727 | Cycle of Death 560727 (spell haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560729 | Parasites (leech only on a debuffed target) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560730 | Parasite Plague (Parasites last 8 sec, forced roll) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560798 | Pandemic | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560800 | Wormfood (Rotling exploded at 8200 ms) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560848 | Master Lich (Soulfreeze debuff lasts 8 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 560851 | Frigid Death (Glacial Impact damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 560852 | Glacier Lord (plain hits without the talent) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561138 | Army of the North (plain hits without it) | 19 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561164 | Blood and Ice (two Skeletal Rogues) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561215 | Forbidden Technique (Animate cooldown) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 561353 | Unholy Runes (Corpse Explosion reset) | 10 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 2 | 1 | 0 |
| 562028 | Sense Undead (damage dealt to Undead) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562210 | Runic Harvest | 16 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 8 |
| 562213 | Runic Harvest (duration) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570046 | Plague Protection 570046 (Bone Ward armor) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570131 | Crypt Plague (a second application does not refresh) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570136 | Waking Crypts (Crypt Plague) | 6 | 0 | 3 | 0 | 2 | 1 | 0 | 0 | 13 | 0 | 0 |
| 570226 | Plague Protection 570226 (Bone Ward armor) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572023 | Soulfreeze | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 572130 | Creeping Plagues (no second Infest without it) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572173 | Chill of the Tomb | 12 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572176 | Chill of the Tomb (aura lasts 1799500 ms, gone at 1800500 ms) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572177 | Greater Chill of the Tomb (party member, duration) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572214 | Greater Razorice (damage shield spell) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572638 | Sepulchral Might (spell power from the minions) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 572787 | Grim Mandate | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572789 | Grim Mandate (aura lasts 1799500 ms, gone at 1800500 ms) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572790 | Greater Grim Mandate (party member, duration) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573298 | Foul Mandate (aura lasts 1799500 ms, gone at 1800500 ms) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573426 | Unstoppable Frenzy (Unholy Frenzy cooldown gate) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 574138 | Rotting Flesh (gone at 5500 ms) | 7 | 0 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 |
| 583256 | Harvest Plague (duration) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 638403 | Depravity (melee haste) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 680283 | Scourge Apprentice Training (Life Force cap: Ghouls kept) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680286 | Greater Foul Mandate (aura lasts 1799500 ms, gone at 1800500 ms) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680388 | Fetid Ward (duration) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 681460 | Glacial Ward (one Ward) | 14 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 681529 | Bone Ward (attack power) | 12 | 0 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 2 |
| 704163 | Plague Science (disease_below_20) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704355 | Glacial Impact | 12 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704528 | Swarmer (Crypt Swarm Runic Power per tick without the talent, control) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704669 | Frigidness | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704670 | Runic Reservoir 704670 (Frost damage) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704676 | Champion of Kel'thuzad (Lich Form cooldown) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704680 | Freeze Dry (Glacial Impact Runic Power) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704681 | Permafrost (lasts) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704682 | Summoning Prodigy (Archers gone at 18500 ms) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704701 | Underking (Animate cooldown) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704713 | Lich Commander (Command cost) | 46 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704715 | Gravedigger (Sacrifice Undead still casting at 975 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704717 | Long March (March of the Dead recast completes) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704718 | Unrelenting (Crypt Swarm channel over at 2300 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704721 | Study of Death (zombies end) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704723 | Diabolical (Crypt Swarm hit) | 13 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704724 | Deadly Bond (free within 6 sec, forced roll) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704729 | Ner'zhul's Blessing (maximum Runic Power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705745 | Harrowing Winds (radius edge around the primary target) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705746 | Life For Power (shield lasts) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705747 | Harvest Plague zombie (lifetime) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705750 | Frost Runes (lasts 12 sec) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705752 | Tears of Lordaeron (periodic crit gives no direct reward) | 6 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705754 | Expunge (two stacks) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706472 | Sepulchral Might (spell power from the minions) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 706948 | Fetid Mark (lasts) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706953 | Summoner (Sacrifice Undead refused 23500 ms after its cooldown starts) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707001 | Putricide (blast damage, +100 spell power) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707006 | Bone Legion 707006 (Lichfrost damage) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707007 | March of the Dead (nearby enemies) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707113 | Touch of Death (Expunge stacks an additional time) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707175 | Bone King (free Lichfrost) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707283 | Chomp | 2 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707402 | Glacial Impact (Glacier Lord crit with the crit chance factor) | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707445 | Runic Animation (Command: Hook refused at 23500 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 707562 | Frozen Bodies (ends) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707588 | Arch Lich (caster maximum mana) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707627 | Fiend (Lichfrost damage on a diseased target) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707670 | Reclaimed Life (Raise: Skeletal Mage still casting at 1675 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707738 | Call of the Grave (aura lasts 9500 ms, gone at 10500 ms) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707739 | Corpse Commander (Corpse Explosion cost gate) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 4 | 0 |
| 707880 | Harvest Plague zombie (lifetime) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707881 | Bone Legion 707881 (Lichfrost damage) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707882 | Putricide (blast damage, +100 spell power) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 712434 | Frozen Bodies (10 stacks: crit hit vs 9 stacks) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800199 | Foul Mandate | 15 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800706 | Ghoulify (damage below the budget) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801530 | Transfer Life (Ghouls healed) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801722 | Lichfrost | 35 | 0 | 0 | 13 | 13 | 0 | 1 | 0 | 4 | 0 | 0 |
| 801724 | Soulfreeze (one hit per second, stamped) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801733 | Necrotic Chain (lasts) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801739 | Heartchill (haste on a successful interrupt) | 8 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801747 |  | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801760 | Ice Barrage | 27 | 0 | 0 | 9 | 10 | 0 | 0 | 18 | 0 | 0 | 0 |
| 801792 | Call of The Scourge | 10 | 0 | 0 | 10 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801938 | Virulency (the copy keeps its power and duration) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 801945 | Plague of Undeath | 19 | 0 | 0 | 8 | 12 | 0 | 0 | 12 | 0 | 0 | 12 |
| 802121 | Bone Tithe (shield size) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 802132 | Lichplague (per disease) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 2 | 0 | 0 | 0 |
| 802986 | Plague Horde (minion crit) | 15 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802988 | Lich Essence (pushback halved) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802990 | Necrosis (Crypt Plague ends) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803291 | Hoarfrost Hands (Lichfrost slow end) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803605 | Call of The Scourge (revive) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803741 | Mass Grave (humanoids only) | 9 | 0 | 1 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803766 | Create Bone Reliquary | 10 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803771 | Create Bone Reliquary (once per combat, then the cooldown from the combat end) | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803772 | Create Frozen Reliquary | 12 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803777 | Create Frozen Reliquary (shares a cooldown with the Bone Reliquary) | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803797 | Ner'zhul's Blessing (no guarantee without the talent) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803850 | Runic Reservoir 803850 (Frost damage) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804360 | Necromancy (cast speed) | 20 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804371 | Foul Invocation (disease cloud of the Undead minions) | 24 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804681 | Animate: Skeletal Smith (repair) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805027 | Sacrifice Undead | 5 | 0 | 0 | 5 | 1 | 0 | 0 | 5 | 0 | 0 | 0 |
| 805029 | Unholy Frenzy (movement speed) | 8 | 0 | 3 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805032 | Animate: Bone Wraith (Bonestorm targets per pulse) | 8 | 0 | 1 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805038 | Summoning Ritual (Ritual Return removes slows) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805040 | Animate: Skeletal Archer (archers end) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805044 | Animate: Tomb King (no Putrid Claws without it) | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805048 | Animate: Plaguefather (Bone Toss every second) | 10 | 0 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 805049 | Gravebound Champion (shared cooldown 2min, ready at 121000 ms) | 12 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805197 | Graveyard (raised damage, +100 spell power) | 8 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| 805369 | Glacial Tap (Runic Power) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805424 | Deathly Chill (Ice Barrage channel, stamped) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805427 | Giant Bones (Giant lifetime) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805428 | Animate: Frost Wyrm (nearby enemies) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805429 | Crown's Call 805429 (Intellect) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805649 | Raising the Kirin Tor | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805674 | Mindless Fury (lasts) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805675 | Rot Fetishist (ends) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806086 | Muck Summoner (Rotlings run towards the enemy) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 806149 | Damnation rank 1 (below 35%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806321 | Plague Revenant | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 806324 | Festering Decay (ends) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806328 | Master of Death | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807494 | Summoning Expert (Ghoul Stamina) | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807700 | Unholy Erosion (Lesser Zombie) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807796 | Death's Due (cast through the shield, diagnostic) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 | 1 |
| 807811 | Spellbound Champion | 17 | 0 | 0 | 1 | 3 | 0 | 0 | 1 | 0 | 0 | 0 |
| 807813 | Icebound Champion | 26 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807924 | Crown's Call 807924 (Intellect) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807925 | Damnation rank 2 (below 35%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807937 | Grave Mages (two Skeletal Mages kept) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807941 | Sacrifice Undead (one minion heals, 1000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807960 | Dark Harvester (melee hit chance) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 118 | 0 | 20 | 0 | 38 | 25 | 0 | 0 | 58 | 5 | 0 |
| P2 | 18 | 0 | 1 | 0 | 6 | 0 | 0 | 1 | 6 | 0 | 0 |
| P3 | 4 | 0 | 2 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 38 | 0 | 0 | 0 | 0 | 16 | 0 |
| P6 | 0 | 0 | 0 | 0 | 29 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 25 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500217 effect_value 500459e1 #4`
- `500217 effect_value e0 #2`
- `500338 effect_value e0 #0`
- `500456 effect_value 500459e1 #4`
- `500456 effect_value e0 #2`
- `500457 effect_value 500459e1 #4`
- `500457 effect_value e0 #2`
- `500458 effect_value 500459e1 #4`
- `500458 effect_value e0 #2`
- `500459 effect_value e0 #2`
- `500459 effect_value e1 #4`
- `500968 effect_value e0 #0`
- `500981 effect_value e0 #1`
- `500981 effect_value e1 #0`
- `500982 effect_value e1 #0`
- `501855 effect_value e0 #0`
- `501856 effect_value e0 #0`
- `501857 effect_value e0 #0`
- `501858 effect_value e0 #0`
- `501859 effect_value e0 #0`
- `501860 effect_value e0 #0`
- `501861 effect_value e0 #0`
- `501890 effect_value e0 #0`
- `501891 effect_value e0 #0`
- `501892 effect_value e0 #0`
- `501940 effect_value e0 #0`
- `501940 effect_value e2 #1`
- `501941 effect_value e0 #0`
- `501941 effect_value e2 #1`
- `501942 effect_value e0 #0`
- `501942 effect_value e2 #1`
- `503095 effect_value e0 #0`
- `503095 effect_value e2 #1`
- `503640 effect_value e0 #0`
- `503640 effect_value e2 #1`
- `504866 effect_value e0 #0`
- `525600 effect_value 525388e0 #1`
- `525600 effect_value 525388e1 #0`
- `562210 effect_value e1 #0`
- `562210 effect_value e1 #1`
- `562211 effect_value e1 #0`
- `562211 effect_value e1 #1`
- `562212 effect_value e1 #0`
- `562212 effect_value e1 #1`
- `562213 effect_value e1 #0`
- `562213 effect_value e1 #1`
- `572638 effect_value e0 #1`
- `572638 effect_value e1 #0`
- `583255 effect_value e0 #0`
- `583256 effect_value e0 #0`
- `680388 effect_value e0 #1`
- `680388 effect_value e1 #2`
- `681460 effect_value e0 #1`
- `681460 effect_value e1 #2`
- `681529 effect_value e1 #1`
- `681529 effect_value e2 #2`
- `705746 effect_value e0 #0`
- `705754 effect_value 573233e0 #0`
- `706472 effect_value e1 #0`
- `801945 effect_value e0 #0`
- `801945 effect_value e2 #1`
- `804371 effect_value e1 #1`
- `805197 effect_value e1 #0`
- `807796 effect_value e1 #1`
- `92121 effect_value 570131e0 #0`
