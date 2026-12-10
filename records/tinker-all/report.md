# Class conformance: Tinker (class 28)

- Manifest: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/generated/tinker-all/manifest.json`
- Results: `/home/fab/Projects/coa-wt-full-rerun-20261210/.cache/conformance/rerun/full-20261210/verify-all`
- Build judged: commit e2142ac04562, worldserver sha256 1b84b4c478bbc6e92e4a8a374d8306fb2c0703544bd4c6156948feab7083404f
- Scenarios: 2825 with a result, 0 without a result, 0 not passed, 0 refused as another build

## Verdicts by status

| status | count |
|---|---|
| ok | 2033 |
| tolerated | 7 |
| alert | 79 |
| unreadable | 19 |
| unmodelled | 299 |
| ambiguous_tooltip | 59 |
| insufficient_trials | 1 |
| unmeasured | 8 |
| measured | 113 |
| closed | 63 |
| not_measured | 39 |

## Known modifiers

Applied to a hit model only when the run measures the aura on the character; values from Spell.dbc.

| aura | effect | aura type | EffectBasePoints | EffectRealPointsPerLevel | value at level 60 | measured present |
|---|---|---|---|---|---|---|
| 887016 | 0 | 341 | -1 | -0.4 | -20% | 2825 of 2825 runs |
| 887016 | 2 | 136 | -1 | -0.4 | -20% | 2825 of 2825 runs |

## Verdicts by spell

| spell | name | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | melee | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92138 | Napalm (the Living Flame ticks of the periodic arm do land) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 92140 | Build: ZIGGI-6K (the built ZIGGI-6K stays until dismissed) | 2 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 92141 | Build: Mechsuit passive (Sticky Bomb generates 10 Scrap) | 9 | 0 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 300636 | Explosive Inventor (the Heavy Spider Bomb explosion 802477 deals the tooltip amount) | 6 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 300653 | Trust the Science! (Zap! cooldown -5 sec: 15 s to 10 s) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 300877 | Fine Tuning (ten stacks of Field Medic raise the spell critical strike chance by 10, 13 with the passive itself) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 0 | 0 |
| 301322 | J27 Upgrade (Nanobot Cleanser lasts 10 sec longer: 15 s to 25 s) (gone at 26500 ms after the cast) | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 500232 | Sticky Bomb | 24 | 0 | 16 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 7 |
| 500235 | Rocket Launcher | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500236 | Deathball (a Build cast cuts its cooldown by 2 sec: beyond) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500239 | Build: Sentry Turret (the Sentry Shot 706689 deals the tooltip amount) | 5 | 1 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500241 | Rocket Boots (launches upward: vertical speed 9) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500242 | Build: Scrapmaw (until dismissed) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500249 | Hyperblast Barrage: the Sentry Turret echo echo_turret_control | 11 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 500535 | Build: Spider Bomb (the explosion 801982 cast by the bomb deals the tooltip amount) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500549 | Scrap Shot | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500561 | Scrap Shot (generates 3 Scrap with 92141) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500600 | Build: Firepot Drone (the oil lasts 6 sec) (gone at 6360 ms after it is applied) | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 500612 | Lesser Sticky Bomb 500612 with Junkyard Loiter 706680 (the Lesser Sticky Bomb explosion 803639 deals the tooltip amount) | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502536 | Med Pack (at 5000 spell power each tick adds 20%: 6 ticks of 1208-1211, x0.8) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502537 | Nanobot Cleanser (survives a hostile Magic dispel) | 22 | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 502561 | Nanobot Reconstruction (survives a hostile Magic dispel) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 502564 | Sticky Bomb (control: Scrap Shot, without the dead-target attribute, is refused at the same corpse) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503534 | I'm The Creator Now (turret damage leaves 3 stacks of 503549 on the caster) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 503550 | I Need More Explosions! (Sticky Bomb Explosion +15%) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503552 | Eureka! (Emergency Heal +30% with the granted aura) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 503568 | Augmechtation (Mechsuit damage +20% with the talent: +10% base and +10% additional) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 503569 | Engine Augmentation (lasts 8 sec after activating the Mechsuit) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504060 | Basic Intuition (the aura lasts 10 sec) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504519 | Build: Battle Turret X-13 | 6 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 2 | 0 |
| 504521 | Flame Jets (Living Flame lasts 4.5 sec) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504523 | Flame Jets (living_flame) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504525 | Cogmaster (each ranged critical strike proc generates exactly 3 Scrap) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 6 | 0 | 0 |
| 504527 | Makeshift Dynamite | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504594 | Gear Grind (the summon damage buff 505161 lasts 8 sec on the pet) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504680 | Build: Battle Turret X-13 (lasts 30 sec) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 504918 | Improved Emergency Heal (Emergency Heal heals 20% more) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505230 | Macro Designer (Med Pack lasts 3 sec longer: 6 s to 9 s) (gone at 9540 ms after it is applied) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505327 | Medical Degree (Med Pack cooldown +30 sec: 60 s to 90 s) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 505336 | Clockwork Ingenuity (the Sentry Turret maximum health +10%) | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 506632 | Mechanical Enhancements (bleed damage taken -20%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 506818 | Mana Capacitors 506818 (Overcharge cooldown -10%: 20 s to 18 s) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 1 | 0 |
| 506819 | Enhanced Procedures (Med Pack lasts 100% longer: 6 s to 12 s) (gone at 12720 ms after it is applied) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 506825 | Mana Capacitors 506825 (Overcharge cooldown -20%: 20 s to 16 s) | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 1 | 0 |
| 510176 | Strength Bionics (spell damage taken +75 on a strike with a coefficient of 1) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520022 | Master Technician: the beam 578335 the Sentry Turret casts at 10 stacks deals the tooltip amount | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520131 | Bomb Squad (Fire spell power 50% of Agility) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520445 | Auto Resuscitation Device (a lethal strike heals the ally for 50% of its maximum health instead) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 520453 | Slam the Cogs! (+4% damage done, Scrap Shot) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 520686 | Flak Guns (Mechsuit: Combustion critical damage +15%) | 4 | 0 | 1 | 0 | 0 | 3 | 0 | 0 | 4 | 0 | 0 |
| 520809 | Turbo Guns (Mechsuit: Combustion has finished 1033 ms after the start with the passive, not without it) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 520811 | Bomb Builder (Fire damage +5%) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 520876 | Slam the Cogs! (+8% damage done, Scrap Shot) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 524834 | Beacon Charging (Repair Shot on a Beacon overcharges it) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 524979 | Turret Upgrade Z-15 (573269 on the Sentry Turret lasts 8 sec after its last application) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 525039 | Scrapper (not usable in combat) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 534480 | Warning Shot (the redirect aura lasts 4 sec after the next damaging attack) (gone at 4240 ms after it is applied) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 537247 | Sparked and Ready! (lasts 10 sec) (gone at 10600 ms after it is applied) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 541493 | Arcane Bionics (healing received -3%) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 547209 | Bomb Toss (the hit follows 0.5 of the Fire spell power) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560593 | The BIG Guns! (group stack cap with Unleashed Rage) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560734 | Electromagnetic Resistors (the resistance lasts 15 sec) (gone at 15900 ms after the cast) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560735 | Technician 560735 (spell pushback reduced by 35%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560742 | Inventor's Tool Belt (pet melee hit +100) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560744 | My Greatest Invention (the largest non-critical heal on an ally at 20000 bonus healing: 13823-13855) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 560750 | Build: Replenishment Beacon (the beacon charge pool is spent by three other beacons: the fourth cast is refused) | 15 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 560754 | Build: Alarm Beacon (Overcharge dispels a curse) | 12 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 0 |
| 560774 | Build: Battery Recharge Station (Depleting Battery lasts 30 sec) (gone at 31800 ms after it is applied) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560782 | Epiphany! (a Beacon cast cuts My Greatest Invention! by 20 sec: 180 s to 160 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560785 | Graftbolts (overhealing does not grant the pet Graftbolts) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 560787 | Emergency Enhancer (the beacon zap heals 0.7724 of the Zap! heal) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 560789 | Field Medic 560789 (Sentry Turret crit chance +5%) | 3 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| 560791 | Zap! guaranteed critical on allies with Nanobots | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 561341 | Technician 561341 (spell pushback reduced by 70%) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 570716 | Battery Recharge Station (Charged Battery lasts 12 sec: the +30% is gone 13500 ms after the charge) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 572367 | Ventilation (direct magic damage taken) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 572538 | Function Over Form (Aether Augmentation reduces Magic damage taken by 15% instead of 10%) | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| 572545 | Aether Augmentation talent: Innate Brilliance after the 3rd Scrap Shot | 3 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 572888 | Makeshift Dynamite (2 charges, 8 sec recharge, Auto Shot unlearned) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573247 | Rocket Engineering: extra Tracer stack on a direct crit | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 573268 | Rocket Launcher 573268 (the rocket hit 500220 deals the tooltip amount) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 574152 | Repair Shot (the heal follows 0.7 of the bonus healing) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653130 | Aether Augmentation (Magic damage taken -10%) | 12 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| 653234 | Piercing Augmentation (spell penetration while on the gun) | 7 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 |
| 653236 | Explosive Augmentation: explosion on Auto Shot | 5 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653239 | Stim Augmentation (the Stim heal on the primary target is 20% of the heal) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653242 | Magic Augmentation: the Magic hit after a Scrap Shot | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 653245 | Tracer Augmentation (the mark explosion amount is 106 at ranged attack power 1115, level 30) | 26 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 653254 | Concussive Spanner (Concussion lasts 8 sec) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 653273 | Aether Augmentation talent (Innate Brilliance lasts 10 sec) (gone at 10600 ms after it is applied) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 675204 | Anti-Cloaking Device (reveals enemies within 10 yd of the target location: 9 yd inside, 12.5 yd outside) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 680196 | Zap! | 11 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 680200 | Mechanical Synergy (Mechsuit: Laser Beam +15%) | 4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 4 | 0 | 0 |
| 680315 | Greater Power Module (it replaces this Tinker's other Module on the ally it reaches) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 680975 | Gear Grind | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 681001 | Blazewrought Titan (all damage taken -10% inside the Mechsuit) | 14 | 0 | 0 | 0 | 2 | 8 | 0 | 0 | 0 | 2 | 0 |
| 681003 | Mechanical Extender (the Overload bonus lasts 10 sec) (gone at 10600 ms after the cast) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 681298 | Zap! (the heal follows 1.5 of the bonus healing) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681306 | Blazewrought Titan (14 stacks lower the dummy Fire resist chance) | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681307 | Blazewrought Titan (Blazewrought Sunder lasts 4 sec) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681358 | Nano-Repair Tech (heals every 8 sec) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 681482 | Mechanical Synergy (Mechsuit: Laser Beam +30%) | 4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 | 4 | 0 | 0 |
| 704107 | Concussive Spanner (Spanner Smash applies Concussion) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704111 | Explosive Personality (ranged attack power 50% of Intellect) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704449 | Arclight Core (the Makeshift Dynamite mark lasts 6 sec) (gone at 6360 ms after it is applied) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 704475 | Master Builder (Build: Firepot Drone cast time -50%) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705780 | Bandage Gun: Stim heal affects 2 additional allies | 1 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705781 | Refined Gunpowder 705781 (no damage change against a Humanoid) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705782 | Refined Gunpowder 705782 (no damage change against a Humanoid) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705786 | Junker (the pet attack power bonus lasts 15 sec) (gone at 15900 ms after it is applied) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705788 | Arclight Adept (Mechsuit abilities critical damage +15%, Combustion) | 2 | 0 | 0 | 0 | 0 | 6 | 0 | 0 | 8 | 0 | 0 |
| 705789 | Bombs? BOMBS! (the bomb has not exploded 3810 ms after the cast, with or without the passive) | 15 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 |
| 705792 | Fine Tuned (Sentry Turret hit +4%) | 7 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705796 | Hacking the Enemy (10 more spell penetration from Piercing Augmentation) | 8 | 0 | 5 | 0 | 7 | 0 | 0 | 0 | 8 | 0 | 0 |
| 705802 | Scientific Nature (critical strike rating 10: 15% of Intellect) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705803 | Rapid Fire Healing (Repair Shot refreshes a Beacon charge) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 |
| 705805 | Hasty Tech (Scrap Shot cast time -15%) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| 705806 | Efficiency (Build: Mortar Turret costs 10% less mana) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705810 | Backup Fuel (once every 3 min) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705811 | Cybernetic Revivification (the first Alarm Beacon pulse frees one additional ally) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705815 | Sparked and Ready! (5% chance per Fire damage event) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 1 |
| 705817 | Self-Sustaining Technology (control: one Scrap Shot heals the pet once) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 705820 | Rocket Pack (a Fire critical strike cuts Rockadier by 3 sec: 180 s to 177 s) | 5 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705825 | Flexible Thinking 705825 (Intellect +4%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705826 | Flexible Thinking 705826 (Intellect +6%) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705827 | Mechanosoldier (Kinetic Shield lasts 2 sec longer: 8 s to 10 s) (gone at 10600 ms after the cast) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705831 | Mechaplating (503535 lasts 15 sec) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 705846 | Healing Radiator radiator_amount_bh | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706375 | Maniacal (Deploy Blast Mine cooldown -2 sec: 10 s to 8 s) | 13 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 706379 | Explosives Expert (a critical Rocket Launcher restores 4% of maximum mana) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706632 | Mechanical Enhancements (party melee haste +10%) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706647 | Gazlowe's Wisdom (the Shrapnel Mine lasts 60 sec) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706680 | Junkyard Loiter (Lesser Sticky Bomb after 807291) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706692 | Molten Grenade Turret (Molten Grenade 706694 strikes within 8 yd of its target) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706695 | Rocket Bombardment (the rocket cluster 706696 strikes within 5 yd of its target) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 706742 | Power Module | 21 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 6 |
| 706904 | Build: Repulsion Unit (lasts 20 sec) | 3 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707104 | Macro-Gravity Zone (Macro-Gravity stacks 4 at 2200 ms) | 10 | 0 | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707115 | Turbo Upgrade! (the Mechsuit mounted speed bonus doubled) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707237 | Flamethrowing (the Sentry Turret flames the target after Bomb Toss) | 2 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707239 | Napalm from 707239: Napalm (stacks up to 10 times) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 707240 | Grenadier (5 Napalm stacks let one more Firepot Drone be built) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707244 | Surprise Launch! (Rocket Launcher always crits a Sticky Bomb target) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707246 | Short Fuse (Rocket Launcher crit chance +20% with Sparked and Ready!) | 2 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 | 0 |
| 707249 | Boomshot (BOOM! is spent by the next Scrap Shot) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707252 | Mega Scope (Rocket Launcher reaches 40 yd, base 35 yd) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707253 | Buster Scope (Rocket Launcher critical damage +10%) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707254 | Tank Buster (no armor change against a target that is not burning) | 3 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707256 | Drone Striker (Napalm stacks up to 10 times) | 9 | 0 | 18 | 0 | 10 | 0 | 0 | 2 | 0 | 0 | 1 |
| 707257 | Oil-Spill Pylon (Sticky Bomb Explosion inside the oil) | 10 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707258 | Duobombers (Build: Spider Bomb creates an additional Spider Bomb) | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707259 | Rocket Turrets (Machine Synergy one stack: +5% Sentry Shot damage) | 10 | 0 | 3 | 0 | 1 | 4 | 0 | 0 | 0 | 1 | 1 |
| 707260 | Aftermath (the next Scrap Shot completes its cast within 1.4 s) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 707262 | Target Acquired (explosion +30% on a single target) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707265 | Frozen Bomb Launcher (707266 on the dummy lasts 8 sec after the pacified Sentry Turret echo hit) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707269 | Incendiary Bullets 707269 (hit chance +2%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 707271 | Bombastic (the free Bomb Toss window lasts 15 sec) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707273 | Bomber Man (a Bomb Toss under Bombastic cuts Sticky Bomb by 5 sec: 12 s to 7 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707277 | Machine Synergy (one stack: +5% Sentry Shot damage of the Sentry Turret) | 11 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 1 |
| 707278 | Machine Synergy with Rocket Turrets (the Sentry Turret aura lasts 6 sec) (gone at 8260 ms) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707395 | Haywired State! (the pet is haywired for 6 sec after a Mechsuit ability) | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 707398 | Cutting Edge Technology (Nanobot Reconstruction tick heals 20% more) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707403 | Overload (second strike 707469 share of the Laser Beam hit) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 707688 | Power Module (casting it on the ally that holds the other Module ends that Module there) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707832 | Modulator (the Power Module attack power +20%: 232 to 278) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707833 | Explosive Personality (ranged attack power 100% of Intellect) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 707841 | Incendiary Bullets 707841 (hit chance +4%) | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| 712289 | Macro-Gravity (the stun lasts 6 sec) (gone at 6360 ms after it is applied) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 800347 | Med Pack | 17 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 1 | 0 |
| 800349 | Upgrade! (the Sentry Turret is a Molten Grenade Turret for 60 sec) | 7 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801005 | Bomb Toss | 49 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801384 | Build: Mechsuit (movement speed +10% in the suit) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801387 | Mechsuit: Combustion | 14 | 0 | 7 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801389 | Mechsuit: Activate Jets (the landing blasts a nearby enemy) | 9 | 0 | 1 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801706 | Bunker Operative (Build: Repulsion Unit cooldown -20%: 90 s to 72 s) | 15 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 801707 | Repair Shot | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 4 | 0 | 0 |
| 801709 | Nanobot Swarm | 28 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 6 |
| 801718 | Deploy Blast Mine (Remote Detonation blasts 7 of 7 enemies inside the 8 yd radius) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 1 | 0 |
| 801744 | Air Strike: the Air Strike hit 801745 deals the tooltip amount (target immune to critical strikes) | 10 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 801799 | Build: Shield Beacon | 12 | 0 | 0 | 5 | 12 | 0 | 0 | 0 | 0 | 2 | 0 |
| 801801 | Build: Restorative Beacon (the beacon charge pool is spent by three other beacons: the fourth cast is refused) | 12 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 801809 | Nanobot Reconstruction | 40 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 801821 | Augmentor: ranged haste with no augmentation | 4 | 0 | 10 | 0 | 6 | 0 | 0 | 0 | 4 | 0 | 1 |
| 801827 | Rockadier (the next 10 Scrap Shots with Rocket Barrage) | 7 | 0 | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802052 | Build: Spider Bomb Factory (the Spider Bomb explosion 801982 deals the tooltip amount) | 7 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 802175 | Defibrillate | 24 | 0 | 0 | 7 | 8 | 0 | 0 | 0 | 0 | 2 | 0 |
| 802684 | Emergency Heal | 16 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802691 | Emergency Heal (the heal follows 0.385 of the bonus healing) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 802963 | Boom Hour (Firepot Drone explosion crit chance +10%) | 5 | 0 | 2 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 |
| 803074 | Gazlowe's Wisdom (Sticky Bomb's explosion spawns 2 Shrapnel Mines) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 803405 | Build: Mechano-Bear (until dismissed) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803436 | Build: Clockwork Assistant (until dismissed) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803437 | Build: Rusthound (until dismissed) | 2 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803438 | Rocket Barrage 803438 (the Barrage hit 801639 follows the cast by $803438d) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803444 | Mechsuit: Combustion 803444 (the Combustion hit 801388 deals the tooltip amount) | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803449 | Nanobot Swarm (sent to an ally 25 yd away, the ticks strike the enemies near that ally) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803552 | Nanobot Recharger (survives a hostile Magic dispel) | 9 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 803631 | Defibrillate (raises 5 of 6 dead allies inside 15 yd, none outside) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803658 | Mana Module | 18 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 5 |
| 803663 | Mana Module (casting it on the ally that holds the other Module ends that Module there) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 803665 | Greater Mana Module (it replaces this Tinker's other Module on the ally it reaches) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 803802 | Build: Shield Beacon (the beacon charge pool is spent by three other beacons: the fourth cast is refused) | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804154 | 'Pick Lock' (opens a locked chest) | 6 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804673 | Build: Destructo-Bot (Self-Destruct deals Fire damage to nearby enemies) | 8 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804690 | Parachute Pack (the Parachute lasts 60 sec) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 804707 | Build: Portable Sawmill (Refine Forestwood Plank 13977861 needs a sawmill: refused without, past the focus check with one) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805303 | Emergency Circumvented (Med Pack ticks may critically strike: 6 of 6 ticks with forced crits) | 7 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805305 | Combat Symbiosis (the aura ends after 20 attacks of the ally) | 13 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805306 | Rejuvenating Gadget (Rejuvenating Gas does not reach an ally 11.6 yd from the target) | 7 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 3 | 0 |
| 805308 | Battery Recharge Station (the charge restores 50% of the ally's maximum Focus) | 19 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 805314 | Rocket Engineering rank: the Rocket Barrage hit 801639 after a Bomb Toss on 10 Tracer stacks deals the tooltip amount (+1000 attack power) | 17 | 0 | 1 | 0 | 1 | 21 | 0 | 0 | 3 | 0 | 0 |
| 805315 | Napalm (healing received by the target -3%) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805351 | Spanner Smash | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805372 | Mechsuit: Laser Beam | 31 | 0 | 0 | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805519 | Haywired State! (Firepot Drone explosion +20% on an enemy with Sprocket Zap! 805657) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 805656 | Spanner Smash (guaranteed critical strike against Mechanicals, non-Mechanical control) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806157 | Freeze Ray (damage below the budget keeps the root) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806224 | Kinetic Shield (damage taken -40%) | 10 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806627 | Scrapshielding (the shield absorbs the tooltip amount of a real strike) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806629 | Battle Engineer | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 806631 | Defensive Utility (the Mechsuit armor +50% more) | 2 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806757 | Overclocked Machine (Overclocked Smash strikes 7 of 7 enemies inside its 10 yd radius) | 19 | 0 | 0 | 0 | 2 | 0 | 0 | 3 | 0 | 1 | 1 |
| 806758 | Clockwork Guardians (Overclocked Machine builds 2) | 6 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 806762 | Goblin Depravity (without it Air Strike creates no Crash Site) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807197 | Discombobulate! damage_ends_hit | 6 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807291 | Mechsuit: Laser Beam (the pet's Sprocket Strike 805459 charge deals its weapon damage plus the tooltip amount) | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807388 | Offensive Utility (Gatling Gun ticks every 350 ms after Sticky Bomb in the suit) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 807498 | Over-Repaired (Repair Shot healing +15%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807499 | Combat Crafter (each Scrap grant in the Mechsuit adds exactly 5 Scrap) | 5 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 2 | 0 |
| 807500 | Sprocket Loaded control (only the first Activate Jets goes off without the passive) | 8 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807531 | Stim Pack (an effective Stim heal cuts Med Pack by 3 sec: 60 s to 57 s) | 5 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807635 | Regeneration Enhancement (20% of base mana refunded on entering the Mechsuit) | 3 | 0 | 0 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807723 | Build: Noise Box (Arcane lockout gone at 5750 ms) | 6 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |
| 807748 | Cybernetic Shield (the shield absorbs 50% of the effective Stim heal) | 4 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807846 | Control Mechanical (the short-circuit damages the Mechanical every 3 sec) | 11 | 0 | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 807897 | Over-Repaired (Repair Shot healing +30%) | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 807966 | Master Builder 807966 (control: Nanobot Reconstruction, not a Build ability, keeps its cost) | 4 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808008 | Graftbolts (808008 on ZIGGI-6K expires 6 sec after its last application) | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 808009 | Stim Shots (the Stim heal rises from 20% to 30% of the heal) | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Passives

Verdicts of the passive effects by measurement family.

| family | ok | tolerated | alert | unreadable | unmodelled | ambiguous_tooltip | insufficient_trials | unmeasured | measured | closed | not_measured |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 | 92 | 0 | 39 | 0 | 44 | 58 | 0 | 0 | 73 | 3 | 0 |
| P2 | 20 | 0 | 3 | 0 | 4 | 0 | 0 | 0 | 24 | 0 | 0 |
| P3 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 10 | 0 | 0 |
| P5 | 0 | 0 | 0 | 0 | 52 | 0 | 0 | 0 | 0 | 8 | 0 |
| P6 | 0 | 0 | 0 | 0 | 36 | 0 | 0 | 0 | 0 | 0 | 0 |
| P7 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| unknown | 0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 | 0 |

## Not measured: CalcValue reads of effects whose amount a CalcAmount hook sets

- `500232 effect_value e1 #1`
- `502512 effect_value e1 #1`
- `502513 effect_value e1 #1`
- `502514 effect_value e1 #1`
- `502515 effect_value e1 #1`
- `502516 effect_value e1 #1`
- `502517 effect_value e1 #1`
- `572545 effect_value 653273e0 #0`
- `572545 effect_value 653273e1 #1`
- `653242 effect_value 653276e0 #0`
- `705815 effect_value 537247e2 #2`
- `706742 effect_value e0 #0`
- `707239 effect_value 805315e0 #1`
- `707256 effect_value 805315e0 #1`
- `707259 effect_value 707278e1 #2`
- `707260 effect_value 707261e0 #1`
- `707260 effect_value 707261e1 #2`
- `707277 effect_value 707278e1 #1`
- `707346 effect_value e0 #0`
- `707347 effect_value e0 #0`
- `707348 effect_value e0 #0`
- `707349 effect_value e0 #0`
- `707350 effect_value e0 #0`
- `707395 effect_value 805657e1 #2`
- `801709 effect_value e0 #0`
- `801821 effect_value e0 #0`
- `803445 effect_value e0 #0`
- `803446 effect_value e0 #0`
- `803447 effect_value e0 #0`
- `803448 effect_value e0 #0`
- `803450 effect_value e0 #0`
- `803658 effect_value e0 #0`
- `803659 effect_value e0 #0`
- `803660 effect_value e0 #0`
- `803661 effect_value e0 #0`
- `803662 effect_value e0 #0`
- `806757 effect_value e0 #1`
- `807388 effect_value 680998e0 #1`
- `92138 effect_value 805315e0 #0`
