# Class conformance: Bloodmage (class 20)

- Manifest: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/generated/bloodmage-all/manifest.json`
- Results: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/verify-all`
- Build judged: commit e2142ac04562, worldserver sha256 1b84b4c478bbc6e92e4a8a374d8306fb2c0703544bd4c6156948feab7083404f
- Scenarios: 2022 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2223 |
| tolerated | 0 |
| alert | 67 |
| unreadable | 257 |
| unmodelled | 376 |
| ambiguous_tooltip | 97 |
| insufficient_trials | 17 |
| unmeasured | 20 |
| measured | 251 |
| closed | 48 |
| not_measured | 78 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92112 | Thirst (stacks cap at 10 after 12 health-cost casts) | 17 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92113 | Unchained (healing Mortal Form spell Sanguine Mend still refused while moving) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92114 | Eternal Curse (treated as a Demon while in Cursed Form) | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300226 | Nightmare (at 50% HP boundary: Rage healing spell Sanguine Mend heals +0% bonus) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300260 | Screech of the Darkwing (1 sec ICD reopens by ~1030 ms) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300585 | Enduring (additional +25% Bloodbolt damage below 35% health: 34% vs 36% boundary) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300590 | Predator (Sanguine Rupture critical damage +10% bonus -> x1.0333) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300957 | Dark Presence (personal spell haste +3% stacks with raid aura) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300978 | Enraging Wounds (melee crit leech at +5000 Stamina: 3598 on 2x DmgClass-2 crit under Eternal Curse -10% dmg) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300982 | Cursed Strikes (Hypovolemic Shock lasts 22500 ms with Cursed Strikes) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300986 | Adrenaline (bleed duration -25%) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301064 | Uncanny Movement (control: Claw Sweep threat without talent is 1.0x) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301363 | Cursed Strikes (Hypovolemic Shock lasts 30000 ms with Cursed Strikes) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500012 | Petrified Legions (Shadow Bat Bat Bite heals master equal to 100% of damage dealt) | 8 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500123 | Ravenous Strike | 0 | 0 | 0 | 10 | 0 | 0 | 1 | 0 | 0 | 0 | 10 |
| 500124 | Night Hunter's Howl | 21 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500125 | Bloodmoon Blast | 6 | 0 | 0 | 21 | 0 | 0 | 1 | 0 | 4 | 0 | 0 |
| 500126 | Lunge (generates 15 Rage via 804864) | 7 | 0 | 1 | 1 | 0 | 0 | 1 | 2 | 0 | 0 | 0 |
| 500169 | Claw Sweep | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 |
| 500444 | Claw Sweep (Physical damage at +20000 SP) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500445 | Forbidden Power (Spell Penetration equals Armor Penetration Rating) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501132 | Fearmonger (increases Taldaram's Torment health cost by +30%: 376 to 488) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501614 | Bloodmoon Blast (Unchained passive 92113 allows casting while moving) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501667 | Bloodthorns (no 0.5 s ICD: strikes 380 ms apart both fire shield packets) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501679 | Ravenous Strike (generates Rage via 805352) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501682 | Night Hunter's Howl (slow lasts 6 sec) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503484 | Rotclaw (generates Rage via 805352) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504071 | Torture (consuming 8 Thirst with Vampiric Fang does not extend Transgression) | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504085 | Sanguine Mend ($?s681078 unempowered at 0 stacks casts 0 self-heal 681032 on injured caster) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504088 | Vampiric Pools (heals caster for 100% SP leech amount when Liquify ends) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504098 | Saturating Sutures (504137 lasts 8000 ms) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504100 | Excess Blood (HoT 504101 healing power scaling +0.01 bh per tick) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504103 | The Council Assembled (Keleseth's Calamity reduces Malediction cooldown by 5 sec) | 23 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 3 | 0 |
| 504116 | Fang Over Fang (Reave 15s cooldown cleared and castable) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504134 | Crimson Tide (Empowered costs 100% less Rage: 400 -> 0 internal) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504241 | Rage Rank 1 (+10% Reave damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504252 | Reckless Abandon (+0% crit at 0 stacks of Thirst) | 3 | 0 | 6 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 1 |
| 504254 | Barely Human R1 (armor penetration 15% on Bloodfang Bite) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504260 | Veinburst | 27 | 0 | 0 | 10 | 0 | 0 | 1 | 9 | 0 | 0 | 0 |
| 504263 | Blood Veil | 20 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 4 |
| 504275 | Vampyr's Kiss | 14 | 0 | 7 | 7 | 0 | 0 | 8 | 0 | 0 | 0 | 0 |
| 504281 | Vampyr's Kiss (replicates another periodic DoT 802580 at 25%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504282 | Crimson Tide | 35 | 0 | 0 | 7 | 15 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504285 | Alacrity 504285 (spirit +4%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504290 | Packleader (504289 aura expired on live summon by ~8400 ms, past 8000 ms) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504292 | Mortal Wounds (bleed 504291 lasts 6000 ms) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504296 | Blood Shield (duration) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504627 | Blood Bond (redirects 10% of bonded ally threat to caster) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 2 | 0 | 0 | 0 |
| 504710 | Accursed Form (cooldown clears 32.5s after return to Mortal Form) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504728 | Transgression (sanity control: Blood Curse 562720 IS treated as Demon by Interdict 560116) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504758 | Hematoma R1 (Bloodbolt leech ratio 1.00 -> 1.20 of damage dealt) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504819 | Veinburst (+25% damage to bleeding targets) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504849 | Vital Shield | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504893 | Alacrity 504893 (spirit +8%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504894 | Barely Human R2 (armor penetration 30% on Bloodfang Bite) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504895 | Rage Rank 2 (+20% Reave damage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504896 | Hematoma (Bloodbolt heals for an additional 40% of damage dealt) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504897 | Coagulated Shield (duration) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505188 | Sanguine Essence (treated as a Demon: Exorcism 1148801 crits for 1.5x in form, non-crits out of form) | 12 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520314 | Heartbreak | 48 | 0 | 0 | 9 | 8 | 0 | 1 | 0 | 0 | 0 | 0 |
| 520493 | Red Thirst (Worn Out blocks subsequent similar haste effect on ally) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 523727 | Crimson Expedition (Aortic Assault critical strike chance +10%) | 8 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 6 | 0 | 0 |
| 524865 | Final Embrace (Hematoma generates 0 Rage per owner ruling Q-bm-4) | 23 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524907 | Hemoglobe (healing scales with Spirit: +1030 Spi with Human +3% racial -> 1.7205x) | 16 | 0 | 0 | 2 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 553267 | Bloodsurge (Bloodchaser Blood Shard Shadow damage at +10000 SP) | 19 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 553272 | Vampiric Fang (clears Insatiable 706621 and 706663 stacks) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560001 | Eternal Presence (10 sec ICD reopens by ~10.5 sec) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560072 | Bloodwell Eruption (Sanguine Rupture damage spell 800775 critical strike chance +10%) | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560073 | Crimson Terror (Transgression grants 50% of +5000 Spirit fixture as spell damage: 2632 SP) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560074 | Veins of Vengeance (curse resist +15%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560249 | Keleseth's Calamity | 2 | 0 | 0 | 13 | 0 | 0 | 1 | 0 | 4 | 0 | 0 |
| 560250 | Blood Banquet R1 (Taldaram's Torment periodic damage +15%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560252 | Dark Curse 560252 (spell critical strike chance +6%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560254 | Blood Rush (504551 lasts 5000 ms) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560256 | Dark Pact (tick 2 has landed by 10.4 sec -> period < 5.5 sec) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560257 | Blood Runs Cold (Blood Pact +20% healing received on caster) | 2 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560259 | Vampyr Lord (+35% Animated Blood Blood Strike damage) | 2 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560261 | Darkfallen's Embrace R1 (Taldaram's Torment refused beyond extended range at 38.2 yd) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 32 | 0 | 0 |
| 560315 | Valanar's Vengeance | 2 | 0 | 0 | 15 | 0 | 0 | 1 | 0 | 5 | 0 | 0 |
| 560479 | Appetite for Blood (type control: no bonus vs Undead) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560535 | Dark Sigil (heals caster for 15% of critical damage dealt via 707449) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 561179 | Keleseth's Calamity (9 Thirst stacks strictly increase damage vs 5 stacks) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561195 | Cursed Ground (561303 bleed lasts 2000 ms bracketed within +-10%) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561196 | Blood Constructor (0 Thirst stacks add 0 sec to Animated Blood) | 6 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 4 | 0 | 0 |
| 561227 | Shadow Pact (Vital Shield Shadow healing received +15% -> +22%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561278 | Dark Mending (control: Bloodmoon Blast cast time unchanged at 2000 ms) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561347 | Blood Banquet R2 (Taldaram's Torment periodic damage +30%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561348 | Darkfallen's Embrace R2 (Taldaram's Torment refused beyond extended range at 43.2 yd) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 32 | 0 | 0 |
| 562228 | Detect Life (tracks Humanoids, Giants, and Beasts) | 2 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562720 | Blood Curse (treated as a Demon: Undead/Demon AoE 289266 lands only in Cursed Form) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562723 | Moon Gaze (cannot be used in combat) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 563736 | Night Feast (increases Bloodbolt Rage cost by 10: 300 -> 400 internal) | 6 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 2 | 0 |
| 570023 | Thirst for Blood (10 Thirst stacks holds Ravenous and excludes Sated) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570735 | Crimson Etchings (removes 230 HP cost of Vital Shield) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570746 | Bloodguard (+3 Rage via 572036 on each dodged melee attack) | 7 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 |
| 570758 | Bloodbound Etchings (Blood Shield out-of-combat health regeneration 1.50x -> 1.75x) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572116 | Greater Bloodthorns (no 0.5 s ICD: strikes 380 ms apart both fire shield packets) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 572279 | Blood Veil (lasts 15000 ms on an ally) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572305 | Hypovolemic Shock | 10 | 0 | 0 | 5 | 1 | 10 | 0 | 0 | 0 | 0 | 0 |
| 572400 | Bloodsoaked Offering | 12 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572403 | Bloodsoaked Offering (duration 30 min on ally) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572404 | Greater Bloodsoaked Offering (duration 30 min on ally) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572412 | Hypovolemic Shock (removes 1 of 2 enrage effects from enemy) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572551 | Bloodfang Bite (Physical damage at +20000 SP) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572575 | Dark Liturgy (Bloodmoon Blast 704119 heal at +5000 Stamina: 608) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572783 | Iron Claws (zero-armor control: no damage gain at 0 dummy armor) | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572795 | Valanar's Vengeance (9 Thirst stacks strictly increase damage vs 5 stacks) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572800 | Bloody Claws (+20% Rage generated from damage dealt) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572855 | Hemoburst (2 stacks of Hemoturgy 572856 extend next Cursed Form by 10 sec: gone at 40.6s) | 15 | 0 | 0 | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 |
| 572895 | Heartbreak (Empowered Visceral Power 807687 adds +55 AP/SP at level 50, raising follow-up Bloodbolt 578305 by +143) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572907 | Sanguine Rupture (Sanguine passive 92112 grants 1 stack of Thirst 706613) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573299 | Animated Blood | 8 | 0 | 1 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573357 | Animated Blood (Blood Constructor 561196 adds +1 sec/Thirst = 25 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575335 | Blood Plague (Claw Sweep 500444 critical strike chance +10% vs Diseased: server gives +0%) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578120 | Bloodmoon Strength (Bloodbolt gains +0.25 * Dodge Rating = +250 at 1000 CR_DODGE) | 7 | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| 578305 | Bloodbolt ($?s681078 unempowered at 0 Pooled Vitality stacks stays 1.0x) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680299 | Greater Sanguinary Offering (duration 30 min on ally) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680657 | Blood Clot (Scarlet Delirium periodic damage +100%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680661 | One Man's Curse... (entering Accursed Form restores $680662s1% = 15% max health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680675 | Adrenaline Boost (non-critical melee hits never proc Adrenaline 680678) | 12 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680679 | Purify Blood (Exhaustion prevents subsequent Purify Blood) | 10 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680680 | Atherann's Anguish (explosion damage cannot critically strike) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680684 | Fleshbending (does not stack with Chilling Presence 300958) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680685 | Heart Rupturer (Sanguine Rupture damage +20%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680695 | Lingering Essence (Vampyr's Kiss triggers 680824 once per tick = 6 times) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680696 | Gruesome Rituals (+9% Physical damage at 9 stacks of Pooled Vitality) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680716 | Dominion of Blood (Vampiric Fang heals caster for 50% of damage dealt) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680730 | Dissipation R1 (Sated 532125 lasts 120 s bracketed within +-10% of 60 s cut) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680731 | Black Heart (Vampyr's Kiss instantly regenerates 20% of maximum Rage on cast) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680732 | Dark Essence (681036 aura expired by 3150 ms, excluding +10% of 3000 ms) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680733 | Bloodcraft (debuff 524182 stacks cap at 4) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680745 | Agonizing Pain (bleed 680744 lasts 10 sec) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680823 | Spice of Life (10% chance per periodic healing tick to grant Pooled Vitality) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680828 | Darkfallen Lament (immune to interrupt: Counterspell does not cut channel ticks) | 15 | 0 | 0 | 3 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681026 | Vitality For Later (heal amount scales with +1000 Spirit -> 1144.33 Human Spirit: 747) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 681077 | Arterial Bind (ally heal +$BH*0.33 scaling at +20000 SP) | 11 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681078 | Pooled Vitality (Cursed Form Rage cast does not consume 10 stacks) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681190 | Endure the Curse (can only occur once per application) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681304 | Hemostasis (680333 heal reduction lasts 10 sec) | 12 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681336 | Raging Hunger (triggering Pooled Vitality generates 3 Rage = 30 internal) | 4 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 2 | 0 | 0 |
| 681403 | Infuse (accumulates grouped party member damage and unleashes 681404 as Shadow damage) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681427 | Waves of Blood (807652 heals for 25% of Crimson Tide periodic tick damage) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681444 | Mucking Around (doubles Scarlet Delirium health cost from 310 to 620) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681491 | Dissipation R2 (Sated 532125 lasts 60 s bracketed within +-10% of 120 s cut) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681792 | Cursed Blood (803722 debuff lasts 10 sec) | 17 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 684331 | Blood-Cursed Weapons (does not stack with Elune's Blessing 300876) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 685028 | Blood-Cursed Armor (aura present alongside Protector's Hand 300730) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704115 | Clotting (+25% damage against bleeding targets) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704166 | Vitality (no Stamina gain outside Eternal Curse) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704621 | Easy Prey (Hemostasis 681304 lasts 5000 ms with talent) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704623 | Rejuvenating Shadows (Bloodbolt health leeched +50%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704624 | Infection (control: non-bleeding target gains 0 stacks) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704625 | Coated In Darkness (Blood Pact still on CD after 5 Bloodfang Bite casts, excluding +10% cut) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704626 | Thick Pelt (reduces next physical attack taken by 15 + 0.2 * AP) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704627 | Heightened Reflexes 704627 (expertise +5) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704628 | Heightened Reflexes 704628 (expertise +10) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704632 | Invigorated Flesh (group stack cap with Clear Skies 500069) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704633 | Flesh Foundry (critical strike rating +15% of Spirit 423 with +300 Spirit -> +63) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704634 | Twisted Magic (504138 lasts 12000 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704635 | Bloodbender (Bloodsoaked Offering Spirit +40 -> +48) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704636 | Blood Lord R1 (control: Bloodsore 805592 consumed by Bloodmoon Blast without Blood Lord) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704641 | Blood Prince's Command (plain Bloodbolt hits occur on Torment target without talent) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704642 | Atherann's Wickedness (spell hit chance +3%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704644 | Dark Frenzy (Mortal Form control: 804845 absent and 504296 GCD stays > 1180 ms) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704646 | Swarm of Flies (Bloodbolt refreshes level-60 Taldaram's Torment 802580) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704649 | Dark Curse 704649 (spell critical strike chance +3%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 704652 | Relentless (Taldaram's Torment extension gated on 704652) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704653 | Cruel Intent (Lunge triggers 3 auto attack strikes) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704654 | Ultra Instinct (stacks cap at 10) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704659 | Night Hunter (Veinburst 40% chance to not trigger a cooldown) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 704660 | No Mercy (Thick Pelt affects 2 hits instead of 1) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704661 | Feral Strength (control: 0 AP gain outside Eternal Curse) | 5 | 0 | 0 | 0 | 7 | 11 | 0 | 0 | 6 | 0 | 0 |
| 704662 | Shadows In The Night (damage reduction off at 75% health entered from 90%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704690 | Killer Instinct (120 Rage with Dark Pact caps Reave crit bonus at +50%) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704692 | Corrupted Blood (scope check: Bloodbolt damage on Humanoid after Taldaram's Torment) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705731 | Dark Mark (reduces hostile enemy chance to hit by 3%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705732 | Rabid (-25% Shadow Howl cooldown) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705733 | Dark Hunt (expertise +10) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 705734 | Transfusion (pure percentage swap above 40% floor) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 705742 | Bloody Sacrifice (+15% healing received) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706247 | Darkcasting (3 stacks cause next Animated Blood to spawn 3 Blood Worms) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706256 | Blood Redistribution (Fleshcraft restores 50% -> 75% of maximum health) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706258 | Coagulation (dispels exactly 1 of 2 bleeds at 5 sec tick) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706598 | Gift of Lana'thel 706598 (spell hit rating at elevated Spirit 423) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706599 | Cunning of Atherann (SP at elevated Spirit +300) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706603 | Consolidation (ranged haste +5%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706605 | Blood Feast (cannot be used in combat) | 15 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706617 | Life Scent (reveals stealthed enemy at 15 yd) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706619 | Enthraller (Keleseth's Calamity critical strike chance +10%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706630 | Sanguinary Offering | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706656 | Crimson Curse (Lacerations 560288 lasts 15000 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706683 | Festering Maw (Lunge CD cut bounded: still refused at 21.80s after 3 procs) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707339 | Sanguinary Offering (duration 30 min on ally) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707371 | Visceral Magic (Blood Shield armor contribution from items +20% -> +60%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707435 | Cursed Blood (rupture deals 100% of Taldaram's Torment tick damage to nearby enemies within 5 yd) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707622 | Dark Intent (Lunge heals 5% of 20000 max health = 1000) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707623 | Blood Moon (above 75% HP does not heal) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707624 | Blood Mark (applies 707625 area aura to nearby enemy) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707626 | Coated In Blood (Blood Pact dodge effectiveness +50%: +50% -> +75%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707864 | Gift of Lana'thel 707864 (spell hit rating at elevated Spirit 423) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707865 | Atherann's Wickedness 707865 (spell hit chance +6%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707866 | Blood Lord R2 (control: Bloodsore 805592 consumed by Bloodmoon Blast without Blood Lord) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707900 | Blood Tap (with Dark Pact 1200 max Rage: regenerates 50% = 600 internal Rage) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800154 | Grim Omen (Howl triggers Call of the Darkwing summoning 1 to 2 Shadow Bats) | 5 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800156 | Bloodfang Bite | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 10 |
| 800175 | Running Wild (plain run speed Sprint does not stack) | 6 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800490 | Reave | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800766 | Enraging Howls (party member damage taken -5%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800772 | Taldaram's Torment | 16 | 0 | 0 | 25 | 9 | 0 | 1 | 0 | 0 | 0 | 0 |
| 800774 | Sanguine Rupture | 5 | 0 | 0 | 16 | 1 | 0 | 0 | 0 | 3 | 0 | 0 |
| 800776 | Malediction (5th direct spell consumes 704120 aura before 12 sec expiry) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800780 | Blood Craving (ticks every 2 sec) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800781 | Dark Liturgy | 1 | 0 | 0 | 20 | 6 | 0 | 0 | 0 | 0 | 0 | 6 |
| 800782 | Blood Howl (taunt aura lasts 5 sec) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800785 | Sacrificial Rite (Cursed Blood 573250 lasts 5000 ms: held at 4600 ms, gone at 5500 ms) | 22 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801074 | Scarlet Delirium | 0 | 0 | 6 | 12 | 19 | 0 | 0 | 0 | 0 | 0 | 6 |
| 801563 | Vampyr Bite | 24 | 0 | 8 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801952 | Fleshcraft (Sated 532125 blocks re-casting Fleshcraft on Sated target) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801955 | Blood Pact (parry while casting) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801957 | Bare Fangs (taunt aura lasts 3 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801959 | Eyes In The Night (generates direct threat when low-HP ally has 0 threat) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801960 | Shadow Strength (1 sec ICD reopens by ~1050 ms) | 14 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801961 | Bloodmoon Power (Liquify cleanses negative effect on cast) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801962 | Eternal Resolve (+50% healing received) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801963 | Battleweaver (1 shard Spellshadow damage at +980 AP: 78) | 9 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802310 | Sanguine Mend | 9 | 0 | 0 | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 9 |
| 802313 | Bloodthorns | 26 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 10 |
| 802315 | Blood Parasites (800988 lasts 15000 ms) | 6 | 0 | 0 | 0 | 1 | 6 | 0 | 0 | 2 | 0 | 0 |
| 802469 | Reave (all 3 conditions met: +100% Shadow damage per condition, 3 copies) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802576 | Lifedrinker (Vampiric Fang damage +25%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802580 | Taldaram's Torment (direct spell crit control under forced spell crit) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803585 | Vampyr Bite (aura lasts 20 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803681 | Hemal Excision (reactivating Excision 803733 places siphoned curse on enemy) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 803688 | Scarlet Delirium (damage above stock cap 1048 breaks fear: 1 -> 0) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804197 | Rotclaw | 12 | 0 | 0 | 12 | 13 | 0 | 0 | 0 | 0 | 0 | 12 |
| 804199 | Blood Moon (Animated Blood spawns an additional amalgam, 1 -> 2) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804201 | Eternal Hunt (-10% spell and ability cost) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804203 | Apotheosis (ends early when Rage runs out) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804207 | Wicked Howl (buff lasts 15 sec) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804223 | Blood Scent (control above 35% HP: no 807300 leech at 55%/50% HP) | 7 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 804599 | Everhungry (802029 lasts 5000 ms) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804602 | Crimson Feast (only reduces Bloodsurge CD while in Cursed Form, 0 reduction in Mortal Form) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804604 | Puncturing Fangs | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804685 | Bloodbolt | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804686 | Everlasting Hunt (1 Blood Shard hit reduces Reave cooldown by 1500 ms: beyond) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804726 | Vampiric Fang | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| 804805 | Gorge (5000 ms period: 2nd trigger landed by 5200 ms, excluding +10%) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804807 | Dark Blood R1 (Blood Rituals healing +25%) | 4 | 0 | 0 | 0 | 0 | 22 | 0 | 1 | 25 | 15 | 0 |
| 804811 | Monstrous Howl (Bat Bite heals master 802399 equal to 100% of 802358 damage) | 16 | 0 | 1 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804849 | Blood Shards (1 shard Spellshadow damage at +980 AP: 78) | 11 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804851 | Sanguine Scripture (504264 lasts $504264d = 5000 ms after Accursed Form expires) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804858 | Blood Trails (Trail of Blood damage dealt +5%) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805035 | Infected Blood (periodic damage slows enemy movement speed by 30%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805591 | Bloodsores (Bloodmoon Blast consumes Bloodsore 805592 on hit) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806049 | Sovereignty (stacks up to 5 times) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806099 | Aneurysm (casting on non-casting enemy does not heal) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806177 | Shadow Howl (ally immunity aura lasts 6 sec) | 14 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806182 | Shadow Vigil (ally stealth detection ends after 8 sec expiry) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806210 | Terrorizer (Claw Sweep +25% damage below 35% health) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806212 | Aortic Assault | 28 | 0 | 14 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806274 | Aortic Aegis (target in raid subgroup 2: party member of target receives Blood Veil) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806310 | Liquify (control: Bloodsurge refused while confused) | 21 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806421 | Essence Harvester (Vampiric Fang removes Wretched 504284) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806423 | Bloodleaper (-10 sec Lunge cooldown: beyond) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806424 | Crimson Scion (806425 lasts 10000 ms) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806428 | Universal Donor (704238 lasts 10000 ms on grouped ally) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806944 | Cardiac Arrest (leech 806946 lasts 2 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807292 | Sanguine Scion (Bloodbolt critical strike chance +10%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807345 | Gore Barrage (Blood Howl health cost reduced by 30%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 60 | 8 | 0 |
| 807487 | The Hunter and the Hunted (Bloodgale 681310 teleports caster backwards) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807488 | Inhumane (empowered Blood Shard damage at +980 AP: 198) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807489 | Leeching Tome (increases Bloodbolt Rage cost by 5: 300 -> 350 internal) | 7 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 2 | 0 |
| 807490 | Organ Orbs (5 stacks of Pooled Vitality increase Spirit by 15%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807491 | Uncanny Speed (mounted movement speed +20%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807544 | The Cup Runneth Over (+20% relative SP scaling on Taldaram's Torment DoT at +100000 SP) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807566 | Acquired Taste (casting Vampyr's Kiss generates 2 additional stacks of Pooled Vitality: 1 -> 3) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807774 | Night Stalker (control: day outdoors gives 0% bonus and no 808013) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807785 | Aortic Assault (Clotting 806214 Physical damage at +10000 AP) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807788 | Gore Tome (after 5 sec window expires, Bloodfang Bite no longer guaranteed to crit) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807919 | Dark Blood R2 (Blood Rituals healing +50%) | 4 | 0 | 0 | 0 | 0 | 22 | 0 | 1 | 25 | 15 | 0 |
| 1108459 | Slaughterhouse Offering | 15 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1108493 | Slaughterhouse Offering (duration 10 min on ally) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1200012 | Blood Covenant (90% health sacrifice check) | 3 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 116 | 0 | 14 | 0 | 33 | 86 | 0 | 2 | 212 | 45 | 0 |
| P2 | 45 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 18 | 0 | 0 |
| P3 | 4 | 0 | 2 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 72 | 0 | 0 | 0 | 0 | 3 | 0 |
| P6 | 0 | 0 | 0 | 0 | 37 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 19 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500123 effect_value e0 #0`
- `500169 effect_value e0 #0`
- `500436 effect_value e0 #0`
- `500437 effect_value e0 #0`
- `500438 effect_value e0 #0`
- `500439 effect_value e0 #0`
- `500440 effect_value e0 #0`
- `500441 effect_value e0 #0`
- `500444 effect_value e0 #0`
- `501623 effect_value e0 #0`
- `501624 effect_value e0 #0`
- `501662 effect_value e0 #1`
- `501663 effect_value e0 #1`
- `501664 effect_value e0 #1`
- `501665 effect_value e0 #1`
- `501666 effect_value e0 #1`
- `501667 effect_value e0 #1`
- `501668 effect_value e0 #1`
- `501669 effect_value e0 #1`
- `501670 effect_value e0 #1`
- `501671 effect_value e0 #0`
- `501672 effect_value e0 #0`
- `501673 effect_value e0 #0`
- `501674 effect_value e0 #0`
- `501675 effect_value e0 #0`
- `501676 effect_value e0 #0`
- `501677 effect_value e0 #0`
- `501678 effect_value e0 #0`
- `501679 effect_value e0 #0`
- `501695 effect_value e0 #0`
- `501696 effect_value e0 #0`
- `501697 effect_value e0 #0`
- `503476 effect_value e0 #0`
- `503477 effect_value e0 #0`
- `503478 effect_value e0 #0`
- `503479 effect_value e0 #0`
- `503480 effect_value e0 #0`
- `503481 effect_value e0 #0`
- `503482 effect_value e0 #0`
- `503483 effect_value e0 #0`
- `503484 effect_value e0 #0`
- `503485 effect_value e0 #0`
- `503486 effect_value e0 #0`
- `503611 effect_value e0 #0`
- `503612 effect_value e0 #0`
- `503613 effect_value e0 #0`
- `503614 effect_value e0 #0`
- `503615 effect_value e0 #0`
- `504079 effect_value e0 #0`
- `504080 effect_value e0 #0`
- `504081 effect_value e0 #0`
- `504082 effect_value e0 #0`
- `504083 effect_value e0 #0`
- `504084 effect_value e0 #0`
- `504085 effect_value e0 #0`
- `504086 effect_value e0 #0`
- `504252 effect_value e0 #0`
- `504263 effect_value e1 #1`
- `572116 effect_value e0 #1`
- `572277 effect_value e1 #1`
- `572278 effect_value e1 #1`
- `572279 effect_value e1 #1`
- `572549 effect_value e0 #0`
- `572550 effect_value e0 #0`
- `572551 effect_value e0 #0`
- `572575 effect_value e0 #0`
- `681026 effect_value 681025e0 #2`
- `800156 effect_value e0 #0`
- `800781 effect_value e0 #0`
- `801074 effect_value e1 #2`
- `802310 effect_value e0 #0`
- `802313 effect_value e0 #1`
- `803684 effect_value e1 #2`
- `803685 effect_value e1 #2`
- `803686 effect_value e1 #2`
- `803687 effect_value e1 #2`
- `803688 effect_value e1 #2`
- `804197 effect_value e0 #0`
