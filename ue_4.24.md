# ue_4.24.md — Unreal Engine 4.24 (delta vs 4.23, group C)

Build: Major=4 Minor=24 Patch=3, CompatibleChangelist=10570792, BranchName="++UE4+Release-4.24". Tree: `UnrealEngine-4.24\UnrealEngine-4.24\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 4.23
Header hash-compare (group C draft): `Stack.h` and `SoftObjectPath.h` IDENTICAL between 4.23 and 4.24 (so `FFrame` layout and `FSoftObjectPath` members unchanged). `UObjectBase.h`/`Object.h`/`NameTypes.h`/`UObjectArray.h`/`Class.h`/`UnrealType.h`/`WeakObjectPtr.h` DIFFER (line-number shifts only; semantics identical per draft — not re-read line-by-line for 4.24, marked `derived`).
- `AGameModeBase::InitGameState()` added (GameModeBase.h:68); `RestartPlayerAtPlayerStart()` (:418); `RestartPlayerAtTransform()` (:422).
- Everything else assumed unchanged vs 4.23 until confirmed: `FName` pool present (same generation), `FName` shipping 8 bytes, `UObjectArray` chunked 65536, `FField`/`FProperty` absent (migration in 4.25+), `UObject` virtual order same, `ProcessEvent` slot mapping same as 4.23 (`derived`, verify at runtime).

## Unknown for 4.24
All section deltas not re-verified line-by-line: object members beyond the hash-compare, networking structs, GameMode beyond the three additions, console, GAS (absent), anchors. `FConsoleVariableBase` absent; `GEngineVersion`/`ENGINE_VERSION_*` macros not in Build.h (UBT-injected).

## Deltas vs next (4.26)
See `ue_4.26.md`. Major: `FField`/`FProperty` migration DONE in 4.26 (present in 4.26, absent in 4.24 → boundary 4.25, not on disk). `ChildProperties(FField*)` added to UStruct. `USoftObjectProperty`/`FFieldPathProperty` appear.
