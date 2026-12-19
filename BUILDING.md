# Development and Validation

## Module Type

The active Scattered Sons distribution is a content-only
RimWorld 1.7 module.

It loads no local C# assemblies. No dotnet build or assembly
deployment is required for it.

Shared runtime functionality is supplied by GrimWorld Framework,
Core Imperialis and Vanilla Expanded Framework.

## Active Content

- 1.7/Defs: XML definitions (apparel, shields, swords,
  workbenches, research, sounds and the parry hediff).
- 1.7/Patches: optional mod patches.
- Common/Textures: shared resources.
- Languages: keyed text.
- WeaponTweakData: melee animation tweaks; must stay at the
  module root.
- About: module metadata and preview resources.
- loadFolders.xml: active and historical loading configuration.

## Inactive Content

- 1.7/Dormant/PrimarchAssault: the dormant Primarch Assault
  definitions and its last (RimWorld 1.6) assembly. Not a load
  folder, so nothing in it loads. See PORT-NOTES.md there.
- Source/PrimarchAssault: the Primarch Assault C# project.
- Unused original textures in Common/Textures, retained
  unchanged.

Historical version directories are retained unchanged.

## Primarch Assault Project

The project uses the RimWorld 1.7 SDK layout shared with Core
Imperialis: `Source/Directory.Build.props` sets `net10.0`, and
`PrimarchAssault.csproj` references `Assembly-CSharp`,
`UnityStubs`, `Waylith`, Harmony and the maintained GrimWorld
Framework.

The project is prepared but not yet ported. It is expected
not to compile against RimWorld 1.7 until the port. Building it
writes to `bin/` only and deploys nothing. Version folders hold
only assemblies, never source.

## Development Requirements

- Local RimWorld 1.7 installation.
- Harmony.
- Vanilla Expanded Framework.
- Accepted GrimWorld Framework and Core Imperialis
  distributions.
- Angels of Death and Talons of the Emperor for optional
  research integration testing.
- Combat Extended for optional compatibility testing.
- Git.
- XML editing and validation tools.
- .NET SDK, only for the Primarch Assault port.

## Validation Workflow

Use targeted validation according to the affected functionality.

1. Inspect modified XML definitions and references.
2. Preserve package IDs and existing definition identities.
3. Check new definition names against Framework and Core so
   that no definition silently overrides another module.
4. Verify applicable conditional mod and DLC loading.
5. Validate affected assets and patch targets.
6. Run relevant isolated runtime profiles.
7. Perform targeted gameplay and save checks where required.
8. Verify protected distributions and original player data.
9. Commit accepted changes and integrate into staging.

Reuse previously accepted evidence when the changed scope does
not invalidate it.

Documentation-only changes do not require runtime testing.

## Automated Runtime Testing

Use the independent GrimWorld RuntimeTestRunner.

From the runner repository:

    bash run.sh --profile gw008-scatteredsons-original \
        --check startup-only --timeout 900 --preflight

    bash run.sh --profile gw008-scatteredsons-original \
        --check startup-only --timeout 900

The runner and its diagnostic module are development tooling,
not player dependencies or production distribution content.

## Module Versioning

The native modVersion field in About/About.xml records the
independent module release version.

Supported RimWorld versions are declared separately.

Do not introduce enforced exact or minimum GrimWorld module
dependency versions.

Release tags and applicable release documentation should match
the released module version.

## Branching

- main: protected stable baseline.
- staging: accepted development integration.
- feature/*: scoped feature or migration work.
- fix/*: scoped corrections.
- docs/*: independent documentation changes.

Stable main promotion is a separate release decision.

Review and synchronize the relevant Framework collection
documentation after each accepted module update.

## Release Safety

Technical acceptance is not redistribution clearance.

Do not reuse the original Workshop publication identifier.

Preserve original credits and applicable license notices.

Do not include local game assemblies, diagnostic fixtures,
development backups, private test saves, the dormant Primarch
Assault folder or the Source folder in Workshop packages.
