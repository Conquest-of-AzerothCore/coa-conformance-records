# Class conformance: Knight of Xoroth (class 17)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/knight_of_xoroth-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 2545 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1754 |
| tolerated | 1 |
| alert | 54 |
| unreadable | 16 |
| unmodelled | 236 |
| ambiguous_tooltip | 36 |
| insufficient_trials | 4 |
| unmeasured | 13 |
| measured | 114 |
| closed | 35 |
| not_measured | 69 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887005 | 0 | 341 | -1 | -0.4 | -20% | 2545 of 2545 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 887037 | 0 of 2545 runs |
| 887038 | 0 of 2545 runs |
| 887039 | 0 of 2545 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92100 | Crusher (Infernal Strike doubles its base Weapon Damage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92101 | Greater Imp (the commanded Greater Imp stuns an enemy with Imp Rush) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 92104 | Brimstone Buckler (10 stacks of Demon's Blood raise total health by 10%) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300374 | Invasion (10% Fire damage above 80% health) | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300375 | Seething Strikes (Sever +30% against a target Burning from a Fire DoT the Knight did not cast) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300376 | Rage of Xoroth (a critical strike enrages: melee attack speed +15%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300382 | Xorothian Strength (Intellect +5%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300384 | Ragefist (disarm duration -15%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300385 | Xorothian Finesse (parry +5%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300386 | Fiend of Forges (critical strike chance while Forgefiend's Bulwark is enraged) | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300387 | Brimstone's Blood | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300388 | Torn Flesh (the attack power of the caster in the Defiance weapon set: 416) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300390 | A Gift from Hell (Melt Rage cost -10) | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300391 | Hellish Rebuke (the fiery explosion strikes up to 5 nearby enemies) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 300393 | Calamity (Unleash Apocalypse is gone 14 s after it is applied) | 6 | 0 | 0 | 0 | 0 | 12 | 0 | 0 | 6 | 0 | 0 |
| 300395 | Boiling Blood (a real Suffuse tick heals 25% more: 230 to 288) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300398 | Lesser Pestilence of War (each heal is 1 + 10% of the Knight attack power) | 23 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 3 | 0 |
| 300963 | Hellbringer (a real Seeking Flame hit with Runic Power also learned stays +3%, not +6%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301302 | Shieldgore (+2 Demonfire) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301356 | Ragefist (disarm duration -30%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301357 | Invasion rank 2 (no bonus at 70% health) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301358 | Flamewrath (Seeking Flame critical strike chance) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302548 | A Curse from Hell (19% at 2 Demonfire: the chance rises 2% per stack) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 302549 | Demonfire Plating (damage taken -4%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 302581 | Demonskin (each Demon's Blood stack adds 1% Armor: 5 stacks) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500003 | Taskmaster (critical strike chance against a non-Demon) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 500004 | Burning Power (spell damage from Strength) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500020 | Flesh Hook | 16 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 500551 | Hellfire Rituals (Hellfire Rituals lasts 8 seconds) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500578 | Partners in Flames (the empowerment lasts 10 sec) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 500904 | Sever | 51 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501490 | Flesh Hook (one hit at attack power 3416: 1008 to 1027) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501505 | Sever (generates 20 Rage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501518 | Infernal Strike (generates 2 Demonfire) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503365 | Chainwhip (without an interrupt the second cast runs once the 20000 ms cooldown has ended, 2 casts) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504581 | Annihilation (+20% damage below 35% health, 30% against 50%) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520005 | Brimstone Bludgeon (250% weapon damage at attack power 416) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520008 | Blood Frenzy (Skulltaker at 3 Demonfire refunds nothing) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520290 | Murderous Might (Flames of Xoroth damage +25%) | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| 520294 | Juggernaut (a real heal tick with 5 Demon's Blood stacks: 95.2) | 10 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 520295 | Burning Rage exception control (Barkskin refused under Gouge) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520296 | Knight of the Apocalypse (the reset works again after 30 sec) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520372 | Conqueror's Will (a Physical critical strike makes the target take 4% more Physical damage) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 1 | 0 |
| 524897 | Implosion (direct hit over 30 casts, attack power 416, spell power 3000) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524913 | Decimation (lasts 30 sec) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524920 | Burning Blade (each critical strike sends a line of fire: 7 lines at attack power 416) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 524922 | Demonic Rage (a Demon's Blood stack from Bloodied Blade generates 1 additional Rage) | 2 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 2 | 0 | 0 |
| 560546 | Demon King (a blocked attack raises the parry chance by 10%) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560633 | Pestilence Unbound (the unleash of a 6 Demonfire spender is half as strong as Brimstone Bludgeon's) | 4 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560655 | Hellfire Forgemaster (block value) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560668 | Seeking Flame (fire spell power term) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560828 | Hellfire Sieger (Black Shield at 50% health) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570100 | Xorothian Strength rank 2 (Intellect +10%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570727 | Warbringer (transforms Flames of Xoroth) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572370 | Legion Strength (Skulltaker ignores 25% of the target's Armor) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 573034 | Demonfire Retaliation (attacked: Demonfire stack) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 573035 | Hellfire Resolve (hit rating +8% of Strength: 8% of 628) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 573036 | Hellfire Striker (melee hit chance +3%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573066 | Demonic Bulwark (36% critical block rate with two Hellfire Imps active) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573336 | Hellmaw (periodic total over 6 casts, attack power 3416, spell power 0) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573448 | Unbound Inferno (the blast also hits an enemy that Flames of Xoroth never marked, 6 yd from the struck one; one 20 yd away stays unhit) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578119 | Meatsaw (55% weapon damage plus 142 to 177 at attack power 416) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680199 | Gorged (Sever with 3 stacks leeches from at most 5 enemies) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680216 | Hellbreaker (Unleash Pestilence removes root) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680300 | Greater Mark of Korth’azz (duration 30 min on ally) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 680723 | Brute Strength (critical Physical hits deal 10% more) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 680900 | Infernal Pummeling (Melt raises the damage Flames of Xoroth deals by 10%) | 4 | 0 | 3 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| 680944 | Gore (100% weapon damage plus 105 at attack power 416) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680991 | Hook, Line, and Sinker (Chainwhip cooldown -5 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 681449 | Bringer of Destruction (once_per_3s) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 704182 | Harbinger of Pestilence (Famine attack speed slow 15 percent) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704185 | Chain Warden (Chainwhip strikes 2 additional enemies) | 10 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 704186 | Hand of Doom (Sever weapon damage +10% plus 10% per Demonfire, 6 Demonfire) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704452 | Rain of Chaos (the rain burns the dummy for its stated total over 9 seconds) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704951 | Render (melee haste rating 30% of Strength) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704952 | The Butcher (Meatsaw damage +10% per stack, 0 earlier Meatsaws) | 11 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 704953 | Chop Shop (5 Demonfire: Sever critical chance +0%) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704954 | Boundless Fury (the unleash of Pestilence of Death is 30% stronger) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704956 | Heart of Xoroth (Demon's Blood grows to 15 stacks from real melee hits) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704957 | Demonic Blade (Gore damage +25% for the next 2 Gores, observed Gore number 3) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704958 | Indiscriminate (Seeking Flame spreads Melt to a nearby enemy) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704959 | Cinderblade (spell hit chance) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704961 | Pestilence of the Imp (the imp's unleash equals the player's for Pestilence of War) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704964 | Bloodrider (Losing Momentum lasts 3 sec instead of 2) | 4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 2 | 0 | 0 |
| 704966 | Demonfire Plating rank 2 (damage taken -2%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704971 | Pestilent Retaliation (blocked hits: once every 5 sec) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 704972 | Brimstone Knight (Fire damage +3% and enemy spell damage taken +10%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704973 | Stoke the Flames (Skulltaker with 6 Demonfire deals 30% more Fire damage) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704975 | Hell Blender (Meatsaw: Rage refund) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704979 | Domination (a melee critical strike modifies the cooldown of Burning Blade) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704980 | Darkrider (spell penetration, level 60) | 5 | 0 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 |
| 704981 | Knight of Pestilence (the critical damage of Pestilences +100%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704986 | Warden of Hellfire (Flames of Xoroth +30%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704987 | Spiked Chains (the additional Chainwhip hit is doubled on a Humanoid) | 3 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704988 | Punisher (Seeking Flame spell power scaling +25%) | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704989 | Shadowflame Forge (Hellmaw lasts 15 sec) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704991 | Hellstriker (the extension cannot take Hellrider past its 12 s maximum) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704992 | Infernal Pursuit (root duration -15%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704994 | Xorothian Empowerment (30802 cast by a grouped ally, b: allylearn_b_aura_704994) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704997 | Unbound Inferno (the blast of an Infernal Strike on an enemy marked by Flames of Xoroth) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704999 | Combusting Blade (Infernal Strike costs 5 Rage less) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705000 | To Ashes (control: sever is not a spender, no gain) | 6 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 18 | 0 | 0 |
| 705005 | Fiend (Sever grants a free Infernal Strike) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705008 | Demonic Frenzy (the attack speed buff lasts 10 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705015 | Gored (stacks 2 times) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705016 | Hellsmelted (Burning Blade damage +30%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 705018 | Dismemberment (a heal the enemy player receives after a Demonfire spender is 20% smaller) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705020 | War Pig (a fixed Physical hit deals 4% more) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706295 | Mounted Champion (control: without the passive the second Xorothian Warsteed cast is refused as mounted, not as on cooldown) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 706331 | Ripper (a Demonfire spender gives Gore one more cast) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706501 | Absolutism (Meatsaw ignores 10% of the target's Armor) | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706502 | Dread (no Annihilation: Meatsaw stays Meatsaw) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706563 | Demon's Breath (a critical Shieldgore unleashes an eruption of Fire damage) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706564 | Infernal Bulwark (blocked attacks: 20% of the damage absorbed) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 706565 | Hellfire Reprimand (the imps' Firebolt deals 0.4 x Strength, no fixed base) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 706566 | Suffusion of Essence (Suffuse lasts 5 s per Demonfire: 15 s with 3) | 4 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| 706569 | Hellsmelted Armor 706569 (2 Hellfire Imps) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706589 | Mark of Korth'azz | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 12 |
| 706590 | Omen of Rage (periodic damage: Demonfire) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706754 | Imp Gang Boss (additional imps) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706755 | Impcaller (maximum health of imps +30%) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706756 | Chains of Xoroth (at the end the enemy is pulled back to the chains) | 6 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706758 | Soul Furnace (shield of 15% of the destroyed imp's health) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707028 | Demonfire Command (Implosion cooldown -10 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707232 | Speed Demon (Suffuse movement speed) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707345 | Mark of Korth’azz (duration 30 min on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707388 | Consuming Blade (Gore critical strike chance +30 points, crit-rate contrast, 80 pooled parts) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707390 | Carver (without it a critical Gore generates only 1 Demonfire) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707515 | Grotesque (Seeking Flame deals 25% more damage in Hellfire Form) | 2 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707614 | Jagged Edge (Rage per swing) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707631 | Hellborn (5%: a stack of Demon's Blood unleashes the active Pestilence) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 3 | 0 |
| 707632 | Burning Swings (Burning Blade affects 4 additional attacks with 3 Demonfire consumed) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707693 | Mark of Blaumeux | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 8 |
| 707696 | Mark of Blaumeux (duration 30 min on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707745 | Infernal Pursuit (root duration -30%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707835 | Mounted Reaver (Hellfire Trample cooldown -20%: 60000 to 48000 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707836 | Hellsmelted Armor 707836 (2 Hellfire Imps) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707837 | Combusting Blade (Infernal Strike costs 10 Rage less) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707838 | Shadowflame Forge (Hellmaw lasts 18 sec) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707839 | Consuming Blade (Gore critical strike chance +60 points, crit-rate contrast, 50 pooled parts) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707840 | Hellborn (10%: a stack of Demon's Blood unleashes the active Pestilence) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 3 | 0 |
| 712460 | Greater Mark of Blaumeux (spell power +62 on nearby allies) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800081 | Chainwhip | 33 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800168 | Skulltaker | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800169 | Snarl (taunts the target) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800340 | Meatsaw | 12 | 0 | 0 | 3 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800702 | Hellknight (five stacks: a second Meatsaw 500 ms after the first is refused, 1125 ms global cooldown with 625 ms left, 1 cast) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800710 | Brimstone Bludgeon (transforms Sever) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800997 | Bloodied Blade (a stack of Demon's Blood per melee Physical hit) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800999 | Demon's Blood (10 stacks raise a real heal by 10%: a Suffuse tick over its own aura amount, 1.00 to 1.10) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801002 | Unleash Pestilence | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801016 | Infernal Strike | 34 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801042 | Flay Corpse (exactly five heal ticks) | 6 | 0 | 4 | 0 | 1 | 0 | 0 | 5 | 0 | 0 | 0 |
| 801053 | Pestilence of Conquest (casting speed of the dummy slowed by 10%) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801054 | Pestilence of Death (critical hits deal 10% more) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 801059 | Flames of Xoroth | 15 | 0 | 0 | 8 | 6 | 0 | 0 | 0 | 0 | 1 | 0 |
| 801061 | Xorothian Sigil (an ally 0 yd away deflects the next hostile spell: two strikes of 1100, one lands) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801063 | Suffuse (damage taken reduced by 10% while 801064 is active) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 801065 | Forgefiend's Bulwark (Enrage 801019 raises damage dealt by 10%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 3 | 0 |
| 801067 | Imprison (a second Demon imprisoned takes the first one's Imprison away) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802342 | Hellstorm (strikes up to 8 nearby enemies: the primary and 7 more) | 15 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802344 | Pestilence of Famine (attack speed of the dummy slowed by 10%) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802345 | Pestilence of War (with Harbinger of Pestilence 704182 each Demonfire spent heals 1.5%) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802581 | Warbringer (a heal the enemy player receives after the slam is 50% smaller) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802586 | Warbringer (damage per Demonfire consumed, 6 against 1) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802602 | Doom (the ignite stacks 6 times) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 1 |
| 802610 | Ascended Warlock (a second Doom 42 s after Skulltaker is refused even with the cut) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802615 | Fury of Xoroth (four Infernal Strikes leave 3 stacks of Xorothian Fury) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802619 | Into the Maw (Hellmaw ends with a Hellfire Explosion) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803185 | Chains of Malice (the dummy's armor is 528) | 13 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803334 | Melt (the dummy's armor falls by 12% with 3 Demonfire consumed) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803667 | Mark of Rivendare | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 8 |
| 803670 | Mark of Rivendare (duration 30 min on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803671 | Mark of Zeliek (Infernal Strike Rage cost -5%) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 803730 | Greater Mark of Rivendare (duration 30 min on ally) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 803731 | Greater Mark of Zeliek (Infernal Strike Rage cost -5%) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 803889 | Hellrider (5 Demonfire: the aura lasts 20 sec) | 10 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803900 | Skulltaker (damage per Demonfire consumed, 6 against 1) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804013 | Fiery Retribution (1 imp dies: Implosion cooldown -1 sec) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804014 | Hellwrath (Demon's Blood grows to 15 stacks from real melee hits) | 8 | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 4 | 0 | 0 |
| 804168 | Hellbound Leash (20% of the damage the Demon takes is redirected: split share of the damage it keeps) | 7 | 0 | 1 | 1 | 2 | 0 | 0 | 3 | 0 | 0 | 0 |
| 804169 | Curse of Xoroth (attack power term of each tick) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804340 | Imp Guards (2 imps: damage taken) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804345 | Demon's Blood (the granted aura lasts 60 s) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804354 | Black Skull Shield (Shieldgore Rage cost -5) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804683 | Hell's Forge (the Forge stands 115 sec after it appears and is gone 125 sec after) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804702 | Dreadrider's Stomp (damage with 5 Path of Hellfire stacks, +125%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804703 | Xorothian Warsteed (the stored speed amount of effect 0 is its own 20 after the real cast) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804704 | Hellfire Trample (the Warsteed surges 25 yd forward) | 8 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 804773 | Drag Through Hell (a summon request reaches the grouped ally) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804774 | Dreadsteed Portal (a grouped ally mounts a Dreadsteed at the portal) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804785 | Hellfire Stirrups (mounted run speed rate 1.95 with the Warsteed's own 20 percent) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804786 | Pestilence of Apocalypse (the dummy takes 10% more Fire damage from you) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804787 | Path of Hellfire (Losing Momentum lasts 2 sec: present at 1.3 s, gone by 2.6 s) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804788 | Hellfire Advance (control: accepted out of combat) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804879 | Legion's Presence (Hellfire Imps deal 150% more Fire damage) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804883 | Call: Hellfire Imp (the owner gains the threat of an imp that hit the dummy) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804947 | Screamin' Demon (Unleash Pestilence cooldown -15 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 805074 | Call: Hellfire Abyssal (the 40 yd damage reduction aura 302580 edge: the radius plus both combat reaches) | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805555 | Gore | 21 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 805669 | Demon Heart (generates 50 Rage) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805671 | Seeking Flame | 19 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805677 | Sacrificial Circle (a Hellfire Imp about 20 yd from the caster is out of the 15 yd radius: the cast is refused) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 805678 | Demonic Grit (summons take 10% less damage) | 4 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805679 | Black Shield (the shield lasts 30 s) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805693 | Infernal Steel (the next Hellmaw costs half the Rage) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805695 | Mutilation (Sever damage +10%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 805696 | Hellfire Form (Fire damage +20%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805697 | Inferno Blast (critical damage +20% against Burning targets) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805703 | Brimstone Splinters (Seeking Flame, 2 Demonfire held) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 805706 | Unleash refresh (Skulltaker with 4 Demonfire keeps Unleash Apocalypse on the target past its 8 s end) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805793 | Warpath (movement speed is kept at 90% while Unleash Pestilence is active) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806965 | Hellmaw | 21 | 0 | 3 | 0 | 8 | 0 | 0 | 0 | 4 | 0 | 7 |
| 807144 | Brimstone Striker (Stoke the Flames clears the Sever cooldown within its 4 sec) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807247 | Hellbound Charge (movement speed +70% for 3 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807336 | Demolisher (Flesh Hook reduces Physical damage taken) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807587 | Hellfire Bellows (attack power term) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807669 | Hellfire Embers (Hellfire Imp Fire damage +30% above 80% target health) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 807671 | Brimstone Flames (an additional 10% per Demonfire, 4 stacks plus the 2 generated) | 5 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807730 | Demonic Power (threat generated +230% with Fire: 50 points more) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807898 | Demonic Grit rank 2 (summons take 20% less damage) | 3 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807899 | Inferno Blast (critical damage +40% against Burning targets) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807900 | Mutilation (Sever damage +20%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 807913 | Mutilation (Sever damage +30%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 77 | 0 | 23 | 0 | 20 | 35 | 0 | 0 | 98 | 0 | 0 |
| P2 | 23 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 12 | 1 | 0 |
| P3 | 6 | 0 | 2 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 54 | 0 | 0 | 0 | 0 | 18 | 0 |
| P6 | 0 | 0 | 0 | 0 | 22 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 19 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `520294 effect_value e0 #0`
- `520294 effect_value e1 #3`
- `520295 effect_value 520752e0 #0`
- `524920 effect_value e1 #1`
- `560546 effect_value 560630e0 #0`
- `573035 effect_value e1 #0`
- `573336 effect_value e0 #0`
- `680300 effect_value e0 #1`
- `680300 effect_value e1 #0`
- `704957 effect_value 681184e0 #0`
- `706564 effect_value e0 #1`
- `706589 effect_value e0 #1`
- `706589 effect_value e1 #0`
- `707341 effect_value e0 #1`
- `707341 effect_value e1 #0`
- `707342 effect_value e0 #1`
- `707342 effect_value e1 #0`
- `707343 effect_value e0 #1`
- `707343 effect_value e1 #0`
- `707344 effect_value e0 #1`
- `707344 effect_value e1 #0`
- `707345 effect_value e0 #1`
- `707345 effect_value e1 #0`
- `707693 effect_value e0 #0`
- `707693 effect_value e1 #1`
- `707694 effect_value e0 #0`
- `707694 effect_value e1 #1`
- `707695 effect_value e0 #0`
- `707695 effect_value e1 #1`
- `707696 effect_value e0 #0`
- `707696 effect_value e1 #1`
- `712460 effect_value e0 #0`
- `801054 effect_value e1 #0`
- `801063 effect_value 500906e2 #2`
- `801063 effect_value 801064e0 #0`
- `802342 effect_value 500906e0 #5`
- `802602 effect_value e1 #1`
- `802615 effect_value 802617e0 #1`
- `803667 effect_value e0 #0`
- `803667 effect_value e1 #1`
- `803668 effect_value e0 #0`
- `803668 effect_value e1 #1`
- `803669 effect_value e0 #0`
- `803669 effect_value e1 #1`
- `803670 effect_value e0 #0`
- `803670 effect_value e1 #1`
- `803671 effect_value e1 #0`
- `803671 effect_value e2 #1`
- `803730 effect_value e0 #0`
- `803730 effect_value e1 #1`
- `803731 effect_value e1 #0`
- `803731 effect_value e2 #1`
- `803889 effect_value e0 #0`
- `804169 effect_value 805680e0 #4`
- `804345 effect_value 800999e0 #3`
- `804703 effect_value e0 #0`
- `804785 effect_value e0 #0`
- `805679 effect_value 800999e2 #1`
- `805679 effect_value 805680e0 #0`
- `805693 effect_value 520021e0 #1`
- `805693 effect_value 520021e1 #2`
- `806965 effect_value e0 #0`
- `806966 effect_value e0 #0`
- `806967 effect_value e0 #0`
- `806968 effect_value e0 #0`
- `806969 effect_value e0 #0`
- `806970 effect_value e0 #0`
- `807247 effect_value 807248e1 #0`
- `92101 effect_value e2 #0`
