# Class conformance: Reaper (class 30)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/reaper-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 1757 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1733 |
| tolerated | 3 |
| alert | 28 |
| unreadable | 46 |
| unmodelled | 194 |
| ambiguous_tooltip | 38 |
| insufficient_trials | 1 |
| unmeasured | 5 |
| measured | 86 |
| closed | 43 |
| not_measured | 30 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92145 | Harvester (heals 15% of the damage dealt) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92146 | Weakened Souls (Shadow damage taken from you +10% after Soulrend) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 92147 | Tormentor (Tormented Souls cooldown after Soulrend consumes Soul Infusion) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 300553 | Soul Protector diagnostic (mail item armor with chest 236 worn) | 8 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300560 | Dreadknight (spells hit you 2% less often: taken spell hit modifier) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300565 | Soulsight (forced roll: a Soul Strike hit gives a Soul Fragment) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 1 | 0 |
| 300569 | Hard Bargain (Dreadwake cost while Tormented Souls is on) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300791 | Deathwail (Wraithblade Runic Power cost -50%) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300889 | Blood Harvester group stack cap | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300969 | Ethereal Guard (a grouped party member takes 3% less damage) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301193 | Beyond Death | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 301213 | Dominator (Soul Strike cost) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 301352 | Dreadknight (spells hit you 4% less often: taken spell hit modifier) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 301366 | Lifestealer (Soul Strike missing-health part 10% -> 13%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301986 | Spirit Culling (Soul Strike damage +20% under one Scythe stack, pooled) | 10 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 2 | 1 | 0 |
| 500286 | Soul Slip | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 500357 | Reap | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500359 | Scythe Rush (accepted again once the 20 sec marker ends) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 500373 | Slaughter | 21 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500376 | Murder | 33 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500434 | Slaughter (damage, +1000 attack power through the normalized weapon roll) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500481 | Tormented Souls (a direct hit removes 1 stack) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500483 | Tormented Souls (Runic Power of three souls: three 355461 rolls) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500484 | Spectral Scythe (the Scythes sweep the Soul Strike target) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500517 | Soul Strike | 31 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500523 | Decimate (strikes at most 10 of 12 enemies across the 8 yd cone) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500542 | Executioner (control: no armor penetration above 35% health) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500584 | This Is My Domain (inside Harvesting Grounds +30 more) | 6 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 6 | 0 | 0 |
| 500631 | Reliquary of the Lost (Soul Bolt damage, +1000 attack power: the $AP*.4 term) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500646 | Soul Strike (heals 10% of missing health) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502994 | Deathwind (cloud lasts 10 sec) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503531 | Dreadwake (damage, +1000 attack power through the normalized weapon roll) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504011 | Crow's Harvest | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504012 | Soul Harvest (heals for 100% of the damage dealt) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504014 | Soulslam (damage at +10000 attack power) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 504037 | Dark Fate (Reliquary of the Lost cooldown -10 sec) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504046 | Purgatory (Reliquary Soul Bolts +20%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504269 | The Grim Reaper (control: no Ghost Claw modifier, the third Wraith Claw is refused) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504309 | Siphon Anima (window gone at 10400 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504537 | Crow's Harvest (Two dummies struck: 2 Fragments (no conversion)) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504560 | Crimson Wraith (critical damage +10%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504622 | Murder (target chance to hit -3%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504880 | Crimson Wraith (critical damage +20%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520046 | Spectral Hand (picking a Humanoid's pocket loots its pickpocket item) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520047 | Whisper of the Lost (the distraction ends after 10 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 520056 | Soul Generator (Dirge crits generate 10 Runic Power) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520371 | Death's Presence (stack cap with Runic Power on the grouped ally) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520862 | Soul Shear (removes 2 beneficial magic effects) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 524735 | Redshade (Bloodshatter Runic Power at most 130) | 20 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524939 | Jailer's Will (Soul Strike damage +0.3 x Strength) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560412 | Between Shadows (Spectre Stride generates 1 Reaped Soul) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560419 | Soul Warden R1 (1 AP per 100 armor at 2675 armor) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560422 | Burial Rites (Rite of Power +20%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560434 | Spirit Chaser (Reap critical damage, forced crits) | 22 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 21 | 0 | 0 |
| 560478 | Intimidating Presence (Intimidated gone at 15400 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560486 | Final Requiem 560486 (above20_control) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560487 | Soul Knight (5 stacks after 6 parries) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560490 | Dark Soldier 560490 (Magic damage taken -3%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560892 | Sanguine Harvester (melee haste +10%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560917 | Mark of Death (melee hit chance) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 560919 | Essence Binder (Strength buff on the caster) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560924 | Genocide (Slaughter critical damage bonus +10%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560927 | Ghastly Hilt (Ghostly Weapon: Reap strikes a second extra target) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561082 | Spirit Walker (ghost movement speed) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561083 | Ghost Form (refused in combat) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561099 | From the Shadows (crit +10% after leaving Underwalk) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561100 | Soulfused Constitution (2 Tormented Souls per Reaped Soul) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561102 | Sepulchral Renewal (usable while stealthed), control: Jailer's Bargain breaks the real Underwalk | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561108 | Mysterious Omen (Soul Shock range +5 yd) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561127 | Soulforged Weaponry R1 (off-hand swing) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 561170 | Spectre (Ghost Claw (slow lasts 8 sec)) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 561289 | Soul Capture (once per corpse) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 561337 | Soul Warden R2 (2 AP per 100 armor at 2675 armor) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561338 | Dark Soldier 561338 (Magic damage taken -6%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561339 | Sanguine Harvester (melee haste +20%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561340 | Soulforged Weaponry R2 (off-hand swing) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 561342 | Into The Shadow Realm (Deathstalker cooldown 25% shorter: attempt 1000 ms after 67500 ms) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561358 | Final Requiem 561358 (above20_control) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561376 | Soulstone Lure (an enemy that attacks the lure is horrified) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 2 | 0 |
| 567532 | Doomrend (Runic Power at most 300 per cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570338 | Spirit Render (spell penetration 40, level 60) | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 572213 | Gravesite (+1000 attack power on the Gravesite hit) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572340 | Soulstrider (Veilwalk speed +25%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572342 | Soulrend (Runic Power at most 300 per cast) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572879 | The Time Has Come (no bonus on an unslowed target) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573038 | Shade (enters Underwalk) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573039 | Extinction (the granted buff 560414 lasts 10 sec) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 573040 | Deathbringer (Harvesting Grounds lasts 30 sec), end bracket | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573041 | Behemoth (armor penetration rating 10% of Strength) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573050 | Soul Harvest blast (+1000 spell power, claims 63 and 209) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573053 | Deathchaser (tick, +1000 attack power) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573071 | Withering Touch (Runic Power at most 300 per cast) | 13 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573303 | Reap (Runic Power at most 130 per cast) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573316 | Soulrend | 31 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573425 | Haunt (visage gone after 10 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 575839 | Rite of Perseverance | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575841 | Rite of Perseverance (ally resistances +20) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575842 | Greater Rite of Perseverance (Shadow resistance +20) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578126 | Rite of Power | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578129 | Rite of Power (ally Strength +77) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578130 | Greater Rite of Power (aura lasts 1799500 ms, gone at 1800500 ms) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680298 | Greater Rite of Resolve (aura lasts 1799500 ms, gone at 1800500 ms) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680337 | Bolstered Form (parry chance +30%) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680995 | Painbringer (a Reaped Soul gain extends an active Masochistic Rage by 3 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 680996 | The End Is Near (the copy casts Dirge) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704193 | Decimation (Decimate gone at 15400 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704356 | Soultaker (Tormented Souls cooldown after a Dreadwake hit) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704357 | Ghastly Form (shield amount) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704552 | Blood Knight (a Doomrend crit refunds a Reaped Soul) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704556 | Doomer (Doomrend +30%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704558 | Dark Passage (a forced Shadow crit sends one Limbo cooldown cut) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705386 | Spectre's Call R1 (Deathwind ticks +15%) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705389 | Apparition (stealth level against a detecting lurker) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705392 | Soul Bane (Reliquary of the Lost cooldown -5 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705397 | Lamenting (Ghostly Weapon damage heals 50%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705401 | Death Dealer (Soulrend lasts 20 sec), end bracket | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705403 | Soulstorm (40% refund per Soulrend hit) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705404 | Spirit Realm (healing taken +10% inside Deathwind) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705406 | Harnessed Life (Tormented Souls stack kept on a hit taken 25%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705409 | Ravenous Thirst (Soul Strike cost) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 705410 | Haunter (Soulrend lasts 25 sec), end bracket | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705413 | Harvesting Grounds (an enemy leaving the ground is pulled back) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705414 | Crimson Death (forced roll: the additional Slaughter is free) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705416 | Blood Fueled (Doomrend's shield absorbs 559 of a real heal, 430 without) | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705418 | Callous Soul (Crow's Harvest on an armored dummy carrying Soulrend: 30% of armor ignored, 20% without) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705424 | Anima Ambusher (the extra damage ticks 5 times) | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705426 | Ghost (next ability +50% after Sinister Litany) | 7 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| 705427 | Ghost (control: the same damage taken ends Underwalk) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705428 | Souls for the Slaughter (control: no Shadow share without 504304) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705432 | Hemorrhage (no crit gain above 35% health) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705436 | Spiritual Reflexes (no Soul Harvest on a dodge at 50% health) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705437 | Mortal's End (Wraithblade grants Extinction up to 2 stacks) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705441 | Shattered Souls (Wraithblade double damage on a Soulrend target) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705442 | Fatesealer (stacks cap at 3 after 4 souls) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706576 | Bountiful Harvest (Murder +25%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 706731 | Soul Collector (the third Reaped Soul makes Soul Infusion) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706784 | Dark Soul (Stamina equal to armor penetration rating, with Behemoth) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706785 | Unbound (Soul Bolt crit damage +25% below 20% health) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706786 | Damned (speed gone after 3 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706788 | Life Tap (the Warden heals the Reaper for 200% of its damage) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706790 | Backswing (Tormented Souls Runic Power at least 70 per soul with the talent) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706792 | Well of Souls (Spectral Scythe cooldown after a Soul Strike hit) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706793 | Well of Eternity (Spectral Scythe gone at 30400 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706795 | Empyrean Fortitude (no Runic Power on a dodge) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707116 | Warden of the Lost (one Spectral Warden cooldown cut per Warden hit) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707305 | Blood Wraith (Wraithblade 250% Weapon Damage, 150% without) | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707455 | Chasing Death (807418 lands on a target below 20% health) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707634 | Spirit Army (Spectral Warden shield +100%) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707707 | Red Wake (a direct crit grants an extra Soul Fragment) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707802 | Spectre's Call R2 (Deathwind ticks +30%) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707899 | Blood Frenzy (end hit attack power term: +980 attack power) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707908 | Essence Harvest | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707909 | To The Shadowlands (Soulslam horror gone at 4400 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712484 | Soul Piercer (Soulslam refunds its 3 Reaped Souls) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712683 | Fleeting Soul (Soulslam cooldown -15 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800172 | Doomrend | 35 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800174 | Deathwind | 21 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 14 |
| 800198 | Rite of Resolve | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800797 | Underwalk (control for Apparition: stealth against a detecting lurker) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800845 | Limbo (lasts 6 sec) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800922 | Endbringer (the aura lasts 15 sec: present at 14.6 sec, gone at 15.3 sec) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801325 | Painmail (Bolstered Form cooldown cut by an expiring stack) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801328 | Dirge | 14 | 0 | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801335 | Hungering Scythe (Crow's Harvest inside one Deathwind +15%) | 27 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 3 | 0 | 0 |
| 801337 | Writhe (taunt gone at 3400 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801624 | Spectre Stride | 24 | 0 | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802426 | Spectre Stride (damage, +10000 attack power) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803030 | Masochistic Rage (self damage landed, attack power 394) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803314 | Rite of Resolve (ally Stamina +54) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803839 | Dirge (Runic Power at most 130 per cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803985 | Ghost Claw (control: without a kill a second Ghost Claw is refused, not ready) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803989 | Soul Shock (control: without Soul Eater the first attack hits as hard as the next) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803990 | Veilwalk (usable while stealthed: stealth_control) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803992 | Dreadwake | 22 | 0 | 6 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803995 | Harvest Time (Soul Infusion kept by Doomrend at 50%) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803997 | Ghostly Weapon (the aura lasts 15 sec: present at 14.6 sec, gone at 15.3 sec) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803998 | Ghostly Magic R1 (Dirge strikes +10%) | 7 | 0 | 0 | 0 | 0 | 12 | 0 | 0 | 5 | 0 | 0 |
| 803999 | Dominion (armor +585 on gaining Soul Infusion) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804004 | Soulbender (more Runic Power from Deathchaser) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804053 | Beyond the Veil (walk on water on entering Underwalk) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804054 | Deathstalker (speed back on re-entering 20 yd of the mark) | 30 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804311 | Soul Harvester (XP-yielding kill without the talent grants nothing) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804312 | Soul Harvester (kill: 100 Runic Power by mid-window, 5.5 s) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804671 | Spectre Strength R1 (Strength +5%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805181 | Eater of Souls (the timed Soul Strike brings the souls back to 3) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805184 | Soul Furnace (Soul Harvest leech heal x1.5) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 805185 | Sinister Litany (generates 3 Reaped Souls) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805186 | Essence Invigoration (50% heal chance per Soul Infusion ability) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805188 | Harvester's Scythe (Soul Strike leech heal x1.25) | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 805190 | Deathchaser | 24 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 2 | 14 |
| 805192 | Ghastly Advance R1 (Spectre Stride range +5 yd) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 805194 | Lord of Death (third target x1.5625) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805195 | The Jailer's Call (+1000 attack power, target below 20%) | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805196 | Soulrot (end damage with 4 stacks) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805198 | Ruin (Doomrend on a Ruin target: haste +15%) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805203 | Mawborn (disarm duration -20%) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805204 | Maw Knight (Doomrend crit +5%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805205 | Darkrend Scythe (bleed ticks every 2 sec) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 805258 | Wraithblade | 27 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805708 | Shudder Scythe (per-cast damage above Murder at 1374 attack power) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805716 | Spectral Warden (the Reaper gains threat once the Warden hit the dummy) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805717 | Requiem | 25 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805718 | Jailer's Bargain (the shield absorbs 600 of a real hit at 2000 maximum health) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805719 | Soul Splinters (Soul Splinter tick, +1000 attack power: the $AP*0.05 term over the Stamina base) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806125 | Siphon Essence | 16 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806146 | Ghastly Screech | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806823 | Wraithblade (applied hit at +20000 attack power and 4000 spell power) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806844 | Requiem (damage, +1000 attack power: the $AP*0.4 term) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807084 | Improved Ghost Form (Ghost Form speed +40%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807234 | Wraith Claw (2 charges, 15 sec recharge) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807397 | Soul Tap (generates 50 Runic Power) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807415 | Crimson Thirst (each stack lasts 15 sec: 807416 DBC duration) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807419 | Reaver (Soul Shear cooldown -50%) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807721 | Ghastly Screech (damage at the end, +1000 attack power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807735 | Dominion (Physical threat per damage under the real stance is 5.40) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807740 | Siphon Essence (leech attack power term: +980 attack power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807885 | Ghastly Advance R2 (Spectre Stride range +10 yd) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807886 | Spectre Strength R2 (Strength +10%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807888 | Maw Knight (Doomrend crit +10%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807889 | Ghostly Magic R2 (Reliquary Soul Bolts +20%) | 7 | 0 | 0 | 0 | 0 | 12 | 0 | 0 | 5 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 175 | 0 | 2 | 0 | 21 | 37 | 0 | 0 | 73 | 1 | 0 |
| P2 | 19 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 12 | 3 | 0 |
| P3 | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 46 | 0 | 0 | 0 | 0 | 14 | 0 |
| P6 | 0 | 0 | 0 | 0 | 32 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500483 effect_value 500482e0 #1`
- `502989 aura_amount e0 #2`
- `502989 effect_value e0 #2`
- `502990 aura_amount e0 #2`
- `502990 effect_value e0 #2`
- `502991 aura_amount e0 #2`
- `502991 effect_value e0 #2`
- `502992 aura_amount e0 #2`
- `502992 effect_value e0 #2`
- `502993 aura_amount e0 #2`
- `502993 effect_value e0 #2`
- `502994 aura_amount e0 #2`
- `502994 effect_value e0 #2`
- `560428 aura_amount e0 #0`
- `560428 effect_value e0 #0`
- `560429 aura_amount e0 #0`
- `560429 effect_value e0 #0`
- `561032 aura_amount e0 #0`
- `561032 effect_value e0 #0`
- `561033 aura_amount e0 #0`
- `561033 effect_value e0 #0`
- `561034 aura_amount e0 #0`
- `561034 effect_value e0 #0`
- `573052 aura_amount e0 #0`
- `573052 effect_value e0 #0`
- `704357 effect_value 704358e0 #0`
- `800174 aura_amount e0 #2`
- `800174 effect_value e0 #2`
- `805190 aura_amount e0 #0`
- `805190 effect_value e0 #0`
