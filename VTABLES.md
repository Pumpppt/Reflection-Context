# VTABLES.md — ordered virtual function lists

Config assumed for slots: Win64 Shipping (`UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1` for game binaries). Pointers = 8 bytes. Every virtual declared under `#if WITH_EDITOR` / `#if WITH_EDITORONLY_DATA` is ABSENT in shipping; every virtual under `#if WITH_ENGINE` is PRESENT in a game build. `STATS`-guarded virtuals/members are present only with `STATS=1`.

## Slot formula

For a class with bases, the vtable is the concatenation of base virtuals (in base declaration order) followed by the derived class's own virtual declarations, in declaration order, **excluding** any virtual guarded by a preprocessor condition that is false in shipping. An override of a base virtual reuses the base slot (does not add a new slot).

```
slot(Class, Virtual) = (number of virtuals in all base classes, shipping) +
                       (index of Virtual among Class's own shipping virtual declarations, 0-based)
```

For `UObject` (shipping):
- `UObjectBase` virtuals (3): `~UObjectBase`=0, `RegisterDependencies`=1, `DeferredRegister`=2
- `UObjectBaseUtility` virtuals (5): `CanBeClusterRoot`=3, `CanBeInCluster`=4, `CreateCluster`=5, `OnClusterMarkedAsPendingKill`=6, `AddToCluster`=7
- So `UObject`'s own shipping virtuals start at slot 8.

```
slot(UObject, V) = 8 + (position of V among UObject's shipping virtual declarations)
```

The consumer can compute the exact slot per build by counting `#if`-filtered virtual declarations before `V` in `Runtime/CoreUObject/Public/UObject/Object.h`. Slots below are `derived` estimates from that count; mark `verify at runtime` in the consumer.

## UObject virtual table — 4.16 (confirmed from Object.h)

Declaration order (shipping-relevant subset; editor-only virtuals removed):
0 `~UObjectBase` [UObjectBase]
1 `RegisterDependencies` [UObjectBase]
2 `DeferredRegister` [UObjectBase]
3 `CanBeClusterRoot` [UObjectBaseUtility]
4 `CanBeInCluster` [UObjectBaseUtility]
5 `CreateCluster` [UObjectBaseUtility]
6 `OnClusterMarkedAsPendingKill` [UObjectBaseUtility]
7 `AddToCluster` [UObjectBaseUtility]
8 `GetDetailedInfoInternal`
9 `PostInitProperties`
10 `PostCDOContruct`
11 `PreSaveRoot`
12 `PostSaveRoot`
13 `PreSave`
14 `Modify` ← WITH_EDITOR → excluded in shipping (count drops by 1)
15 `LoadedFromAnotherClass` ← WITH_EDITOR → excluded
16 `PostLoad`
17 `PostLoadSubobjects`
18 `BeginDestroy`
19 `IsReadyForFinishDestroy`
20 `PostLinkerChange` ← WITH_EDITOR → excluded
21 `FinishDestroy`
22 `Serialize` (FArchive&)
23 `ShutdownAfterError`
24 `PostInterpChange`
25 `PreEditChange` ×2 ← WITH_EDITOR → excluded
26 `CanEditChange` ← WITH_EDITOR → excluded
27 `PostEditChangeProperty` ← WITH_EDITOR → excluded
28 `PostEditChangeChainProperty` ← WITH_EDITOR → excluded
29 `GetTransactionAnnotation` ← WITH_EDITOR → excluded
30 `PreEditUndo` ← WITH_EDITOR → excluded
31 `PostEditUndo` ← WITH_EDITOR → excluded
32 `PostRename`
33 `PostDuplicate` (bool)
34 `PostDuplicate` (EDuplicateMode)
35 `NeedsLoadForClient`
36 `NeedsLoadForServer`
37 `NeedsLoadForEditorGame`
38 `IsEditorOnly`
39 `IsPostLoadThreadSafe`
40 `GetPreloadDependencies`
41 `ExportCustomProperties`
42 `ImportCustomProperties`
43 `PostEditImport` ← WITH_EDITOR → excluded
44 `PostReloadConfig`
45 `Rename`
46 `GetDesc`
47 `GetWorld` ← WITH_ENGINE → present in game shipping
48 `GetNativePropertyValues`
49 `GetResourceSize`
50 `GetResourceSizeEx`
51 `GetExporterName`
52 `GetRestoreForUObjectOverwrite`
53 `AreNativePropertiesIdenticalTo`
54 `GetAssetRegistryTags`
55 `GetAssetRegistryTagMetadata` ← WITH_EDITOR → excluded
56 `IsAsset`
57 `GetPrimaryAssetId`
58 `IsLocalizedResource`
59 `IsSafeForRootSet`
60 `TagSubobjects`
61 `GetLifetimeReplicatedProps`
62 `IsNameStableForNetworking`
63 `IsFullNameStableForNetworking`
64 `IsSupportedForNetworking`
65 `GetSubobjectsWithStableNamesForNetworking`
66 `PreNetReceive`
67 `PostNetReceive`
68 `PostRepNotifies`
69 `PreDestroyFromReplication`
70 `BuildSubobjectMapping`
71 `GetConfigOverridePlatform`
72 `ProcessEvent` ← **key target**
73 `GetFunctionCallspace`
74 `CallRemoteFunction`
75 `ProcessConsoleExec`
76 `RegenerateClass`
77 `MarkAsEditorOnlySubobject`

