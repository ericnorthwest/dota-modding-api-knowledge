# Dota 2 Mod Manager and ModKit

## Project role

Dota 2 Mod Manager is an open-source modding platform and mod manager. Its current repository includes an AI skill at:
https://github.com/dota2modmanager/dota2-mod-manager/tree/main/skills/dota2-modding

A pinned copy of the complete skill and its references is included locally under vendor/dota2-mod-manager/skills/dota2-modding/. Read that copy first; check the upstream link for later changes. This document is a compact index, not a replacement.

## Setup facts from upstream skill (checked 2026-12-31)

- The current skill requires a checkout of the Dota 2 Mod Manager repository and Rust/cargo.
- The documented minimum in SETUP.md is Rust 1.100 or newer.
- Node.js 24 is optional and is used only for shorter npm command aliases; the core command line is the Rust mm-ci executable.
- The project can be built with:

    cargo install --locked --path gpui/crates/mm-ci

- To run without installing mm-ci globally:

    cargo run --release --manifest-path gpui/Cargo.toml -p mm-ci --

Run commands from the repository root unless the command says otherwise. Re-check upstream setup if prerequisites change.

## Documented ModKit commands

| Command | Purpose |
|---|---|
| mm-ci modkit check [--json] | Detect Dota 2, Workshop Tools, Source2Viewer, Blender and Python. |
| mm-ci modkit find <words...> [--ext vmdl_c] [--limit 200] | Find matching paths in the game's pak01. |
| mm-ci modkit extract <path-or-folder>... --out <dir> | Extract compiled game files. |
| mm-ci modkit recolor <hero> <colour> --out <dir> | Recolour supported hero particle/status resources. |
| mm-ci modkit warp <status-effect.vpcf_c> <colour-warp.vtex> --out <dir> | Point a status effect at another existing colour warp. |
| mm-ci modkit compile <addon> [source...] [--dry-run] | Compile addon source using Valve's resource compiler. |
| mm-ci modkit pack <dir> --out <mod.vpk> | Pack a mod folder into VPK. |
| mm-ci modkit model <hero> [--out model.json] | Inspect hero model bones and sequences. |
| mm-ci modkit clips <compiled.vmdl_c> --hero <hero> --out <dir> | Process and validate animation clips. |
| mm-ci modkit sounds <hero> | Inspect sound events; see upstream help for replacement options. |
| mm-ci modkit pictures <hero> --out <dir> | Export hero pictures; optional workflow compiles edited pictures. |
| mm-ci doctor <mod.vpk> | Check mod-specific structural issues against the game. |

The upstream documentation describes additional options. Check --help and the current references/tools.md before scripting against them.

## Tool requirements

According to current upstream SETUP.md:
- Dota 2 installation is required for the game's own files and game-aware workflows.
- Dota 2 Workshop Tools are required to compile models, materials, textures, sounds and animation clips. The Valve resource compiler is Windows-only in the documented workflow.
- Source2Viewer CLI is used to decompile game resources. It has Windows, Linux and macOS builds.
- Blender 4.2+ is used for model/animation work.
- Python 3.11+ with relevant packages is used by helper scripts.

A simple recolour or a mod assembled from existing game resources may need fewer tools. Run the current mm-ci modkit check rather than guessing.

## What this toolchain is designed for

The current AI skill focuses on cosmetic/resource mods: recoloured effects, game-owned items, custom models, animations, sounds and static UI pictures. It documents fixed-path resource replacement. Its documented skill does not establish a general-purpose API for injecting an arbitrary live, data-driven HUD into normal matchmaking.

Do not tell the user that ModKit has a proven dynamic Inventory HUD generator. It does not follow from the documented cosmetic commands.

## Critical upstream workflow

1. Plan with the game's own data (item-plan, find, model/sound/picture inspection).
2. Work in a dedicated project work directory.
3. Build/compile only the needed resources.
4. Pack into VPK.
5. Run mm-ci doctor.
6. Inspect/render and test in a controlled client.
7. State what is and is not verified.
8. Install through the manager only after validation.

## Command correction

Do not invent an npm command such as npm run modkit unless the checked-out package scripts explicitly define it. The upstream skill documents mm-ci as the actual CLI and Node/npm aliases as optional convenience only.
