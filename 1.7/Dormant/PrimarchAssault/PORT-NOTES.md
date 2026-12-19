# Primarch Assault: dormant feature and port notes

Status: **dormant**. Nothing in this folder is loaded: `loadFolders.xml` loads only `/`, `Common` and `1.7`,
and RimWorld reads only the direct `Defs`, `Patches`, `Assemblies`, `Textures`, `Sounds` and `Languages`
folders of a load folder. Porting is deferred until after the Steam Workshop release (Harrow, GW-008).

## History

- 2024-11-11 `3449c4a` (KennonNichols): Primarch Assault merged into Scattered Sons (RimWorld 1.5).
- 2025-03-19 `c909709`: game conditions end when the Primarch dies (last change on main's copy).
- 2025-07-25 `26a403b` (aranmaso, "1.6 prep"): defs and the 1.5-built DLL moved out of the 1.6 load
  path into `1.6/to be updated/` with an empty "waiting for updated dll" note. The DLL still targeted
  1.5, so 1.6 could not load it.
- 2025-08 to 2025-11, upstream branch `testing_bosses` (GrimWorld-40-000/Scattered-Sons, head
  `cdc61e4ee24850fc15c6e8e193ad7d9bfe38fc0d`, 2025-11-09; KennonNichols, TwoLargeGayMen, Clashgore):
  1.6 rework with working Lion and Guilliman fights, a unified health bar, duels, learning helper,
  Phonicmas race support and new icons; feature reactivated in `1.6/Defs` and `1.6/Assemblies`.
  Never merged into upstream main.
- 2026-12-13: main's 1.6 copy (with the older `to be updated` content) duplicated to 1.7.
- 2026-12-19 GW-008: the `testing_bosses` Primarch Assault files replace the older copy here and in
  `Source/PrimarchAssault` (exact upstream blobs), the project file is premigrated to the RimWorld 1.7
  SDK layout, and the defs are sorted by def type.

## What was imported from `testing_bosses` (exact blobs)

- `1.6/Source/PrimarchAssaultModule/**` -> `Source/PrimarchAssault/**` (56 files; obj, .idea, .vs and
  DotSettings.user excluded). The project file was then premigrated (see Building).
- `1.6/Defs/PrimarchAssault/**` -> `Defs/` here, sorted `<DefType>/<Prefix>_<Subject>.xml` (21 files;
  `.vs/` excluded).
- `1.6/Assemblies/PrimarchAssault.dll` and `.pdb` -> `Assemblies/` here. This is a **1.6** build; 1.7 needs
  a rebuild.
- `Languages/English/Keyed/UI.xml` (six GWPA duel keys added) and `Textures/Icons/Guilliman.png`,
  `Lion.png` (new boss icons): active paths, but used only by Primarch Assault.

## Not imported: active-content changes on `testing_bosses` to reconcile during the port

These touch the active armour, research and bench defs, which main changed independently afterwards
(colour masks, maskCount auto-discovery, research names, bench texture). Re-apply them by hand when the
feature is activated, from `cdc61e4`:

- `1.6/Defs/SSResearches.xml`: the special STC study requirement (`GW_Frame.DefModExtension_ExtraPrerequisiteActions`
  with the `PASS_*STC` items) is enabled instead of the plain one.
- `1.6/Defs/ThingDefs_Building/ThingDefs_Building_Production.xml`: bench research prerequisite removed.
- `1.5/1.6 ThingDefs_Misc/Armors/*` and `Weapons/ThingDefs_Weapon.xml`: Primarch items dropped by the bosses,
  not craftable, swappable to a painted version; swords no longer biocoded.
- `About/About.xml`: removes the CVN Ocularis Terribus dependency (already handled differently on main).
- `1.5/**`: the same rework backported to 1.5; historical, not imported.

## Building (premigrated, not yet ported)

- `Source/PrimarchAssault/PrimarchAssault.csproj` uses the Core Imperialis 1.7 layout: SDK style,
  `net10.0` via `Source/Directory.Build.props`, references `Assembly-CSharp`, `UnityStubs`, `Waylith`,
  Harmony and the maintained GrimWorld Framework. Output goes to `bin/` only; nothing is deployed.
- `testing_bosses` compiled against `Chaos-core/1.6/Assemblies/GrimWorld_Framework.dll` (the CVN framework
  copy); the premigrated project points at the maintained GrimWorld-Framework instead.
- Expect API breaks against RimWorld 1.7 (UnityEngine moved to UnityStubs; `JetBrains.Annotations` is used
  in `AssaultEvent/AssaultEventAction.cs`). The port task builds, fixes and activates it.