**4.16 shipping estimate:** `ProcessEvent` ≈ slot 72, `GetFunctionCallspace` ≈ 73, `CallRemoteFunction` ≈ 74, `ProcessConsoleExec` ≈ 75. `GetWorld` ≈ 47 (WITH_ENGINE on). `PostLoad` ≈ 16. These are `derived` counts from Object.h:154-690; exact value must be verified at runtime by scanning the vtable for the `ProcessEvent` code anchor.

Note: 4.16 `UObject` adds no member variables of its own (state lives in bases); `GetWorld` returns `class UWorld*`.

## UObject virtual table — 4.19 (delta vs 4.16)

Same virtual order as 4.16; `PreSaveRoot` signature changed (dropped `TArray<FString>&` out-param) but slot unchanged. All other UObject virtuals confirmed same (4.19:Object.h).

## UObject virtual table — 4.20 (delta vs 4.19)

Same virtual order as 4.19; no structural change located in sampled headers. Slot mapping identical to 4.16/4.19.

## UObject virtual table — 4.21 (confirmed from Object.h)

Same 8 base slots (3+5). UObject virtuals in declaration order (shipping-relevant):
8 `GetDetailedInfoInternal`
9 `PostInitProperties`
10 `PostCDOContruct`
11 `PreSaveRoot`
12 `PostSaveRoot`
13 `PreSave`
14 `Modify` (WITH_EDITOR, excluded)
15 `LoadedFromAnotherClass` (WITH_EDITOR, excluded)
16 `PostLoad`
17 `PostLoadSubobjects`
18 `BeginDestroy`
19 `IsReadyForFinishDestroy`
20 `PostLinkerChange` (WITH_EDITOR, excluded)
21 `FinishDestroy`
22 `Serialize` (FArchive&)
23 `ShutdownAfterError`
24 `PostInterpChange`
25 `PreEditChange` ×2 (WITH_EDITOR, excluded)
26 `CanEditChange` (WITH_EDITOR, excluded)
27 `PostEditChangeProperty` (WITH_EDITOR, excluded)
28 `PostEditChangeChainProperty` (WITH_EDITOR, excluded)
29 `GetTransactionAnnotation` (WITH_EDITOR, excluded)
30 `PreEditUndo` (WITH_EDITOR, excluded)
31 `PostEditUndo` (WITH_EDITOR, excluded)
32 `PostTransacted` (NEW in 4.21, WITH_EDITOR → excluded)
33 `IsSelectedInEditor` (WITH_EDITOR, excluded)
34 `PostRename`
35 `PostDuplicate` ×2
36 `NeedsLoadForClient/Server/TargetPlatform/EditorGame`
37 `IsEditorOnly`
38 `IsPostLoadThreadSafe`
39 `GetPreloadDependencies`
40 `GetPrestreamPackages`
41 `ExportCustomProperties`
42 `ImportCustomProperties`
43 `PostEditImport` (WITH_EDITOR)
44 `PostReloadConfig`
45 `Rename`
46 `GetDesc`
47 `GetWorld` (WITH_ENGINE)
48 `GetNativePropertyValues`
49 `GetResourceSizeEx`
50 `GetExporterName`
51 `GetRestoreForUObjectOverwrite`
52 `AreNativePropertiesIdenticalTo`
53 `GetAssetRegistryTags`
54 `IsAsset`
55 `NotifyObjectReferenceEliminated`
56 `GetPrimaryAssetId`
57 `IsLocalizedResource`
58 `IsSafeForRootSet`
59 `TagSubobjects`
60 `GetLifetimeReplicatedProps`
61 `IsNameStableForNetworking`
62 `IsFullNameStableForNetworking`
63 `IsSupportedForNetworking`
64 `GetSubobjectsWithStableNamesForNetworking`
65 `PreNetReceive`
66 `PostNetReceive`
67 `PostRepNotifies`
68 `PreDestroyFromReplication`
69 `IsDataValid` (WITH_EDITOR)
70 `BeginCacheForCookedPlatformData` ×5 (WITH_EDITOR)
71 `CookAdditionalFiles` (WITH_EDITOR)
72 `BuildSubobjectMapping`
73 `GetFunctionCallspace`
74 `CallRemoteFunction`
75 `ProcessConsoleExec`
76 `RegenerateClass`
77 `MarkAsEditorOnlySubobject`

