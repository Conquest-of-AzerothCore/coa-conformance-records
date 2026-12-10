# Class conformance: Stormbringer (class 16)

- Manifest: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/generated/stormbringer-all/manifest.json`
- Results: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/verify-all`
- Build judged: commit e2142ac04562, worldserver sha256 1b84b4c478bbc6e92e4a8a374d8306fb2c0703544bd4c6156948feab7083404f
- Scenarios: 3350 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2205 |
| tolerated | 8 |
| alert | 49 |
| unreadable | 13 |
| unmodelled | 246 |
| ambiguous_tooltip | 21 |
| insufficient_trials | 2 |
| unmeasured | 15 |
| measured | 166 |
| closed | 6 |
| not_measured | 16 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887004 | 0 | 341 | 7 | 0.48 | +36% | 3350 of 3350 runs |
| 887004 | 2 | 108 | 9 | 0 | +10% | 3350 of 3350 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 887034 | 0 of 3350 runs |
| 887035 | 0 of 3350 runs |
| 887036 | 0 of 3350 runs |
| 887104 | 3350 of 3350 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92096 | Electrocutioner (chance with 100 Static, Q-sb-7 A) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 92097 | Air Elemental (learning it teaches Summon: Air Elemental) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92098 | Conductive (Torrential Wrath triggers Conduction on a Conductive enemy) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300593 | Dark Skies 300593 (a critical strike removes the stacks) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300595 | Conjuration Mastery (Conjure Storm refunds 10 Static) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300596 | Surge Overload (Body of Lightning regenerates 1% more per tick: 15% at once plus ten ticks of 2%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300597 | Improved Forked Lightning 300597 (Forked Lightning strikes one more enemy: 5 of 6 dummies) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300606 | Tome of Lightning 300606 (interrupt lockout -20%: probe at game_time [6900, 7200] ms, about 6600 to 6900 ms after the interrupt (above 6400): refused (67) in the control phase, accepted (0) with the passive) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 300609 | Lightning Rod (Volt spread chance at Static 100) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300610 | Thundershocker 300610 (control: an enemy not rooted takes the same damage with the passive) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300611 | Stormcaller 300611 (Eye of the Storm cooldown -15%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300612 | Storm Chaser (two stacks of 300915 let Call Lightning land before its 2000 ms cast ends) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300615 | Stormcaller 300615 (Eye of the Storm cooldown -30%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300616 | Hydro Powered 300616 (Electrocute critical damage +35 percent) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300618 | Arcane Lightning (Spirit +5%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300619 | Hydromatic 300619 (Electrocute +10 percent per Conductive stack, 5 stacks) | 6 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 |
| 300827 | Cyclone's Recharge (cut_gale: the cast cuts the Kiss of the Clouds cooldown) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300834 | Wrath of Al'Akir (a Static depletion extends the Unshackle form: reverted by 21 s) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 300839 | Hurricanes (a Shock after Unshackle, 15% more damage) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300961 | Conductor In Charge 300961 (all damage +3 percent on a Nature Shock hit) | 7 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301219 | Thunder Grip | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 301220 | Thunder Grip (an enemy cannot move above normal movement speed) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301260 | Ascension 301260 (Storm Ascendance gone 25300 ms after the cast) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301298 | Sparks 301298 (Electrocute leaves the critical-strike debuff 706729 on the target) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301318 | Cyclone's Embrace (the Kiss of the Clouds shield doubles) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500038 | Invigorating Surge | 9 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 |
| 500039 | Kiss of the Clouds | 24 | 0 | 9 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 0 |
| 500040 | Call Lightning | 23 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 500041 | Body of Lightning (damage dealt deals additional Nature damage 800406) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500042 | Windsurf (control: the same ranged attack lands without Windsurf) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 500069 | Clear Skies (group stack cap with Invigorated Flesh 704632) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500580 | Storm Bond (damage dealt by the Air Elemental generates 2 Static) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500923 | Gale Guard (a knockback gust on each of 3 attacks) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500928 | Volt | 30 | 0 | 0 | 0 | 11 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500932 | Gust of Wind (Arcane lockout over 5300 ms after the cast) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501395 | Call Lightning (damage at +20000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501409 | Volt (six ticks at +20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501420 | Conjure Storm (initial hit plus six ticks at spell power 0) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501428 | Electrocute (damage at +20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501446 | Kiss of the Clouds (a 600 damage hit is wholly absorbed by the 616 shield) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501455 | Tempest Calling (the echo tick lands 1 sec after the Aeroblast hit) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501475 | Invigorating Surge (heal +0.245 spell power at 10000 spell power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503323 | Call of the Wind (+33 mana per 5 sec on the ally) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503359 | Torrential Wrath (Nature spell power term, Nature only raised) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503596 | Wind Shift 503596 (spell pushback reduced by 25%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504401 | Wind Gate (Evacuate pulls an ally standing 20 yd away to the gate) | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504634 | Shock (control: Electric Energy 804278 raises the Shock hit by 20 percent) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504846 | Mystic Thunder 505347 (the silence lasts 3 sec), end bracket | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504879 | Wind Shift 504879 (spell pushback reduced by 50%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520083 | Surge of Might (the ally's own cast 573254 adds the Nature hit at +2000 spell power) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520087 | Lexicon of Servitude (lasts 15 sec: Summon is not instant after 16 s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524954 | Static Electricity (the dissipating elemental cuts the Drown cooldown by exactly 2000 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 526362 | Whirlpool (the knock-back goes up: next to no horizontal speed) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 531512 | Aether Current (the server sends the hover state: levitate) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 532751 | Stormfury (zap control, edge form around the caster, radius 30 yd) | 18 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560020 | Tempest Sovereign (Call Lightning becomes Torrential Wrath) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560023 | Prodigy of Lei Shen (the same forced-crit Stormflow ticks land without crit before the talent) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560030 | Lightning Cage 560030 (control: the same Shock at 40 yards from outside the cage does not land) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560567 | Tempest's Call (melee attack time -30% on the ally) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560568 | Electrifying Aura group stack cap with N'zoth's Cunning 300888 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 561228 | Blessing of Lei Shen (Stormflow heals the caster for the damage dealt) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562227 | Cloud Watcher (damage dealt to Elementals) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567520 | Arm of Thorim landed hit Static 1 then 50 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567533 | Storm Warning (Storm Alert completes 500 ms sooner) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 567542 | Heavy Winds (Stabilizing Pressure reduces pushback by 50%: +15 points) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567555 | Stormflow | 19 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570057 | Fast as Lightning 570057 (Electrocute damage +20 percent while Electrocutioner is active) | 4 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 1 | 0 | 0 |
| 570128 | Flow (Invigoration stacks 5 additional times: cap 15) | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 570141 | Gale (damage at +20000 spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570166 | Tempest Calling (an Updraft tick at +20000 spell power) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570173 | Thorim's Gift 570173 (the patch deals 15% of the Arm of Thorim hit each second: after the whole 3000 ms patch (3 ticks): 0.45) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570191 | High Voltage 570191 (the Arm of Thorim stun is gone 3800 ms after the cast start) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570722 | Concentrated Static 570722 (Ride the Lightning restores 5 percent of maximum mana through the Discharge modifier) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 572303 | Calm the Storm (depletes 10 Static) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572310 | Shockingly Powerful 572310 (Stormflow damage +50 percent) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572399 | Stabilizing Pressure (35% less casting time lost when damaged) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572764 | Drown (the burst at +20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572866 | Stormflow (eight ticks at +20000 spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573436 | Electrified Waters (the dissipating elemental cuts the Drown cooldown by exactly 2000 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574356 | Veering Winds (the threat of the caster goes to the targeted party member) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 575843 | Call of the Lightning | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575845 | Call of the Lightning (lasts 30 min) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575846 | Greater Call of the Lightning (lasts 30 min) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578299 | Unbridled Flow (raises the Shock hit by 15 percent during a Stormflow channel) | 2 | 0 | 5 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578300 | Storm Synergy (Electrocute 2 s into Stormflow leaves Conductive on the caster) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578302 | Piercing Lightning 578302 (a dummy with +60 Nature resistance: the resist chance falls from 24 to 12, a penetration of exactly 60) | 6 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 578311 | Call of the Storm | 20 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578315 | Call of the Storm (does not stack with Call of the Wind: the caster's own Wind is replaced) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578316 | Greater Call of the Storm (Intellect +31 on the caster) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582304 | Forked Lightning (damage at +20000 spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 632621 | Electric Ingenuity (Enchanting skill +15) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 654545 | Call of the Maelstrom (a banished elemental player is immune to Physical damage) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680282 | Whirlwind Aegis | 36 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680291 | Greater Call of the Wind (+33 mana per 5 sec on the ally) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680316 | Shocking Aegis (chance to be critically struck, $s1% of Effect[1] aura 197) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680334 | Tempest Aegis (lasts 30 min: held at 29 min 50 s, gone at 30 min 10 s) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680594 | Whirlwind Aegis (lasts 30 min) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680918 | Invigoration (10 stacks raise the pet's strike by 3% each) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681110 | Storm Ascendance (Magic damage dealt +20%, the transform recast before every trial) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704149 | Electrical Charge 704149 (three natural charges raise spell haste by 3 percent) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704201 | Raging Zephyr (no pull after the zephyr ended, with an enemy in its area) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704209 | Comforting Winds (the Air Elemental's damage hastes you by 10% at the cap of 5 stacks) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704211 | Unrelenting Winds (Gale critical strike chance +15) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 704212 | Nimbus (the Wind Gate: Evacuate charges are restored) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704222 | Raging Zephyr (Whirlpool becomes Raging Zephyr) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705639 | Voltaic Bursts 705639 (Shock periodic damage +50 percent: the damage over time is 30% of the initial damage) | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 705643 | Flux Arc 705643 (Arm of Thorim marks the enemy it hits) | 10 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705645 | Crackling Devastation 705645 (Electrocute critical damage +30 percent) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705646 | Superconductor 705646 (Arm of Thorim damage +1 percent per Static: 50 Static gives +50 percent) | 3 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705650 | Wicked Storms 705650 (Nature damage +5 percent) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705652 | Lingering Storm (Body of Lightning lasts 30% longer than its 12 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705653 | Titanic Thunderbolt 705653 (Rank 1: Conjure Storm critical chance +4 points) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705655 | Stormy Days 705655 (Conjure Storm periodic damage ticks 8 times in 12 seconds instead of 6) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705657 | Studious (Shock cast time -15%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705659 | Spellstorm Mastery (Aegis effectiveness +15%: Whirlwind Aegis armor without and with the talent) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705660 | Spellstorm Mastery (Aegis effectiveness +30%: Whirlwind Aegis armor without and with the talent) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705661 | Invigorating Winds (Counterspell does not interrupt Forked Lightning) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705662 | Master Elementalist (Aeroblast Nature spell power term 0.635 + 0.20) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705663 | Lethal Current 705663 (no critical strike chance bonus at 25% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705666 | Undertow 705666 (Drown burst critical strike chance +25 points) | 5 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 8 | 0 | 0 |
| 705667 | Invoking Storms 705667 (Arm of Thorim spell power term +15 percent: slope 1.38 per spell power point) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705668 | Magic Elimination (and no farther than 10 yd) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705669 | Stormbreaker (a spent charge returns 15 s after the cast: SpellChargesCategory 40 RecoveryTime 15000; the tooltip says 12 sec), end bracket | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705672 | Exhale (dispels a movement slowing effect from allies) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705675 | Airing Out (and holds past 5.8 s) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705677 | Storm Rider (Cloudburst can be cast again 5 sec sooner) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705686 | Storm Clouds (Body of Lightning cast on an ally also lands on the caster) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705689 | Storm Sorcery (Call of the Storm gives +37 Intellect instead of +31) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 705690 | Aethermancy Rank 1 (Invigorating Surge critical chance +20 points) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705691 | Aethermancy Rank 2 (Invigorating Surge critical chance +40%) | 2 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705692 | Thunder Wave | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 705693 | Improved Body of Lightning (Body of Lightning is ready again 61 s after a cast) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705700 | Invigoration (Aeroblast grants the Air Elemental a stack) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705702 | Unbound Elementalist (Unshackle's +25% damage is 20% more effective) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 705704 | Quickdraft rank 1 (Updraft still holds 22 s after the cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 705708 | Aeromancy (the damage of Updraft is increased) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705709 | Clearsky Pendant (Updraft ally movement speed 25% -> 50%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705715 | Gift of Air (the extension is 1.5 s: Tailwind gone by 16.8 s) | 9 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705717 | Evergale (Call Lightning and Gale: with the talent a fourth Gale goes) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705719 | Master Airbender (a second Kiss of the Clouds goes 29.4 s after the first) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705720 | Aviana's Blessing (threat of Gale with the passive) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 14 | 0 | 0 |
| 705721 | Power the Elements (Windpelt of the Air Elemental +10%) | 6 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 3 | 0 | 0 |
| 705723 | Unstable 707222 (Stormflow ticks 20 percent faster), median tick interval without it | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705725 | Whirling Maelstrom (spell cast speed with 20 percent of Intellect as haste rating) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705727 | Disciple of Thorim 705727 (Torrential Wrath cast time -200 ms, still casting at 2700 ms) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 706297 | Eye of the Tornado (no refund without a critical strike) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706434 | Spheres of Power 706434 (control without Stormflow: area1 is not struck) | 12 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706625 | Unshackle (the pet's strike carries +25% damage dealt) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 4 | 0 | 0 | 0 |
| 706628 | Everlasting Invigoration (Invigoration lasts 5 sec longer: gone after) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 706629 | Focal Point (Aeroblast raises the ally spell critical strike chance by 5%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706660 | Raining and Pouring 706660 (Torrential Wrath critical damage +30 percent) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706661 | Voltaic Mastery 706661 (Deluge +5 percent per Conductive stack, 5 stacks) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707044 | Storm Alert | 3 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707053 | Altered Course (stacks at most 2 times: three Discharges leave 2 stacks) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707054 | Jolt 707054 (Rank 1: Electrocute critical chance +15 points) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707055 | Fulmination 707055 (control: Shock critical chance unchanged against a Volt target) | 8 | 0 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 |
| 707204 | Storm Barrier (a hostile ranged attack cannot hit the caster while Lightning Cage is active) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707220 | Thunder Wave (50 percent more damage to an enemy affected by Volt) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707365 | Overload Mechanical (a Mechanical player is disoriented for 8 sec), end bracket | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707542 | Binder of Storms | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707543 | Flurry (the debuff lowers the target's resistances) | 10 | 0 | 0 | 0 | 2 | 1 | 0 | 1 | 0 | 0 | 0 |
| 707546 | Enveloping Winds (a second Enveloping Winds source in the group does not stack) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707548 | Air Flow (Aeroblast lands before its 2500 ms cast time) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707615 | Tempest Calling (Call Lightning becomes Aeroblast) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707618 | Lord of Lightning 707618 (a real Storm Ascendance cast grants Lord of Lightning 801841) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707619 | Pulse Conversion (a Stormbreaker dispel heals 3% of maximum health, share of maximum health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707652 | Ionic Aura (maximum mana +3% on the ally) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707719 | Windrunner (movement speed +15%) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707792 | Fulmination 707792 (Rank 2: Arm of Thorim critical chance +30 points against a Volt target) | 6 | 0 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 |
| 707793 | Invoking Storms 707793 (Arm of Thorim spell power term +30 percent: slope 1.56 per spell power point) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707794 | Titanic Thunderbolt 707794 (Rank 2: Conjure Storm critical chance +8 points) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707795 | Disciple of Thorim 707795 (Torrential Wrath cast time -400 ms, still casting at 2500 ms) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707796 | Undertow 707796 (Drown burst critical strike chance +50 points) | 5 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 8 | 0 | 0 |
| 707797 | Lethal Current 707797 (Electrocute critical strike chance +60 points below 20% health) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707798 | Disciple of Thorim 707798 (Torrential Wrath cast time -600 ms, still casting at 2300 ms) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707799 | Power the Elements (Windpelt of the Air Elemental +20%) | 5 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 3 | 0 | 0 |
| 707800 | Everlasting Invigoration (Invigoration lasts 10 sec longer: gone after) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 707801 | Quickdraft rank 2 (Updraft still holds 25 s after the cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 707859 | Jolt 707859 (Rank 2: Electrocute critical chance +30 points) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707905 | Storm Alert (a big hit breaks the fear) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712431 | Aurat Scripts (Invigoration gives 5% a stack (3% + 2%): 10 stacks) | 10 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 6 | 0 | 0 |
| 800014 | Raging Storm (spell haste +3% per stack, 10 stacks) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800098 | Thunder Ward (cannot generate Static while active) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800099 | Ride the Lightning 800099 (the blink strike at +20000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 |
| 800227 | Conjure Storm | 14 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 |
| 800699 | Power Surge (Storm Ascendance raises Shock hits a further 10 points) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801802 | Summon: Thunder Orb (the orb 50074 stands 16 sec with an enemy in its area) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801838 | Cloudburst (knocks away all nearby enemies) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801841 | Lord of Lightning 707618 (Electrocute strikes 3 additional enemies: 1 of 5 dummies without, 4 with) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801844 | Electrocute | 36 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 801847 | Arm of Thorim | 33 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 801851 | Forked Lightning | 14 | 1 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801855 | Flow of Wrath 801855 (Electrocute critical strike chance +15 points against an enemy with Drown) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 801859 | Stormcloud (Geyser hit amount at 20000 spell power) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801868 | Orb Shock (first pulse amount at 20000 spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801869 | Titanstorm 801869 (Call Lightning takes exactly 1.5 s off the Lightning Cage cooldown) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803563 | Barometric Pressure (enemy casting speed reduced by 20%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803564 | Crushing Pressure control (without it a fear lasts its 20000 ms: up at 21000 ms after the cast starts, gone at 22000 ms) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803565 | Atmospheric Pressure (+1 Static per damage taken event) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804018 | Call of the Wind | 24 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804019 | Summon: Air Elemental (gains a stack of Invigoration whenever it deals damage) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804020 | Shock | 33 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 804033 | Gift of Air (the pet's strike carries +20% damage dealt) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804035 | Tailwind (does not stack with Vitality Surge 504215) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804036 | Gale | 8 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 2 | 0 | 0 |
| 804038 | Child of the Storm (a second Windsurf 73.5 s after the first goes) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804040 | Storm Channeling (Stormcloak adds armor of its Intellect share) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804278 | Electric Energy 804278 (Shock damage +20 percent) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| 804591 | Thunder King (Thunder Fist at +20000 spell power) | 17 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804592 | Electrocutioner 92096 (a real Electrocutioner cast resets Electrocute and lifts its 35 percent health gate) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804605 | Residual Power (Magic damage taken -10%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804724 | Windride (the ally who accepts arrives at the caster) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804763 | Conjure Thunder Ale | 14 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804826 | Charge (lasts 10 sec) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804827 | Thunderous 804827 (spell critical damage +150 percent) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804828 | Never Strikes Twice? | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 804830 | Skyfall (allies are back to normal speed 18.5 s after the cast) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 804833 | Stormcloak (each attack at you generates 10 Static: Static gained per Add Static cast) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805288 | Discharge | 21 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806100 | Fog (gone 8500 ms after the cast: a cast across the old edge lands) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806124 | Aerodynamics | 38 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806223 | Razorwind (Divine Shield 642 (damage immunity) is destroyed) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806307 | Eye of the Storm | 60 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 12 | 0 | 0 |
| 806374 | Conduit (the enemy debuff stacks up to 4 times) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806397 | Bursting 806397 (Drowning stack value +20, 4 stacks on the Drown burst) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806400 | Deluge | 29 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 806407 | Drown | 48 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806409 | Kinetic Energy (Deluge grants one stack) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806410 | Kinetic Energy (lasts 12 sec), end bracket | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806411 | Amped Flow (the additional Shock hit lands at 75% value) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806412 | Waterfall (a critical Brine hit takes 0.5 sec off the Gust of Wind cooldown) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806414 | Cloudsurfer (raises the Brine hit by 15 percent) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 806433 | Aerodynamics (ally 39 yd away gets +165 spell power, ally 45 yd away does not) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807111 | Brine range with Lightning Cage 560030 (+35 yd) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807196 | Torrential Rage 807196 (Stormflow damage +15 percent) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807233 | Predictable Weather (a Storm Alert 31 s after the first is instant again) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807259 | Discharge (damage at +20000 spell power) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807314 | Critical Circuit 807314 (a critical Call Lightning refunds 10 Static) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807462 | Aether Mastery 807462 (30% of mana regeneration continues while casting) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 807585 | Eye of the Storm (end hit at +20000 spell power) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807657 | Washed Away (Drown cooldown -15 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807716 | Deluge (the Conduction hit with five real Conductive stacks) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807849 | Thunderkeg (the Thunderkeg stands 175 sec after it appears and is gone 185 sec after) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807884 | Torrential Rage 807884 (Stormflow damage +30 percent) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807887 | Aether Mastery 807887 (60% of mana regeneration continues while casting) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 808073 | Conjure Thunder Ale (an ally drinks a tankard from the Thunderkeg) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 190 | 0 | 18 | 0 | 24 | 19 | 0 | 1 | 116 | 0 | 0 |
| P2 | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 24 | 0 | 0 |
| P3 | 7 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 42 | 0 | 0 | 0 | 0 | 6 | 0 |
| P6 | 0 | 0 | 0 | 0 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500038 effect_value e0 #0`
- `501415 effect_value e0 #0`
- `501416 effect_value e0 #0`
- `501417 effect_value e0 #0`
- `501418 effect_value e0 #0`
- `501419 effect_value e0 #0`
- `501420 effect_value e0 #0`
- `501469 effect_value e0 #0`
- `501470 effect_value e0 #0`
- `501471 effect_value e0 #0`
- `501472 effect_value e0 #0`
- `501473 effect_value e0 #0`
- `501474 effect_value e0 #0`
- `501475 effect_value e0 #0`
- `705692 effect_value 707220e0 #1`
- `800227 effect_value e0 #0`
