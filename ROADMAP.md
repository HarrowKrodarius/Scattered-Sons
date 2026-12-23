# Scattered Sons Development Roadmap

The collection-wide development plan is maintained in
[GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md).

The authoritative live task tracker is the
[GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2).

## Phase 01 - Restoration (complete)

Task: GW-008.

Completed within the documented technical scope:

- Original runtime baseline investigation.
- Dependency and metadata standardization, including the
  previously missing GrimWorld Framework and Vanilla Expanded
  Framework dependencies.
- C# source moved out of the version folder; IDE and build
  output removed.
- 1.7 definitions sorted by definition type.
- Primarch Assault preserved as dormant content, including the
  original team's unmerged `testing_bosses` rework, with its
  project prepared for the RimWorld 1.7 build layout.
- Shared texture loading through Common.
- Text and ignore rules.
- Native independent module version metadata.
- Automated startup runtime acceptance.
- Gameplay and save/reload testing in a full mod list.

## Compatibility Notes

The collection-wide compatibility checks before the release are
complete, with documented limitations; see
[README.md](README.md) and the central roadmap. Topics noted
during the restoration of Scattered Sons:

- Gameplay without Combat Extended.
- Shield parry and sword combat.
- Research order without Angels of Death and Talons of the
  Emperor.
- Other applicable official DLC functionality.

## Phase 02 - Initial Workshop Release (complete)

Version 1.0.0 was released on 2026-12-22:
[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3860696679),
part of the [GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).

The original Workshop publication identifier must not be reused.

## Post-Release Development

Potential future work includes:

- Porting and reactivating Primarch Assault for RimWorld 1.7,
  starting from the preserved rework and its port notes
  ([GW-063](https://github.com/HarrowKrodarius/Scattered-Sons/issues/2), after the first Necron release).
- Reworking the module's development setup.
- Removing the identical copies of Core Imperialis definitions.
- Further compatibility improvements.

The order of new work across the collection is in the
[central roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md#current-order-of-work).

All future development remains subject to the central roadmap,
technical feasibility and applicable permissions.