**4.21 shipping estimate:** `ProcessEvent` — note ProcessEvent is declared at Object.h:1052 in 4.21 but its slot position among the list above must be counted with editor exclusions; approx slot 70-78 region. `GetFunctionCallspace`≈73, `CallRemoteFunction`≈74, `ProcessConsoleExec`≈75. `derived`, verify at runtime.

## UObject virtual table — 4.23 (confirmed from Object.h)

Base slots 0-7 unchanged. UObject shipping virtuals (editor ones excluded):
8 `GetDetailedInfoInternal` 9 `PostInitProperties` 10 `PostCDOContruct` 11 `PreSaveRoot` 12 `PostSaveRoot` 13 `PreSave` 14 `Modify`(excl) 15 `LoadedFromAnotherClass`(excl) 16 `PostLoad` 17 `PostLoadSubobjects` 18 `BeginDestroy` 19 `IsReadyForFinishDestroy` 20 `IsReadyForAsyncPostLoad` 21 `PostLinkerChange`(excl) 22 `FinishDestroy` 23 `Serialize`(FArchive&) 24 `Serialize`(FStructuredArchive::FRecord) 25 `ShutdownAfterError` 26 `PostInterpChange` 27 `PreEditChange`×2(excl) 28 `CanEditChange`(excl) 29 `PostEditChangeProperty`(excl) 30 `PostEditChangeChainProperty`(excl) 31 `PreEditUndo`(excl) 32 `PostEditUndo`(excl) 33 `PostTransacted`(excl) 34 `IsSelectedInEditor`(excl) 35 `PostRename` 36 `PreDuplicate` 37 `PostDuplicate`×2 38 `NeedsLoadForClient/Server/TargetPlatform/EditorGame` 39 `IsEditorOnly` 40 `HasNonEditorOnlyReferences` 41 `IsPostLoadThreadSafe` 42 `IsDestructionThreadSafe` 43 `GetPreloadDependencies` 44 `GetPrestreamPackages` 45 `ExportCustomProperties` 46 `ImportCustomProperties` 47 `PostEditImport`(excl) 48 `PostReloadConfig` 49 `Rename` 50 `GetNativePropertyValues` 51 `GetResourceSizeEx` 52 `GetExporterName` 53 `GetRestoreForUObjectOverwrite` 54 `AreNativePropertiesIdenticalTo` 55 `GetAssetRegistryTags` 56 `IsAsset` 57 `GetPrimaryAssetId` 58 `IsLocalizedResource` 59 `IsSafeForRootSet` 60 `TagSubobjects` 61 `GetLifetimeReplicatedProps` 62 `IsNameStableForNetworking` 63 `IsFullNameStableForNetworking` 64 `IsSupportedForNetworking` 65 `GetSubobjectsWithStableNamesForNetworking` 66 `PreNetReceive` 67 `PostNetReceive` 68 `PostRepNotifies` 69 `PreDestroyFromReplication` 70 `GetConfigOverridePlatform` 71 `OverridePerObjectConfigSection` 72 `ProcessEvent` 73 `GetFunctionCallspace` 74 `CallRemoteFunction` 75 `ProcessConsoleExec` 76 `RegenerateClass` 77 `MarkAsEditorOnlySubobject` 78 `BuildSubobjectMapping`

