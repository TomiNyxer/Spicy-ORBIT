# Spicy ORBIT changelog

[Installation](./README.md#installation) · [All downloads](https://github.com/TomiNyxer/Spicy-ORBIT/releases)

## RC2

**1.0.0 RC2 · 2026-12-31**

[Release notes and ZIP](https://github.com/TomiNyxer/Spicy-ORBIT/releases/tag/1.0.0RC2) · SPT 5.0.x · ORBIT 4.0.0-RC2

### RC1 → RC2 at a glance

| Across 13 map variants | RC1 | RC2 | Change |
|---|---:|---:|---:|
| Zones | 206 | 219 | +13 |
| Rush points | 386 | 411 | +25 |
| Enabled rush points | 344 | 369 | +25 |
| Sniper spots | 36 | 44 | +8 |

Sniper spots count toward rush points. Factory and Ground Zero each have two variants. Counts come from the published `zones.json` files.

### Maps and routes

- Expanded coverage to 219 zones and 411 rush points across 13 map variants. The preset enables 369 rush points, including all 44 sniper spots.
- Added objectives around Scav Village, EMERCOM Camp, Big Red, KIBA and the Post Office.
- Added and moved sniper positions, including the rocks overlooking Scav Village on Woods.
- Adjusted zone sizes, floor assignments and underground activity, especially on Ground Zero, Reserve and Interchange.
- Tuned all 13 map variants to spread traffic beyond the busiest locations.

### AI behavior

- Reworked priorities, movement, aggression and looting for all five PMC personalities.
- Rebalanced spawn rushing, ambush frequency and sniper behavior.
- Adjusted squad coordination, looting and extraction timing.
- Tuned Ghost Mode, hearing distances and reactions to distant gunfire.

<details>
<summary><strong>All 13 map variants · new zones, destinations and guard settings</strong></summary>

The last column compares the configured maximum guard duration in seconds. A dash means no new entries in that category.

| Map | New zones | New rush destinations | Guard max |
|---|---|---|---:|
| Customs | Skeleton ground crossing | Big Red yard, Old Gas rail crossing and upper Skeleton | 75 → 65 |
| Factory (day) | — | — | 45 → 32 |
| Factory (night) | — | — | 45 → 44 |
| Ground Zero | North garage link | Underground passage and TerraGroup offices | 55 → 47 |
| Ground Zero (high level) | North garage link and MG street | Underground passage and TerraGroup offices | 55 → 54 |
| Interchange | Parking tents | Public corridor outside KIBA | 80 → 68 |
| Labs | — | — | 50 → 45 |
| Labyrinth | — | — | 50 → 35 |
| Lighthouse | — | Northern train yard, Water Treatment gate and south entrance | 85 → 70 |
| Reserve | Knight courtyard | Helicopter courtyard | 80 → 65 |
| Shoreline | Gas station to pier | Pier search and approach, Power Station hillside and smuggler camp perimeter | 85 → 74 |
| Streets of Tarkov | Concordia and Chekannaya approaches, underpass shops | Post Office and school approach | 75 → 58 |
| Woods | Old Sawmill and convoy approaches, sunken village | Scav Village houses and overlook, EMERCOM camp and approach, northern Scav bunker, Sniper Rock lower ledge and USEC perimeter | 85 → 78 |

Woods gained the most destinations. Factory kept the same counts, but daytime guards now have a shorter window (10–32 seconds) than nighttime guards (14–44 seconds).

</details>

<details>
<summary><strong>PMC personalities · objective weights and rush chances</strong></summary>

Each cell shows RC1 → RC2. The first three columns describe the mix of main objectives. Rush chance is a separate setting. These are configuration values, not measured encounter rates.

| Personality | Quest | Loot value | Kills | Rush chance |
|---|---:|---:|---:|---:|
| Timmy | 45% → 50% | 45% → 43% | 10% → 7% | 8% → 7% |
| Cautious | 35% → 36% | 55% → 55% | 10% → 9% | 18% → 20% |
| Average | 35% → 39% | 35% → 36% | 30% → 25% | 28% → 27% |
| Aggressive | 20% → 24% | 20% → 22% | 60% → 54% | 65% → 54% |
| Very Aggressive | 10% → 13% | 15% → 15% | 75% → 72% | 80% → 73% |

Aggressive PMCs saw the largest drop in rush chance. Cautious PMCs were the only group to gain rush chance, while loot remained their top priority.

</details>

<details>
<summary><strong>Squads, loot, ambushes and extraction</strong></summary>

| Setting | RC1 | RC2 |
|---|---:|---:|
| Chance to split across floors | 8% | 5% |
| Regroup timeout | 45 s | 50 s |
| Multi-step looting duration | 75 s | 85 s |
| Loot detection distance | 60 m | 50 m |
| Solo loot extraction chance | 15% | 10% |
| Ambush cooldown | 420 s | 480 s |
| Cautious extract ambush chance | 8% | 5.5% |
| Cautious extract ambush duration | 120–300 s | 85–190 s |
| Average extract ambush chance | 2.6% | 2% |
| Average extract ambush duration | 60–150 s | 45–110 s |

Squad members have more time to regroup and a lower chance of splitting across floors. Cautious and Average PMCs have shorter extract ambush windows.

</details>

<details>
<summary><strong>Scavs, Player Scavs and Ghost Mode</strong></summary>

- Scav looting chance increased from 20% to 25%.
- Player Scav objective weights shifted from 80% loot and 20% kills to 85% loot and 15% kills. Their loot-value extraction threshold dropped from 400,000 to 350,000.
- Player Scav sprint chance increased from 45% to 50%.
- Ghost Mode hearing cooldown increased from 150 to 165 seconds. The player hearing range fell from 350 to 310 m (suppressed, 120 to 100 m). The vanilla hearing range rose from 200 to 240 m (suppressed, 80 to 90 m).

</details>

## RC1

**1.0.0 RC1 · 2026-12-31**

[Release notes and ZIP](https://github.com/TomiNyxer/Spicy-ORBIT/releases/tag/1.0.0RC1) · SPT 5.0.x · ORBIT 4.0.0-RC2

The first Spicy ORBIT release candidate brought the [Live-Like ORBIT](https://github.com/TomiNyxer/Live-Like-ORBIT-Full-Config-Routes) preset to SPT 5.0 under its new name.

### Starting configuration

The published RC1 ZIP contains 206 zones and 386 rush points across 13 map variants. Of those rush points, 344 are enabled, including 36 sniper spots.

> **Version note:** The description inside RC1’s `zones.json` still says `Spicy ORBIT 2.0.0`. The GitHub release tag for this archive is `1.0.0RC1`.

### Maps and routes

- Added loot rushes at Crackhouse and Green Screen on Customs and introduced loot rushes on Labyrinth.
- Added alternative rush destinations across several maps and updated sniper positions.
- Adjusted zone sizes, attraction forces and overlapping hotspots.
- Rebalanced quest, PvP and loot priorities for individual maps.

### AI behavior

- Reworked PMC personalities and objective priorities.
- Rebalanced looting, sprinting and squad movement.
- Adjusted extraction thresholds and reduced the chance of extract camping.
- Refined Scav roaming and Player Scav behavior, and updated Ghost Mode settings.
