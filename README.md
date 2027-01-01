<img src="./assets/banner.png" width="100%" alt="Spicy ORBIT">

# 🌶️ Spicy ORBIT

I created this preset to bring SPT raids closer to the online Tarkov experience. *Previously known as [Live-Like ORBIT](https://github.com/TomiNyxer/Live-Like-ORBIT-Full-Config-Routes).*

[![Downloads](https://img.shields.io/github/downloads/TomiNyxer/Spicy-ORBIT/total?style=flat-square&color=D9501B)](https://github.com/TomiNyxer/Spicy-ORBIT/releases) [![Latest version](https://img.shields.io/github/v/release/TomiNyxer/Spicy-ORBIT?style=flat-square&color=D9501B&include_prereleases)](https://github.com/TomiNyxer/Spicy-ORBIT/releases) [![Release date](https://img.shields.io/github/release-date-pre/TomiNyxer/Spicy-ORBIT?style=flat-square&color=D9501B)](https://github.com/TomiNyxer/Spicy-ORBIT/releases) [![Stars](https://img.shields.io/github/stars/TomiNyxer/Spicy-ORBIT?style=flat-square&color=D9501B)](https://github.com/TomiNyxer/Spicy-ORBIT/stargazers)

**1.0.0 RC2 · Pre-release** for **SPT 5.0.x** and **ORBIT 4.0.0-RC2**.

[![Download 1.0.0 RC2](https://img.shields.io/badge/Download%201.0.0%20RC2-D9501B?style=for-the-badge)](https://github.com/TomiNyxer/Spicy-ORBIT/releases/download/1.0.0RC2/Spicy-ORBIT-1.0.0-RC2.zip) [![SPT Forge](https://img.shields.io/badge/SPT%20Forge-216798?style=for-the-badge)](https://sp-mod.com/addon/135/spici-orbit) [![Changelog](https://img.shields.io/badge/Changelog-223A4C?style=for-the-badge)](./CHANGELOG.md) [![Feedback](https://img.shields.io/badge/Feedback-223A4C?style=for-the-badge)](https://github.com/TomiNyxer/Spicy-ORBIT/issues/new/choose)

[Installation](#installation) · [TomiNXR](https://github.com/TomiNyxer)

## What to expect

You might rush Dorms only to find someone already upstairs, catch a squad rotating from Crackhouse towards Stronghold or get sniped from the rocks overlooking Scav Village on Woods.

Some PMCs will be busy completing quests, others will head straight for valuable loot or follow the sound of gunfire. Some will take their time, stick to cover and avoid unnecessary fights.

A few might leave early with a backpack full of loot, while others are still roaming around with only minutes left in the raid.

Regular Scavs tend to stay in their usual areas, while Player Scavs are more likely to explore, scavenge and try to make it out alive.

You might have Resort all to yourself in one raid and spend half the next one trying to get out of there.

And yes, you might still get extract camped. 🙂

**Inside RC2** · 13 map variants · 219 zones · 369 of 411 rush points enabled, including 44 sniper spots

<details>
<summary><strong>Map statistics · 1.0.0 RC2</strong></summary>

| Map variant | Zones | Rush points | Enabled | Sniper spots |
|:---|---:|---:|---:|---:|
| Customs | 26 | 44 | 39 | 7 |
| Factory (day) | 12 | 12 | 6 | 0 |
| Factory (night) | 12 | 12 | 6 | 0 |
| Ground Zero | 14 | 22 | 22 | 3 |
| Ground Zero (high level) | 14 | 37 | 37 | 3 |
| Interchange | 18 | 49 | 46 | 5 |
| Labs | 18 | 20 | 5 | 0 |
| Labyrinth | 3 | 19 | 19 | 0 |
| Lighthouse | 16 | 24 | 23 | 4 |
| Reserve | 22 | 33 | 33 | 4 |
| Shoreline | 22 | 47 | 44 | 7 |
| Streets of Tarkov | 24 | 45 | 44 | 4 |
| Woods | 18 | 47 | 45 | 7 |
| **Total** | **219** | **411** | **369** | **44** |

**How to read the table**  
Zones include both built-in and custom zones. Of the 411 rush points, 369 are enabled and 42 are disabled. All 44 sniper spots are enabled and already counted in both rush point columns.

Each row represents one preset configuration. Factory and Ground Zero each have two variants, so shared locations can appear in both rows.

Source: `zones.json` in [Spicy ORBIT 1.0.0 RC2](https://github.com/TomiNyxer/Spicy-ORBIT/releases/tag/1.0.0RC2).

</details>

<details>
<summary><strong>Routes, personalities and preset contents</strong></summary>

A lot of time has gone into figuring out where players usually go, which routes they take and where encounters are most likely to happen. Each map has been individually adjusted around popular loot runs, quest locations, PvP hotspots, common rotations and sniper positions.

The same applies to PMC behavior. Different personalities have different priorities, influencing how they move around the map, approach objectives, search for loot, look for fights and decide when to extract.

The idea is to have a raid that feels alive even when you're nowhere near the action. PMCs have their own reasons for being there, and sometimes your paths just happen to cross.

**What's included**

- Full ORBIT configuration
- Custom zones and routes for each supported map
- Rush objectives based on popular loot spots, quest locations and PvP hotspots
- Handpicked sniper positions and ambush locations
- Map-specific settings and objective priorities
- Adjusted PMC personalities, movement and squad behavior
- Reworked looting and extraction behavior
- Separate behavior settings for Scavs and Player Scavs

</details>

## Installation

1. Install a compatible version of [ORBIT by Chazut](https://sp-mod.com/mod/2706/orbit). Back up any custom settings you want to keep.
2. Download the [Spicy ORBIT 1.0.0 RC2 ZIP](https://github.com/TomiNyxer/Spicy-ORBIT/releases/download/1.0.0RC2/Spicy-ORBIT-1.0.0-RC2.zip) from **Assets**. GitHub’s *Source code* archives only contain the repository files.
3. Extract the ZIP into your main SPT folder and start the SPT server.
4. Open the [ORBIT dashboard](https://127.0.0.1:6969/orbit) on the server PC. If you changed the server address or port, use your own address.
5. Under **Presets**, find **Spicy ORBIT** and click **Use preset**.
6. Select **Config + Zones**, confirm with **Use preset**, then click **Save** in the top right.

<details>
<summary><strong>Update an existing installation</strong></summary>

Simply extract the new ZIP into your main SPT folder and overwrite the existing files. If Spicy ORBIT is already your active preset, the update will be applied automatically. No need to select it again.

If you've made personal changes, ORBIT will have created a separate Custom preset. To use the latest version of Spicy ORBIT, follow steps 4–6 again.

</details>

<details>
<summary><strong>Switch back or uninstall</strong></summary>

In **Presets**, select your previous preset, apply **Config + Zones** and click **Save**. To remove Spicy ORBIT from the list, stop SPT and use the original ZIP as a file list. Remove only files unique to this preset. Restore any overwritten files from your backup and leave shared ORBIT folders intact.

</details>

## FAQ

**Do I need Live-Like ORBIT first?** No. Install ORBIT and then apply Spicy ORBIT directly.

**Why are my changes still active after updating?** Check whether **Custom** is selected. Back up your edits before reapplying Spicy ORBIT.

**Why was Dorms empty?** Quest objectives, loot and PMC personalities all affect where squads go. If a location stays empty across several raids, [send map feedback](https://github.com/TomiNyxer/Spicy-ORBIT/issues/new?template=01-map.yml).

## Credits & feedback

Special thanks to Chazut for creating ORBIT and to everyone who has helped shape this preset through feedback, suggestions and testing.

Found an issue, noticed some unusual bot behavior or know a spot I missed? [Open a report](https://github.com/TomiNyxer/Spicy-ORBIT/issues/new/choose) or leave a comment on [Forge](https://sp-mod.com/addon/135/spici-orbit). Map-specific feedback is especially helpful.

If you enjoy Spicy ORBIT, an endorsement is always appreciated! 🌶️
