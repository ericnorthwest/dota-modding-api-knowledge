# Scope and terminology / Область проекта

## Four different layers

### VPK
Valve Pak is an archive/container format used by Source and Source 2 games. A VPK can be created as a file without having Dota 2 installed if the packer only needs a directory tree of input files. This does not mean the inputs are valid Dota resources or that the game will load them.

### Source 2 compiled resources
Resource source files include formats such as VMDL, VMAT, VTEX, VPCF and sound-event sources. Compiled game resources commonly have a _c suffix (for example, .vmdl_c or .vtex_c). Source 2 Viewer can inspect and decompile many resources, but its own documentation states that some data is not present in compiled files, some features are not implemented, and some export formats lose information.

### Panorama
Panorama is Dota 2's UI framework. It uses layout files, stylesheets, scripts, images and other UI resources. A Panorama UI change is not the same thing as replacing a hero model or texture. A static image replacement does not prove that a new dynamic HUD script can be inserted or run.

### Custom Games
Custom Games use addon/game-mode systems and server-side scripting (commonly Lua, with Panorama UI on the client). An API available to a Custom Game is not automatically available in the normal matchmaking HUD.

## Scope for this knowledge base

Supported knowledge areas:
- VPK packaging and inspection.
- Dota 2 Mod Manager's documented cosmetic ModKit workflow.
- Source 2 file formats and tool boundaries.
- Panorama API declarations and UI layout concepts.
- Feasibility research for a local client HUD.

Not promised:
- A working dynamic HUD injection path for ordinary matchmaking.
- Access to all 10 players' inventory data.
- Access to hidden enemy information.
- Official Valve approval of third-party modifications.
- Full reversible decompilation of every Source 2 asset.

## Evidence labels

| Label | Meaning |
|---|---|
| DOCUMENTED | Present in a cited upstream document or declaration. |
| RUNTIME-VERIFIED | Confirmed by a reproducible test in the exact target client context. |
| UNVERIFIED | Some documentation or a plausible design exists, but no runtime proof. |
| UNSUPPORTED | Repeated test failure or explicit tool scope limitation. |
| VERSION-SENSITIVE | May change after Dota 2, Panorama, ModKit or tool updates. |

## Core design rule

A declaration file is a map of possible interfaces, not a permission grant and not a promise that every method works in every UI context. For Inventory Tracker HUD, a method is only considered usable after a minimal runtime test in the exact Dota client context.

The intended HUD is a small panel near each hero containing item icons. Position tracking, item data acquisition and UI injection are separate engineering problems. Test each independently before combining them.

A compliant implementation must not reveal information the ordinary client does not expose under current game visibility rules.
