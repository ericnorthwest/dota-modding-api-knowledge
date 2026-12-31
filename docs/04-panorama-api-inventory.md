# Panorama API reference for Inventory HUD

## Source of truth

Vendored declarations in vendor/panorama-types/types/api.d.ts come from ModDota's @moddota/panorama-types package. Source commit and license are recorded in SOURCES.md.

Relevant declaration names/signatures are transcribed below for convenient retrieval. For exact types and updates, inspect the vendored .d.ts file.

## Player API

The declarations expose these methods on the player binding (Players in Panorama scripts):

    GetMaxPlayers(): number;
    GetLocalPlayer(): PlayerID;
    IsValidPlayerID(iPlayerID: PlayerID): boolean;
    GetPlayerName(iPlayerID: PlayerID): string;
    GetPlayerHeroEntityIndex(iPlayerID: PlayerID): EntityIndex;
    GetTeam(iPlayerID: PlayerID): DOTATeam_t;
    GetSelectedHeroID(iPlayerID: PlayerID): HeroID;
    GetPlayerSelectedHero(iPlayerID: PlayerID): string;
    GetPlayerIDsOnTeam(nTeam: DOTATeam_t): PlayerID[];

GetPlayerHeroEntityIndex returns the entity index of the hero controlled by that player. Always validate the returned index before using it.

## Game API

The declarations expose:

    GetPlayerItems(nPlayerID: PlayerID): ItemEntityIndex[];
    GetScreenWidth(): number;
    GetScreenHeight(): number;
    WorldToScreenX(x: number, y: number, z: number): number;
    WorldToScreenY(x: number, y: number, z: number): number;

Game.GetPlayerItems is declared on the Game binding, not on Players. Its documentation comment says it gets information about the player's items. The returned array contains item entity indices. Do not assume its order, slot semantics or visibility behavior without testing.

## Entity API

The declarations expose:

    GetAbsOrigin(nEntityIndex: EntityIndex): [number, number, number];
    GetHealthBarOffset(nEntityIndex: EntityIndex): number;
    GetTeamNumber(nEntityIndex: EntityIndex): DOTATeam_t;
    IsValidEntity(nEntityIndex: EntityIndex): boolean;
    IsHero(nEntityIndex: EntityIndex): boolean;
    IsRealHero(nEntityIndex: EntityIndex): boolean;
    IsAlive(nEntityIndex: EntityIndex): boolean;
    GetNumItemsInStash(nEntityIndex: EntityIndex): number;
    GetNumItemsInInventory(nEntityIndex: EntityIndex): number;
    GetItemInSlot(nEntityIndex: EntityIndex, nSlotIndex: number): ItemEntityIndex;
    GetUnitName(nEntityIndex: EntityIndex): string;

GetItemInSlot returns an item entity index for the requested slot. The declaration does not define the complete slot-index map in this section. Derive/test the valid slot indices in the actual build; do not assume the first six indices or that stash, backpack and neutral slots share one range.

## Item API

The declarations expose:

    GetAbilityTextureSF(nEntityIndex: ItemEntityIndex): string;
    GetCurrentCharges(nEntityIndex: ItemEntityIndex): number;
    GetSecondaryCharges(nEntityIndex: ItemEntityIndex): number;
    GetDisplayedCharges(nEntityIndex: ItemEntityIndex): number;
    ShouldDisplayCharges(nEntityIndex: ItemEntityIndex): boolean;

Use the returned texture identifier as a clue for locating the correct icon resource. Verify the Panorama image path and whether the identifier is empty/valid for the current item. Do not invent a path prefix or assume the texture is always available.

## Ability API

The declarations expose:

    GetAbilityName(nEntityIndex: AbilityEntityIndex): string;
    GetAbilityTextureName(nEntityIndex: AbilityEntityIndex): string;

These are ability methods, not a substitute for item lookup. Do not call an item entity index a generic ability index without validating the type/contract.

## GameUI projection API

The declarations also expose:

    WorldToScreenXYClamped(vec3: [number, number, number]): [number, number, 0];

The declaration comment says this returns a normalized 0..1 position and clamps the coordinate to stay in front of camera. It belongs to the GameUI binding, unlike Game.WorldToScreenX/Y. Check the exact UI context and behavior before choosing one projection method.

## What the declarations do NOT establish

- That the full inventory of every enemy player is exposed in normal matchmaking.
- That hidden/fogged enemies' items may be displayed.
- That the declarations' API is callable from a particular HUD panel script.
- That a local VPK can add and mount a new dynamic HUD script.
- That item entity indices are stable across frames or hero replacement.
- That slot indices are identical across all current Dota versions.

## Runtime verification procedure

1. Confirm the script loads in the intended Panorama context.
2. Log the method's existence/type without invoking unknown methods.
3. Call only a documented method with validated IDs.
4. Record return values for local hero, ally hero and visible enemy in a controlled test.
5. Repeat for a fogged enemy and a hero outside the camera, but never attempt to bypass visibility.
6. Record game build and exact context.
7. Report DOCUMENTED versus RUNTIME-VERIFIED separately.

The types are maintained upstream and can become stale. Check repository activity and compare current declarations before relying on these signatures in a future Dota build.
