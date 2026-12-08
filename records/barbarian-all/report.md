# Class conformance: Barbarian (class 12)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-1aacef4a-0bbc2cac078f6039/.cache/conformance/barbarian-pair/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-1aacef4a-0bbc2cac078f6039/.cache/verify-all/20261208-021309`
- Build judged: commit b332246f4682, worldserver sha256 21b6612b5773b3ca184544d0cc112086d445e6509b4ab3dd5e4919adeabb25d8
- Scenarios: 2846 with a result, 0 without a result, 1 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2170 |
| tolerated | 0 |
| alert | 27 |
| unreadable | 12 |
| unmodelled | 266 |
| ambiguous_tooltip | 15 |
| insufficient_trials | 3 |
| unmeasured | 12 |
| measured | 50 |
| closed | 12 |
| not_measured | 10 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887000 | 0 | 341 | -1 | 0.1 | +6% | 2846 of 2846 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92081 | Excessive Power (max Energy 100 -> 200) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92082 | Headhunter (504916 costs 15 less Energy) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92083 | Fill Level | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300497 | Bloodthirsty (one Physical crit extends Outrage by 2000 ms: 12000 ms) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300499 | 300499 bleed_noncrit | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300505 | Relentless (control: a non-critical Ancestral Strike refunds nothing) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300857 | Brutal Shout | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300879 | Manhunter (damage dealt against Humanoids +10%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300886 | Brutal Shout (Agility +77 to the caster) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500002 | Barbaric Whirl | 20 | 0 | 1 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500060 | 500060 throw_pushback | 5 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 12 | 0 | 0 |
| 500453 | Barbaric Whirl (strikes up to 5 nearby enemies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500534 | 500534 ancestor_share_overheal_pet | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500913 | Brutal Swing | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 500915 | Crush | 51 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500918 | Ancestral Roar | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 |
| 500919 | Whirling Advance | 12 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 500984 | Impaling Spear | 42 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500995 | War Cry (a grouped ally 30 yd away does not hold the aura) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501001 | 501001 swing_targets | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501009 | Crush (the dummy is no longer stunned 5500 ms after the cast start) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501034 | Smash (165% of the weapon roll plus 232 at +20000 attack power) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501062 | Ancestral Roar (attack power term 0.5) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503092 | shatter_hits | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503406 | 503406 spear_rap | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503413 | 503413 dummy_armor | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504217 | Javelin Toss (control: Crush refused while moving) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504916 | Whirling Advance (71..84 plus 0.15 attack power) at +20000 attack power | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520523 | Headbutt | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520539 | Sustaining Swings (524675 heals for 10% of the damage of the Ancestral Strike hit) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520541 | Spite | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520711 | Headbutt (200..233 plus 0.375 attack power) at +20000 attack power | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560205 | Vengeance For Zul'jin | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560364 | Drunken Brawler (12 direct hits give 10 stacks of 561312) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560441 | Unbridled Rage crit damage (non-critical hits unchanged) | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560444 | Overkill (Headhunter's Spear crit +30 below 20% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560446 | Ancestral Trauma (Ancestral Strike hits +38.67% with +1000 Strength) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560450 | Anger Issues (a critical hit reduces the cooldown of Carnage) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560452 | One With The Ancestors R1 (all critical strike chance +2%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560456 | Athleticism (Energy regeneration +25%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560517 | Skullseeker (no bonus at or below 80% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560518 | Berserker Rush | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560521 | 560521 energy_807482 | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560532 | Skull Smash (removes the bleed on the enemy: Rend 772 gone) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560543 | 560543 no_stack_frost | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560558 | 560558 heal_cut | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560563 | 560563 icd_open | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560564 | You Want Axe? (an emptied Berserker Axe casts again after an enraged Spear) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560586 | 560586 guts_armor | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560880 | break_cap | 12 | 0 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 |
| 560881 | Barbed Spear | 37 | 0 | 0 | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560883 | Warband (Born in Blood applied every 3000 ms: 4 times in the first 9500 ms) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560886 | Savage Strength R1 (Agility +5%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560889 | One With The Ancestors R2 (all critical strike chance +4%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560906 | First Blood (no bonus at or below 80% health) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560909 | 560909 ud_crush_crits | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560910 | 560910 ud_held | 8 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| 560938 | 560938 enrage_speed | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560939 | 560939 freeze_gone | 3 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561013 | 561013 rooted_target | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561160 | Ogre's Strength (Strength +25%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561314 | Plugging the Hole (Skull Smash removes bleeds: Rend 772 gone) | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561321 | Rage Whirling (Whirling Advance critical strike chance +50%) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 561322 | Bellowing Voice (Enduring Shout Stamina +54 -> +64) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561323 | Savage Strength R2 (Agility +10%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561326 | Battering Ram (armor penetration +10% with a two-handed weapon) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561331 | 561331 ram_trigger | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561332 | 561332 ignore_armor | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 561359 | Maximum Carnage (first whirl tick: 151..154 plus 0.3 attack power, with the +10 percent Physical of Unbridled Rage) at the reference attack power 379 | 5 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561360 | Mak'Gora (the Whirl struck both enemies: 2 hits, one challenge) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561394 | Smasher (Skull Smash cost 30 -> 0) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561397 | 561397 once_held | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570122 | Smash Lock (opens a locked lockbox) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570235 | Bloody Fighter (Born in Blood stacks twice) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570236 | Thirst for Battle (Smash restores 25% max Energy) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570242 | 570242 agility_direction | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 572331 | Keg Smash (Frost attack power term 0.25 on the nearby enemies) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572614 | Throw Weapon (125% of the ranged roll at +20000 ranged attack power) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572799 | Drunken Frenzy (Unbridled Rage: Honored Ancestor Physical damage +15%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 573064 | 573064 ale_ap | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573228 | Decapitate (each additional Energy spent +1% damage against monsters) | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573256 | Frozen Blades (does not stack with Chilling Presence 300958) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574321 | Spear Thrower (Throw Weapon resets the Spears' cooldown at 30%) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680302 | Enduring Shout | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681060 | Liquid Courage (5 Fill Level stacks: damage taken x 0.90) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681063 | Reckful (Smash 30% chance to not trigger a cooldown) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681441 | Enduring Shout (Stamina +54 to the caster) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681466 | 681466 reset_rate | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681473 | Breaking Morale (Ancestral Strike +25%) | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704240 | 704240 ten_stack_damage | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704876 | Rancor (a Brutal Swing hit triggers 2 extra main-hand auto attacks) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705152 | Trip to the Alehouse R1 (Keg Smash at 10.5 yd: accepted) | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705153 | Ancestral Spirit (Brutal Shout duration +50%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705154 | Ancestral Spirit (Brutal Shout duration +100%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705156 | Splash Zone | 38 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705158 | Frostbite (Breath of The North bleeds for 30% of its damage) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705161 | 705161 frost_per_stack | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705162 | plain_ends | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705167 | Bloody Fighter R1 (Brutal Swing crit +5) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705168 | Ancestor's Fury (control: the melee critical chance does not move) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705169 | Unrelenting (Physical damage taken +5%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705171 | Rapid Recovery (Onslaught: 25 + 10 pulses of 20 = 225 Energy) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705173 | Pure Power R1 (expertise +5) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705176 | Strong Arm (Spears +15%, Headhunter's Spear) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705186 | Increases Crit damage (brutal_swing_crit_damage) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705196 | Knockout Artist (no refund without an interrupt: 70 -> 70) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705198 | 705198 rapid_chance | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705202 | Strength of Goria (Born in Blood energizes 3 x 4 = 12 Energy) | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705204 | Reckless Movements (Barbaric Whirl +20%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705206 | Ogre's Endurance (Born in Blood heal total +10% at attack power 1180) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705208 | The Spins (Keg Smash makes the Honored Ancestor cast Ancestral Whirl) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705211 | 705211 icd_one_stack_hits | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705212 | Unified Rage (Ancestral Combat 25% -> 50% while Unbridled Rage is active) | 4 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| 705214 | Hodir's Revenge (560125 lasts 6 s) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705216 | Icebound Ancestry (Breath of The North crit +10) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705218 | The Finest Ale (Ale keeps the Tankard: 5 stacks stay) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705221 | Rage of the North (Ale hits of the hasted Ancestor: 10 without the talent, 20 more with it) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705222 | Beheader (with the talent a Decapitate that does not kill still leaves 27.5 Energy: the kill is needed) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705227 | damage_806887 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 705232 | 705232 guts_spilled | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705234 | Frothing Savage (no gain on a dummy that is not bleeding) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705235 | tick_rate | 4 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705238 | 705238 entrails_cap | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705240 | Deep Fury (one Smash hit sends one cooldown modification of Unbridled Rage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705242 | 705242 bib_held | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706352 | 706352 horror resist (+25% to resist a horror) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706353 | Unstoppable Rage (Unbridled Rage lasts 10000 ms) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706354 | Face Smasher (ability crit cuts Thick Skull cooldown) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706404 | 706404 no_stack_ally | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706481 | Body Builder (size +7% while Strength is below Agility) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706558 | Hunting for Sport (damage vs 2528 armor while Unbridled Rage is active: x1.0672) | 4 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706653 | 706653 hunt_slow | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706804 | Legacy of the Amani (extra spear strikes for 40% of the damage dealt) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706821 | Drinking Frenzy (one proc grants exactly one Fill Level stack: 0 -> 1) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707207 | Forward Advance (Whirling Advance travels 12 -> 15 yd) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707389 | Furious Berserker | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707410 | Raging Spirit (one Energy gain per Unbridled Rage cast) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707541 | 707541 party_armor | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707583 | Bloody Onslaught (Onslaught lasts 16000 ms) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707584 | Spite (3 Berserker Throws) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707661 | 707661 javelin_crit | 8 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 707721 | Iron Gut (poison resist +30 points) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707760 | Bloody Fighter R2 (Brutal Swing crit +10) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707761 | Pure Power R2 (expertise +10) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707762 | Power Swings (Crush cooldown 25000 -> 20000 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707763 | Spirit of the Hunt (enemy run speed -20%) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707764 | Spirit of Conflict (each Energy gain is 10) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707765 | 707765 javelin_scales | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 707766 | Trip to the Alehouse R2 (Keg Smash at 12 yd: accepted) | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707775 | Spirit of Savagery (enemy attack power -240) | 3 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 |
| 707778 | Ice Cold Bubbles (5 Fill Level stacks: Frost damage +20%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707779 | 707779 no_bleed_crit | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712429 | Rally Behind Me! (the window after the free Warband lasts 90 s) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712467 | Spirit of War (the enemy mage's spell pushback +20%) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712468 | Spirit of Bloodshed (Physical damage taken unchanged above 35% health) | 9 | 0 | 0 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 0 |
| 712673 | To The Bone (Magic damage taken +2%, Q-bb-9 answer A, F-bb-14) | 6 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 800131 | kill_stack_cap | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800132 | Thane's Guard fixture (worn shield 17190 armor of subclass 6: 0 -> 1212) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 800152 | Hodir's Wrath (Frost attack power term 1.2) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800193 | Battle Rhythm (two crits inside 8 s give 2 x 5 Energy) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800401 | 800401 throw_chain | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800637 | Storm of Steel (7 strikes: one at the cast and one every 0.5 s over 3 s) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800838 | Breath of The North | 48 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800943 | Savagery (Born in Blood at most once every 2 sec) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801549 | Thick Skull (immune to stun and horror for 10000 ms) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801576 | Ancestral Strike | 16 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801753 | 801753 makgora_absorb | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801755 | Smash | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801758 | Onslaught (6 energize events: 1 instant and 5 pulses) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801759 | Outrage cap, current server (12 crits: gone at 20000 ms) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801761 | Unbridled Rage (lasts 8000 ms) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801767 | Bloodbound (Ancestral Roar cooldown 25000 -> 20000) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801768 | Battle Vigor (full health 3040 while active, back to 2172 after the effect expires) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801782 | Ancestral Combat (one proc grants exactly one Fill Level stack: 0 -> 1) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802391 | Breath of the North (refused without Empty Tankard 806055, accepted with it) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802450 | Ancestral Strike with a faster weapon (2.2 s Dual Wield set): 2200 / 2700 of the 2.7 s amount | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802792 | Jawbreaker (Arcane free 4500 ms after the interrupt) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803085 | Efficient Killer (Barbaric Whirl cost 30 -> 27) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803511 | Ancestral Wisdom (group stack cap with Clear Skies 500069) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803798 | Thane's Grip (two-handers in each hand) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803814 | Carnage (Barbaric Whirl cost 30 -> 15) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803817 | 803817 crush_reset_rate | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804136 | Throw Weapon | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804137 | Headhunter's Spear | 41 | 0 | 0 | 1 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804138 | Berserker Axe | 32 | 0 | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804139 | Maiming Spear | 44 | 0 | 0 | 5 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804141 | 804141 chance_stacks | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804337 | Barbaric Rage (global cooldown calibration: 1500 ms over at a 1150 ms wait) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804414 | Decapitate | 19 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804456 | 804456 worn_out | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804728 | Powerful Grip (disarm duration -30%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804729 | Ancestor's Call (teaches Ancestor's Call 804834) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804730 | Symbol of the Warspear (group stack cap with Unleashed Rage) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804731 | Ancestral Fury group stack cap (with Monster Hunting 300872) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804737 | Clanlord's Totem (honor from a player kill +50%) | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804745 | Horde Breaker (Wounded: Physical damage taken +4%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804746 | Dauntless (a movement slowing effect is dispelled: Infection 800983 gone) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804748 | Ancestral Keg (entering combat ends the drink) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804749 | 804749 no_min_range | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804750 | Steelslinger (Barbaric Whirl cooldown 6000 -> 4000 ms) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804765 | Grisly Meal | 12 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804768 | Might of Utgarde (the Honored Ancestor is healed by Ancestral Combat attacks) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804834 | Ancestor's Call (Whirling Advance makes the Honored Ancestor cast Ancestral Whirl 804756) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805780 | Ale of The God-King | 4 | 0 | 0 | 4 | 1 | 0 | 0 | 8 | 0 | 0 | 0 |
| 805804 | Ramhorn Rage (one auto attack: held 4.6 s after the cast, gone 5.3 s after it) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805808 | Keg Smash | 33 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805810 | Cheers! (the ally takes 5% less) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805811 | Blind Stupor (583020 lasts 15 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805812 | 805812 haste_held | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805813 | Fill Level (one stack every 2 s once Fill Level is learned) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805815 | Frozen Tankard | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805821 | 805821 glory_reduction | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805832 | Gutspiller | 43 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805835 | Vital Spirit (Spirit of Bloodshed does not reach a dummy at 26 yd) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805864 | 805864 maiming_survivor_ends | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 805893 | 805893 shard_gone | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805927 | Mounting Fury (Born in Blood lasts 6000 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805997 | Puncture Wound bleed total (base points x scalingbp plus RAP x 0.055, 3 ticks) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806228 | Defiance (lasts 15000 ms) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806229 | Ancestral Evolution (the caster reflects 20% of the damage the dummy deals) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806887 | 806887 spilled_rap | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806892 | Maiming Spear (ranged attack power term 0.2 of the normalized thrown weapon roll) | 5 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 807047 | Hail of Hammers (Crush finished by 1100 ms) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807183 | Crusher (Crush no longer stuns: not stunned 1500 ms after the cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807236 | Rapid Throw | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807482 | Rapid Throw (Gurubashi Technique 705198 grants Born in Blood) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807809 | Frozen Tankard (control: the stun alone without Icebound Ancestry leaves the armor) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807861 | 807861 kill_extends | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807863 | Giant Tosser (no extra Energy within 20 yd) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807864 | 807864 hunt_beyond | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807875 | Crusher (auto attacks 20% chance to reset Crush) | 0 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807948 | Grisly Meal (refused in combat) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 850021 | Killing Spree | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 4 | 0 | 0 |
| 850043 | Killing Spree (Ready to Kill holds 5.7 s, ended 6.3 s after Born in Blood) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 926591 | 926591 twirl_targets | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 108 | 0 | 9 | 0 | 25 | 12 | 0 | 1 | 27 | 0 | 0 |
| P2 | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 18 | 1 | 0 |
| P3 | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 48 | 0 | 0 | 0 | 0 | 11 | 0 |
| P6 | 0 | 0 | 0 | 0 | 27 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500918 effect_value e0 #0`
- `501057 effect_value e0 #0`
- `501058 effect_value e0 #0`
- `501059 effect_value e0 #0`
- `501060 effect_value e0 #0`
- `501061 effect_value e0 #0`
- `501062 effect_value e0 #0`
- `501063 effect_value e0 #0`
- `501064 effect_value e0 #0`
- `501065 effect_value e0 #0`

## Runs that did not pass

- `conformance-barbarian-behaviour-573228-metric-delta-energy-half`: failed: set_health_pct cannot raise health
