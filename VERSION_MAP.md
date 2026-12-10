# VERSION_MAP.md — chapter/season to engine mapping (resolved)

Source of truth for the mapping: `ue_versions.md` (root repo) and `README.md` (duplicate). Engine trees on disk: one nested extracted tree per release branch
`<root>\UnrealEngine-<v>\UnrealEngine-<v>\Engine\` with `Build\Build.version` giving Major.Minor.Patch + BranchName + CompatibleChangelist.

## Resolved mapping table

| Chapter and season | Engine | Source branch | On-disk tree used | Resolution confidence |
| :--- | :--- | :--- | :--- | :--- |
| Ch.1 S1 | UE4.16–UE4.19 | 4.16 → 4.19 | 4.16 (lower bound) + 4.19 (upper bound) | certain |
| Ch.1 S2 | UE4.19–UE4.20 | 4.19 → 4.20 | 4.19 + 4.20 | certain |
| Ch.1 S3 | UE4.20 | 4.20 | 4.20 | certain |
| Ch.1 S4 | UE4.20 | 4.20 | 4.20 | certain |
| Ch.1 S5 | UE4.21 | 4.21 | 4.21 | certain |
| Ch.1 S6 | UE4.21 | 4.21 | 4.21 | certain |
| Ch.1 S7 | UE4.21–UE4.22 | 4.21 → 4.22 | 4.21 + 4.22 | certain |
| Ch.1 S8 | UE4.23 | 4.23 | 4.23 | certain |
| Ch.1 S9 | UE4.23 | 4.23 | 4.23 | certain |
| Ch.1 S10 | UE4.24–UE4.23 | 4.24 / 4.23 | 4.24 + 4.23 | certain |
| Ch.2 S1 | UE4.24 | 4.24 | 4.24 | certain |
| Ch.2 S2 | UE4.24 | 4.24 | 4.24 | certain |
| Ch.2 S3 | UE4.26 | 4.26 | 4.26 | certain |
| Ch.2 S4 | UE4.26 | 4.26 | 4.26 | certain |
| Ch.2 S5 | UE4.26 | 4.26 | 4.26 | certain |
| Ch.2 S6 | UE4.26.1 | 4.26 branch (patch not listed) | 4.26 tree (CompatibleChangelist 14830424, 4.26.2-class) | derived |
| Ch.2 S7 | UE4.26.1 | 4.26 branch | 4.26 tree | derived |
| Ch.2 S8 | UE4.26.1 | 4.26 branch | 4.26 tree | derived |
| Ch.3 S1 | UE5.0 | 5.0 | 5.0 | certain |
| Ch.3 S2 | UE5.1 | 5.1 | 5.1 | certain |
| Ch.3 S3 | UE5.1 | 5.1 | 5.1 | certain |
| Ch.3 S4 | UE5.x (no exact branch) | interpolated 5.1–5.3 | 5.1 → 5.2 → 5.3 | derived (see below) |
| Ch.4 S1 | UE5.1.0 | 5.1 | 5.1 tree (5.1.1 patch class) | derived |
| Ch.4 S2 | UE5.1.1 | 5.1 | 5.1 tree (PatchVersion=1) | certain |
| Ch.4 S3 | UE5.2 | 5.2 | 5.2 | certain |
| Ch.4 S4 | UE5.3 | 5.3 | 5.3 | certain |
| Ch.4 S OG | UE5.4 | 5.4 | 5.4 | certain |
| Ch.5 S1–S3 | UE5.5 | 5.5 | 5.5 | certain |

## Resolved open items

### Chapter 3 season 4 — which engine generation it matches

The table marks it `UE5.X / no exact branch (5.0–5.9 active; ue5-main)`. The on-disk 5.x trees let us bound it:

- 5.0 (Changelist 19505902): introduces Large World Coordinates (FVector/FRotator/FQuat/FTransform → `double`) and FName outline number, but NO Iris (not present).
- 5.1 (Changelist 23058290): same generation as 5.0; adds `UE_FNAME_OUTLINE_NUMBER` macro (default 0), deprecates EFindName on Number ctors; no Iris.
- 5.2 (Changelist 25360045): same generation; Iris NOT present (Iris lives under `Runtime/Experimental/Iris` starting 5.3).
- 5.3 (Changelist 27405482): Iris present (`Runtime/Experimental/Iris/Core/Public/Iris/ReplicationSystem/ReplicationSystem.h`), CVar `net.Iris.UseIrisReplication` switches it on; `ServerReplicateActors` still exists but is bypassed when Iris is on.

**Resolution:** Chapter 3 season 4 sits between UE5.1 and UE5.3 in the Fortnite lineage (it shipped after Ch.3 S3/5.1 and before Ch.4 S1/5.1.1–5.2-era). Given the on-disk evidence, the safest runtime detection is:

1. Read `Build.version` Major.Minor.Patch → narrows to 5.0/5.1/5.2/5.3-class.
2. If `FName` members are `ComparisonIndex + Number` only (8 bytes shipping) → 5.0/5.1/5.2/5.3 all match (same).
3. If `net.Iris.UseIrisReplication` CVar exists / Iris replication system symbols present → generation ≥ 5.3.
4. If `FSoftObjectPath` holds `FTopLevelAssetPath AssetPath` (not `FName AssetPathName`) → generation ≥ 5.1 (deprecated `AssetPathName` accessor since 5.1).
5. If `UFunction::Func` is private `FNativeFuncPtr` and `UObject::ProcessEvent` virtual at Object.h (~1417 region in 5.4; ~1388 in 5.2) → 5.x confirmed.

**Verdict for Ch.3 S4:** treat as UE5.1–5.2 generation unless Iris symbols are found (then ≥5.3). No structural break between 5.1 and 5.2 in the object system, name pool, or UObject virtuals (all confirmed identical in drafts group_E/group_F). The distinguishing feature is Iris (5.3+). Recorded as `derived` with runtime checks above.

### Ranges straddling two engines

| Range | Season(s) | What changes inside the range | Runtime detection |
| :--- | :--- | :--- | :--- |
| Ch.1 S1 | 4.16→4.19 | FNameEntry.HashNext goes raw→`TAtomic<FNameEntry*>` (4.19); NameHashHead/NameHashTail `TAtomic` (4.19); `PreSaveRoot` drops out-param (4.19); StatID guard `STATS`→`STATS||ENABLE_STATNAMEDEVENTS` (4.19) | Check NameTypes.h for TAtomic on FNameEntry::HashNext; check Object.h PreSaveRoot signature |
| Ch.1 S2 | 4.19→4.20 | `ENABLE_STATNAMEDEVENTS`→`ENABLE_STATNAMEDEVENTS_UOBJECT` rename (4.20); Replication Graph plugin appears (4.20) | grep `ENABLE_STATNAMEDEVENTS_UOBJECT`; check Plugins/Runtime/ReplicationGraph presence |
| Ch.1 S7 | 4.21→4.22 | EObjectFlags drops `RF_StrongRefOnFrame`; EInternalObjectFlags drops `HadReferenceKilled`; UStruct gains `FStructBaseChain`/fast IsChildOf; UArrayProperty `CountBytes const`; FScriptSetHelper::FindElementPtrFromHash added; `TNameEntryArray` max 2M→4M names; FNameEntry member order swapped; FName loses CompositeComparisonValue | Check ObjectMacros.h RF_StrongRefOnFrame presence; check NameTypes.h TNameEntryArray max |
| Ch.1 S10 | 4.24→4.23 | Actually maps to both 4.23 and 4.24 (same generation; FName pool present in both). 4.24 adds `AGameModeBase::InitGameState`, `RestartPlayerAtPlayerStart`, `RestartPlayerAtTransform`; Object.h/UObjectBase.h/NameTypes.h/UObjectArray.h/Class.h/UnrealType.h/WeakObjectPtr.h differ by hash vs 4.23 (line shifts only; semantics identical per draft) | Build.version MinorVersion 23 vs 24; check GameModeBase.h for InitGameState |

No version inside any range introduces the `UProperty`→`FField` migration (that lands in 4.26 per on-disk evidence; not bracketed by any Fortnite season range), nor large-world-coordinate `double` FVector (lands at 5.0, bracketed only by Ch.3 S1 which is exactly 5.0).

## Absent / interpolated

- 4.17, 4.18: absent on disk → bounded by 4.16/4.19. See `MISSING_SOURCES.md`.
- 4.25: absent → the UProperty→FField migration can't be placed exactly; on-disk shows FField present in 4.26 and absent in 4.24, so migration occurs in (4.24, 4.26]. Treat 4.25 as the migration boundary.
- 4.26.1: same branch as 4.26; use the 4.26 tree.
- 5.1.0 / 5.1.1: single on-disk 5.1 tree (5.1.1 patch class); treat Ch.4 S1 as 5.1.
