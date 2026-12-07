# Class conformance: Witch Hunter (class 15)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/witch_hunter-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 4905 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2309 |
| tolerated | 7 |
| alert | 45 |
| unreadable | 131 |
| unmodelled | 347 |
| ambiguous_tooltip | 14 |
| insufficient_trials | 3 |
| unmeasured | 5 |
| measured | 127 |
| closed | 34 |
| not_measured | 0 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92091 | Boltslinger (Darkslayer cast while moving) | 5 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92093 | Deadeye (Rage from ranged auto attacks) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92094 | Flames of Sin (Dawn Blade extension, absent at 5050 ms) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 139778 | Expulsion of Evil (Houndmaster's Call reset rate) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300571 | Dusk (Dawn Blade damage at the reference attack power) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300572 | Three Sevens (Death Trap ends) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 0 |
| 300575 | Protector of Darkshire (Dusk Blade damage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 300789 | Pure Agony (Quickdraw critical damage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300792 | Night Stalker | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300793 | Night Stalker (critical strike chance) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300795 | Vishas' Memoir (Brand of the Unworthy cooldown) | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300872 | Monster Hunting (raid member haste) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300968 | Slayer (own spell critical strike chance, area half only) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 301251 | Brooding Hatred (off-hand swing) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301338 | Scarlet Inquisitor (Brand of the Damned mana spent) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301362 | Brooding Hatred (off-hand swing) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500055 | Bane of Witches (buff duration) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 500056 | Feast of Talons (Darkflock at the five-enemy gate) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500085 | Vault (distance at +50% run speed) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500086 | Daring Escape (next Bolt knocks the enemy back) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 500093 | Bola Throw | 41 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500094 | Dark Regeneration (+50% maximum Rage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500101 | Bringer of Darkness (next Vault free of cost) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500161 |  | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500567 | Sixfold Shot (four casts do not unlock it) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 501342 | Bola Throw (slow duration 8 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501349 | Tormentor (periodic total at +20000 ranged attack power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501380 | Brand of the Unworthy (Brand 562390 replaced by 501380) | 9 | 0 | 0 | 1 | 3 | 0 | 0 | 1 | 0 | 0 | 0 |
| 503655 | Sermon of Flame (Fire damage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503659 | Dark Riposte (parried swing restore) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 503662 | Torchlight (one critical hit at +20000 spell power) | 9 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503664 | Cycle of Despair (consumption at 20 stacks) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 0 |
| 503669 | Darkhunter (Darkslayer cast after Quickdraw is instant) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503679 | Caltrops (504823 slow gone at 2600 ms) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503680 | Everything You Have (Twilight Frenzy duration) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503681 | Heavy Crossbows (Darkslayer 681203 cast increase, read at 2270 ms) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503682 | My Trusty Arbalest (Witchbane Rage spent) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503698 | Follow The Edict (Witching Edict spell power) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504470 | Hatred & Vitriol (Stake non-critical, no refund) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 6 | 3 | 0 |
| 504645 | Wicked Intent (Noctis Blade reset rate) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 504677 | Duskwood Renegade (Burrow Bolt cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504742 | Anguish (the Anguish aura lasts $500566d) | 6 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 504890 | Sermon of Flame (Fire damage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504891 | Duskwood Renegade (Burrow Bolt cooldown, Inquisition) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504892 | My Trusty Arbalest rank 2 (Shadowblast Rage cost) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504903 | Loksey's Journal (Shadow Rage hound haste) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520062 | Damnation | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520217 | Damnation (damage rising with the Rage consumed) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520270 | Darkflock | 20 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 5 | 0 | 0 |
| 520277 | Shadowstorm (leeched heal at 20000 spell power) | 9 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520548 | Enchanted Bolts (Armor penetration on Burrow Bolt) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520593 | Relentless (Witchbane hits an additional nearby enemy) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520670 | Bolt and Dash (buff duration) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520851 | Arbalist (ranged attack power) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523485 | Knight's Edict | 20 | 0 | 0 | 4 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523488 | Knight's Edict (per-caster exclusivity with Greater Inquisitor's Edict 680303) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523510 | Greater Knight's Edict (per-caster exclusivity with Greater Inquisitor's Edict 680303) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524812 | Renegade (caltrops gone at 6300 ms) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524854 | Veiled in Darkness group stack cap | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524970 | Neverending Pursuit (Rage refund) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560207 | Flames of the Sinned (Smite Evil grants Flames of Sin with Wickedness) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560208 | Dark Juggernaut (Desecrate restore, 1 percent per branded target) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560219 | The Hunt Continues (Hunt Rage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 0 |
| 560226 | Torch the Wicked! (duration) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561210 | Evil Never Sleeps (Hunt slow ends) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 562025 | Darkflock (tick period) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562225 | Night Hunter (daytime control: no stealth detection boost at hour 12) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562390 | Brand of the Profane (ranged hit chance +2%, pooled) | 22 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562573 | Brand of the Condemned (replaces Brand of the Profane 562390) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570726 | Rampaging Hounds (hound melee cleaves 1 additional enemy) | 0 | 0 | 1 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572298 | Dark Tonic exclusivity | 6 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 572306 | Purge Evil (removes enemy enrage while keeping non-enrage Magic buff) | 3 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572530 | Lethal Pursuit (Shadow Rage stacks) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572770 | Refined Combatant | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574148 | Dark Mind (spell crit rating) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574149 | Silver Bullets 10% (Darkslayer damage against Undead) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574163 | Silver Bullets 20% (Darkslayer damage against Undead) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574320 | Witchbane (ticks per cast) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574343 | Dawn Blade (Holyfire NOT absorbed by Shadow Ward 6229) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578118 | Call From The Shadows (resurrects dead Shadow Hound 50124) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582310 | Kingdom Hearts (mana from Heartseeking Bolt) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680230 | Saber Slash (Fire) (generates 10 Rage via 500179, Q-wh-ex-1) | 5 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680236 | Repulse | 11 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680238 | Shadow Trap (damage over time among seven enemies) | 13 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680247 | Low Dawn (channel gone at 1015 ms) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680253 | Trap Card (Death Trap ends) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680255 | Deal With The Devil (Shadowhound Shadow critical damage) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680263 | Dismiss Hound (dismisses active Shadow Hound 50124) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680269 | Shadowblast (Shadow school NOT absorbed by Fire Ward 43010) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680273 | Repulse (enemies in front knocked back) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680275 | Coordinated Killing (Shadow Rage, ranged auto attack strike, +1000 attack power) | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680303 | Greater Inquisitor's Edict (per-caster exclusivity with Greater Knight's Edict 523510) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680322 | Witching Bolt (Dusk Blade crit at an Undead, contrast) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680323 | Rapid (shots by 2900 ms, with Rapid) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680326 | Heartless r1 (ranged critical damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680327 | Heartless r2 (ranged critical damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680331 | One Shot (Heartseeking Bolt critical strike chance) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680384 | Crossbow Expert r1 (Witchbane damage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680491 | Dark Tonic | 26 | 0 | 5 | 1 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680492 | Clinch Fighting (Noctis Blade bonus duration) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680494 | Witchblight | 31 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680496 | Bulwark of Darkness (Dawn Blade damage with 3 Pommel Smash stacks) | 4 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 4 | 0 | 0 |
| 680497 | Dawn Knight (Dawn Blade damage) | 12 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680498 | Knight's Seal (Dark Oath damage taken) | 17 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680503 | Shadow Order (Shadow Brand damage) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 |
| 680504 | Undying (gate at 75 percent, 76 percent health) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680513 | Secret of Raven Hill (Surging Blade weapon damage) | 37 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680514 | Secret Society (Shadow crit chance) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680515 | Pommel Smash (582588 stacks up to 5 times) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680516 | Shadow Brand (High Threat) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680517 | Destroyer of Evil (Shadow Brand duration) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680518 | Desecrate | 13 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680521 | Chains of Darkness (pull of nearby enemies) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680523 | Black Guard (March of the Black King damage) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680525 | Dark Chivalry | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680528 | Destroyer of Evil (Shadow Brand High Threat) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680529 | Combat Training (parry chance) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680530 | Blade of the Misbegotten (maximum health of the last three Dawn Blade hits) | 5 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680535 | Dark Aura | 12 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680537 | Stake | 11 | 4 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680538 | Lightbringer (Purifier's Edge mana spent) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680540 | Heartstopper (Stake refused again after 8 sec) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680542 | Sin Eater (Flames of Sin grants per Torchlight) | 4 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 |
| 680544 | Purity & Wickedness (helper damage at 20000 spell power) | 11 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680585 | Dark Aura (does not stack with Prayer of Shadow Protection R2 39374) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680599 | Foresight (Dawn Blade critical rate against Undead) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680611 | Secret Society r1 (Shadow crit chance) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680615 | Noctis Blade (heals for 70% of the damage dealt) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681092 | Resilient to Darkness | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681093 | No Regrets (March of the Black King armor) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681095 | March of the Black King | 28 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681097 | Guardbreaker r1 (Pommel Smash strikes one more) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681098 | Wide Swings (Grasp of the Undying damage on Shadow Brand) | 3 | 0 | 10 | 0 | 3 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681100 | Noctis Protection (shield ends) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681152 | Alertness (Witching Shroud cooldown cut, gate) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681156 | Strategist (Hunt regenerates mana) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681169 | Plagueland Survivalist (disease duration) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681173 | Daredevil (35% edge, one point above) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681180 | Trapper (death trap cooldown) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681200 | Dusk Knight (dodge rating) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681203 | Darkslayer (generates 10 to 25 Rage via 680235) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681211 | Desecrate (the damage is still logged) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681217 | March of the Black King (aura duration) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681220 | Witchblight (up to 10 enemies) | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681327 | Holy Frenzy | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681328 | Evil Doer's Beware (Stake critical rate at 50% health) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681329 | Brushin' Off The Dusk r1 (extra strikes) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 681340 | Dark Power (Stamina) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681341 | Flexible Fighter (Agility) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681350 | Stake (armored contrast, non-ignoring physical control) | 5 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681411 | Sinner (Torchlight damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681442 | Greater Witching Edict (cross-class spell power exclusivity vs 575045) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681445 | Inquisitor's Trap (silence duration on the fired enemy) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681450 | Death Trap (damage after the delay at +20000 attack power) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681453 | Pavise Crossbowman (Pavise deflect rolls, data arm) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681455 | Scourge Trap (5 yd explosion splash hits nearby Undead and misses distant Undead, Q-wh-ex-6) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681484 | Combat Training (Physical damage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681486 | Shadow Order rank 2 (Shadow Brand damage) | 12 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 6 | 0 | 0 |
| 681488 | Brushin' Off The Dusk r2 (extra strikes) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 681490 | Crossbow Expert (Witchbane damage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681493 | Guardbreaker r2 (Pommel Smash applies an additional stack) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705450 | Houndmaster (Lesser Shadow Hound leaps to the target) | 9 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705453 | Darkrider (Shadowblast Rage cost) | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 8 | 8 | 0 |
| 705455 | Shadow Rage talent (Shadowblast grants it to the hound) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705456 | Sharpshooter (maximum mana of the caster) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705463 | Coordinated Killing (Shadow Rage duration) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 705465 | Dark Ranger rank 1 (Lesser Shadow Hound Shadow strike damage) | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705467 | Expert Shot (Shadowblast damage) | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705477 | Houndfeeder (Shadowhound critical strike chance) | 4 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 705478 | Burned Alive (critical strike chance above 20% health, contrast) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705480 | Searing Hilt (melee haste) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705484 | Dawn (stacks) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705490 | Escape Artist (Daring Escape resets Vault) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705496 | Brimming Hatred (mana from a critical strike) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705497 | Tonic Supply (Pyro Tonic cooldown cut by Surging Tonic, gate) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705498 | Alchemical Research (Witchblood Tonic effectiveness) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705499 | Crossbow Frenzy (Twilight Frenzy movement speed) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705500 | Bringing the Law (Shadowblast critical strike chance) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705506 | Contract Killing (negative arm: damage between 35% and 75% health) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| 705512 | Rapid Reload rank 1 (ranged haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705514 | Mechanized Crossbows (Shadowblast refused beyond the extended range) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705515 | Strafing Shot (one Tormentor copy per ranged crit) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705519 | Calm Under Pressure (Burrow Bolt cooldown) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705520 | Dark Barrier (Stoicism parry effectiveness) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705524 | Dead and Gone (Smite Evil cast proof) | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705526 | Trickster (Smoke Grenade gone at 9045 ms) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705528 | Regenerative Elixirs (Rage from a Tonic) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705531 | Defender of Darkshire (hound melee haste duration) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705533 | Just A Sip (mana restored by a Tonic) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705534 | Vengeful Intent (strike back weapon damage) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706240 | Arbalest Mastery (per-shot ramp) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706260 | Scent of Magic (duration, control) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706365 | Kennel Master Rank 1 (extra Lesser Shadow Hound lifetime, pooled) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706741 | Inquisitor's Edict | 12 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707064 | Grasp of the Undying (leeched health) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707067 | Night King (Shadow Brand applied before the learn, held) | 8 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 4 | 0 | 0 |
| 707230 | Purified Bola (base-rank Bola Throw hit, for the record) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707317 | Cinder and Ashes (Purifier's Edge off hit 803517, spell power 20000) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707355 | Inquisitor's Edict (cross-class Agility exclusivity group 2110001) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707407 | Unbroken (attack power below the cap rises without limit by its rate) | 11 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707535 | Malice (attack power) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707648 | Resourceful Pursuit (Tormentor Rage cost) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707684 | Witching Edict | 8 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707687 | Witching Edict (cross-class spell power exclusivity group 2110012) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707861 | Dark Ranger rank 2 (Lesser Shadow Hound Shadow strike damage) | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707862 | Alchemical Research (Pyro Tonic Fire damage) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707863 | Rapid Reload rank 2 (ranged haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707889 | Expert Shot rank 2 (Shadowblast damage) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707891 | Kennel Master Rank 2 (extra Lesser Shadow Hound lifetime, pooled) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 712479 | Rapid Reload (ranged haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 789256 | Night Walker (Vault 3 yd farther) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 0 |
| 800162 | Tormentor | 29 | 0 | 0 | 0 | 13 | 0 | 0 | 0 | 11 | 0 | 0 |
| 800165 | Witchbane | 14 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801343 | Houndmaster's Whistle (the Shadowhound receives a share of healing) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802004 | Smite Evil (nearby enemies struck) | 16 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802006 | Hunt (charges and recharge) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 802011 | Dark Souls (Pyro Tonic ends) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802013 | Vicious Mockery (no 501383 Shadow damage on Mechanical non-Demon/Undead) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802019 | Purifier's Edge | 21 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802020 | Dusk Blade rank 1 (a Shadow absorb still applies) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802024 | Dawn Blade | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802138 | Gaze of the Black Knight (party damage transfer) | 17 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802139 | Darkslayer's Lantern interrupt | 8 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802140 | Fiery Judgement | 16 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802258 | Dusk Blade rank 1 (piercing resistances, off hand) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802269 | Burrow Bolt (pull of the target) | 4 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802272 | Trap Launcher (680376 refused without Trap Launcher 802272) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802273 | Houndmaster's Call (Shadowhound strikes) | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802276 | Vampiric Tonic (no dodge without Undertaker) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802277 | Pyro Tonic (only one Tonic active) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802278 | Witchblood Tonic exclusivity | 19 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802279 | Surging Tonic | 12 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802280 | Noctis Blade | 15 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802281 | Infiltrate (hostile shifts to neutral while friendly NPC stays friendly) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802308 | Surging Tonic (replaces Holy Water Tonic self-buff 803535) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802434 | Purifier's Edge (off-hand strike) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802826 | Holy Water Tonic (replaces Surging Tonic 802308) | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803333 | Purified Bola Throw (aura 271 on Saber Slash) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803369 | Fiery Judgement (Flames of Sin extension, absent at 5050 ms) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803638 | Vampire Hunter (reduction gone after 14 s, 3 curse(s)) | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804024 | Slayer of Darkness (Holy hit) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804026 | Silver Bolts (Darkslayer control, trap) | 19 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 6 | 0 | 0 |
| 804051 | Witching Idol (party pulse dispel) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804068 | Slayer's Mark (ranged attack power of attackers, Tormentor periodic total) | 33 | 0 | 0 | 1 | 2 | 0 | 2 | 0 | 0 | 0 | 0 |
| 804179 | Darkslayer | 19 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804185 | Evil Never Sleeps (day haste) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804187 | Hail of Gunfire (ranged haste) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804190 | Reload (Quickdraw cooldown) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 804191 | Shadowblast | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804192 | Shadow Rage (Lesser Shadow Hound strike, +1000 ranged attack power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804193 | Quickdraw | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804194 | Decimate (Shadowhound ignores Armor) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804404 | Expert Killer (Slinging Bolts again at 5100 ms) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804432 | Guard Strike (3 sec school lockout) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804667 | Charming Conversation (+5% reputation gains for party within 40 yd, out-of-range control) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804802 | Stoicism (duration 8 sec) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805346 | Witch Knight (Tonic cooldown cut) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805347 | Witch Knight (Witching duration) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805365 | Flourish (control: Flames of Sin without Flourish cleaves none on a real swing) | 18 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805533 | Dark Penance (Agility held for the dodge contrast) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805738 | Rearmament (Death Trap free of cooldown, control) | 14 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805751 | Twilight Frenzy (parry while channeling) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805754 | Heartseeking Bolt | 20 | 0 | 11 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805756 | Smoke Grenade (duration) | 7 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805758 | Tormenting the Tormented (Tormentor ticks crit under a forced ranged crit) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805767 | Evasive (damage taken while Twilight Frenzy is active) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805770 | Witching Shroud (window after a melee critical hit) | 33 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805773 | Bounty Hunter (Collect Bounty 504687 consumed by the first bolt) | 12 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806188 | Interrogator (damage over time ends) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806195 | Dark Intuition (stacks) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806851 | Quickdraw r7 (usable only after an ability crit) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807284 | Heartseeking Bolt (Rage based on the damage dealt) | 6 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807364 | Sixfold Shot (channel lasts 1.5 sec) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807682 | Brand of the Damned | 47 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807710 | Brand of the Damned (1 Brand per enemy: replaces Brand of the Profane 562390) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807733 | Night's Watch (staggered 25% paid out over 5 seconds) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807907 | Dark Penance rank 2 (Agility held for the dodge contrast) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807918 | Unleash the Hounds | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807933 | Unleash the Hounds (Lesser Shadow Hounds end) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1257670 | Foresight (Replenishment reaches a grouped ally) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 100 | 0 | 10 | 0 | 42 | 13 | 0 | 0 | 74 | 13 | 0 |
| P2 | 38 | 0 | 3 | 0 | 8 | 0 | 0 | 0 | 31 | 0 | 0 |
| P3 | 9 | 0 | 2 | 0 | 5 | 0 | 0 | 1 | 3 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 52 | 0 | 0 | 0 | 0 | 20 | 0 |
| P6 | 0 | 0 | 0 | 0 | 32 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
