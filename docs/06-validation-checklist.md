# Build and validation checklist

## Before editing

- [ ] Read AGENTS.md and relevant documentation.
- [ ] Record Dota 2 build/version.
- [ ] Record ModKit commit/version.
- [ ] Record operating system and tool versions.
- [ ] Confirm intended execution context: normal HUD or Custom Game.
- [ ] Find original resource paths from the current game files.

## API validation

- [ ] Every nontrivial call exists in the vendored declarations or another cited source.
- [ ] Exact argument and return types have been checked.
- [ ] Type-level evidence is labelled DOCUMENTED, not RUNTIME-VERIFIED.
- [ ] Runtime test was run in the intended UI context.
- [ ] Invalid IDs and undefined values are handled.
- [ ] Hidden information is not requested or rendered.

## Source 2 resource validation

- [ ] Inputs are valid source or compiled resource files.
- [ ] The chosen compiler is appropriate for the resource.
- [ ] The output path is correct.
- [ ] Shared resources are not accidentally replaced.
- [ ] VPK internal paths match the intended resource paths.
- [ ] VPK can be listed and verified by Source2Viewer-CLI or an equivalent validator.
- [ ] For ModKit work, run mm-ci doctor <mod.vpk> when available.

## Panorama validation

- [ ] The layout/script is actually loaded by the target context.
- [ ] No assumed browser-only APIs.
- [ ] Panel lifecycle is handled.
- [ ] Position coordinates use the measured coordinate convention.
- [ ] Screen resize and HUD scaling are tested.
- [ ] Runtime errors are recorded.
- [ ] The base HUD still works.

## Inventory HUD tests

- [ ] Local hero data.
- [ ] Ally data.
- [ ] Visible enemy data.
- [ ] Fogged enemy data is not revealed.
- [ ] Item purchased.
- [ ] Item consumed or sold.
- [ ] Item moved between slots.
- [ ] Item dropped or transferred.
- [ ] Backpack and stash mapping.
- [ ] Neutral item mapping.
- [ ] Death and respawn.
- [ ] Hero absent/invalid.
- [ ] Multiple nearby heroes.
- [ ] Camera movement and hero leaving screen.
- [ ] Resolution and HUD scale.

## Final report

Include files created/modified, commands executed, build result, VPK validation output, test environment, runtime test results, known limitations and any behavior still UNVERIFIED.
