# Class conformance: Witch Doctor (class 13)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/generated/witch_doctor-all/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-062d247d-c961ca4b40b80f9a/.cache/conformance/rerun/tinker-class-end-2/verify-all`
- Build judged: commit 12b87936af97, worldserver sha256 5b9dbc0bf5b6c5ee6d93ca4bde2e5f353e0d72b9aa1f094e017f7b4096347a03
- Scenarios: 2323 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 1827 |
| tolerated | 12 |
| alert | 71 |
| unreadable | 266 |
| unmodelled | 403 |
| ambiguous_tooltip | 28 |
| insufficient_trials | 0 |
| unmeasured | 16 |
| measured | 225 |
| closed | 2 |
| not_measured | 106 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 674 | Dual Wield | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92084 | Puppeteer's Threads (the released hit is 15% of the hit that fed the Threads) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92085 | Cauldron Brewer (Mixologist: a third Ingredient replaces the first) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92086 | Shadowhunter (allows Auto Shot with a ranged weapon) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300660 | Disciple of Sseratus (Hexbreak dispels one more nearby ally) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 5 | 0 | 0 |
| 300662 | Shadow Enchantments (Misery deals 25% more: 3 ticks of about 153) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300663 | Will of the Serpent (Hexfire crit share against a Jinxed dummy, pooled) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 4 | 0 | 0 |
| 300871 | Strength of Da Loa (a Spirit restores mana 50% more often: four energizes by 9.3 sec, five by 9.9 sec) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301175 | Spirit Out Of The Bottle (a Bottle in the Mojo Beam channel heals more allies) | 9 | 0 | 1 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 301297 | Blatant Curse (Shrinking Jinx costs 25% less mana) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 301361 | Shadow Enchantments (the Lethargy Jinx slow is half again as strong) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500015 | Shadow Puppets | 50 | 0 | 0 | 20 | 11 | 0 | 0 | 0 | 0 | 0 | 20 |
| 500053 | Tiki Splash (with the talent known, Spirit in a Bottle becomes Tiki Splash only once Base: Beast Blood is active) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500472 | Mojo: Jungle Thistle (the Potion Toss cooldown is reset) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500478 | Tiki Splash (a Spirit in a Bottle modifier, Disciple of Sseratus, raises its heals) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500947 | Slither (the caster takes a model of the Snake 2914) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 500950 | Mojo Beam | 39 | 0 | 3 | 7 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500952 | Amphibimorph (a frog dummy stops attacking the caster) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500957 | Healing Ward (each pulse heals for the stated amount) | 8 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500960 | Serpent Ward (the unselected engaged enemy draws no spit) | 5 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500961 | Spirit Idol (the mana pulse reaches a grouped ally 0.5 yd inside its 30 yd edge, not one 0.5 yd beyond) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500962 | Base: Crystal Water (the shield lasts 5 sec) | 12 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501087 | Shadow Puppets (the Spirit it collects stacks 5 times) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501117 | Mojo Beam (a Potion Toss cast during the channel spends 20% more mana) | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501134 | Umbral Glaive (the refreshed Hex of Malice is still on the target after its own 24 sec) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501136 | Mirage (the threat on the dummy falls again within the second second: lower at 2500 ms than at 1500 ms) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501146 | Shadowflare (602 + 35% of 20000 spell power + 10% of 47 ranged attack power) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501181 | Bad Juju (a Marked enemy receives 20% less healing) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501205 | Loa's Brew (a Brew at a new target heals the previous target for half) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501212 | Spirit in a Bottle (an enemy 0.5 yd beyond 5 yd of the healed caster is not struck) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503608 | Juju Injection (Agility +5%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503609 | Juju Injection rank 2 (Agility +10%) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503696 | Mojo Addiction (maximum mana +5%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503707 | Darkspear Traditionalist (a periodic Hex of Malice tick collects a Spirit 20% of the time) | 12 | 0 | 1 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 503712 | Spirit Volley (each Volley hit deals the stated Shadow damage at level 60) | 18 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503714 | Eye of Kimbul (damage dealt to a target with 5 Eyes +5%) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503727 | Spiritual Devotee (collecting a Spirit restores 3% of maximum mana) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503742 | Chosen One (additional Mimic Ward) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503748 | Potent Mixes (threat generated without the talent, two equal hits) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503750 | Rage Brew (a Ranger ally regains half of its maximum Focus) | 11 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503774 | Spirit Warden (the buff lasts 60 sec after an Idol) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504424 | Spice: Earthroot (Jungle Shrooms Cauldron healing +30%) | 2 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 16 | 0 | 0 |
| 504426 | Sen'jin's Swiftness (Mirage recast accepted after its cooldown is cut by 60 sec) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 504459 | Spirit Walker (Vol'jin's Vigil damage taken -27.5% against -25%) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504462 | Voodoo Mind (Shadow Puppets has ended at 4650 ms with 5 Spirits) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504465 | Vol'jin's Vigil (lasts 10 sec) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 504608 | Hex of Malice (a periodic tick deals 159 Shadow damage: 1272 over 24 sec) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504636 | Spirit Walker (Swift Idol movement speed +20% stronger) | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504759 | Serene Idol (pushback reduction 30%, game time) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504774 | Sen'jin's Wisdom (Mirage is still on at 38 sec and gone by 41 sec) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504840 | Cleansing Idol (removes 1 poison effect every 3 sec) | 11 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504888 | Potent Mixes (threat generated without the talent, two equal hits) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504889 | Mojo Addiction (maximum mana +10%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505339 | Shadow Effigy (the field reaches an enemy player 0.5 yd inside its 30 yd edge, not one 0.5 yd beyond) | 9 | 0 | 0 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 506634 | Hexing Effigy (the next enemy that casts at the caster is frogged) | 10 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 506635 | Graven Effigy (the field reaches an enemy player 0.5 yd inside its 20 yd edge, not one 0.5 yd beyond) | 6 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 507082 | Dark Idol (a grouped ally beyond 30 yd does not gain the aura) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 507084 | Jungle Idol (a grouped ally beyond 30 yd does not gain the aura) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 525377 | Dark Loa's Incantation (the Hex of Malice curse deals damage every 3 sec) | 11 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 536213 | Natural Alchemist (Alchemy skill +15) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560278 | It's Da Voodoo (Shadowflare deals 25% more) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560280 | Spirit Healer (healing power rises by 40% of Spirit) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560294 | Spirit Wuju | 12 | 0 | 0 | 4 | 5 | 0 | 0 | 0 | 0 | 0 | 8 |
| 560544 | Sen'jin's Presence (a Potion Toss also gives the shorter Brew) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 560545 | Dark Loa's Blessing (control: Shadow Puppets every 750 ms) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560748 | Frenzied Spirits (critical damage +5% per Spirit consumed: two Spirits, 1.0333) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 4 |
| 561069 | Mixologist (teaches Ingredient: Fish Oil) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561072 | Potion Boss (the Frog Bones potion shield is 20% stronger: 388 then 465) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| 561142 | Spirit Wuju (one Wuju at a time: the new Spirit Wuju is active) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 562719 | Spirit Glaive (with Agility raised the live cast has ended 1400 ms in, without it it still runs) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567736 | Splash Potion (a splash heals 206 to 228 plus 0.224494 of the healing power and 0.08 of Spirit, Spirit raised to 5259) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572383 | Reclamation (Spirit adds 4% movement speed with 707335) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572415 | Concoct Rejuvenating Mojo (the mojo restores 1200 health when used) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572747 | Concoct Rejuvenating Mojo | 4 | 0 | 1 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572870 | Blessing of Hir'eek (Hexbreak removes two curses instead of one) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572871 | Presence of the Loa | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 573026 | Hexfire (the hit deals 469.5 to 516.5 Fire damage with the reference Spirit) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573435 | Potion Toss (the potion follows the active Ingredient) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 575025 | Rite of the Loa (one cast places the Spirit Idol 50106 held on an action button, with the Ward, Effigy and Idol) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578295 | Touch of the Spirits (the debuffed enemy takes 3% more damage) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 578344 | Resourceful Wuju (a real cast spends 5% less mana) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 583092 | Spiritual Recall (destroyed Ward, Idol and Effigy restore 50% of the mana each cost) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 602220 | Death Draught (an enemy meleeing the drinker stops attacking it) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 674303 | Sentry Ward (a stealthed enemy 3 yd away becomes detectable) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680872 | Greater Spirit Wuju (replaces the Resourceful Wuju already on the caster) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| 680882 | Village Wisdom (Reclamation damage +20%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 681007 | Fool's Play (the copy casts the target's spell back at it) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681199 | Sen'jin's Apprentice (spell power rises by 25% of Agility) | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681222 | Call of Sseratus (a Serpent Ward cost modifier, Seeker, makes it affordable at 380 mana) | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681242 | Umbral Glaive (a ranged critical strike rating makes three of three ranged hits ready the glaive) | 8 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681465 | Jinx of Decay (control: the Lethargy Jinx alone leaves periodic healing received unchanged) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 3 | 0 | 0 |
| 704495 | Hexplosion (the critical hit shortens the next casts: 20% haste) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704497 | Soul Marionette (the explosion stuns for 4 sec) | 24 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704500 | Hexfire Adept (the Serpent Ward stands beneath the target) | 15 | 1 | 1 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704503 | Malignant (Bad Juju damage spreads Hex of Malice to one nearby enemy) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704505 | Prolonged Malice (Malefic Wrath beyond the extended range) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 66 | 0 | 0 |
| 704511 | Voodoo Spirits (Hexfire snaps Puppeteer's Threads and collects one Spirit) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 704512 | Brewmaster (the Loa's Brew cast has completed 2.8 sec after the start) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705840 | Ritual Hexing (Bad Juju without Hex of Malice) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705841 | Ritual Hexing (rank 2) (Bad Juju without Hex of Malice) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705843 | Loa Spirits (Reclamation casts an additional time, 5% per Spirit) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 705844 | Overflowing Juju (the next Bad Juju cooldown is 10 sec shorter: attempt 700 ms before its end) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705848 | Loa's Blessing (each random empowerment does what its tooltip states) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705850 | Mojo: Fish Bones (the Potion Toss cooldown is reset) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705851 | Mojo: Frog Shrooms (the Potion Toss cooldown is reset) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705856 | Fresh Ingredients (Jungle Shrooms Cauldron healing +15%) | 2 | 0 | 0 | 0 | 0 | 5 | 0 | 0 | 1 | 0 | 0 |
| 705859 | Jungle Booms (the Jungle Shrooms pulse heals 3 fewer targets: 5 of 8) | 4 | 0 | 0 | 0 | 1 | 5 | 0 | 0 | 1 | 0 | 0 |
| 705864 | Master Mixologist (Spirit in a Bottle can be cast while moving) | 7 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705870 | Base: Beast Blood (the whole 15% is paid by the end: the same total loss as without it) | 13 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705871 | Mojo Madness (a forced proc makes the next Malefic Wrath free) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705877 | Stranglethorn Style (Hexfire threat without the talent, two equal hits) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 705880 | Seeker (Spirit Link Idol, reached by the script-added mask, costs 20% less mana) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705894 | Soul Feeder (Spirit Eclipse +5% per active Spirit: five Spirits, 1.25) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705899 | Hastened (Stasis Ward cooldown 25% shorter) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705901 | Voodoo Unleashed (the Mimic Ward also casts Bad Juju) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705902 | Zalazane's Malice (Shrinking Jinx lasts 22 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705903 | Wizened (a real cast spends 3% less mana) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705904 | Wizened (Malefic Wrath spends 154 instead of 164 mana) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705906 | For Da Loa! (Mass Allcure cleanses party members within 30 yd) | 9 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705907 | Loa Communion (Veil of Darkness pulses deal 100% more) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705909 | One Armed Waltz (Big Bad Voodoo reduces the damage allies take by 25%) | 14 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 7 | 0 | 0 |
| 705910 | Voodoo Strings (the strikes deal 30% of the Bad Juju damage over 3 sec) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705911 | Spiritual Traditions (40% of the mana regeneration continues while casting) | 4 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705912 | Malicious Golems (a Shadow Puppet hit cuts the War Golem cooldown by 0.5 sec) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705916 | The Price of Power (Voice of Bwonsamdi raises Spirit by 100%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705917 | Hollow Spirit (Shadowflare damage puts the crit debuff on the target) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705921 | Alchemical Enhancement (spell cast time 5% shorter) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705922 | Dark Magic (Bad Juju cast done at 2060 ms) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 0 | 0 |
| 705925 | Berserking (one forced Hex tick: the ward haste lasts 15 sec) | 6 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705928 | Serpent's Guile (each tick deals 15% of the Arrow's damage) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705936 | Loa's Strength (Shadow damage +3%: Spirit Volley) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705937 | Loa's Strength (Agility +6%) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705939 | Serpent Handler (Call of Sseratus summons 2 more Serpent Wards: 6) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | 0 |
| 705942 | Voodoo Hunger (ten real stacks before every Malefic Arrow, 2.0) | 9 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705943 | Shadow Avatar (with Vol'jin's Blessing, the Spirit Glaive cooldown falls 20% a second) | 10 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 705948 | A Price To Pay (without the talent the same Glaive is not critical) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706368 | Loa Empowerment (Power Wuju attack power +20%: 232 becomes 278) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 12 | 1 | 0 |
| 706369 | Spirit Link Idol (party members end at one health percentage) | 5 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706482 | Voodoo Power (spell hit rating 5% of Spirit) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706488 | Mojo High (Mimic Wards last 15 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 706538 | Touch of Mueh'zala (the Stasis stun lasts 5 sec) | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| 706542 | Cursed Effigy (the field reaches an enemy player 0.5 yd inside its 15 yd edge, not one 0.5 yd beyond) | 7 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706543 | Residual Energy (the Lesser Shadow Avatar cuts the Spirit Glaive cooldown 20% a second) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706545 | Doctor of the Jungle (the Jungle Shrooms Cauldron heals every 4 sec: two heals by 8.3 sec) | 2 | 0 | 0 | 0 | 0 | 5 | 0 | 0 | 1 | 0 | 0 |
| 706551 | Growing Malice (a recast Hex keeps counting: the stacks stop at 10) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706557 | Hex of Death (a heal the debuffed enemy receives is 20% smaller) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706577 | Vol'jin's Blessing (Shadow Avatar cuts the Spirit Glaive cooldown 20% a second) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707162 | Mimic Ward (the ward lasts 12 sec) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707168 | Beware Da Voodoo rank 1 (the Spirit lasts 16 sec) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 |
| 707209 | Puppeteer's Grasp (the Spirit lasts 12 sec) | 13 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707212 | Jungle Secrets (a Loa's Brew heal makes the Effigy heal the lowest-health ally for 35%) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707329 | Viper Ward (280 ranged critical strike rating raises the Hexfire Blast chance to 70%) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707331 | Dark Effigy (Hexfire strikes 2 additional nearby enemies) | 5 | 0 | 0 | 0 | 5 | 3 | 0 | 0 | 1 | 0 | 0 |
| 707405 | Overflowing Juju (Malefic Wrath spell power scaling +20%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 13 | 0 | 0 |
| 707504 | Spirit Hunting (Spirit adds 4% movement speed with 707335) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707505 | Jin'do's Wrath (forced Hexfire crits, the critical bonus +25%: owner question Q-P-1) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 707617 | Mojo Wave (each Mojo Beam heal heals the 2 lowest-health nearby allies for 50%) | 11 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707650 | Bwonsamdi's Gift (ranged haste 15% while Mimic Ward is active) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 2 |
| 707671 | Power Wuju | 12 | 0 | 0 | 6 | 7 | 0 | 0 | 0 | 0 | 0 | 6 |
| 707676 | Power Wuju (one Wuju at a time: the new Power Wuju is active) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707854 | Malefic Arrow (Shadowhunter heals 40% of the Arrow damage) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707855 | Improved Malefic Arrow (Malefic Arrow cooldown 2 sec shorter) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707856 | Brewmaster (Loa's Brew cast done at 1560 ms) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707857 | Beware Da Voodoo rank 2 (the Spirit lasts 20 sec) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 |
| 707858 | Fresh Ingredients (Jungle Shrooms Cauldron healing +30%) | 2 | 0 | 0 | 0 | 0 | 5 | 0 | 0 | 1 | 0 | 0 |
| 712312 | Dambala's Lethality (the next Shadowflare after Spirit Eclipse deals 50% more) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712396 | Dark Mojo (curse resist +20%) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 712435 | Bwonsamdi's Edge (the Spirit Eclipse explosion deals 40% more) | 2 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 |
| 712458 | Greater Power Wuju (one Wuju at a time: the new Greater Power Wuju is active) | 8 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 712478 | Improved Malefic Arrow 712478 (Malefic Arrow cooldown 4 sec shorter) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800195 | Greater Resourceful Wuju (a real cast spends 5% less mana) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 800330 | War Golem (a harmful spell cast at a grouped ally goes to the golem) | 4 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801607 | Spirit Eclipse | 21 | 2 | 12 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 7 |
| 801660 | Ingredient: Jungle Shrooms (the Cauldron pulse heals grouped allies within 30 yd of the caster) | 13 | 0 | 0 | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801661 | Potion Toss | 0 | 0 | 0 | 14 | 1 | 0 | 0 | 7 | 0 | 0 | 0 |
| 801662 | Cauldron Brewer (Fish Oil: an ally beyond 40 yd is not buffed) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801663 | Ingredient: Frog Bones (Potion: absorption shield) | 8 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 801664 | Ingredient: Bloodthistle (the potion leeches 5% of the damage dealt) | 14 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801669 | Shadowflare | 30 | 8 | 1 | 13 | 14 | 0 | 0 | 0 | 0 | 0 | 13 |
| 801670 | Loa's Brew | 15 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 801678 | Stasis Ward (the burst stuns for 4 sec) | 9 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801689 | Arcane Brew (spell power +58.5 at caster level 50, +73.5 at 60) | 8 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801690 | Master of Concoctions (only the next 3 offensive casts heal: 3 heals over 4 Hexfires) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 1 |
| 801693 | Hex of Malice | 18 | 0 | 0 | 10 | 15 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801696 | Spirit in a Bottle | 17 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801716 | Voice of Bwonsamdi (control: the same Hex without the Voice unleashes nothing) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801796 | Reclaim Soul | 8 | 0 | 0 | 16 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801925 | Mana Jinx (the cursed creature regenerates no mana) | 6 | 0 | 3 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802065 | Lethargy Jinx (only 1 Jinx at a time: Shrinking Jinx is replaced) | 3 | 0 | 2 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802087 | Bad Juju | 37 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802092 | De Other Side (the buff stacks to 10 and no further) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802100 | Veil of Darkness (each pulse deals the stated Shadow damage, raised by the Veil's own +15%) | 11 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 802219 | Splash On 'Em (Mojo Beam heals cut the Splash Potion cooldown) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802262 | Voodoo Fire (each shot reaches at most 3 of 4 nearby enemies) | 5 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802268 | The True Spirit (The True God from a Serpent Ward lasts 10 sec) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802487 | Unstable Concoction (the explosion gains 0.4 of the spell power) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802710 | Splash Potion | 0 | 0 | 0 | 14 | 8 | 0 | 0 | 7 | 0 | 0 | 0 |
| 802714 | Godslayer (the Spirit Glaive blast at the end of its duration) | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802719 | Big Bad Voodoo (the field leaves the caster 0.5 yd beyond its 15 yd reach of the spirit) | 31 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802756 | Devotion to Bwonsamdi | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803325 | Hir'eek's Jinx (the fear lasts 8 sec on an enemy player in Cat Form) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 2 | 0 | 0 | 1 |
| 803463 | Plentiful Potions (Hexbreak costs 10% less mana) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803624 | Reclaim Soul (resurrects with 820 health and 1030 mana out of combat, refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803678 | Malignant Jinx (the Jinxed enemy cannot cast: its second Renew is refused) | 9 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803700 | Spice: Peacebloom (stuns 25% shorter on the caster) | 10 | 0 | 1 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803846 | Voodoo Fire (each shot reaches at most 3 of 4 nearby enemies) | 4 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804049 | Allcure Elixir (the ally is immune to curse) | 24 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804226 | Swift Idol (the field raises the chance to resist a snare by 25 points) | 11 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804620 | Loa Spirits rank one (a self heal rolls the 8% chance) | 12 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 804684 | Voodoo Cauldron (the cauldron heals grouped allies within 15 yd) | 9 | 0 | 0 | 2 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806240 | Hexbreak (dispels exactly one curse from the ally) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806283 | Latent Curse (Misery deals damage every 1 sec: Misery cast for real at the dummy) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806285 | Shrinking Jinx | 0 | 0 | 18 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 12 |
| 806286 | Voodoo Fire modifier 806286 (a ward attack shoots Voodoo Fire 30% of the time) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 806288 | Reclamation | 29 | 0 | 8 | 9 | 9 | 0 | 0 | 0 | 0 | 0 | 9 |
| 806289 | Spirit Glaive | 1 | 0 | 14 | 7 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806469 | Gonk's Blessing (the Amphibimorph cast has completed 1530 ms after the start) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806563 | Staff of the Coven (Spirit +8%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807037 | Malefic Wrath | 9 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807038 | Soul Marionette stack (haste per stack) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807040 | Shadowstalker (the speed aura lasts 20 sec) | 6 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807042 | Hexfire | 17 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807050 | Brew Stew | 7 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807056 | Brew Stew (the Bisque survives 14.5 min offline and is gone after 15.5 min) | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807070 | Brew Cocktail | 7 | 0 | 0 | 14 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807076 | Brew Cocktail (the Cocktail survives 14.5 min offline and is gone after 15.5 min) | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807296 | Juju Spirits (Bad Juju critical strike chance +5% per Spirit, five Spirits) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 807450 | Hexfire Mass (a Hex of Malice tick summons a Serpent Ward 30% of the time) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807743 | Spirit Shock interrupt | 5 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807833 | Shrinking Jinx (the cursed dummy is 15% smaller) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807855 | Krag'wa's Blessing (Amphibimorph is instant cast) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807904 | Loa Spirits rank two (a self heal rolls the 15% chance) | 12 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807905 | Staff of the Coven (spell hit chance +4%, pooled) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807908 | Mojo Cauldron (a player outside the group cannot use the Cauldron) | 9 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807915 | Staff of the Coven (Spirit +25%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 811117 | Spirit Eclipse (one hit every 0.25 sec, five Spirits) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 102 | 0 | 0 | 0 | 56 | 28 | 0 | 0 | 206 | 1 | 0 |
| P2 | 31 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 12 | 0 | 0 |
| P3 | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 46 | 0 | 0 | 0 | 0 | 1 | 0 |
| P6 | 0 | 0 | 0 | 0 | 36 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `301175 effect_value 561136e1 #0`
- `500015 effect_value 561136e1 #2`
- `500015 effect_value e0 #0`
- `500947 effect_value e0 #0`
- `501080 effect_value 561136e1 #2`
- `501080 effect_value e0 #0`
- `501081 effect_value 561136e1 #2`
- `501081 effect_value e0 #0`
- `501082 effect_value 561136e1 #2`
- `501082 effect_value e0 #0`
- `501083 effect_value 561136e1 #2`
- `501083 effect_value e0 #0`
- `501084 effect_value 561136e1 #2`
- `501084 effect_value e0 #0`
- `501085 effect_value 561136e1 #2`
- `501085 effect_value e0 #0`
- `501086 effect_value 561136e1 #2`
- `501086 effect_value e0 #0`
- `501087 effect_value 561136e1 #2`
- `501087 effect_value e0 #0`
- `501088 effect_value 561136e1 #2`
- `501088 effect_value e0 #0`
- `501139 effect_value 561136e1 #1`
- `501140 effect_value 561136e1 #1`
- `501141 effect_value 561136e1 #1`
- `501142 effect_value 561136e1 #1`
- `501143 effect_value 561136e1 #1`
- `501144 effect_value 561136e1 #1`
- `501145 effect_value 561136e1 #1`
- `501146 effect_value 561136e1 #1`
- `501147 effect_value 561136e1 #1`
- `501148 effect_value 561136e1 #1`
- `501149 effect_value 561136e1 #1`
- `501150 effect_value 561136e1 #1`
- `503707 effect_value 561136e1 #2`
- `504465 effect_value e0 #0`
- `560294 effect_value e0 #1`
- `560294 effect_value e1 #2`
- `560544 effect_value 561017e0 #0`
- `560748 effect_value 561137e1 #0`
- `560748 effect_value 561137e2 #1`
- `560748 effect_value 561299e0 #4`
- `560748 effect_value e2 #2`
- `561140 effect_value e0 #1`
- `561140 effect_value e1 #2`
- `561141 effect_value e0 #1`
- `561141 effect_value e1 #2`
- `561142 effect_value e0 #1`
- `561142 effect_value e1 #2`
- `572343 effect_value 561136e1 #2`
- `572344 effect_value 561136e1 #2`
- `572345 effect_value 561136e1 #2`
- `572383 effect_value 561136e1 #2`
- `578344 effect_value e0 #0`
- `680872 effect_value e0 #1`
- `680872 effect_value e1 #2`
- `680902 effect_value 561136e1 #2`
- `680903 effect_value 561136e1 #2`
- `680904 effect_value 561136e1 #2`
- `680905 effect_value 561136e1 #2`
- `704511 effect_value 561136e1 #0`
- `705843 effect_value 561361e0 #0`
- `705943 effect_value e1 #1`
- `707209 effect_value 561136e1 #2`
- `707504 effect_value 561136e1 #0`
- `707650 effect_value e0 #0`
- `707650 effect_value e2 #1`
- `707671 effect_value e0 #0`
- `707672 effect_value e0 #0`
- `707673 effect_value e0 #0`
- `707674 effect_value e0 #0`
- `707675 effect_value e0 #0`
- `707676 effect_value e0 #0`
- `707854 effect_value 92086e1 #2`
- `712458 effect_value e0 #0`
- `800195 effect_value e0 #0`
- `801607 effect_value e0 #0`
- `801663 effect_value e0 #1`
- `801669 effect_value 561136e1 #1`
- `801690 effect_value 570064e0 #1`
- `802065 effect_value e0 #1`
- `802100 effect_value e0 #0`
- `803325 effect_value e1 #0`
- `804620 effect_value 561136e1 #2`
- `806283 effect_value 806346e0 #1`
- `806285 effect_value e0 #1`
- `806285 effect_value e2 #2`
- `806288 effect_value 561136e1 #2`
- `807040 effect_value 807214e0 #0`
- `807829 effect_value e0 #1`
- `807829 effect_value e2 #2`
- `807830 effect_value e0 #1`
- `807830 effect_value e2 #2`
- `807831 effect_value e0 #1`
- `807831 effect_value e2 #2`
- `807832 effect_value e0 #1`
- `807832 effect_value e2 #2`
- `807833 effect_value e0 #1`
- `807833 effect_value e2 #2`
- `807904 effect_value 561136e1 #2`
- `811111 effect_value e0 #0`
- `811112 effect_value e0 #0`
- `811113 effect_value e0 #0`
- `811114 effect_value e0 #0`
- `811115 effect_value e0 #0`
- `811117 effect_value e0 #0`