**4.23 shipping estimate:** `ProcessEvent` ≈ slot 72, `PostLoad` ≈ 16, `GetWorld` ≈ (WITH_ENGINE block ~slot 53-54 region, declared at Object.h:540), `ProcessConsoleExec` ≈ 75. `derived`, verify at runtime.

## UObject virtual table — 4.26 (confirmed from Object.h, 90 declared slots)

Base slots 0-7 unchanged. UObject-declared shipping virtuals (slot = 8 + index):
8 `GetDetailedInfoInternal` 9 `PostInitProperties` 10 `PostCDOContruct` 11 `PreSaveRoot` 12 `PostSaveRoot` 13 `PreSave` 14 `Modify`(excl) 15 `LoadedFromAnotherClass`(excl) 16 `IsReadyForAsyncPostLoad` 17 `PostLoad` 18 `PostLoadSubobjects` 19 `BeginDestroy` 20 `IsReadyForFinishDestroy` 21 `PostLinkerChange`(excl) 22 `FinishDestroy` 23 `Serialize`(FArchive&) 24 `Serialize`(FStructuredArchive::FRecord) 25 `ShutdownAfterError` 26 `PostInterpChange` 27 `PreEditChange`×2(excl) 28 `CanEditChange`(excl) 29 `PostEditChangeProperty`(excl) 30 `PostEditChangeChainProperty`(excl) 31 `PreEditUndo`(excl) 32 `PostEditUndo`(excl) 33 `PostTransacted`(excl) 34 `FactoryTransactionAnnotation`(excl) 35 `IsSelectedInEditor`(excl) 36 `PostRename` 37 `PreDuplicate` 38 `PostDuplicate`(bool) 39 `PostDuplicate`(mode) 40 `NeedsLoadForClient` 41 `NeedsLoadForServer` 42 `NeedsLoadForTargetPlatform` 43 `NeedsLoadForEditorGame` 44 `IsEditorOnly` 45 `IsPostLoadThreadSafe` 46 `IsDestructionThreadSafe` 47 `GetPreloadDependencies` 48 `GetPrestreamPackages` 49 `MoveDataToSparseClassDataStruct`(excl) 50 `GetWorld`(WITH_ENGINE) 51 `GetNativePropertyValues` 52 `GetResourceSizeEx` 53 `GetExporterName` 54 `GetRestoreForUObjectOverwrite` 55 `AreNativePropertiesIdenticalTo` 56 `GetAssetRegistryTags` 57 `GetAssetRegistryTagMetadata`(excl) 58 `IsAsset` 59 `GetPrimaryAssetId` 60 `IsLocalizedResource` 61 `IsSafeForRootSet` 62 `TagSubobjects` 63 `GetLifetimeReplicatedProps` 64 `IsNameStableForNetworking` 65 `IsFullNameStableForNetworking` 66 `IsSupportedForNetworking` 67 `GetSubobjectsWithStableNamesForNetworking` 68 `PreNetReceive` 69 `PostNetReceive` 70 `PostRepNotifies` 71 `PreDestroyFromReplication` 72 `IsDataValid`(excl) 73 `BeginCacheForCookedPlatformData`×5(excl) 74 `CookAdditionalFiles`(excl) 75 `BuildSubobjectMapping` 76 `GetConfigOverridePlatform` 77 `OverridePerObjectConfigSection` 78 `CheckDefaultSubobjectsInternal`(protected) 79 `ProcessEvent` 80 `GetFunctionCallspace` 81 `CallRemoteFunction` 82 `ProcessConsoleExec` 83 `RegenerateClass` 84 `MarkAsEditorOnlySubobject` 85 `ValidateGeneratedRepEnums` 86 `SetNetPushIdDynamic`(protected) 87 `GetNetPushIdDynamic`

