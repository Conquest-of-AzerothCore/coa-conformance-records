# Class conformance: Primalist (class 31)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/primalist-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 2760 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2903 |
| tolerated | 2 |
| alert | 50 |
| unreadable | 181 |
| unmodelled | 427 |
| ambiguous_tooltip | 13 |
| insufficient_trials | 3 |
| unmeasured | 43 |
| measured | 75 |
| closed | 9 |
| not_measured | 71 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887019 | 0 | 341 | -1 | -0.3 | -15% | 2760 of 2760 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92148 | Spirit Beast Master (Harness Animal Spirit 574301 tames at 20 sec, excluding +-10%) | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92149 | Earthshaping (additional applications do not refresh duration) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92150 | Grove Training (Aftershock makes next Earthquake instant cast and consumes charge) | 16 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300688 | Primal Resurgence (Seismic Spike +3 Rage) | 6 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 4 | 0 | 0 |
| 300690 | Primal Rage (Totemic Smash refreshes 1 charge of Rylak's Bite) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300691 | Rush of the Hunt (Rylak's Bite 0% bonus against non-bleeding enemy) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300693 | Seismic Smash (shared Category 89 cooldown refuses Seismic Spike 582532) | 53 | 1 | 0 | 1 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300695 | Blessed by the Earth (Earth's Rage 806068 caps at $u = 5 stacks across 6 targets hit by Quake) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300697 | Crushing the Earth (+1000 ArP rating -> +500 spell power) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300698 | Earthshaker (Seismic Tremor periodic ticks critically strike) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300728 | Primal Guardian (503716 increases parry chance by 10%: 5% -> 15%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300729 | Environmentalist (Rage ability cost -5%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300730 | Protector's Hand (aura present alongside Blood-Cursed Armor 685028) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300731 | Infusion of Neptulon (300735 lasts 12000 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300733 | Battleweaver (stacks cap at 3) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300738 | Earthmother's Empowerment (300739 lasts 5000 ms on ally) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300740 | Ancient Power R1 (spell hit chance +3%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300742 | Nature's Fury (triggered 300743 restores 5% maximum mana per proc) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300744 | Running on Instinct (572029 at 5 stacks increases Seismic Crash DoT damage by +25%) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300867 | Ride the Wave (300868 movement speed buff lasts 4 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301087 | Pulverize (500945 repeat deals Totemic Smash AoE portion damage) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301280 | Wild Rage (Rylak's Bite free Rage cost) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301299 | Verdant Warrior R1 (Wildclaw +15% damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 301306 | Earthmother's Roar (ungrouped outsider at 5 yd is not healed by 301307) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301354 | Ancient Power (spell hit chance +6%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 303014 | Power Hammer (1H weapon grants +10% Rage standalone and does NOT apply 2H bonus 303030) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500294 | Torn to Shreds (bleed 560313 caps at 2 stacks after 3 casts) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500302 | Emerald Will (negative control: no debuff to dispel refuses cast and yields 0 heal) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500402 | Geode Barrage | 0 | 0 | 18 | 10 | 11 | 0 | 0 | 0 | 2 | 0 | 0 |
| 500615 | Cave In (control: non-interrupt cast generates 0 Earthshaping) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500692 | Boulder Dash (forces forward movement while active and clears on expiry) | 28 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500696 | Primal Rush | 28 | 0 | 0 | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 |
| 500764 | Throat Clamp (3 sec pet school lockout via 500811) | 3 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 500860 | Recall Animal Spirit (revives dead tamed pet 1188) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500935 | Boon mutual exclusivity | 8 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500937 | Totemic Echoes (echo suppressed when caster stands beyond 5 yd at expiry) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500939 | Boon of the Bear (Rage generated from auto attacks +10%) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500940 | Primal Shred | 30 | 0 | 0 | 0 | 21 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500943 | Boon of the Hawk (second heal tick arrives by 10.3 sec) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 3 |
| 502724 | Primal Rush (generates 20 Rage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502732 | Primal Shred (bleed lasts 21 sec on dummy) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502776 | Geode Barrage (each stone generates Rage via 802885) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502808 | Hand of the Earthmother (ally heal at +20000 AP: [4932, 5012]) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503264 | Seismic Crash (Magic SP aura scaling alert at +861 SP via 1175473: [2395, 2425]) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503630 | Rock Barrier (Geode 804002 Physical damage scales with +20000 AP * 0.085: [1450, 1462]) | 12 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 503717 | Wild Carnage (buff 800041 lasts 6000 ms) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503718 | Infused With Power (does not stack with Chilling Presence 300958) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503721 | Grove Guardian (enemies within Grove are rooted for 2 sec) | 23 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 2 |
| 503736 | Therazane's Rage (503735 lasts $503735d = 10000 ms) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504193 | Primal Fury (period upper bracket: 1 tick at 5300 ms > 5000 ms) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504196 | Elemental Cascade (healing power scaling arm at +20000 SP) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504197 | Wild Rampage R1 (spell hit chance +2%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504198 | Protector of the Grove (direct damage cuts Boulder Dash 500692 cooldown by 1 sec) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 504214 | Vitality Surge (does not stack with Elune's Blessing 300876) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504219 | Therazane's Gift (Therazane's Rage +5% mana) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504220 | Spiritual Warrior (Spirit Charge +25% crit chance) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 504222 | Ancient of War (movement speed reduced by 30% while transformed) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504223 | Tranquil Mind R1 (healing done +4%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504226 | Sharpened Claws (stacks capped at $504225u = 3 on caster and pet) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504229 | Primal Totem (aura 806694 lasts 15 sec) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504446 | Earthmother's Pendant (500 ms ICD allows second strike at ~524 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504570 | Spirit Charge (Nature splash hits within 5 yd of ally, misses beyond) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504732 | Thorns (control: periodic damage does not break 504784) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504856 | Boon of the Lion (second dispel pulse at 6 sec removes debuff applied after first pulse) | 15 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504874 | Bloody Claws (stacks capped at $505226u = 3) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504881 | Wild Rampage R2 (spell hit chance +4%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504882 | Tranquil Mind R2 (healing done +8%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505157 | Quake (haste debuff 520463 duration 10 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520412 | Earthquake | 6 | 0 | 0 | 0 | 13 | 0 | 0 | 6 | 0 | 0 | 12 |
| 520464 | Mineralization (520465 lasts $520465d = 6000 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520466 | Judgement of The Three Hammers (scales +50% with Mountain Hammer modifier 680405) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520469 | Shattering (stacks cap strictly at 10 after 12 hammers) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520566 | Wildclaw (negative control: 2H without off-hand suppresses off-hand 504240 while MH 520566 still hits) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520745 | Earthquake (Earthshaping +5% damage per stack: 5 stacks -> +25%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520841 | Soothing Touch (removes 1 disease and 1 poison effect from ally) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524677 | Wild At Heart (Cat-133 GCD still active at 950 ms after Wildclaw) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 524971 | Mending Touch (Soothing Touch dispels +1 poison and +1 disease: 1 -> 2 each) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 537212 | Spinebreaker (537216 root expires by 3800 ms, bracketing 3500 ms) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 537218 | Primal Weapons (1H Bestial Might: pet Talonfury 806071 is consumed on 2nd pet attack before 8 s expiry) | 23 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 555723 | Earthmother's Precision (555724 lasts $555724d = 15000 ms after final Seismic Crash tick) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560034 | Resilient Constitution | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560055 | Blessing of Neptulon (Hand of the Earthmother bounces to 1 nearby ally) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560135 | Trembling Rage (Seismic Tremor Rage per hit 1 -> 3 across 9 hits: 90 -> +270) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 560140 | Nature's Will (control: non-Seismic Mountain Hammer does not trigger 536256) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560145 | Cracking the Earth (560146 stacks cap at 5 after 6 Volcanic Blast triggers) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560147 | Earthbreaker (Geode Barrage +25% threat_per_damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560150 | Earthmaker (Seismic Crash cooldown -3s) | 14 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 5 | 1 | 0 |
| 560154 | Rockslide (free repeat Stoneshard can trigger itself: 1 -> +3 casts) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560156 | Therazane's Blessing (Earthquake periodic ticks can crit: 0 -> 4) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560157 | Earthmother's Blessing (2 min ICD reopens after 120 sec) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560158 | Stone Cold R1 (maximum health +4%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560159 | Stone Cold R2 (maximum health +8%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560167 | Cave Dweller (armor penetration rating 50% of boosted Intellect) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560169 | Geomolding (560170 caps at 10 stacks after 12 Seismic Tremor ticks) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560182 | Earth Pummeling (504201 debuff lasts 12000 ms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560286 | Lacerations (does not stack with Mangle Cat 33876 in spell_group 1033) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560298 | Earthmother's Protection (Hand of the Earthmother 502808 Rage cost -50%: 350 -> 175 while Rock Barrier active) | 6 | 0 | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560305 | Verdant Chase (cuts Spirit Charge 30s cooldown by ~6.55s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560481 | Cragforming (Earth's Embrace aura gone at 12250 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560505 | Improved Ursoc's Bellow (Ursoc's Bellow +40% AP reduction) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 560508 | Earth Destroyer (Mountain Fury aura gone at 8250 ms) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 560510 | Journey To The Core (Crag debuff 302590 lasts 5000 ms on dummy) | 14 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560548 | Resources of the Earth (Replenishment lasts $1257669d = 15000 ms) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 561037 | Embraced By Earth! (damage dealt ends 706200 disorient early) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561190 | Everlasting Rage (Seismic Tremor ticks every 2700 ms) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561191 | Rage Rolling (Boulder Dash instantly generates 50 Rage = 500 raw) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561193 | Quaking Thane (Thane's Rage Stamina +10% of boosted Strength: +10 Stamina) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561208 | Hand of a God (Hand of the Earthmother -5 Rage cost) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 570157 | Stone Soldier R1 (spell hit chance +3%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570183 | King of the Mountain (attack power 30% of boosted Stamina) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570225 | Stone Soldier R2 (spell hit chance +6%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570335 | Mend Animal Spirit (HoT lasts 15 sec on pet) | 2 | 0 | 0 | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| 570752 | Earthen Endurance | 28 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570755 | Earthen Endurance R4 (duration 30 min on ally) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570756 | Greater Earthen Endurance (duration 30 min on raid member) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572810 | Grove Instinct | 12 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572815 | Instinct mutual exclusivity (Grove Instinct / Primal Instinct) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572817 | Greater Grove Instinct (raid restores +33 mana per 5 sec = +66 mana over 10 sec) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572878 | Seismic Wave (casting Seismic Spike allows Seismic Wave at 8.65s) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573132 | Verdant Warrior R2 (Wildclaw +30% damage) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 573349 | Primal Instinct (duration 30 min on ally) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573365 | Spirit Beast Communion (Spirit Stable 573310 swaps active pet with stabled pet) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574162 | Terrasurge (5 Earthshaping stacks grant +50% damage) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574302 | Call Animal Spirit (summons dismissed tamed pet 1188) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574303 | Dismiss Animal Spirit (dismisses active tamed pet 1188) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574313 | Crashing Out (Seismic Crash +30% damage) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574314 | Cave Dweller R1 (spell pushback reduction 50%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574323 | Tremors (562312 makes only the next cast free; second cast pays full mana) | 8 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574326 | Tears of the Earthmother (Seismic Spike +4 targets hit) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574361 | Cave Dweller R2 (spell pushback reduction 100%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 581314 | Essence of Nature | 6 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 581315 | Essence of Nature (duration 10 min on ally) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582261 | Greater Essence of Nature (duration 10 min on party member) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582532 | Seismic Spike (Nature/Magic SP aura scaling alert at +861 SP via 1175473: [1638, 1778]) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680310 | Greater Primal Instinct (duration 30 min on raid member) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680395 | Mountain Giant (Aftershock consumed after next Earthquake: Rage cost returns to 250) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680404 | Mountain Thane R1 (Earth's Rage stacks 1 additional time: 5 -> 6) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680405 | Everythings A Nail (Mountain Hammer damage +50%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680406 | Call of the Mountain (680472 increases damage dealt by 5%: 1.05x on Mountain Hammer 681424) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680408 | Earthenforged Barrier (Rock Barrier reduces spell/ability cost by 25% for duration) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680409 | Tilling the Earth R1 (expertise +5) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680410 | Thane's Guidance (Primal Rush CD cut bounded: still refused at 21.80s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680412 | Fury of the Earthmother (5 procs extend Rock Barrier duration from 10s to 15s: gone by 15.45s) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680413 | Seismically Efficient (Seismic Spike +2 Rage) | 6 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 4 | 0 | 0 |
| 680415 | Stonebound (Earth's Rage +50% melee haste: +3% -> +4%) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680419 | Quakeformer (Seismic Smash 300693 refreshes 1 charge of Quake under forced roll) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680421 | Earthen Avatar (usable while stunned) | 25 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680424 | Legacy of the Bronzebeards (Earthen Avatar melee haste +20% -> +40%: 2000 -> 1714.29 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680439 | Blessing of Therazane (4 Earthshaping stacks increase critical damage by +20%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680442 | Seismic Tremor | 10 | 0 | 5 | 5 | 11 | 0 | 0 | 0 | 0 | 0 | 5 |
| 680444 | Cataclysm (real 680444 proc on Stoneshard triggers 681380 and clears Seismic Grasp 807432 8s cooldown) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680446 | Rolling Momentum (Boulder Dash movement speed +30%, 1.7x -> 2.0x) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680448 | Stoneshard | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 9 |
| 680451 | Volcanic Blast (control: non-crit Physical hit does not trigger 681353) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680452 | Dream (buff 578255 lasts 3 sec) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680453 | Gaze of Therazane R1 (Seismic Tremor range capped at 31.4 yd) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680458 | Gaze of Therazane R2 (Seismic Tremor range capped at 40.2 yd) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680476 | Molten Fervor (personal spell haste +5% stacks with raid aura) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680862 | Stone Tosser (Seismic Crash SP coefficient +25% at +20000 SP) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680936 | Focus (Strength +5%: 73 -> 76.65) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680964 | Bash (melee proc stun 681377 expires after 1000 ms) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681114 | Seismic Tremor (Seismic Spike cast refused with SPELL_FAILED_NOT_READY after cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681119 | Terrasurge | 36 | 0 | 0 | 0 | 0 | 0 | 0 | 10 | 0 | 0 | 9 |
| 681130 | Mountain Hammer | 13 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 |
| 681281 | Fae Presence (causes Fae Dust to increase ally stealth detection at 20 yd) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681363 | Rock Solid (Rock Barrier lasts 15 hits instead of 10) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681364 | Spiritbound (Seismic Wave 572878 CD cut — literal tooltip vs 681365/Guidance omission defect) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681375 | Tilling the Earth R2 (expertise +10) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681424 | Mountain Hammer (stun interrupts humanoid target channel) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681435 | Hammer Time! (Mountain Hammer strikes 1 primary + 4 extra = 5 enemies) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681477 | Primal Focus (Strength +10%: 73 -> 80.3) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681478 | Untamed (Primal Rush displacement 20 yd -> 23 yd) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681479 | Mountain Thane R2 (Earth's Rage stacks 2 additional times: cap 5 -> 7) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681480 | Volcanic Blast (control: non-crit Physical hit does not trigger 681353) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681494 | Whispers of the Earth (control: Earthquake cast time unchanged at 2000 ms) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681536 | Stoneshard (10 Earthshaping stacks grant +50% damage) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704096 | Raptor Talons R1 (expertise +4) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704099 | Totem Warrior (negative control: 2H without off-hand drops 555732 strikes from 2 to 1) | 4 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704101 | Ursoc's Bellow | 25 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704402 | One With The Earth (Stoneshard restores 4% of maximum mana) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 706137 | Keeper of the Grove (Bramblepatch cooldown 120s -> 90s) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706138 | Earth's Guidance (20% chance per Seismic Crash tick to cut the Seismic cooldowns, read as SMSG_MODIFY_COOLDOWN for 503264) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706148 | Grove Tender (doubles Bramblepatch duration from 12 sec to 24 sec) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706150 | Nature's Call R1 (healing done +6%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706153 | Pulverize R1 (Totemic Smash critical strike chance +10%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706159 | Lithic Lance (scales with Geode Barrage modifier Stone Tosser 680862 +25% SP coeff) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706160 | Heavy Earth (cannot generate Earthshaping while active) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706161 | Unyielding Form R1 (control: leather item armor contribution unchanged) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706162 | Stoneskin R1 (damage taken -3% on incoming Holy hits) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706165 | Fury of the Elements (Primal Rush generates +10 additional Rage) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706167 | Natural Efficiency (negative control: non-CC debuff 55095 yields 0 heal) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706171 | Primal Strikes (control: non-crit Physical ability generates 0 Rage) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706174 | Magmatism (control: Magma Geodes deal 1.00x damage at 70% target health) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706176 | Son of Ursoc (Savage Frenzy cooldown upper bracket: ready at 122 s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706201 | Stonefaced (defect #11: casting Seismic Spike 582532 without Call of the Mountain 680406 must not grant 680472) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706203 | Bountiful Boons R1 (Primal Instinct attack power effectiveness +10%: +232 -> +255) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706204 | Bountiful Boons R2 (Primal Instinct attack power effectiveness +20%: +232 -> +278) | 22 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706208 | Rupturer (control: Terrasurge still refused at 15.8 s post-cast after Lithic Lance) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706216 | Primal Power (Seismic Wave cuts next Hand of the Earthmother Rage cost by 50% for 8 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706220 | Terrasmash (Geode 804002 generates 5 Rage = 50 internal via 804099) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706338 | Elemental Berserker (Totemic Smash costs +5 additional Rage: 350 -> 400) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 2 | 0 |
| 706340 | Empowered Boons (Lion: regenerates 50 Focus for pet) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706342 | Rylak's Bite | 21 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 706344 | Heavy Handed (706345 lasts $706345d = 10000 ms on ally and caster) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706494 | Rylak's Bite (both caster and pet rush towards enemy via 707293) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706622 | Raging Earth (681089 fissure lasts 6000 ms) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706633 | Killer's Path (spell critical strike chance +3%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707173 | Tectonic Resonance (Earthquake slow increased by +30%: 0.80000 -> 0.45714 run_speed_rate) | 2 | 0 | 4 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707367 | Spiritual Frenzy (707369 lasts 21 sec on pet) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707514 | Earthmother's Warden (Seismic Spike cooldown -2s: 8s -> 6s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707560 | Druid Training (Geode Barrage heal reaches allies within 20 yds and excludes beyond 20 yds) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707616 | Mountain Avatar (unlearned vs learned control: active Earthen Avatar 680421 + Geode 804002 extends only with 707616) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707735 | Ursoc's Bellow (duration 30 sec on enemy) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707807 | Nature's Call (control: self-heal gets +12% done only, not double-dipped +25.44%) | 5 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707808 | Unyielding Form R2 (control: leather item armor contribution unchanged) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707809 | Stoneskin R2 (Magic damage taken -6%) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707810 | Tectonic Power (Earthquake damage +25%) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707811 | Pulverize R2 (Totemic Smash critical strike chance +20%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707812 | Raptor Talons R2 (expertise +8) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800094 | Bearskin (reduces 20000 ms Polymorph 118 duration by 30% -> held at 13600 ms, gone by 14400 ms, DR-clean) | 17 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800133 | Frenzied Roar (lasts $d = 15000 ms) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800135 | Hand of the Earthmother | 8 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800137 | Boon of the Wolf (dodge chance +8%) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 800140 | Wildclaw | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800141 | Rips and Tears (pet periodic damage generates 2 Rage and 5 Focus per tick) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800144 | Spirit Charge | 5 | 0 | 0 | 15 | 1 | 0 | 0 | 6 | 0 | 0 | 0 |
| 800145 | Stone Grip (damage dealt breaks the effect early) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800146 | Nature's Call (up to 3 enemies attacking the ally attack the Primalist for 3 s) | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 800178 | Totemic Smash | 42 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800180 | Sacred Grove (14-player raid caps Grove Blessing 800186 at 12 allies) | 18 | 0 | 0 | 1 | 2 | 0 | 1 | 0 | 0 | 0 | 1 |
| 800181 | Primal Convergence (duration 30 sec) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800184 | Legacy of Rexxar (Huffer's Speed stacks capped at $560973u = 3) | 22 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800185 | Primal Shaman's Mask (Geode 804002 generates 5 Rage = 50 raw via 804099) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800197 | Primal Instinct | 21 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801234 | Fury of the Wild (Boon of the Lion pet dispel period: 1 pulse at 6000 ms, rejecting 0 and unhalved 3000 ms) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801794 | Return to Life | 8 | 0 | 0 | 16 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802335 | Eruption (10 Earthshaping stacks -> 2200 ms duration) | 13 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802494 | Tectonic Flow (Boulder Dash cooldown -20%: beyond arm, refused at 143.5 s) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802557 | Totemic Smash (AoE radius 8 yd around primary target) | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802595 | Rylak's Blessing (duration $802596d = 10000 ms) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802782 | Protective Roar (with 301306, ally at 100% health receives 0 missing-health heal) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802793 | Magma Fissure | 17 | 1 | 0 | 5 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 802888 | Eternally Chosen (2 Spirits Lesser Spirit Charge AP scaling 0.2: 1408 under -15% tuning — reproduces 1-hit Spirit-2 defect) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803347 | Bestial Wrath (572047 duration $572047d = 10000 ms) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803610 | Return to Life (resurrects dead ally with 820 health and 1030 mana out of combat, refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803829 | Magma Fissure (second Stoneshard after consumption is NOT instant) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803973 | Hammer of Life (damages nearby enemy for 20% of melee damage dealt) | 6 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803974 | Quake | 28 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803980 | Wildheart (5% cooldown cut every 1.5 sec via cooldown_cut_series) | 23 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803981 | Seismic Crash | 24 | 0 | 0 | 8 | 25 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804433 | Seismic Spike | 14 | 0 | 0 | 8 | 7 | 0 | 1 | 0 | 0 | 0 | 7 |
| 804664 | Fae Dust (lasts 15 min on grouped ally) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 804705 | Ring of Life (Physical damage taken unchanged by Magic-only reduction) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805105 | Ancient of Lore (movement speed reduced by 30% while transformed) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805107 | Earthmother's Binding (redirect aura 807858 lasts 6000 ms: held at 5.6s, gone at 6.3s) | 9 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805335 | Golem Form (scope control: non-damaging Stone Grip 800145 still refused while moving) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805336 | Therazane's Might (negative condition control: Terrasurge does not crit without Seismic Tremor) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805442 | Flourishing Growth | 38 | 0 | 2 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805443 | Grovekeeper's Presence (group stack cap with Clear Skies 500069) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805445 | Shaman Training (Bioerosion 575848 stacks cap at 5) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805462 | Seismic Wave | 21 | 0 | 1 | 14 | 15 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805643 | Mountain Mover (Wildclaw deals +5% damage per stack = +25% at 5 avoided stacks) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805867 | Dreamslip (SPELL_AURA_MOD_PACIFY_SILENCE refuses ally spell casts with SPELL_FAILED_SILENCED) | 12 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 805919 | Gaze of Theradras (572908 consumed by target's next melee attack) | 7 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806143 | Earth's Embrace (control: ordinary spell refused while polymorphed) | 26 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806185 | Mountain Fury (807434 stacks cap strictly at 5 when 7 enemies are pulled) | 22 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806415 | Bramblepatch (enemies in area unable to charge — SPELL_EFFECT_CHARGE 96) | 16 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806533 | Keen Senses (ranged haste +3%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 806536 | Primordial Earth (1 Spirit Lesser Spirit Charge AP scaling 0.2 at +2000 AP: 704 under -15% tuning) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806549 | Savage Frenzy (pet attack speed +30%) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 4 | 0 | 0 | 0 |
| 806552 | Bring Me Their Bones (5-stack burst ignores Armor) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 806559 | Rexxar's Might (bleed duration $806562d = 6000 ms) | 6 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806583 | Stone Skin (control: non-Seismic/Geode Mountain Hammer 681424 does not scale with parry rating) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807334 | Flourishing Growth (does not stack with Battle Screech 705070 in spell_group 1133) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807432 | Seismic Grasp (shared category-89 cooldown refuses Seismic Crash) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807466 | Nature's Blessing (HoT lasts 9 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807467 | Neptulon's Wrath (Exhaustion prevents re-applying Neptulon's Wrath) | 12 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807558 | Douse (803514 Doused debuff lasts 10 sec) | 7 | 0 | 2 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 807560 | Primal Awakening (Worn Out 804457 blocks similar raid haste 560567 Tempest's Call on ally) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807734 | Heart of the Mountain (Stoneshard threat per damage with buff is 5.0x = 2.5x * TankStance 2.0) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 809935 | Dreamway: Dream Bough (party-only Feralas portal 376296 lasts 60 sec and despawns) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 809936 | Dreamway: Bough Shadow (party-only Ashenvale portal 376297 lasts 60 sec and despawns) | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 809937 | Dreamway: Twilight Grove (named destination The Twilight Grove reached from Eastern Kingdoms) | 2 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 809938 | Dreamway: Seradane (named destination Seradane reached from Eastern Kingdoms) | 2 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 154 | 0 | 9 | 0 | 32 | 12 | 0 | 0 | 47 | 2 | 0 |
| P2 | 46 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 24 | 2 | 0 |
| P3 | 6 | 0 | 1 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 87 | 0 | 0 | 0 | 0 | 5 | 0 |
| P6 | 0 | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `300744 effect_value 301203e0 #1`
- `500294 effect_value 560313e0 #0`
- `500692 effect_value 500693e0 #2`
- `500935 effect_value e2 #0`
- `500939 effect_value e1 #0`
- `500943 effect_value e0 #1`
- `500943 effect_value e1 #0`
- `500943 effect_value e2 #2`
- `503630 effect_value 804002e0 #2`
- `503721 effect_value 504824e0 #5`
- `503721 effect_value 505208e0 #2`
- `504856 effect_value e0 #0`
- `520412 effect_value 520696e0 #2`
- `520412 effect_value e0 #0`
- `520466 effect_value 520468e0 #2`
- `520741 effect_value 520696e0 #2`
- `520741 effect_value e0 #0`
- `520742 effect_value 520696e0 #2`
- `520742 effect_value e0 #0`
- `520743 effect_value 520696e0 #2`
- `520743 effect_value e0 #0`
- `520744 effect_value 520696e0 #2`
- `520744 effect_value e0 #0`
- `520745 effect_value 520696e0 #2`
- `520745 effect_value e0 #0`
- `560171 effect_value e0 #0`
- `560172 effect_value e0 #0`
- `560173 effect_value e0 #0`
- `560174 effect_value e0 #0`
- `560175 effect_value e0 #0`
- `560510 effect_value 302590e0 #2`
- `573235 effect_value e0 #0`
- `573236 effect_value e0 #0`
- `573237 effect_value e0 #0`
- `573238 effect_value e0 #0`
- `574160 effect_value e0 #0`
- `574161 effect_value e0 #0`
- `574162 effect_value e0 #0`
- `582532 effect_value e0 #0`
- `680442 effect_value e0 #0`
- `680448 effect_value e0 #0`
- `681112 effect_value e0 #0`
- `681113 effect_value e0 #0`
- `681114 effect_value e0 #0`
- `681115 effect_value e0 #0`
- `681116 effect_value e0 #0`
- `681117 effect_value e0 #0`
- `681119 effect_value e0 #0`
- `681130 effect_value e0 #0`
- `681223 effect_value e0 #0`
- `681224 effect_value e0 #0`
- `681225 effect_value e0 #0`
- `681226 effect_value e0 #0`
- `681227 effect_value e0 #0`
- `681420 effect_value e0 #0`
- `681421 effect_value e0 #0`
- `681422 effect_value e0 #0`
- `681423 effect_value e0 #0`
- `681424 effect_value e0 #0`
- `681535 effect_value e0 #0`
- `681536 effect_value e0 #0`
- `706159 effect_value 681251e0 #2`
- `706220 effect_value 804002e0 #1`
- `706622 effect_value 681089e0 #0`
- `800137 effect_value e0 #0`
- `800137 effect_value e1 #1`
- `800180 effect_value e0 #2`
- `800185 effect_value 804002e0 #1`
- `804433 effect_value e0 #0`
- `806143 effect_value e1 #1`
- `806185 effect_value 806186e1 #0`
