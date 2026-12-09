# BlitzKit

BlitzKit is an offline-friendly Windows desktop reference app for Dungeon Blitz. Browse gear, skills, Slayer encounters, progression costs, and Legendary drop estimates in one place.

## Download

Get the latest portable Windows build from the [GitHub Releases page](https://github.com/koders913/Blitz-kit/releases/latest).

The release is a single Windows x64 executable. Download it and run it; no installer or separate data files are needed. The app bundles its interface, reference data, and images, and does not need an internet connection after download.

The app is unsigned. Windows may identify the publisher as unknown when you run it. Only run a copy obtained from the official [Blitz-kit releases](https://github.com/koders913/Blitz-kit/releases) page.

## What’s included

- **Gear archive:** Search gear and filter by class, slot, rarity, stats, bonuses, runes, and source. Inspect variants and source maps.
- **Legendary hunt:** Estimate drop odds by enemy, class, Gear Finding, and kill count.
- **Slayer advisor:** Explore dungeon maps and encounter recommendations.
- **Skills library:** Browse 108 class skills and their rank data, including mana requirements, values, gold costs, and upgrade times.
- **Discipline tower:** Reference recorded talent point and discipline tower upgrade costs and times.
- **Light and dark themes** and an optional floating launcher.

## Data notes

Skill rank data is based on the archived [Dungeon Blitz v1.5.22 power data](https://github.com/db-preservation-contributors/classic-dungeon-blitz/blob/6b7ca3d644bd1ba0187c48e21a5a7daeae36f9e0/src/client/content/xml/PlayerPowerTypes.xml). If that source does not specify a separate `ManaRequirement`, the rank's mana cost is used as the minimum requirement.

Slayer advisor data was retrieved from [dblitzbuilds.vercel.app](https://dblitzbuilds.vercel.app/data/slayer-advisor.json). Legendary hunt results are reference estimates, not live-game results or estimates for a particular item. Data may be incomplete or differ from the current game.

## License and third-party material

Original BlitzKit source code and documentation are licensed under the [MIT License](./LICENSE). This license does not apply to third-party game artwork, icons, or other bundled assets; those remain the property of their respective rights holders.