**4.26 shipping estimate:** `ProcessEvent` ≈ slot 79, `GetFunctionCallspace` ≈ 80, `CallRemoteFunction` ≈ 81, `ProcessConsoleExec` ≈ 82, `GetWorld` ≈ 50 (WITH_ENGINE), `PostLoad` ≈ 17. `derived`, verify at runtime.

## UObject virtual table — 5.0 (confirmed from Object.h)

Base slots 0-7 unchanged. UObject shipping virtuals (editor excluded):
8 `GetDetailedInfoInternal` 9 `PostInitProperties` 10 `PostReinitProperties`(NEW) 11 `PostCDOContruct` 12 `PostCDOCompiled`(excl) 13 `PreSaveRoot`(filename/deprecated) 14 `PreSaveRoot`(ctx) 15 `PostSaveRoot`(bool/deprecated) 16 `PostSaveRoot`(ctx) 17 `PreSave`(platform/deprecated) 18 `PreSave`(ctx) 19 `Modify`(excl) 20 `LoadedFromAnotherClass`(excl) 21 `ResolveSubobject`(NEW) 22 `IsReadyForAsyncPostLoad` 23 `PostLoad` 24 `PostLoadSubobjects` 25 `BeginDestroy` 26 `IsReadyForFinishDestroy` 27 `PostLinkerChange`(excl) 28 `FinishDestroy` 29 `Serialize`(FArchive&) 30 `Serialize`(FRecord) 31 `DeclareCustomVersions`(NEW) 32 `ShutdownAfterError` 33 `PostInterpChange` 34 `PreEditChange`×2(excl) 35 `CanEditChange`(excl) 36 `PostEditChangeProperty`(excl) 37 `PostEditChangeChainProperty`(excl) 38 `PreEditUndo`(excl) 39 `PostEditUndo`(excl) 40 `PostTransacted`(excl) 41 `FactoryTransactionAnnotation`(excl) 42 `IsSelectedInEditor`(excl) 43 `PostRename` 44 `PreDuplicate` 45 `PostDuplicate`(bool) 46 `PostDuplicate`(mode) 47 `NeedsLoadForClient` 48 `NeedsLoadForServer` 49 `NeedsLoadForTargetPlatform` 50 `NeedsLoadForEditorGame` 51 `IsEditorOnly` 52 `HasNonEditorOnlyReferences`(NEW) 53 `IsPostLoadThreadSafe` 54 `IsDestructionThreadSafe` 55 `GetPreloadDependencies` 56 `GetPrestreamPackages` 57 `MoveDataToSparseClassDataStruct`(excl) 58 `GetWorld`(WITH_ENGINE) 59 `GetNativePropertyValues` 60 `GetResourceSizeEx` 61 `GetExporterName` 62 `GetRestoreForUObjectOverwrite` 63 `AreNativePropertiesIdenticalTo` 64 `GetAssetRegistryTags` 65 `GetExternalActorExtendedAssetRegistryTags`(NEW) 66 `GetAssetRegistryTagMetadata`(excl) 67 `IsAsset` 68 `GetPrimaryAssetId` 69 `IsLocalizedResource` 70 `IsSafeForRootSet` 71 `TagSubobjects` 72 `GetLifetimeReplicatedProps` 73 `IsNameStableForNetworking` 74 `IsFullNameStableForNetworking` 75 `IsSupportedForNetworking` 76 `GetSubobjectsWithStableNamesForNetworking` 77 `PreNetReceive` 78 `PostNetReceive` 79 `PostRepNotifies` 80 `PreDestroyFromReplication` 81 `IsDataValid`(excl) 82 `BeginCacheForCookedPlatformData`×5(excl) 83 `CookAdditionalFiles`×2(excl) 84 `BuildSubobjectMapping` 85 `GetConfigOverridePlatform` 86 `ProcessEvent` 87 `GetFunctionCallspace`(NOTE: 5.0 signature is `GetFunctionCallspace(UFunction*, FFrame*)` without `void* Parameters`) 88 `CallRemoteFunction` 89 `ProcessConsoleExec` 90 `RegenerateClass` 91 `MarkAsEditorOnlySubobject`

