# Instructions for AI agents

## Mission

Assist with Dota 2 client-side modding, VPK packaging, Source 2 resource inspection and Panorama UI research. The current target project is Inventory Tracker HUD: item icons positioned near hero models.

## Mandatory reading

At the start of every task, read:
1. README.md
2. docs/00-scope-and-terminology.md
3. Relevant technical pages in docs/
4. The upstream declarations in vendor/panorama-types/types/ when writing or reviewing Panorama TypeScript.

For Dota 2 cosmetic changes, also consult the current Dota 2 Mod Manager skill and its references:
https://github.com/dota2modmanager/dota2-mod-manager/tree/main/skills/dota2-modding

## Evidence rules — no invented APIs

- Never invent a Panorama method, event name, signature, resource path, compiler option or ModKit command.
- Before using an API, search the vendored declarations and quote the exact signature in notes or code comments.
- Type declarations are not runtime proof. Label claims as DOCUMENTED, RUNTIME-VERIFIED, UNVERIFIED or UNSUPPORTED.
- Do not silently promote DOCUMENTED to RUNTIME-VERIFIED.
- If a method is missing from declarations, do not assume it exists. Search current first-party or upstream source evidence before proposing it.

## Context separation

Keep these systems distinct:
1. Cosmetic resource replacement through VPK.
2. Panorama client UI.
3. Dota 2 Custom Games (server-side Lua / game-mode scripting).
4. Dota 2 Workshop Tools and Source 2 resource compilation.
5. The Dota 2 Mod Manager application and its ModKit CLI.

Do not use a Custom Games API as proof that the same function can be called from ordinary matchmaking HUD code.

## Safety and fairness

- Never inspect or read the Dota 2 process memory.
- Never use DLL injection, executable patching, code hooks, network interception, packet decoding or anti-cheat evasion.
- Never bypass fog of war or reveal hidden enemy state.
- Only display data exposed to the client under normal game rules and current game visibility.
- Unknown or unavailable information must remain unknown. Do not infer hidden enemy inventory from purchases, player ID, stale caches or external data.
- Before recommending use in online matchmaking, tell the user to verify current Valve rules and the game's own restrictions. Do not claim that a VPK modification is officially supported or guaranteed safe.

## Development workflow

1. Establish the exact feature and execution context.
2. Check feasibility with a minimal diagnostic prototype before implementing the full UI.
3. Record the game build, ModKit commit/version, OS, launch context and test conditions.
4. Implement one feature at a time.
5. Keep generated files under a project work directory; do not overwrite original game files.
6. Build a VPK only after all resource inputs are valid.
7. Run structural checks and inspect the resulting package.
8. Test in an allowed local environment.
9. Report exactly what was tested and what remains unverified.

## Inventory HUD gates

Do not implement the complete HUD until all these questions have evidence-based answers:
- Can the intended Panorama context load a custom script in the ordinary Dota client?
- Can the script get the hero entity for each player?
- Can it get the player's item entity indices?
- Can item indices be mapped to icon texture paths without guessing?
- Which inventory slots are exposed, and how are backpack/neutral slots represented?
- What data does the client expose for enemy heroes under fog and outside vision?
- Can the panel be anchored to world-to-screen coordinates in this context?
- Can the modification be loaded as a local VPK without modifying executable code?

If any requirement fails, document the blocker and propose a compliant alternative, such as a static scoreboard panel using only normally exposed information, or a Custom Game prototype. Do not bypass the missing capability.

## Required output for coding tasks

- Files changed and their purpose.
- Source/API signature used for every nontrivial API call.
- Build commands actually executed.
- Errors and warnings actually observed.
- Test matrix and results.
- Known limitations.
- No claims of success without a successful command or test result.
