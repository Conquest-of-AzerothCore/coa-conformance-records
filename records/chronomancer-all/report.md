# Class conformance: Chronomancer (class 22)

- Manifest: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-0d22a196-9e03a823e8d7ac30/.cache/conformance/chronomancer-final/manifest.json`
- Results: `/home/fab/.t3/worktrees/azerothcore-wotlk-coa/t3-0d22a196-9e03a823e8d7ac30/.cache/verify-all/20261209-145903`
- Build judged: commit 11695d65a4d3, worldserver sha256 cda7dabc1b23a1316e9442b807446ff0a4b52b7ba812d9aa2824634a3e2bf3c1
- Scenarios: 1857 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2278 |
| tolerated | 0 |
| alert | 13 |
| unreadable | 41 |
| unmodelled | 297 |
| ambiguous_tooltip | 21 |
| insufficient_trials | 0 |
| unmeasured | 6 |
| measured | 82 |
| closed | 4 |
| not_measured | 39 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887010 | 2 | 136 | -1 | -0.4 | -20% | 1857 of 1857 runs |

## Probe auras

Measured and reported, never used to explain a deviation.

| aura | measured present |
|---|---|
| 887053 | 0 of 1857 runs |
| 887054 | 0 of 1857 runs |
| 887055 | 0 of 1857 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92118 | Infinite Power: an Unmake cast cuts 10% of the remaining Timerend cooldown (cost gate) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92119 | Aeon of Resilience (the passive teaches the Aeon) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92120 | Two real Wand of Time gains give Aether Compression the duration of two fixture fragments | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300873 | Infinity Stone: the caster gains 3% more crit beside Chilling Presence | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 500115 | Infinite Sands: Infinite Clone cooldown 180 s cut by 60 s (cost gate) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500116 | Discovery: a Wand of Time cast at 3 stacks holds a fourth stack until its hit | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 501777 | Accelerated Recovery heals 75 per tick for 15 ticks at 0 power | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503825 | Anomaly Spikes: 8 % chance per Unmake periodic tick to launch an Anomaly Spike | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 503826 | Anomaly Spike damage with +1000 spell power is 409 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503831 | Unearthed: three Chromatic Shard stacks add 18% crit chance to Chromatic Shard | 7 | 0 | 0 | 0 | 6 | 4 | 0 | 0 | 6 | 0 | 0 |
| 503836 | Unstable Chronoglass stands 30 s | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503875 | Discordance | 19 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 9 |
| 504575 | Epoch (the spell_bonus_data row gives the heal 0.5 of the spell power, times the class tuning) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504602 | Warped Reality lasts 10 s (held 9500, gone 10500) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504603 | Warped Reality: Chromatic Shard (not named) still cannot be cast while moving | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504886 | Anomaly Spikes rank 2: 15 % chance per Unmake periodic tick to launch an Anomaly Spike | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 510236 | Fray Magic: no silence without an interrupt | 10 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520042 | Keep Accelerating (Accelerated Recovery also lands on one nearby grouped ally) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520043 | Past Mistakes: Chromatic Shard hits the marked enemy for 20% more | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520045 | Converge the Infinite (Fortify Timeline grants the buff) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520164 | Perfect Timing rank 1: 35% less spell pushback | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520166 | Caverns of Time: Discordance generates 1 Echo Fragment (3 targets) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520171 | Magic Sensitivity gone 8.5 s after a critical Shatter Echo | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520173 | Tripping the Rift: a Clasp of Infinity cast cuts Backtrack's 40 s cooldown by 10 s (cost gate) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520175 | Wand of Time | 15 | 0 | 0 | 6 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520188 | Buy Time (an ally inside 8 yd of the target point is put in stasis 520185, one outside is not) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520386 | Erode Armaments: the attack power debuff lasts 5 s | 9 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 520457 | Infinite Shield lasts 30 s (held 29500, gone 30500) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 520707 | Wand of Time: one non-critical hit lies in the wand roll plus 121 to 140 Arcane damage | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520780 | Entropy Reversal: disease duration -40% | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520800 | Bronze Echoes: Artificer's Wand done by 1890 ms | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520840 | Converge the Infinite: every heal of the empowered Correct the Mistake is critical | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520854 | Procrastination: Timeguard cooldown 120 s cut by 30 s (cost gate) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520855 | Mass Babify on a creature lasts the DBC 40 s (held 39500, gone 41600) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520874 | Perfect Timing rank 2: 70% less spell pushback | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520875 | Reverse Engineering: the haste buff 520936 lasts 6 sec (held at 5700 ms, gone at 6300 ms) | 10 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520922 | Temporal Dissonance: Chronostasis slows 10% more | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520923 | Mind Over Matter: Nozdormu's Wisdom Intellect +20% | 5 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 4 | 0 | 0 |
| 524853 | Arcane timestorm: each tick deals 138 at level 60 (no spell power, no crit) | 14 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524856 | Hands of Time: Accelerate's +75 becomes +93 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 524945 | Cheating Time: the Flux Emitter extension stops at its 10 s maximum (gone at 10300 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 536263 | Temporally Warped on a striking enemy lasts 5 s | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 555729 | Constant Recovery: Physical threat unchanged | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 555737 | Timeblender (Fabric of Time heals always critically strike) | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560129 | Elder Wand: the damage debuff 560128 lasts 15 sec (held at 14500 ms, gone at 15500 ms) | 13 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560130 | Archaeology: at 3 stacks the bonus-hit cast restores health once (42 of 1410), not twice | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 560283 | Sands of Life (50% of Spirit as healing power) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560310 | Through The Aeons: the regeneration buff lasts 8 sec | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560382 | Ripple (Renewal): an ally at 46 yd, beyond 40 yd plus the engine leeway and combat reach, is not healed | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560383 | Sands of Life (25% of Spirit as healing power) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560386 | Ripple (Oblivion): a dummy at 22 yd, outside the 20 yd radius of 560387, takes no tick | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560393 | Ripple (Protection): +1000 bonus healing adds 750 to the absorb | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560397 | Cadence of Time: Cadence caps at 5 stacks | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560528 | Timerend rank 7 spell power term per tick: 0.19 x 1.2 (Infinite Horizon) x level factor 58/60 | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560541 | Wonders of Time: Wrath of Air replaces it, not added | 9 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560948 | Ahead of the Game: the spell power buff lasts 10 s (held 9500, gone 10500) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560949 | Impeccable Timing: Accelerated Recovery's periodic heal snapshots the caster's Holy spell crit chance (0 without the talent) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561310 | Resynchronization lasts 6 s | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 561357 | Artificer's Wand wand attack 561064: Ranged Weapon damage plus ${$m1+0} (52) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 567544 | Anomaly stacks on Chromatic Shard last 30 s | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570061 | Sporadic Incantations: Flux Emitter strikes one additional enemy (3 + 1 hits of a Wand of Time) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 8 | 0 | 0 |
| 570067 | Incarnation of Chaos gone at 15.5 s | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570149 | Rapid Acceleration: the instant heal is 15% of the whole periodic heal times the class factor | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572127 | Thread of Eternity: the mark lasts 6 s (gone at 6400 ms) | 16 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572352 | Correct the Mistake | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572357 | Time Means Nothing: the debuff lasts 30 s (held 29500, gone 30500) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572360 | Correct the Mistake: base heal 357-445 times the class tuning 0.8 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572361 | Fabric of Time: base heal 805-834 times the class tuning 0.8 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572378 | Timeblender Fabric of Time heals 668 to 692 at 0 bonus healing | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572391 | Nozdormu's Wisdom | 20 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572395 | Only one Wisdom: Nozdormu's then Chromie's then Nozdormu's again | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572396 | Greater Nozdormu's and Greater Chromie's Wisdom in turn (observation, no text claim) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572417 | Shatter Echo: five Echo Fragments consumed against one | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572527 | Timewalking: the level-1 Wand of Time rank keeps its 5 s cooldown (mask spill control) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 572578 | Haste fixture: QA Test +100 Haste Rating 10033 at 5 stacks sets the cast speed to 1 / 1.5 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572628 | Reverse Wound heals 690 to 776 at 0 power | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572631 | Moment's Reprieve lasts 10 s | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572632 | Decelerate: Epoch heals the decelerated ally 5% less | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572633 | Accelerate | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572635 | Accelerate: Correct the Mistake heals the accelerated ally for 33 more | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572722 | Null Orbs last 8 s (held 7500, gone 8500) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572723 | Null Orbs: a forced critical Chromatic Shard deals x(1 + spell critical strike chance), chance capped at 100 % | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572771 | Mind Melt lasts 15 s with 572771 (held 14500, gone 15500) | 11 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 2 | 0 | 0 |
| 572835 | Melt Reality: $o1 = 9 ticks of 779 = 7011 over 36 s | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574308 | Wand Expert: hit rating +5% of Spirit | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574309 | Unearthed Pools: Artificer's Wand done by 1790 ms | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574310 | Time Beacon rank 1: Renewal lasts 7 s (gone at 9200 ms) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574312 | Infinite Guard: Temporal Swiftness melee haste doubled | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | 0 |
| 574345 | Control: Arc Collision ticks are partly resisted without spell penetration (6 casts, 12 ticks at the level-60 dummy) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574362 | Time Beacon rank 2: Renewal lasts 11 s (gone at 13400 ms) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582356 | Excruciating Discord: a Discordance used with Chronological always crits | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 582760 | Discordance: base damage 391-416 at level 60 (no spell power, no crit) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 583245 | Chaotic Time: every Unmake periodic tick casts the cooldown cut 583258 (21 of 21 over three casts, no forced roll) | 17 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 4 | 0 | 0 |
| 583248 | Aeon Rend: with the roll forced a second real Chromatic Shard inside its 30 s cooldown goes through | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 583403 | Temporal Return takes the caster to an inn made its home (x) | 4 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 592008 | Chronological: after the first Discordance the next one takes its full cast time | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680307 | Greater Chromie's Wisdom: lasts 30 minutes | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680373 | Borrowed Time: the heal is 10% of the Physical hit taken | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680389 | Temporal Resilience | 42 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680390 | Temporal Swiftness: spell haste from 10% of Spirit | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680456 | Temporal Restoration: regeneration kept in combat 0 -> 9.863 | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680808 | Life Cycles: Babify spends 15% less mana | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 680845 | Timekeeper (a fourth and a fifth hit are reduced) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680946 | Paradox: Unmake after Melt Reality spends no mana | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680971 | Destabilize Time: one enemy cast doubles the casting slow | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704197 | Discovery bonus hit ranged attack power term: 0.1 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704487 | Gift of the Bronze: haste on periodic damage lasts 10 s (held 12000, gone 13000 from the Melt cast start) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704488 | Mark of Order (Fortify Timeline applies the Mark to every healed ally) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704489 | Erasion: Anomaly Spike damage +20 % (159 -> 191) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 704490 | End of Time: another caster's Mind Melt stacks do not boost the Chronomancer's ticks (from you) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706040 | Infinity Crash: critical damage of Chromatic Shard +50 % of the critical bonus | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706046 | Magic Erosion lasts 30 s (held 29500, gone 30500) | 9 | 0 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 |
| 706053 | Improved Reverse Wound: Reverse Wound done by 2290 ms | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706055 | Expediting Time: Time Out! stasis is 40 % shorter (gone at 3800 ms) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706059 | Shifting Chaos: a Chromatic Shard's damage is replicated at 20 % as 801269 on a nearby enemy | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706063 | Chaos Omen: Gravity Bomb explodes 3 s sooner | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706071 | Hyperwand: critical Shatter Echo +30% damage and +30% critical bonus | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706076 | Clocked In: that Artificer's Wand generates an additional Echo Fragment | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706077 | Tamed Incantations: Flux Emitter with 5 fragments lasts 32.5 s (gone at 32750 ms) | 9 | 0 | 0 | 0 | 6 | 0 | 0 | 0 | 5 | 0 | 0 |
| 706079 | Resonance: one Artificer's Wand (roll forced) cuts Hasten's 90 s cooldown by 1 s (cost gate) | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706083 | Vast Expanse lasts 10 s (held 9500, gone 10500) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706084 | Entropy Overload (slows resisted 20% more often) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706085 | Luck rank 1: 40% of mana regeneration continues in combat | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706096 | A Ripple In Time: a critical Chromatic Shard cuts Ripple's 30 s cooldown by 1 s (cost gate) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706098 | Epic Recovery (Epoch is cast again at 50% on up to two other allies with Accelerated Recovery) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706099 | The Bieko Effect: Temporal Focus still cooling down 103.5 s after its cast when Hasten came at 100 s (not a 1 s period) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706100 | Charm of Power: Gravity Bomb explosion +50% | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706102 | Sands of Time stacks do not raise Epoch without Carbon Dating | 5 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 706107 | Unmaker of Realities: Hasty Strike deals 30% of the hit that triggered it (roll forced) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706109 | Reverse Wound extends Accelerated Recovery by 2 s (gone at 15800 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706114 | Gift of the Infinite Dragonflight: spell hit rating 3% of Spirit (4 at 135 Spirit) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706121 | Pulse Driver: Shatter Echo triggers the Singularity Core damage only with the talent | 5 | 0 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| 706122 | Concentrated Fate: five Echo Fragments raise Shatter Echo by 48% each instead of 40% | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 7 | 0 | 0 |
| 706128 | Infinity: Infinite Shield has no cooldown (cost gate, removal) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706130 | Splitting Time with Flux Emitter: each Crystal Cannon attack strikes the target and 4 additional nearby enemies (hits of 560134 summed over six dummies) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706131 | Timeless: Unmake spends 15% less mana with 5 Endless Sands stacks | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706133 | Fate Twister: Unstable Chronoglass cooldown 60 s cut by 30 s (cost gate) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706134 | Chronicler: the Fortify Timeline cap rises from 15 s to 30 s (gone at 39350 ms) | 10 | 0 | 0 | 0 | 4 | 2 | 0 | 0 | 0 | 0 | 0 |
| 706777 | Eternal: Accelerated Recovery lasts 6 s longer (gone at 21300 ms) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 706779 | Time Wizard: Correct the Mistake crit +8% | 11 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 706969 | Chronostasis: the slow lasts 8 sec | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706973 | Backtrack: the dummy is not yanked before 3.5 s into the aura | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707430 | Timerend transforms Wand of Time (572578 at level 60) | 2 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707551 | Wand Master (10%): Artificer's Wand attacks +10% | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707553 | Distorted Time: Decomposition lasts 3 s longer (gone at 24200 ms) | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707555 | Slipstream makes the enemy immune to damage: a Discordance cast during it deals no hit, one without it deals one | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707556 | Warpstriker: 15% dispel resist | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707557 | Black Hole: Melt Reality ticks +15% against a slowed enemy | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707656 | Maker of Realities: Epoch done by 1423 ms under Hasten | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707657 | Overcorrection (Correct the Mistake on a damaged caster) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707828 | Luck rank 2: 80% of mana regeneration continues in combat | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707829 | Time Wizard rank 2: Correct the Mistake crit +15% | 11 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| 707830 | Warpstriker rank 2: 30% dispel resist | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707831 | Wand Master (20%): Artificer's Wand attacks +20% | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800669 | Do Over | 16 | 0 | 0 | 8 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800856 | Decomposition | 26 | 0 | 0 | 8 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800857 | Accelerated Recovery | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801270 | Epoch | 25 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 |
| 801271 | Continuum Restoration removes an immunity shield of an enemy (normally undispellable) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801277 | Waves of Time: only one repeat | 9 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801281 | Gravity Bomb explosion: an enemy 9 yd from the bombed target is struck, one 12 yd away is not (10 yd radius) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 1 |
| 801292 | Chromatic Shard | 47 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 |
| 801294 | Rewind: the run speed is back to 1.0 6300 ms after the cast | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 0 |
| 801303 | Reverse Wound | 17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 801304 | Hasten: duration | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801523 | Chromie's Wisdom | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802229 | Time Out! | 21 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802597 | Decomposition keeps its duration under haste | 12 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802790 | Dimensional Divergence: the stolen speed lasts 3 sec | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 802829 | Chromie's Wisdom: lasts 30 minutes | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803578 | Do Over (resurrects a dead ally with the effect health and mana, refused in combat) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803897 | Time Out!: damage taken -90% | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804418 | Unmake | 11 | 0 | 0 | 0 | 23 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804435 | Flux Emitter: one Wand of Time strikes the target and 2 nearby enemies | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804436 | Aether Compression lasts 20 s with 3 Echo Fragment(s) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804438 | Singularity Core hit 804437 ranged attack power: 0.12 flat + 50 % of the normalized wand roll = 0.22 | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804441 | Timeguard lasts 120 s | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804444 | Persistent Vigilance: the stack is still held 2700 ms after the crit | 17 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804451 | Time Skip (Roll Back removes 2 harmful effects) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804452 | Conduction Burst: Shatter Echo +20% while Aether Compression is active | 6 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 10 | 0 | 0 |
| 804461 | Babify: damage dealt breaks the babify | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804462 | Time Out! with 804462: the reduction is cut by 75% (damage taken x0.775) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804478 | Artificer's Wand transforms Unmake (561357 at level 60) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804488 | Sands of Time: the stack is gone 10.6 s after it was applied | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804490 | Roll Back: the increase is gone 5.6 s after the first use | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804491 | Fortify Timeline | 11 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 5 |
| 804492 | Infinite Clone lasts 10 s | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804495 | Resynchronize | 6 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804503 | Shatter Echo | 31 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804505 | Timeline Tether: the 7 periodic damage events of one Unmake cut Fortify Timeline by 7 s (cost gate) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804753 | Teleport: Caverns of Time lands the caster at the Tanaris entrance (x) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805844 | Eternity: Chromatic Shard hits a Clasp-rooted enemy for 15% more | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805847 | Clasp of Infinity bounces to an enemy 5 yd from the target and not to one 25 yd from it | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805851 | Deconstruction R1: Unmake's periodic effect snapshots +5 critical strike chance (Impeccable Timing known) | 4 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805854 | Crown of Power: Melt Reality ticks every 3 s (max interval) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806162 | Orderly Protector caps at 10 stacks | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806165 | Temporal Focus lasts 10 s (held 9500, gone 10500) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806167 | Artificer's Empowerment: Spirit +8% | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806203 | Paradox Cannon lasts 20 s with 3 Echo Fragment(s) | 12 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806204 | Crystal Cannon: one of the 2 attacks has landed 950 ms after Discordance | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806206 | Time Is A Circle: Flux Emitter is not extended beyond its 10 s maximum (gone at 10300 ms) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806209 | Threads of Eternity: Discordance damage applies Thread of Eternity to the enemy | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806216 | Wand Mastery with Paradox Cannon active and Conduction Burst known: 35 % by the text (the DBC predicts 55 %) | 9 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806269 | Mark of Order gone from the ally at 20.5 s | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806290 | Aeon of Renewal: Renewal heals 75% of the Epoch heal in total (3 ticks of 25%) | 17 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806291 | Aeon of Resilience: Epoch on an ally with Accelerated Recovery bounces it to one other nearby ally | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806292 | Aeon of Protection: the Epoch shield absorbs 50% of the amount healed plus the level term, with +3000 spell power | 18 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806293 | Aeon of Oblivion: Epoch crit +25% | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806296 | Ripple (an ally at 46 yd, beyond 40 yd plus the engine leeway and combat reach, is not healed) | 14 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806299 | Fabric of Time | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806300 | Rippling Power rank 1: Spirit +8% | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806301 | Eternity Warper (Aeon of Resilience: an ally at 46 yd, beyond 40 yd, does not carry the delay) | 12 | 0 | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 3 |
| 806302 | Shimmer: one stack raises healing done by 4% | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806312 | Infinite Keeper vortex does not strike an enemy beyond 8 yd: 0 events | 13 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 1 |
| 806315 | Temporal Anomaly lasts 10 s | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806335 | Melt Reality | 29 | 0 | 0 | 8 | 14 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806337 | Hourglass haste lasts 5 s (held 4700, gone 5300) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806338 | Endless Sands (stacks after 2 Epoch casts) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806727 | Displacement frees a grouped ally snared by Hamstring 1715 | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| 806728 | Endless Sands: the 806728 window lasts 15 s (held 14500+cast, gone 15500+cast) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806753 | Timemage: harmful Magic duration -30% | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807036 | Ideal Time: only the next ability is guaranteed to critically strike (one to three critical Epochs of four) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807309 | Bronze Timeways (Correct the Mistake grants Endless Sands, 2 ally) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807458 | A new Accelerated Recovery cast can be extended again | 11 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807569 | Pure Chaos: a hand Chromatic Shard cast during the proc's Time Loop channel lands | 13 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807578 | Chaos Fusion: Incarnation of Chaos over at 18.5 s | 7 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |
| 807588 | Temporal Convergence: with the roll forced a second Wand of Time inside its 5 s cooldown goes through | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807589 | Intuition: critical Wand of Time bonus +25% | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807690 | End of Time: a striker that carries the damage-reduction debuff 525050 deals 10 % less | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807691 | Nozdormu's Gaze (regenerates 2% less per tick) | 4 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807754 | Discordance blasts the enemy and 6 nearby enemies with Timelost Power | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807893 | Rippling Power rank 2: Spirit +15% | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807894 | Deconstruction R2: Unmake's periodic effect snapshots +10 critical strike chance (Impeccable Timing known) | 4 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807895 | Artificer's Empowerment rank 2: Spirit +16% | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807896 | Artificer's Empowerment rank 3: Spirit +25% | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807949 | Resynchronize (resurrects the party with the effect health and mana, refused in combat, cast while dead) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1200006 | Hourglass of Time (ritual, hourglass and party summon) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1257670 | Replenishment: no tick after 15 sec | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 133 | 0 | 8 | 0 | 31 | 20 | 0 | 0 | 74 | 1 | 0 |
| P2 | 9 | 0 | 1 | 0 | 6 | 0 | 0 | 0 | 6 | 0 | 0 |
| P3 | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 58 | 0 | 0 | 0 | 0 | 3 | 0 |
| P6 | 0 | 0 | 0 | 0 | 12 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 22 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `501779 effect_value e0 #0`
- `501780 effect_value e0 #0`
- `501781 effect_value e0 #0`
- `501782 effect_value e0 #0`
- `501783 effect_value e0 #0`
- `501784 effect_value e0 #0`
- `501836 effect_value e0 #0`
- `501837 effect_value e0 #0`
- `501838 effect_value e0 #0`
- `501839 effect_value e0 #0`
- `501840 effect_value e0 #0`
- `503825 effect_value 503826e0 #1`
- `503875 effect_value e0 #1`
- `503876 effect_value e0 #1`
- `503877 effect_value e0 #1`
- `503878 effect_value e0 #1`
- `503879 effect_value e0 #1`
- `503880 effect_value e0 #1`
- `504575 effect_value e0 #0`
- `504886 effect_value 503826e0 #1`
- `520457 effect_value 520458e0 #1`
- `567543 effect_value e0 #0`
- `574346 effect_value e0 #0`
- `582758 effect_value e0 #1`
- `582759 effect_value e0 #1`
- `582760 effect_value e0 #1`
- `801270 effect_value e0 #0`
- `801281 effect_value 801282e0 #1`
- `801292 effect_value e0 #0`
- `804491 effect_value e0 #0`
- `806301 effect_value 560385e0 #0`
- `806301 effect_value 560387e0 #1`
- `806301 effect_value 560394e0 #2`
- `806312 effect_value 806313e0 #0`
- `807455 effect_value e0 #0`
- `807456 effect_value e0 #0`
- `807457 effect_value e0 #0`
- `807458 effect_value e0 #0`
- `807690 effect_value 503826e0 #2`
