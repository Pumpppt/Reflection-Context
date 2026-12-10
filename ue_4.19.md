# ue_4.19.md — Unreal Engine 4.19 (delta vs 4.16, group A)

Build: Major=4 Minor=19 Patch=2, CompatibleChangelist=3944462, IsPromotedBuild=1, BranchName=(empty). Tree: `UnrealEngine-4.19\UnrealEngine-4.19\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 4.16 (confirmed from source)
- `UObjectBase`: `StatID`/`CreateStatID` guard changed `#if STATS` → `#if STATS || ENABLE_STATNAMEDEVENTS`; added `mutable PROFILER_CHAR* StatIDStringStorage` `#if ENABLE_STATNAMEDEVENTS` (UObjectBase.h:33,146-164,241-248). Other members/virtuals unchanged.
- `UObject` (Object.h): `PreSaveRoot` signature changed — dropped `TArray<FString>& AdditionalPackagesToCook` out-param; now `virtual bool PreSaveRoot(const TCHAR* Filename)` (Object.h:172). `GetWorld` still `#if WITH_ENGINE`. Other virtuals unchanged. Slot mapping same as 4.16 (`derived`, verify at runtime).
- Names (NameTypes.h): `FNameEntry.HashNext` → `TAtomic<FNameEntry*>` (was raw pointer); `TStaticIndirectArrayThreadSafeRead.NumElements` → `TAtomic<int32>`; `NameHashHead`/`NameHashTail` → `TAtomic<FNameEntry*>`. `FName` layout unchanged (ComparisonIndex, optional DisplayIndex, Number/CompositeComparisonValue). `WITH_CASE_PRESERVING_NAME` still defaults `WITH_EDITORONLY_DATA` → off in shipping. Added `INVALID_OBJECTPATH_CHARACTERS` macro and `FName::CompareIndexes`.
- `UObjectArray`: flat `FFixedUObjectArray` still used; no `NumElementsPerChunk`. `GUObjectArray` same site.
- Pointers/Enums: `FWeakObjectPtr`/`FLazyObjectPtr` unchanged; `FSoftObjectPath`/`TSoftObjectPtr` still absent; enum tables unchanged locations/values.

## Unchanged (confirmed same as 4.16)
`UObjectBaseUtility`, `UStruct`/`UFunction`/`UClass`/`UProperty` members, `FFrame` layout, `ProcessEvent`/`ProcessConsoleExec` signatures.

## Unknown for 4.19 (not re-read in extraction pass; paths checked only)
Sections 9 (exec macros/.cpp), 12 (containers/math details), 13-15 (engine framework details beyond 4.16), 16 (GetMaxTickRate not re-verified), 17 (GAS absent), 18-20 (anchors/cpp/structurals). See `ue_4.16.md` for the 4.16 baseline these are bounded by.

## Deltas vs next (4.20)
See `ue_4.20.md`. Fortnite Ch.1 S1 (4.16–4.19 range): detect the 4.16→4.19 break via `TAtomic` on `FNameEntry::HashNext`/`NameHashHead` and the `PreSaveRoot` signature (see `VERSION_MAP.md`).
