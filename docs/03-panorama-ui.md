# Panorama UI fundamentals

Panorama is Dota 2's user-interface framework. UI resources may include layout markup, stylesheets, JavaScript, images, localization and other UI resources. The current TypeScript declarations describe parts of its scripting API; they do not prove that an arbitrary new layout/script can be mounted in every Dota client context.

## Keep these workflows separate

### Static UI resource replacement
Examples: replace an existing hero portrait, ability icon, scoreboard image or minimap texture with a resource at the matching path. The current ModKit pictures workflow handles selected static hero UI pictures.

### Dynamic Panorama UI
Examples: create a panel at runtime, update it as entities move, or attach a panel's position to a hero's screen coordinates. This requires a runtime script to be loaded in a suitable Panorama context, access to the relevant APIs, and a way to include the UI resources in a local modification. These are separate preconditions; proving one does not prove the others.

### Custom Game UI
A Custom Game has an addon context and an extension mechanism for its own UI. It is not a drop-in proof that the same custom UI can be injected into the normal matchmaking HUD.

## Typical development stack

- XML-like Panorama layout resources for panels and hierarchy.
- CSS-like Panorama styles for sizing, layout, opacity and positioning.
- JavaScript or TypeScript for runtime logic.
- TypeScript declarations such as @moddota/panorama-types for editor/compiler checking.
- A game-appropriate resource compilation workflow for compiled UI resources.
- VPK only as a packaging container, where the game actually loads the internal paths.

Do not assume web-browser APIs are available. Panorama is a game UI runtime with its own API and sandbox.

## Project architecture proposal

Separate code into modules:
- PlayerSource: enumerate players and get hero entity indices.
- InventorySource: read item entity indices and map them to icon names.
- VisibilityPolicy: decide whether the data is currently permitted/available to display.
- WorldProjection: convert world positions to screen positions.
- HeroOverlay: own one panel per eligible hero.
- Settings: local preferences such as icon size and orientation.
- Diagnostics: log unavailable APIs, invalid entity indices and update timing.

This is an architectural proposal, not proof that all modules can be connected in an ordinary match.

## UI performance principles

- Do not create/destroy panels every frame. Create a stable panel per tracked hero and update its position.
- Separate position refresh from inventory refresh.
- Cache icon paths and panel references.
- Handle invalid/disappearing entities without exceptions.
- Remove or hide panels when a hero is absent or not eligible for display.
- Use throttled updates only after measuring acceptable responsiveness.
- Do not retain stale enemy inventory as if it were current.

## Coordinate notes

The current declarations expose both Game.WorldToScreenX/Y(x, y, z) and GameUI.WorldToScreenXYClamped(vec3). The latter comment states normalized 0..1 output and clamps in front of camera. Do not mix normalized and pixel coordinates. Check actual return behavior in the target UI context and use Game.GetScreenWidth() / GetScreenHeight() only after verifying the coordinate convention.

## First prototype

A safe technical prototype should draw a diagnostics panel for the local hero only, showing:
- player ID;
- hero entity index;
- whether the entity is valid;
- world origin;
- projected screen coordinates;
- item entity indices returned by the permitted client API.

Do not display other players' item details until the runtime test establishes what is exposed and permitted.
