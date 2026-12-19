# GrimWorld 40,000 - Scattered Sons [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Scattered Sons](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Scattered Sons brings the equipment of the Primarchs, the
gene-fathers of the Space Marines, to the GrimWorld collection:
their armour sets, shields and swords, and the workbenches
and research to make them.

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

- Four armour sets: Imperial Regent armor, Armor of Fate,
  Imperial Warden armor and Lion's Armor, with helmets or hoods,
  shoulder pads and backpacks, recolourable through the
  three-channel colour mask.
- Set bonuses: an inspiring aura and a battle frenzy for pawns
  wearing a full set.
- Shields: the Emperor's Shield and the Imperial Warden shield,
  with a melee parry.
- Swords: Fealty and the Emperor's sword.
- An armour workbench and a weapon workbench.
- Research: Primarch fabrication, Imperial regent and Imperial
  warden; the last two also need STC fragments studied at a
  cogitator.

Shared resources come from Core Imperialis, and the set
bonuses, colour masks, parry and research study come from
GrimWorld Framework.

The migration preserves the existing content and does not
introduce new gameplay balance changes.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required for the active distribution |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | Pending collection release readiness |

Historical RimWorld 1.5 and 1.6 files remain preserved but are
not actively maintained or newly validated.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Harmony | Required through Framework |
| Angels of Death | Optional research integration |
| Talons of the Emperor | Optional research integration |
| Combat Extended | Optional compatibility |
| Save Our Ship 2 | Optional vacuum stats on helmets |

All three mod requirements are explicitly declared as module
dependencies.

With Angels of Death active, Primarch fabrication follows the
Codex Astartes, and the Imperial regent and Imperial warden
research follow Primarch fabrication. With Talons of the Emperor
active, Primarch fabrication also follows Custodes fabrication.
Without them, these links are skipped.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `grimworld.scatteredsons`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. GrimWorld Framework.
5. Core Imperialis.
6. Angels of Death and Talons of the Emperor, if used.
7. Scattered Sons.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

The original Workshop publication identifier has been removed
from the continuation's active metadata.

No new continuation Workshop publication is announced here.

The initial collection-wide release belongs to Phase 02 and
remains subject to collection acceptance and applicable
redistribution permissions.

## RimWorld 1.7 Migration

### Primarch Assault

Primarch Assault, the boss event in which a Primarch attacks
the colony, only ever worked in RimWorld 1.5. During the 1.6
preparation the original team moved its definitions and its
1.5-built assembly out of the load path while waiting for an
updated assembly. A later rework on the original team's
`testing_bosses` branch was never merged.

The continuation keeps the feature dormant: the `testing_bosses`
rework is preserved unchanged in `1.7/Dormant/PrimarchAssault`
and `Source/PrimarchAssault`, and its project file is prepared
for the RimWorld 1.7 build layout. Nothing of it loads. See
`1.7/Dormant/PrimarchAssault/PORT-NOTES.md`. The port is planned
after the initial release.

### Repository Standardization

- Declared the GrimWorld Framework and Vanilla Expanded Framework
  dependencies, which the original 1.7 metadata did not list.
- Established explicit Framework and Core dependencies pointing
  at the maintained repositories.
- Preserved the original module package ID, which Combat
  Extended uses to load its Scattered Sons patches.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Moved the C# source out of the 1.7 version folder to
  `Source/PrimarchAssault` and removed tracked IDE and build
  output.
- Sorted the 1.7 definitions by definition type.
- Relocated 414 shared textures to Common/Textures, loaded
  through a new loadFolders.xml for 1.6 and 1.7.
- Added UTF-8/LF text rules and a standard .gitignore.

All relocated assets remain byte-identical. Texture paths
and definition identifiers remain unchanged.

## Repository Structure

    Scattered-Sons/
    |-- 1.5/
    |-- 1.6/
    |-- 1.7/
    |   |-- Defs/
    |   |   |-- HediffDefs/
    |   |   |-- ResearchProjectDefs/
    |   |   |-- SoundDefs/
    |   |   |-- ThingDefs_Apparel/
    |   |   |-- ThingDefs_Buildings/
    |   |   `-- ThingDefs_Weapons/
    |   |-- Dormant/
    |   |   `-- PrimarchAssault/
    |   `-- Patches/
    |-- About/
    |-- Common/
    |   `-- Textures/
    |-- Languages/
    |-- Source/
    |   `-- PrimarchAssault/
    |-- WeaponTweakData/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

## Validation

### Original Runtime Baseline

The original module passed startup acceptance with no error
markers.

Run ID: `0026a471dc1641a888ce176aa57c23cd` (35 passed, 0 failed).

### Automated Runtime Acceptance

Using the same profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded
Security, Vehicle Framework, GrimWorld Framework, Core
Imperialis and Scattered Sons, without the optional modules):

| Validation | Result |
| --- | --- |
| Runtime checks | 39/39 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `526253ef0d4841fa9484b2bc56c2dab6`.

### Manual Gameplay and Save Acceptance

A 13-item gameplay and save/reload checklist was completed in
the maintainer's full 365-mod list, including Combat Extended,
Save Our Ship 2, Angels of Death and Talons of the Emperor.

| Test scope | Result |
| --- | --- |
| Research and workbenches | Passed |
| Crafting the armour sets and swords | Passed |
| Armour rendering on several body types, and recolouring | Passed |
| Set bonuses | Passed |
| Combat Extended armour and shield values | Passed |
| No Primarch Assault content appears | Passed |
| Save and reload | Passed |
| Shield parry and sword combat | Not exercised in this test |

The native Player.log from the session contained no errors
caused by Scattered Sons definitions. A GrimWorld Framework
jump-landing error on a flyer generated at runtime for the
Imperial Warden backpack is tracked separately.

Manual gameplay observations are tester-reported. Technical
acceptance applies only to the tested distributions, profiles
and scenarios.

## Known Limitations

The following areas remain outside the completed migration scope:

- Primarch Assault is dormant and not available in 1.7.
- The shield parry and sword combat were not exercised
  in the gameplay test; the parry is provided by GrimWorld
  Framework.
- Gameplay without Combat Extended.
- Scattered Sons still carries identical copies of a few Core
  Imperialis definitions (volkite sounds, shoulder and backpack
  layers, shoulder pad category); harmless, planned for later
  cleanup.
- Unused original textures, mostly Primarch Assault artwork,
  are preserved but not loaded by any active definition.
- Broader third-party mod compatibility.
- Historical save compatibility outside the tested colony.
- Final collection-wide redistribution and release review.

## Development

Scattered Sons' active distribution is content-only.

No local C# compilation is required for it. The dormant
Primarch Assault project is not built. See
[BUILDING.md](BUILDING.md) for development and validation
procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.

Scattered Sons owns the Primarch armour, shields, weapons,
workbenches, research and the Primarch Assault feature.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Scattered Sons repository](https://github.com/GrimWorld-40-000/Scattered-Sons)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3390925031)
- [Scattered Sons continuation](https://github.com/HarrowKrodarius/Scattered-Sons)
- [Migration task GW-008](https://github.com/HarrowKrodarius/Scattered-Sons/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Angels of Death](https://github.com/HarrowKrodarius/Angels-of-Death)
- [Talons of the Emperor](https://github.com/HarrowKrodarius/Talons-of-the-Emperor)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
