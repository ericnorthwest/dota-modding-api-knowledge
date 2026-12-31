# Inventory Tracker HUD — feasibility and implementation plan

## Product concept

A compact row or column of item icons appears beside a hero on screen. It follows the hero's projected world position and updates when currently available item data changes.

The requested coverage is all ten players. Treat this as a goal, not an assumption: data and visibility policy must be verified for each player.

## Critical unknowns

The TypeScript declarations document building blocks for:
- player IDs and hero entity indices;
- player item entity-index arrays;
- entity world positions;
- per-slot inventory lookup;
- item texture identifiers;
- world-to-screen projection.

They do not prove that all these features are accessible in the ordinary matchmaking HUD or that every opponent's inventory is available. The project is blocked until normal-client runtime tests pass.

## Phase 0 — prove the execution context

1. Identify a candidate Panorama panel/context loaded in the ordinary Dota client.
2. Determine how a local VPK can replace or extend that exact UI resource path without executable patching.
3. Confirm whether the game loads the script and layout. Log a unique diagnostic marker.
4. Confirm the panel can be displayed without breaking the standard HUD.
5. Verify the same behavior after restarting the client and after a Dota update if possible.

Deliverable: a tiny test VPK or proof that this is not supported by the available toolchain. Do not build the Inventory HUD before this gate passes.

## Phase 1 — local hero diagnostic

Collect only local-player data:
- local player ID;
- hero entity index;
- entity validity and hero status;
- world coordinates from Entities.GetAbsOrigin;
- screen projection;
- item entity indices from Game.GetPlayerItems;
- item icon name from the item API.

Show raw diagnostic text, not the finished overlay. Confirm no exceptions, stale references or inconsistent IDs.

## Phase 2 — inventory model

Build a normalized internal record:

    PlayerInventorySnapshot {
      playerId,
      heroEntityIndex,
      itemEntities,
      iconIdentifiers,
      observedAt,
      availabilityState
    }

Use explicit states:
- available: values were actually returned and validated.
- unavailable: API did not provide data.
- not-visible: client visibility rules do not permit presentation.
- invalid-entity: entity index is no longer valid.
- unknown: no reliable conclusion.

Do not translate unavailable into an empty inventory. Empty inventory and unavailable inventory are different states.

Test main inventory, backpack, stash where appropriate, neutral item slot, empty slots, consumed/sold/dropped items, item transfer, charges, death and respawn, illusion/clone handling.

The item-slot range and exact mapping must be verified against current UI behavior and declarations.

## Phase 3 — world projection

1. Get current hero origin.
2. Determine a stable vertical offset. Candidate data includes Entities.GetHealthBarOffset, but its suitability for this overlay must be tested.
3. Project the adjusted point using either Game.WorldToScreenX/Y or GameUI.WorldToScreenXYClamped.
4. Normalize coordinate convention (pixels vs 0..1) before CSS positioning.
5. Hide the overlay when invalid, behind the camera or outside the useful screen rectangle.
6. Handle camera movement, resolution changes, HUD scaling and flipped HUD.

Do not assume that world-to-screen coordinates represent pixels unless measured.

## Phase 4 — multi-player coverage and visibility

Add players one at a time:
1. Local hero.
2. Allies.
3. Visible enemies.
4. Fogged/out-of-vision enemies — expected to be unavailable and must stay hidden unless the normal client explicitly exposes an allowed state.

The final feature must never reveal hidden inventory. Do not scrape memory, decode traffic, infer stale state or bypass game visibility.

Use an explicit visibility gate before rendering item icons. If the correct visibility API is not known, leave the panel hidden for that player and mark the blocker.

## Phase 5 — overlay UI

Suggested initial display:
- Vertical strip of up to six square item icons.
- Small team-colour border.
- Optional player name.
- Configurable icon size and offset.
- Compact dark background.
- Stable panel per hero.
- Collision avoidance when heroes overlap on screen.

Do not spend time on polishing until data and projection tests pass.

## Phase 6 — performance and state

- Keep panel instances stable.
- Poll/project positions at a measured moderate cadence.
- Refresh inventories less often than position.
- Prefer events where they are documented and confirmed available.
- Cache icon identifiers and static image paths.
- Avoid repeating expensive lookups for unchanged state.
- On invalid entity or player state, remove stale UI immediately.
- Never cache enemy items beyond the period where the client legitimately exposes them.

## Acceptance criteria

- Custom Panorama script is proven to load in the target normal-client context.
- Local player's item icons match the game UI.
- Ally and visible-enemy data behavior is explicitly tested.
- Hidden enemy inventory remains hidden.
- Icons track hero coordinates without coordinate-scale errors.
- Panels handle death, respawn, missing hero, out-of-frame hero and resolution changes.
- No persistent exceptions or stale item panels.
- VPK passes integrity/structure checks.
- User receives a test report that distinguishes verified from unverified behavior.

## Stop conditions

Stop and report a technical blocker if no supported VPK mount path for dynamic Panorama script can be identified, the script cannot run in the target HUD context, the client does not expose required item information, or implementation would require memory injection, network interception, executable modification or visibility bypass.
