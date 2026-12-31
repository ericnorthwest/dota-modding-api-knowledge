# VPK and Source 2 resources

## VPK basics

VPK is an archive format. Source 2 games may store a package as an index file such as pak01_dir.vpk plus data chunks such as pak01_000.vpk. A single-file VPK is also possible.

A VPK archive can be built without a full Dota 2 installation when using a generic archive packer. Source 2 Viewer CLI documents this folder-to-VPK command:

    Source2Viewer-CLI -i "my_addon" --vpk_create "my_addon.vpk"

This is an archive operation only. It does not compile editable source assets, validate that the files match Dota's runtime expectations, or prove that Dota will mount the package.

## Dota 2 Mod Manager packer

The current Dota 2 Mod Manager skill documents:

    mm-ci modkit pack <folder> --out <mod>.vpk

Optional repeated keep-path flags are documented:

    mm-ci modkit pack <folder> --out <mod>.vpk --keep <path>

The ModKit packer is designed for Dota mod work and excludes copies of files already present in the game. Do not assume its behavior is identical to a generic VPK archive creator. Consult the current tool help and ModKit source before relying on optional flags.

## Inspecting a package

Source2Viewer-CLI supports these documented options:
- -i / --input: input file or folder.
- -o / --output: output path.
- --vpk_list: list entries.
- --vpk_dir: list archive index/offset/metadata.
- --vpk_verify: verify package checksums/signatures.
- --vpk_create: create VPK from a folder.
- --vpk_decompile: decompile supported resources.
- --vpk_search: search file contents.
- --vpk_extensions: filter by file extensions.
- --vpk_filepath: filter by internal paths.

Examples:

    Source2Viewer-CLI -i "pak01_dir.vpk" --vpk_list
    Source2Viewer-CLI -i "pak01_dir.vpk" --vpk_verify
    Source2Viewer-CLI -i "pak01_dir.vpk" -o "exported/" --vpk_decompile
    Source2Viewer-CLI -i "my_addon" --vpk_create "my_addon.vpk"

Check current CLI help; option names and behavior are version-sensitive.

## Compiled resource names

Common Source 2 compiled extensions:
- .vmdl_c — compiled model.
- .vmat_c — compiled material.
- .vtex_c — compiled texture.
- .vpcf_c — compiled particle system.
- .vsndevts_c — compiled sound-event definitions.
- .vsnd_c — compiled sound resources.

The source form usually has the _c suffix removed or uses a source-side extension, but do not perform blind suffix replacement. Follow the tool's decompile/export output and the matching resource compiler workflow.

## Important limits of decompilation

Source2Viewer is a reverse-engineering project because Valve does not publish full Source 2 format documentation. Its documentation distinguishes:
- Data absent from compiled files and therefore unrecoverable.
- Data present but not yet implemented in the parser.
- Data that cannot be represented in the requested export format.

Treat decompiled content as a useful editable starting point, not a perfect reconstruction.

## Resource path strategy

Never invent paths. Find the original path in the current game's VPK or use the ModKit search command. Use the exact internal resource path and casing/normalization expected by the target tool. Build only changed resources and avoid replacing shared resources unintentionally.

This document describes file-format tooling. It does not establish that every VPK modification is allowed in every Dota 2 game mode or by every current Valve policy. Check current rules before use.