**5.0 shipping estimate:** `ProcessEvent` ≈ slot 86, `GetFunctionCallspace` ≈ 87, `CallRemoteFunction` ≈ 88, `ProcessConsoleExec` ≈ 89, `GetWorld` ≈ 58, `PostLoad` ≈ 23. `derived`, verify at runtime.

## UObject virtual table — 5.1 (delta vs 5.0)

Same generation as 5.0; `GetWorld` still `#if WITH_ENGINE` (Object.h:691-696). Slot mapping identical to 5.0; no UObject virtual reorder located. `UE_FNAME_OUTLINE_NUMBER` macro does not affect vtable.

## UObject virtual table — 5.2 (excerpt from Object.h)

`ProcessEvent` at Object.h:1388; `GetWorld` under `#if WITH_ENGINE` (~Object.h:695, present in shipping); `RegisterReplicationFragments` under `#if UE_WITH_IRIS` (Object.h:973-974); `SetNetPushIdDynamic`/`GetNetPushIdDynamic` (Object.h:1698-1711). Full slot list not re-extracted; formula unchanged: slot = 8 + position among shipping declarations. `derived`, verify at runtime.

## UObject virtual table — 5.3 (delta vs 5.2)

Core UObject identical to 5.2 (no member/virtual reorder located). Adds `RegisterReplicationFragments(UE::Net::FFragmentRegistrationContext&, UE::Net::EFragmentRegistrationFlags)` guarded `#if UE_WITH_IRIS` (Object.h:980-986). Iris is experimental; `UE_WITH_IRIS` off in shipping by default → slot mapping same as 5.2 in shipping.

## UObject virtual table — 5.4 (partial from Object.h)

`ProcessEvent` at Object.h:1417; `GetWorld` under `#if WITH_ENGINE` (Object.h:696-711); `RegisterReplicationFragments` under `#if UE_WITH_IRIS`. Full slot list not re-extracted; formula unchanged. `derived`, verify at runtime.

## UObject virtual table — 5.5 (delta vs 5.4)

No virtual reorder located vs 5.4 (assumed unchanged, not re-extracted). `derived`, verify at runtime.

## Other classes' vtables — NOT fully extracted

`AActor`, `UNetDriver`, `UNetConnection`, `UWorld`, `UEngine`, `UAbilitySystemComponent` virtual orders were NOT located in the read headers (sections 12-20 of the drafts were partial). Slots for `AActor::PostNetReceive`, `UNetDriver::TickFlush`, `UNetDriver::ServerReplicateActors`, `UWorld::Listen`, `UEngine::Tick`, `UAbilitySystemComponent::GiveAbility` are `UNKNOWN` in this pack; verify at runtime via vtable scan against code anchors (see `ANCHORS_STRUCTURAL.md`, `UNKNOWN.md`).

## Preprocessor conditions that change virtuals (summary)

| Version | Condition | Effect on shipping vtable |
| :--- | :--- | :--- |
| 4.16–5.5 | `WITH_EDITOR` / `WITH_EDITORONLY_DATA` | ~20-30 editor virtuals (PreEditChange*, PostEditChange*, BeginCacheForCookedPlatformData*, IsDataValid, etc.) excluded → slot count lower than header declaration count |
| 4.16–5.5 | `WITH_ENGINE` | `GetWorld` present in game builds (on by default) |
| 4.19 | `ENABLE_STATNAMEDEVENTS` | adds `StatIDStringStorage` (member only, no virtual) |
| 4.20 | `ENABLE_STATNAMEDEVENTS_UOBJECT` | rename of above |
| 5.0–5.5 | `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` | defined `WITH_EDITORONLY_DATA` → off in shipping; affects `FObjectPtr`/`TObjectPtr` ctor, not UObject vtable |
| 5.3–5.5 | `UE_WITH_IRIS` | adds `UObject::RegisterReplicationFragments` virtual; off in shipping by default |
