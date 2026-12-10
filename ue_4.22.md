# ue_4.22.md — Unreal Engine 4.22 (delta vs 4.21, group B)

Build: Major=4 Minor=22 Patch=3, CompatibleChangelist=5660361, BranchName="++UE4+Release-4.22". Tree: `UnrealEngine-4.22\UnrealEngine-4.22\Engine\`.

## Changes vs 4.21 (confirmed from source)
- `UStruct`: gains `FStructBaseChain` (`USTRUCT_FAST_ISCHILDOF_IMPL`); `IsChildOf` uses TArray-based struct chain; extra `#include` "UObject/ReflectedTypeAccessors.h" / "FallbackStruct.h".
- Names: `TNameEntryArray` max 4M names (was 2M); `FNameEntry` member order swapped (`HashNext` public before `Index` private); `FName` drops `CompositeComparisonValue`; `operator==` uses bitwise `&`; `FName(TCHAR*,int32,EFindName)` gains `bSplitName=true` param (NameTypes.h:517,127-133,687,938).
- `EObjectFlags`: drops `RF_StrongRefOnFrame` (0x1000000). `EInternalObjectFlags`: drops `HadReferenceKilled` (1<<31); adds `UnusedFlag = 1 << 31` comment.
- `UArrayProperty::CountBytes` becomes `const`; `FScriptSetHelper::GetKeyPtr` drops `+KeyOffset`; `FScriptSetHelper::FindElementPtrFromHash` added; `UObjectPropertyBase` serialize functions add `FUObjectSerializeContext*` param; `USoftObjectProperty` adds `NetSerializeItem`/`LoadObjectPropertyValue`.
- `UObjectBaseUtility::IsA` simplified (fast outer-walk path removed); `GetParentNativeClass` added; `USE_LIGHTWEIGHT_UOBJECT_STATS_FOR_HITCH_DETECTION` added.
- Everything else (object layout, UObject virtual order, UProperty members, UObjectArray chunked 65536, FName shipping layout, pointers) unchanged vs 4.21 (`derived`/assumed for un-re-verified sections).

## Unknown for 4.22
Sections 12-20 not re-verified; assume unchanged vs 4.21 unless listed above (`estimate`). GAS absent. `ensure()` compiles out in shipping.

## Deltas vs next (4.23)
See `ue_4.23.md`. Major: FName pool introduced (replaces GNames table); `FNamePoolShards` 16 shipping/1024 case-preserving; `FNameEntryHeader` with `bIsWide`/`Len` or `LowercaseProbeHash`/`Len`.
