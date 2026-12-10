# ue_5.5.md — Unreal Engine 5.5 (delta vs 5.4, group G)

Build: Major=5 Minor=5 Patch=4, CompatibleChangelist=37670630, BranchName="UE5". Tree: `UnrealEngine-5.5\UnrealEngine-5.5\Engine\`.

## Changes vs 5.4 (confirmed)
- `AActor::NetUpdateFrequency`/`MinNetUpdateFrequency` deprecated in favor of accessors (5.5 delta).
- `StructUtils` public dir: ABSENT in 5.4 → PRESENT in 5.5 (`Runtime/CoreUObject/Public/StructUtils`).
- `VerseVM` present in both (`Private\VerseVM`).
- Core object layout unchanged vs 5.4: `UObjectBase` member order (`ObjectFlags|InternalIndex|ClassPrivate|NamePrivate|[ObjectListInternalIndex]|OuterPrivate`) unchanged (UObjectBase.h:311-331); `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` not in UObjectBase.h; `UObject` virtual order assumed unchanged (not re-extracted → unknown); `UFunction`/`UStruct`/`UClass`/`FProperty` members unchanged vs 5.4 (not re-extracted → unknown); `NumElementsPerChunk` unchanged 64*1024 (UObjectArray.h:573); `GUObjectArray` decl unchanged; `WITH_CASE_PRESERVING_NAME` default unchanged (=`WITH_EDITORONLY_DATA` → 0 shipping); `FName` members unchanged; `FFrame`/`FNativeFuncPtr`/`GNatives`/`ProcessEvent`/`Invoke`/`Func` unchanged; `FWeakObjectPtr`/`FLazyObjectPtr`/`TLazyObjectPtr`/`FSoftObjectPath`/`TSoftObjectPtr`/`TSubclassOf`/`TScriptInterface`/`FObjectPtr` unchanged.
- Enum tables: no delta located (not re-extracted → unknown).

## Unknown for 5.5
All of sections 12-20 (engine framework, networking, GameMode, console, GAS, misc, anchors, structurals) UNKNOWN. Remaining 5.5 deltas pending full source diff. Bounded by 5.4 (`ue_5.4.md`) unless noted.
