# Known pitfalls and diagnostic rules

This page consolidates common failure patterns from the Dota 2 Mod Manager skill and Source 2 Viewer documentation. For cosmetic-model/particle specifics, consult the original upstream references.

## General

- A VPK that is structurally valid can still contain invalid or unmountable resources.
- Packing a file does not compile it.
- A compiled resource may not be safely editable by hand.
- Decompiled resources may lose or approximate data.
- A successful TypeScript compile only confirms type compatibility, not Panorama runtime availability.
- A method in declarations is not proof that it is available in normal matchmaking.
- A loaded image replacement is not proof that a new dynamic panel script can be injected.
- A Custom Game UI example does not prove that a normal-client HUD extension works.

## Panorama and Inventory HUD

| Symptom | Likely issue | First diagnostic |
|---|---|---|
| No UI appears | Script/layout not loaded, invalid path or context | Add a static marker to an existing known-loaded test panel; inspect console. |
| API call is undefined | Wrong binding, wrong UI context, stale declarations | Check exact namespace in vendored types; log the binding safely. |
| Invalid entity | Player has no hero or entity index is stale | Validate player and entity before reading. |
| Item icon blank | Bad texture identifier, wrong path or unavailable resource | Log raw result of Items.GetAbilityTextureSF; inspect actual icon resource names. |
| Icon panel drifts | Wrong coordinate scale, stale origin or update interval | Compare projection output with screen dimensions and test normalized vs pixel coordinates. |
| Icon appears when hero is behind camera | Incorrect handling of -1 or clamped projections | Hide out-of-view coordinates; test Game and GameUI methods separately. |
| Enemy icon remains after loss of vision | Stale cache | Clear immediately when data is no longer legitimately available. |
| UI lags | Excessive polling/panel creation | Keep panels stable; separate position and inventory update rates. |

## Cosmetic resource failures

The upstream ModKit skill records concrete pitfalls involving shared textures/colour warps unintentionally affecting multiple heroes; alpha-channel loss and black squares in particles; sequence-number changes breaking online animations; missing particle children or invalid control-point assumptions; model clipping, missing interior faces and bone-axis mismatches; and compiler errors caused by unavailable source images for decompiled materials.

Do not guess a fix. Find the matching symptom in the upstream reference, isolate one cause, build a small test, and run the ModKit doctor or Source2Viewer checks.

## Required bug report format

    Environment:
      Dota build:
      OS:
      ModKit commit:
      Panorama context:
    Reproduction:
    Expected:
    Actual:
    Console/log:
    Related declaration or source:
    Evidence label:
    Minimal test result:
