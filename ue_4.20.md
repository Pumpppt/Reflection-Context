# ue_4.20.md — Unreal Engine 4.20 (delta vs 4.19, group A)

Build: Major=4 Minor=20 Patch=3, CompatibleChangelist=4212847, IsPromotedBuild=0, BranchName="++UE4+Release-4.20". Tree: `UnrealEngine-4.20\UnrealEngine-4.20\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 4.19 (confirmed from source)
- `UObjectBase`: `StatID` macro renamed `ENABLE_STATNAMEDEVENTS` → `ENABLE_STATNAMEDEVENTS_UOBJECT`; guard `#if STATS || ENABLE_STATNAMEDEVENTS_UOBJECT`; `StatIDStringStorage` `#if ENABLE_STATNAMEDEVENTS_UOBJECT` (UObjectBase.h:242-249). Other members/virtuals unchanged.
- `UObject`/`UStruct`/`UFunction`/`UClass`/`UProperty`: no structural change located in sampled headers; slot mapping same as 4.16/4.19 (`derived`, verify at runtime).
- Names: `FName`/`FNameEntry` confirmed same as 4.19 (TAtomic HashNext/NumElements/NameHashHeadTail). `WITH_CASE_PRESERVING_NAME` still off in shipping.
- `UObjectArray`: flat `FFixedUObjectArray` still used; no `NumElementsPerChunk`; `GUObjectArray` same site.
- Pointers: `FSoftObjectPath`/`TSoftObjectPtr` still absent. Enum tables unchanged.

## New: Replication Graph plugin
Present: `Engine/Plugins/Runtime/ReplicationGraph/ReplicationGraph.Build.cs` (Build.cs:5). Entry points / node classes NOT extracted (see UNKNOWN.md). Fortnite Ch.2 S3+ uses it.

## Unknown for 4.20 (not re-read)
Sections 9, 12, 13, 15, 16, 18, 19, 20. Replication Graph node details not extracted. See `ue_4.16.md` baseline.

## Deltas vs next (4.21)
See `ue_4.21.md`. Fortnite Ch.1 S2 (4.19–4.20 range): detect the 4.19→4.20 break via `ENABLE_STATNAMEDEVENTS_UOBJECT` rename and Replication Graph plugin presence (see `VERSION_MAP.md`).
