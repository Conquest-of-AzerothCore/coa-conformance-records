# Class conformance: Venomancer (class 29)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/venomancer-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 4140 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2274 |
| tolerated | 0 |
| alert | 70 |
| unreadable | 176 |
| unmodelled | 599 |
| ambiguous_tooltip | 41 |
| insufficient_trials | 5 |
| unmeasured | 12 |
| measured | 132 |
| closed | 6 |
| not_measured | 106 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92142 | Rot Lich (an ungrouped ally gets no Replenishment) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92143 | Brood Marks (the sixth Venom Fang leaves 5 marks) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92144 | Exposed Flesh (the aura lasts 20 s: held at 19.2 s and gone by 20.7 s) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 300664 | Acute Senses 300664 (Agility +5%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300665 | Acute Senses 300665 (Agility +10%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300678 | Shadra's Seance (Facemelter lasts 21000 ms: expiry pair) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 300680 | Cover (Harden clears Exposed Flesh) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300682 | Venomagus rank 1 (Blight Venom damage +20%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300685 | Advisor's Perfidy (Shadra's Balm heal bonus scaling +20%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300855 | Envenomed Weapons (jet damage at 20000 spell power: 0.1 per point) | 6 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300959 | Fungal Link (Mycosis threat with the passive) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300974 | Charmed Plating (spell hit chance taken -2%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301364 | Venomagus rank 2 (Blight Venom damage +40%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500219 | Cycle of Decay (Spore ticks critically strike under forced spell crit) | 5 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500230 | Bile Eruption | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 502895 | Spindlebind (Nature damage at 5000 spell power) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502903 | Venom Fang (applies a Brood Mark with Widow's Kiss known) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502911 | Nerubian Sting (the DoT stacks 3 times: the fourth cast leaves 3 stacks) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502947 | Shadra's Prayer (the heal over time lasts 24 sec: held at 22.2 s, gone at 25.8 s) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502957 | Mending Mist (the delayed heal at 20000 healing power: [7290, 7294]) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502973 | Shadra's Balm (the heal over time lasts 21 sec: held at 19.8 s, gone at 22.2 s) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502981 | Green Salve (the seek heal picks the lowest-health other ally) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503160 | Venomtip Poison (the attack speed debuff lasts 15 s: held at 14 s and gone by 15.5 s) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503172 | Claw Strike (needs the Beetle Form aura) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503799 | One Man's Poison... (a Rotfang cast that consumed a Brood Mark leaves one for a Widowmaker 25% of the time) | 3 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 |
| 503812 | Shadra's Gift (lasts 12 s: held at 11.7 s and gone by 12.6 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503850 | Fury of Shadra (Venom Bolt damage on a target at 30% health) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 503851 | Contagion (a periodic tick bursts 30% of the time) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503852 | Lethality (no bonus on a target without a Disease) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503854 | Potency (the target is critically struck 3 points more often by Venom Fang, pooled) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 503856 | Avatar of Shadra (a Serpent's Fang heal on a cursed ally, here the caster, adds 25 percent of its healing) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503907 | Disciple of Shadra (control: the snare stays when the passive is not learned) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503918 | Ritualistic (Green Salve refunds 20% of base mana: 304 of 1520) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503919 | Necessary Preparations (572059 lasts 20000 ms from its last application) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503923 | Serpent Lord's Ring (control: Shadra's Prayer keeps its cost) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503930 | Captivation (Mycosis damage per Fungal Growth stack 20% -> 25%, 10 stacks) | 4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 503960 | Enduring Exoskeleton (a strike 1050 ms after a proc is answered: procs on all 5 strikes) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503970 | Fang Blessing 503970 (critical strike chance +3%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 503976 | Mamba Mentality (the speed aura lasts 3 s: held 2.9 s and gone by 3.2 s after a critical Venom Fang) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504322 | Black Widow (the lurker 62 yd away still sees the Skulking caster: the reduction is bounded) | 9 | 0 | 1 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 |
| 504326 | Master of Venoms (Blight Venom lasts 9000 ms instead of 6000: expiry pair) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504335 | Web Wrap (the stun lasts 5000 ms: held at 4.8 s and gone by 5.3 s) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504339 | Occultist (Serpent's Fang gives back a spent usable Alkahest charge) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504342 | Alkahest | 15 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 504344 | Fungal Assailant (Fungarian strike reads the tooltip base at reference stats) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504347 | Toxic Stride (the blessing lasts 15000 ms: expiry pair) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504348 | Shadra's Presence (100 yd radius: grouped ally at 101 yd inside, at 105 yd outside) | 14 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 504352 | Shadra's Aid (the aura lasts 15 sec: held at 13.9 s, gone at 16.1 s) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504355 | From Death Comes Life (Decay cooldown modified once) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504356 | Mycelial Synchronization (Emerald Veil absorbs 10% more per stack: 3 stacks, 394 -> 512) | 5 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 2 | 0 | 0 |
| 504361 | Septic Trauma (Wilt absent 18520 ms after a critical Serpent's Fang) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504375 | Deadly Neurotoxins (critical Venom Fang extends Rotfang 40% of the time) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504393 | Natural Weapons (Venomtip Poison 803195 critical strike chance +10) | 4 | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 10 | 0 | 0 |
| 504400 | Pendo's Charm (+15% Rage from damage dealt) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504402 | Wicked Barbs (Wicked Poison lasts 6 s: held at 5.6 s and gone by 6.5 s) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504406 | Chitinous Spikes (a forced strike returns 5% of the damage taken) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504407 | Drown In Poison (one Venomtip Poison cast deals one hit) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504543 | Mushroom (the From Life Comes Death kill Mushroom explodes 2 s after it spawns) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504704 | Deadly Kiss (Widow's Kiss critical damage +50% on a Poisoned target) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504705 | Widow's Kiss (applies a Brood Mark) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504706 | Tunneler (one hit at 5000 spell power) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504736 | Venom Weaving (gone after the second of the next two Alkahests) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504798 | Vizier Form (the passive teaches Vizier Form 800912) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504799 | Tranquil Essence (healing threat -10%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504837 | Poison for Everyone! (Venomtip Poison costs 10 Rage less) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504855 | From Life Comes Death (a kill 1050 ms after a Mushroom is answered: two Mushrooms) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504867 | Sepsis Bloom (the disorient lasts 6000 ms) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504898 | Fang Blessing 504898 (critical strike chance +6%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 505203 | Shadra's Vigil (the next 5 periodic heals: still on after the fourth, gone after the fifth) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505204 | Tranquil Essence (healing threat -20%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520153 | Blight Antidote (dispels 2 of 3 curses) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520307 | Venomwing Form (can only be used outdoors) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520681 | Prayer Beads | 6 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520848 | Prayer Beads (resurrects with 820 health and 1030 mana out of combat, refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 552783 | Serpent's Fang (the heal reaches 5 of 7 eligible allies near the target) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560188 | Hallucinogenic Venom (50% of the mana regeneration continues) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560194 | Serpent's Embrace 560194 (Serpent's Fang at 100000 spell power) | 3 | 0 | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560195 | Fangbinder (Serpent's Fang can no longer miss, pooled) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560200 | Cycle of Rebirth (control: Shadra's Prayer keeps its cost under the aura) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560247 | Locust Swarm (the first Locust tick leeches 2074.6 at 20000 spell power) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560248 | Impale (the line reaches 15 yd) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560264 | Deadly Sting (Hivebreak deals 50% more damage inside the window) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560266 | Potent Expulsion (Expulsion periodic damage +20%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560282 | Blightcap Ingestion (poison resist +30 points) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561349 | Serpent's Embrace 561349 (Serpent's Fang at 100000 spell power) | 3 | 0 | 8 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570123 | Mantid Descent (the slow fall lasts 30000 ms: expiry pair) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570208 | Miasma (with Lethargy 573307 a Miasma tick applies Lethargy 804979 to the dummy) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570336 | Shadra's Gift (haste rating at Intellect 393: +78) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572038 | Hivebreak (forced critical hit at +20000 attack power: [6868, 6914]) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572156 | Mycosis (the shield absorbs 1060 healing on an enemy player at spell power 200) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572304 | Myotoxin (a further enrage effect is removed every 4000 ms) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572869 | Spore (the Mushroom drops 10 s after Spore lands) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572901 | Facemelter (Requires Spider Form: a cast outside Spider Form must be refused, one in it goes through) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573063 | Carapace Crash (the slam strikes enemies inside 8 yd and not beyond) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573307 | Lethargy (a Wilt tick with Lethargy learned leaves no Sporelord 804990 on the caster) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573334 | Venom Bolt (with Blightcap Ingestion three hits leave Blightcaps at its 2-stack cap) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573342 | Widowmaker (Requires Spider Form: a cast outside Spider Form must be refused, one in it goes through) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574353 | Virulent Opening (Facemelter tick, enemy at 60% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574354 | Vulnerability (Venom Fang crits on a Vulnerable target deal 10% more) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578310 | Alkahest (2 charges, 12 sec recharge from the end of the first cast) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578320 | Relentless (Energy regeneration +20%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 620072 | Wilt (six ticks of the rank value) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 630868 | Rejuvenating Venom (the heal reaches 30 yd around the target) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 1 | 0 | 0 |
| 630872 | Remove Venoms (usable in Beetle Form) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 630900 | Venomous Bite (Brood Marks stack 7 times: eight Venom Fangs leave 7 marks) | 2 | 0 | 0 | 0 | 0 | 4 | 0 | 0 | 2 | 0 | 0 |
| 630932 | Tunneler (the Spindlebind button is the 2-charge Spindlebind) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 630934 | Corrosive Bile (Corrosive Bite lasts 15000 ms after Facemelter: expiry pair) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680312 | Greater Spider Pheromones (lasts 1800000 ms: expiry pair) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680763 | Blightfang (Mushroom damage at spell power 20000: [2799, 2844]) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680767 | Toxic Communion (an ally 33 yd away loses Shadra's Balm at its normal end: not extended) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680768 | Sage (Alkahest spreads Shadra's Balm to a nearby ally) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680794 | Venomizer | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680797 | Good Venom (Rejuvenating Venom heals two allies instead of one) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680800 | Shadra's Vigil (a Serpent's Fang heal puts Shadra's Vigil on the ally) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 680871 | Nature Against Nature (Widowmaker damage +8% per Nerubian Sting stack, 3 stacks) | 5 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 0 | 0 |
| 681047 | Ritual Healing (a Necromancer ally regains 4 Runic Power: 40 internal) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681048 | Spirit of the Jungle | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681052 | Versatile and Deadly rank 1 (Beetle Form damage taken -3% more) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681054 | Fungal Allies (Fungal Assailant summons 3 Fungarians instead of 1) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681056 | Mycelial Ring (cast in Vizier Form: a ring tick deals 25 to the dummy) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681057 | Limb Decayer (control: Shadra's Prayer keeps its cost) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681059 | Venom Fanatic (Serpent's Fang strikes 2 additional nearby enemies) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681315 | The Antidote (Rejuvenating Venom ticks every 1400 ms instead of 2000) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681320 | Sublime Extraction (control: Shadra's Prayer keeps its cost after the Green Salve) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681443 | Shadra's Boon (group stack cap with Nature Resistance 10596) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681492 | Versatile and Deadly rank 2 (Beetle Form damage taken -6% more) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704235 | Pinch (Weakening Venom 706000 reduces attack power by 234: aura amount read) | 8 | 0 | 0 | 0 | 1 | 1 | 0 | 2 | 0 | 0 | 0 |
| 704264 | Spider Lord (forced melee auto attacks in Beetle Form summon Scarabs) | 10 | 0 | 6 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 2 |
| 704347 | Slimy Stingers (the pool lasts 8 s: held at 7.6 s and gone by 8.5 s) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705876 | Beetle Poison (Wicked Poison stacks a second time) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705949 | Skin Shedder (control: Shadra's Prayer, not a shapeshift, keeps its cost) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705957 | Book of Shadra (Green Salve seeks another ally every 6 sec) | 8 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705959 | Toxic Expulsion (control: below the cap the slime strikes its target and both others) | 7 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705961 | Runed Carapace (the Shadow helper lasts 10 s: held at 9.5 s, gone by 10.9 s) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705962 | Genesis (melee haste +4%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705966 | Reinforced Shell (in Spider Form the caster's swings cannot be dodged) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705967 | Charm of Warding (the 15 stacks of a Molt heal 15% of maximum health) | 2 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705969 | Agitation (a dodged melee strike generates 3 Rage: 90 raw units for 3 strikes) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705970 | Magic Shell (hit rating 7 gains 3% of all primary attributes with Spirit +300) | 8 | 0 | 7 | 0 | 3 | 0 | 0 | 0 | 2 | 0 | 2 |
| 705973 | Chitinous Surge (Chitin Rush damage +15%: 331.7 at the reference stats) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705975 | Venomics (Debilitating Venom slow -40% becomes -52%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705980 | Alacrity (a ninth application leaves the buff at 8 stacks) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705982 | Wicked Poison (a critical Chitin Rush applies Wicked Poison) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705985 | Wicked Poison (the first tick of Wicked Poison deals 60 plus 7.6) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705991 | Unbreakable (twenty hits on 10 stacks reach 15 and stop there: the cap is 15) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705993 | Tome of Ahn'kahet (the free-cost window lasts 15000 ms: expiry pair) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705996 | Empowering Pheromones (Greater Spider Pheromones lasts 45 min: held at 41 min, gone at 49 min) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705998 | Slimy (a strike 3150 ms after a pool is answered: pools on all 5 strikes) | 12 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705999 | Reconstructive Carapace (Carapace Regeneration drains 7 Rage a tick instead of 10) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706000 | Pinch (Weakening Venom 706000 damage at spell power 20000: [2558, 2561]) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706001 | Slimy Stingers (a Carapace Crash makes a Beetle Slime pool under each enemy struck) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706002 | Reinforced Exoskeleton (maximum health +3%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706006 | Vile Fury (spell chance to hit +2) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706007 | A Pit of Snakes (Serpent's Fang hits with the full 3-stack buff 145 percent of those without) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706009 | Bountiful Gifts rank 1 (Green Salve seek heal +10%) | 5 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706010 | Bountiful Gifts rank 2 (Green Salve seek heal +20%) | 5 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706012 | Wilting Away (only one additional enemy is struck) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706014 | Widow's Watch (control: without the talent a Balm ally resists no more often) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706015 | Venom Glands (healing on a Poisoned ally above 35% health) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706016 | Worship (the buff lasts 5 sec: held at 4.7 s, gone by 5.8 s) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706018 | Serpent Lord's Ritual (six forced heals extend the Amulet 5 s each and cap it at 15 s: present 16.6 s and gone 17.6 s after the sixth cast) | 7 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706021 | Mycelial Replenishment (periodic critical heals copy 20% of the heal) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 706023 | Intoxicating Venoms (Blight Venom: Mycosis lengthens Spore by 4000 ms) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706025 | Acid Bolt 706025 (Venom Bolt critical strike chance +2%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706026 | Bugging (damage +30% while in Skulk) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706027 | Venomancy Expert (Chitin Rush Rage cost 150 -> 142) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706030 | Infestation (a forced Wilt tick cuts 20% of the remaining Fungal Assailant cooldown) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706032 | Rot Lich 706032 (control: Shadra's Prayer keeps its cost after the cast) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706033 | Glory To Shadra! (Nerubian Sting 502911 critical strike chance +10) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706035 | Surprise Strategy (critical Venom Fangs trigger Surprise Strategy 15% of the time) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706036 | Vile Fangs | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706038 | Withered (100000 spell power: the scaling term grows 15%) | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706209 | Rotpriest (spell critical damage +100%) | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706211 | Spiritual Healing (spell critical strike rating gains 20% of Intellect 93: 18) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706270 | Blistering Fangs (4 Brood Marks consumed) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706271 | Death Spray (a tick 2100 ms after a proc is answered: two casts of 706272 by 5500 ms) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 706370 | Rotting Away (15% chance per Wilt tick to strike again) | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706455 | Fungic (a third application leaves the damage over time at 2 stacks) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706477 | Lifemender (Serpent's Fang heals up to 10 allies instead of 5) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706937 | Shadra's Gift rank 1 (spell pushback reduced by 35%, game time) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706938 | Viridian Renewal (the next Emerald Veil after an Alkahest heal is instant) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706940 | Weaver Form (the passive teaches Weaver Form 804980) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706942 | Protraction (spore lasts 24000 ms instead of 21000) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706945 | Melioration (a Serpent's Fang cast gives back a spent Alkahest charge) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706955 | Enchanted Chitin rank 1 (mail armor contribution +25%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 706956 | Prophetic Speaker (Decay applies Wilt to 10 enemies instead of 5) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706962 | Withering Venom | 25 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 7 | 0 | 8 |
| 707090 | Withering Venom (the poison lasts 21000 ms: expiry pair) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707224 | Venoxis Rage (a Mycosis enrage raises the Fungarian strike by 30%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707233 | Suffocating Coils (a periodic tick launches Suffocating Coil 8% of the time) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707234 | Suffocating Coil (the dropped Mushroom explodes 2 s after it spawns) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707320 | Poisonous (spell damage +30% of attack power: +71 at 238 attack power) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707382 | Essence of Decay (control: a Widow's Kiss that is not critical applies 1) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707563 | Playing With Poison (healing done +3%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707574 | Venomcult Scrolls (the seeking heal at the end of the duration is 1.5 times larger) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707620 | Protogenesis (the stack-cap consumption cuts the Expulsion cooldown by 3000 ms) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707668 | Brood Lord (the Spiderlings last 8 s: held at 7.2 s and gone by 8.8 s) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707689 | Toxic Pheromones | 8 | 0 | 0 | 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707692 | Toxic Pheromones (+62 spell power on the ally) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707726 | Soothing Venoms rank 1 (Shadra's Prayer critical heal bonus +25% -> x1.083333) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707868 | Shadra's Gift rank 2 (spell pushback reduced by 70%, game time) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707869 | Soothing Venoms rank 2 (Shadra's Prayer critical heal bonus +50% -> x1.166667) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707870 | Acid Bolt 707870 (Venom Bolt critical strike chance +4%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707871 | Protraction (spore lasts 27000 ms instead of 21000) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707872 | Enchanted Chitin rank 2 (mail armor contribution +50%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707873 | Reinforced Exoskeleton rank 2 (maximum health +6%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707874 | Vile Fury rank 2 (control: the cost of Chitin Rush is unchanged) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712459 | Greater Toxic Pheromones (+62 spell power on the ally) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712480 | Acid Bolt 712480 (Venom Bolt critical strike chance +6%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800841 | Spider Form (immune to polymorph) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800843 | Skulk (next Widow's Kiss +300% damage) | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800848 | Skitter (the use window lasts 10000 ms: expiry pair) | 10 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800861 | Cycle of Decay (Venom Bolt finished at 1480 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800869 | Venom Bolt | 7 | 0 | 0 | 11 | 0 | 0 | 1 | 0 | 7 | 0 | 0 |
| 800870 | Shadra's Prayer | 17 | 0 | 0 | 10 | 21 | 0 | 0 | 0 | 3 | 0 | 10 |
| 800871 | Facemelter | 16 | 0 | 0 | 0 | 41 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800878 | Ambush Predator (each 1 sec tick under Skulk cuts the Burrow cooldown by 1000 ms) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800880 | Venom Fang | 18 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| 800882 | Nerubian Sting | 28 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 4 | 0 | 0 |
| 800887 | Spindlebind | 15 | 0 | 7 | 0 | 0 | 0 | 1 | 0 | 6 | 0 | 0 |
| 800892 | Harden (each removed stack heals 1% of maximum health: 15 stacks, 15%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800894 | Fury of Anub'Rekhan | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800895 | Catalyst (a tick energizes 5 Rage) | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800899 | Mending Mist | 34 | 0 | 0 | 8 | 33 | 0 | 0 | 0 | 14 | 0 | 0 |
| 800901 | Shadra's Balm | 23 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 1 | 0 | 8 |
| 800902 | Green Salve | 30 | 0 | 0 | 18 | 1 | 0 | 0 | 0 | 0 | 0 | 9 |
| 800905 | Antivenom (cures 1 poison effect) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800910 | Decay (applies Wilt to 5 of 12 enemies at the target location) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800912 | Vizier Form (a periodic heal grants Replenishment 20% of the time) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800914 | Serpent Lord's Amulet (the aura lasts 15 sec: held at 13.9 s, gone at 16.1 s) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800921 | Parasite (a recast after the exit is refused by the cooldown) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 800926 | Emerald Veil | 10 | 0 | 2 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 6 |
| 800946 | Serpent's Fang | 22 | 0 | 0 | 9 | 8 | 0 | 1 | 0 | 2 | 0 | 0 |
| 801152 | Emerald Veil (damage absorbed at spell power 5000: 5144) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803177 | Spider Pheromones | 18 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803183 | Beetle Form (maximum health +500% of Intellect plus Agility) | 12 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803193 | Hivebreak | 24 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803195 | Venomtip Poison | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803196 | Barbed Stinger (the rip damage rises with the time the stinger was left in) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803197 | Regrow Exoskeleton (the aura lasts 5 s without stacks: expiry pair) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803198 | Claw Strike | 37 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803199 | Carapace Crash | 27 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803210 | Regenerative Properties (the reduction returns once the shattered state ends) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 803212 | Sea Serpent Form (water breathing prevents the breath timer underwater) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803525 | Brood Trap (control: spell power 3000 without a Venom Fang leaves the root) | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803570 | Chitin Rush | 15 | 0 | 5 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 |
| 803644 | Chitin Rush (threat per damage at least the spell_threat multiplier) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803650 | Spider Pheromones rank 6 (the aura on the ally lasts 30 minutes) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803651 | Beetle Pheromones | 25 | 0 | 0 | 5 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803655 | Beetle Pheromones (does not stack with Greater Beetle Pheromones 803657: melee damage read) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803657 | Greater Beetle Pheromones (does not stack with Beetle Pheromones 803655: melee damage read) | 14 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804342 | Prowler (rating at Intellect 393) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804687 | Venom Shield (periodic Magic damage ticks are 5 percent lower) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804961 | Widowmaker | 18 | 0 | 0 | 1 | 45 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804962 | Celerity (the speed aura lasts 10 s: held at 9.4 s and gone by 10.5 s) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804963 | Lifeblood (spell pushback reduced by 20%, game time) | 15 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 804964 | Noxious Empowerment (damage dealt +20%) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804968 | Hive Instinct (generates 100 Rage) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 804969 | Virulent Resonance (melee hit chance +5) | 7 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 |
| 804970 | Arachnophobia (horrifies a nearby enemy) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 804975 | Boding Dread 804975 (Widow's Kiss Shadow damage +3%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804977 | Rotfang | 18 | 0 | 0 | 0 | 46 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804978 | Shadra's Lair (an enemy inside the Lair still targets the caster inside it) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804980 | Weaver Form (periodic damage restores 5% base mana 15% of the time) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804982 | Wilt | 9 | 0 | 0 | 12 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804983 | Spore | 10 | 0 | 0 | 15 | 14 | 0 | 1 | 0 | 4 | 0 | 0 |
| 804984 | Venom Saturation (Wilt tick on a target below 50% health) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804986 | Mycosis | 21 | 0 | 0 | 8 | 8 | 0 | 1 | 0 | 3 | 0 | 16 |
| 804987 | Fungal Growth (an eleventh application leaves the buff at 10 stacks) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804989 | Sporelord (three Mushrooms: three detonation hits on the dummy) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804993 | Empowered Exoskeleton (Chitin Rush charges 5 yd farther) | 4 | 0 | 4 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805093 | Cunning (Chitin Rush critical hits deal 5% more: the critical bonus +10%) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805094 | Expulsion | 50 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 10 | 0 | 10 |
| 805096 | Nullifying Toxin (the Arcane lockout is gone 3200 ms after the interrupt) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805097 | Vile Sting (the taunt lasts 3 s: held at 2.8 s and gone by 3.25 s) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805102 | Molt (the speed aura lasts 8 s: expiry pair) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805103 | Reformed (clearing 10 Exposed Flesh stacks heals) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805104 | Serpent Lord (Facemelter ticks just inside 10 yd: no bonus) | 11 | 0 | 2 | 2 | 4 | 0 | 0 | 0 | 1 | 0 | 4 |
| 805140 | Cunning of the Nerub'ar (Nerubian Sting stacks 4 times in Spider Form) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805141 | Wasp Form (the cast is refused in combat) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805238 | Mycelial Ring (the end heal reaches 15 of 17 allies inside the ring) | 12 | 0 | 0 | 0 | 2 | 17 | 0 | 0 | 4 | 0 | 2 |
| 805517 | Widowmaker rank 6 (Requires Spider Form: refused with ONLY_SHAPESHIFT in Beetle Form, works in Spider Form) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805568 | Spawn | 10 | 0 | 0 | 5 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805731 | Debilitating Venom (a second Venom is accepted with one active) | 7 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805775 | Adrenal Venom (a fourth application leaves the haste at 3 stacks) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805776 | Blight Venom (the poison 805896 lasts 6 s: held at 5.6 s, gone at 6.5 s) | 10 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805777 | Nullifying Venom (the casting speed debuff lasts 8 s) | 9 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805778 | Weakening Venom (the helper 706000 lowers an enemy's attack power by 234) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805884 | Extraction (a critical Balm tick restores 5% of the missing mana) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805895 | Debilitating Venom (the slow lasts 8000 ms) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805900 | Envenom (control: Mycosis cast time unchanged at 3000 ms) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 12 | 0 | 0 |
| 805931 | Carapace Regeneration (Physical damage taken -4%) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 805933 | Black Widow (Noxious Empowerment cooldown left, enemy at 60% health) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806154 | Burrow (the burrowed caster cannot cast) | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806449 | Mycelial Healing (a ninth application leaves the buff at 8 stacks) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806602 | Acidfang (the eleventh critical strike leaves 10 stacks) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806603 | Acidfang (a periodic tick grants a stack of Acidfang 40% of the time) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 2 |
| 807243 | Corrosive Toxin (the end of Withering Venom adds the 807342 base plus 0.725 of shadow spell power at 20000, owner O-20) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807598 | Expulsion (attack power in Beetle Form while the poison ticks) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807600 | Widow's Kiss (the haste aura lasts 4 s: held at 3.6 s and gone by 4.4 s) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807601 | Rotting Sores (Rotfang ticks every 3000 ms without the talent) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807605 | Rotfang (Requires Spider Form: a cast outside Spider Form must be refused, one in it goes through) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807610 | Caustic (Noxious Empowerment cooldown 180 s shortened by 60 s) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807675 | Spawn (refused inside an arena) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807759 | Lure (the cast keeps Skulk) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| 807920 | Boding Dread 807920 (Widow's Kiss Shadow damage +6%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808082 | Chrysalis (13 direct attacks after it matures: 12 heals) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 1257670 | Replenishment (granted by Rot Lich 92142, each tick restores 5% of maximum mana) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 117 | 0 | 53 | 0 | 48 | 40 | 0 | 0 | 53 | 0 | 0 |
| P2 | 24 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 12 | 2 | 0 |
| P3 | 4 | 0 | 0 | 0 | 6 | 0 | 0 | 1 | 0 | 0 | 0 |
| P4 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 72 | 0 | 0 | 0 | 0 | 3 | 0 |
| P6 | 0 | 0 | 0 | 0 | 35 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `502939 effect_value e0 #1`
- `502940 effect_value e0 #1`
- `502941 effect_value e0 #1`
- `502942 effect_value e0 #1`
- `502943 effect_value e0 #1`
- `502944 effect_value e0 #1`
- `502945 effect_value e0 #1`
- `502946 effect_value e0 #1`
- `502947 effect_value e0 #1`
- `502968 effect_value e0 #0`
- `502969 effect_value e0 #0`
- `502970 effect_value e0 #0`
- `502971 effect_value e0 #0`
- `502972 effect_value e0 #0`
- `502973 effect_value e0 #0`
- `502974 effect_value e1 #2`
- `502975 effect_value e1 #2`
- `502976 effect_value e1 #1`
- `502977 effect_value e1 #1`
- `502978 effect_value e1 #1`
- `502979 effect_value e1 #1`
- `502980 effect_value e1 #1`
- `502981 effect_value e1 #1`
- `504736 effect_value 504737e1 #0`
- `560264 effect_value 560265e0 #2`
- `570206 effect_value e0 #0`
- `572150 effect_value 804971e1 #3`
- `572150 effect_value e1 #1`
- `572151 effect_value 804971e1 #3`
- `572151 effect_value e1 #1`
- `572153 effect_value 804971e1 #3`
- `572153 effect_value e1 #1`
- `572154 effect_value 804971e1 #3`
- `572154 effect_value e1 #1`
- `572155 effect_value 804971e1 #3`
- `572155 effect_value e1 #1`
- `572156 effect_value 804971e1 #3`
- `572156 effect_value e1 #1`
- `573355 effect_value 804971e1 #3`
- `573355 effect_value e1 #1`
- `630934 effect_value 631226e0 #1`
- `680800 effect_value 505203e0 #0`
- `704264 effect_value 805139e2 #0`
- `704264 effect_value e0 #1`
- `705966 effect_value e0 #0`
- `705970 effect_value e0 #0`
- `705970 effect_value e1 #1`
- `705993 effect_value 504341e0 #2`
- `706016 effect_value 706017e0 #0`
- `706021 effect_value e0 #0`
- `706021 effect_value e2 #3`
- `706035 effect_value 504211e0 #1`
- `706271 effect_value 706272e1 #2`
- `706962 effect_value e0 #0`
- `707084 effect_value e0 #0`
- `707085 effect_value e0 #0`
- `707086 effect_value e0 #0`
- `707087 effect_value e0 #0`
- `707088 effect_value e0 #0`
- `707089 effect_value e0 #0`
- `707090 effect_value e0 #0`
- `707233 effect_value 707234e1 #1`
- `800841 effect_value e0 #0`
- `800843 effect_value 800906e0 #0`
- `800870 effect_value e0 #1`
- `800901 effect_value e0 #0`
- `800902 effect_value e1 #2`
- `800926 effect_value e1 #1`
- `800939 effect_value e1 #1`
- `800959 effect_value e1 #1`
- `801110 effect_value e1 #1`
- `801115 effect_value e1 #1`
- `801152 effect_value e1 #1`
- `803183 effect_value 803216e2 #0`
- `803196 effect_value 805095e1 #1`
- `803197 effect_value 805095e1 #2`
- `803210 effect_value e1 #0`
- `804962 effect_value e0 #0`
- `804986 effect_value 804971e1 #3`
- `804986 effect_value e1 #1`
- `804987 effect_value 804971e0 #1`
- `805094 effect_value 805095e1 #1`
- `805104 effect_value 800293e0 #0`
- `805104 effect_value 800293e1 #2`
- `805104 effect_value e0 #1`
- `805104 effect_value e2 #3`
- `805140 effect_value 800389e1 #1`
- `805140 effect_value 800389e2 #0`
- `805238 effect_value 681291e0 #2`
- `805238 effect_value e0 #0`
- `805931 effect_value e0 #0`
- `805931 effect_value e2 #3`
- `806449 effect_value 806454e0 #0`
- `806603 effect_value 806602e0 #3`
- `806603 effect_value 806602e1 #4`
- `807591 effect_value 805095e1 #1`
- `807592 effect_value 805095e1 #1`
- `807593 effect_value 805095e1 #1`
- `807594 effect_value 805095e1 #1`
- `807595 effect_value 805095e1 #1`
- `807596 effect_value 805095e1 #1`
- `807597 effect_value 805095e1 #1`
- `807598 effect_value 805095e1 #1`
- `807599 effect_value 805095e1 #1`
- `808082 effect_value e0 #1`
- `92144 effect_value 805095e0 #2`
