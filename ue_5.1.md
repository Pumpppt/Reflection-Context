# ue_5.1.md — Unreal Engine 5.1 (delta vs 5.0, group E)

Build: Major=5 Minor=1 Patch=1, CompatibleChangelist=23058290, BranchName="++UE5+Release-5.1". Tree: `UnrealEngine-5.1\UnrealEngine-5.1\Engine\`. Used for 5.1.0 (Ch.4 S1) and 5.1.1 (Ch.4 S2) — patch class not separately listed.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 5.0 (confirmed)
- `FName`: new `UE_FNAME_OUTLINE_NUMBER` macro (default 0) (NameTypes.h:36-38). When set, `Number` is not directly stored (compile error); `FScriptName`/`FMemoryImageName` refactored. `EFindName` deprecated on Number ctors (`UE_DEPRECATED(5.1, ...)`, NameTypes.h:920-971). Shipping `FName` layout unchanged: `ComparisonIndex`+`Number`=8 bytes.
- LWC: `FVector`/`FRotator` still `double` (LargeWorldCoordinates.h identical to 5.0) — `estimate` (not re-verified line-by-line).
- `UObjectBase` members/order unchanged: `ObjectFlags`/`InternalIndex`/`ClassPrivate`/`NamePrivate`/`OuterPrivate`; virtuals `~UObjectBase`/`RegisterDependencies`/`DeferredRegister` (line shifts only) (UObjectBase.h:75,92,102,232-244).
- `UObject::GetWorld` unchanged: `#if WITH_ENGINE`, `virtual class UWorld* GetWorld() const` (Object.h:691-696 vs 5.0 :641).
- `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` unchanged (`WITH_EDITORONLY_DATA`, ObjectHandle.h) — `estimate`.

## Unknown for 5.1 (not re-verified)
`FField`/`FProperty` family, `UStruct`/`UFunction`/`UClass`, `UObjectArray`, pointers, enum tables, containers/math, engine framework, networking, GameMode lifecycle, console, GAS, misc, anchors — all marked UNKNOWN (not re-verified against 5.1 sources). Bounded by 5.0 (`ue_5.0.md`) unless noted.

## Deltas vs next (5.2)
See `ue_5.2.md`. 5.2: same core layout as 5.1; `FSoftObjectPath` changes to `FTopLevelAssetPath AssetPath` (deprecated `AssetPathName` since 5.1); `GetFNameForStatID` virtual added to UObjectBase; math types aliased double via MathFwd.h.
