# UE_CONTEXT_COMPACT.md — self-contained UE context pack (Nihon AI)

Config: Win64 Shipping (`UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`), MSVC x64, pointers 8 bytes. Citations `<v>:\path:line` relative to `<v>\<v>\Engine\`. Conf: certain/derived/estimate. Fortnite-fork changes = `unknown, verify at runtime`. Full detail: `ue_<version>.md`, `LAYOUTS_*.json`, `ENUMS_*.json`, `VTABLES.md`.

## 1. Version map (chapter/season → engine)

| Chapter/season | Engine | Tree | Conf |
| :--- | :--- | :--- | :--- |
| Ch.1 S1 | 4.16–4.19 | 4.16 + 4.19 | certain |
| Ch.1 S2 | 4.19–4.20 | 4.19 + 4.20 | certain |
| Ch.1 S3/S4 | 4.20 | 4.20 | certain |
| Ch.1 S5/S6 | 4.21 | 4.21 | certain |
| Ch.1 S7 | 4.21–4.22 | 4.21 + 4.22 | certain |
| Ch.1 S8/S9 | 4.23 | 4.23 | certain |
| Ch.1 S10 | 4.24/4.23 | 4.24 + 4.23 | certain |
| Ch.2 S1/S2 | 4.24 | 4.24 | certain |
| Ch.2 S3/S4/S5 | 4.26 | 4.26 | certain |
| Ch.2 S6/S7/S8 | 4.26.1 | 4.26 tree (patch, 14830424) | derived |
| Ch.3 S1 | 5.0 | 5.0 | certain |
| Ch.3 S2/S3 | 5.1 | 5.1 | certain |
| Ch.3 S4 | 5.x (5.1–5.3) | interpolated 5.1→5.3 | derived |
| Ch.4 S1 | 5.1.0 | 5.1 tree | derived |
| Ch.4 S2 | 5.1.1 | 5.1 tree (Patch=1) | certain |
| Ch.4 S3 | 5.2 | 5.2 | certain |
| Ch.4 S4 | 5.3 | 5.3 | certain |
| Ch.4 S OG | 5.4 | 5.4 | certain |
| Ch.5 S1–S3 | 5.5 | 5.5 | certain |

Absent on disk: 4.17/4.18 (bounded by 4.16/4.19), 4.25 (FField boundary, between 4.24 and 4.26), 4.27. Ch.3 S4 resolution: treat as 5.1–5.2 generation unless Iris symbols present (≥5.3).

## 2. Object system (shipping layout)

### 2.1 UObjectBase (all versions): same member order
`ObjectFlags`(EObjectFlags,4) `InternalIndex`(int32,4) `ClassPrivate`(UClass*,8) `NamePrivate`(FName,8) `OuterPrivate`(UObject*,8); `StatID`(TStatId) `#if STATS`/`ENABLE_STATNAMEDEVENTS_UOBJECT`. Size ≈40–44 bytes shipping (incl. vptr). 5.4+: `ClassPrivate`/`OuterPrivate` are `TNonAccessTrackedObjectPtr<>`, optional `ObjectListInternalIndex`(int32) `#if UE_STORE_OBJECT_LIST_INTERNAL_INDEX` (default 0).
Virtuals: `~UObjectBase`(0), `RegisterDependencies`(1), `DeferredRegister`(2). 5.2+: `GetFNameForStatID`(3).
`UObjectBaseUtility`: no data; 5 virtuals slots 3–7 (CanBeClusterRoot, CanBeInCluster, CreateCluster, OnClusterMarkedAsPendingKill, AddToCluster).
`UObject`: no own data members. Virtuals start at slot 8.

### 2.2 UStruct / UClass / UFunction / UProperty
- `UStruct` (≤4.24): `SuperStruct`(UStruct*,8) `Children`(UField*,8) `PropertiesSize`(int32) `MinAlignment`(int32) `Script`(TArray<uint8>*,24 ≤4.22; by-value TArray 24 in 4.23+) `PropertyLink`/`RefLink`/`DestructorLink`/`PostConstructLink`(U/FProperty*,8) `ScriptObjectReferences`(TArray<UObject*>,24). `ChildProperties` ABSENT until 4.25; PRESENT (FField*) from 4.26.
- 4.26+: `Script` by-value; `ScriptObjectReferences` renamed `ScriptAndPropertyObjectReferences`; plus `UnresolvedScriptProperties`, `UnversionedSchema`.
- `UClass`: `ClassFlags`(EClassFlags,u32) `ClassCastFlags`(EClassCastFlags,u64) `ClassWithin`(UClass*) `ClassConfigName`(FName) `ClassDefaultObject`(UObject*) `ClassReps`(TArray<FRepRecord>) `NetFields`(TArray<UField*>) `FirstOwnedClassRep`(int32) `FuncMap`(TMap<FName,UFunction*>). `Super` via `SuperStruct`. `NumReplicatedProperties` NOT a direct member (4.21+; ClassReps only).
- `UFunction`: `FunctionFlags`(EFunctionFlags,u32) `NumParms`(u8) `ParmsSize`(u16) `ReturnValueOffset`(u16) `RPCId`(u16) `RPCResponseId`(u16) `FirstPropertyToInit`(F/UProperty*) `Func`(FNativeFuncPtr, private). `RepIndex` NOT on UFunction in 5.0+ (lives on FProperty). `Invoke(UObject*,FFrame&,RESULT_DECL)` present all versions.
- `UProperty` base: `ArrayDim`(i32) `ElementSize`(i32) `PropertyFlags`(EPropertyFlags,u64) `RepIndex`(u16) `BlueprintReplicationCondition`(ELifetimeCondition,private) `Offset_Internal`(i32,private) `RepNotifyFunc`(FName) `PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(F/UProperty*,8).
- Subclass extras: `UBoolProperty` FieldSize/ByteOffset/ByteMask/FieldMask(u8); `UObjectPropertyBase` PropertyClass(UClass*); `UArrayProperty` Inner; `UMapProperty` KeyProp/ValueProp(+MapLayout/MapFlags); `USetProperty` ElementProp(+SetLayout); `UDelegateProperty`/`UMulticastDelegateProperty` SignatureFunction(UFunction*); `UMulticastInline/SparseDelegateProperty` (no extra data); `UTextProperty`/`UNameProperty`/`UStrProperty` (no extra); `FFieldPathProperty` PropertyClass(FFieldClass*) (4.26+); `FLargeWorldCoordinatesRealProperty` (5.2+).
- `FField`/`FProperty`: ABSENT ≤4.24 (UField/UProperty only). PRESENT in 4.26 (`FField`: ClassPrivate/Owner/Next/NamePrivate/FlagsPrivate; `FProperty`: UProperty base members). Migration boundary = 4.25 (not on disk).

### 2.3 UObject virtual table (slot formula, shipping)
```
slot(UObject, V) = 8 + (index of V among UObject's shipping virtual declarations)
8 = 3 (UObjectBase) + 5 (UObjectBaseUtility)
```
Exclude `#if WITH_EDITOR`/`#if WITH_EDITORONLY_DATA` virtuals (≈20–30, e.g. PreEditChange*, PostEditChange*, BeginCacheForCookedPlatformData*, IsDataValid). `#if WITH_ENGINE` GetWorld IS present in game shipping.
Estimated `ProcessEvent` slot: 4.16≈72, 4.21≈70–78, 4.23≈72, 4.26≈79, 5.0≈86, 5.2≈?, 5.4≈? — `derived`, verify at runtime by vtable scan. `GetWorld`≈47 (4.16)/50 (4.26)/58 (5.0), `#if WITH_ENGINE`. `PostLoad`≈16–23. `ProcessConsoleExec`≈75–89. Other classes' vtables (AActor/UNetDriver/UWorld/UEngine/UAbilitySystemComponent) NOT extracted → UNKNOWN.

## 3. Names (FName)
- Shipping `FName` = `ComparisonIndex`(FNameEntryId/u32) + `Number`(u32) = 8 bytes. `DisplayIndex`(u32) only `#if WITH_CASE_PRESERVING_NAME` (off in shipping → 12 bytes editor). `CompositeComparisonValue`(u64) replaces Number when case-preserving off (4.16–4.22).
- `FNameEntry`: `Index`+`HashNext`(`TAtomic<FNameEntry*>` from 4.19)+`AnsiName/WideName[1024]` (NAME_SIZE=1024). `FNameEntryHeader`: `bIsWide:1` + (`Len:15` if case-preserving else `LowercaseProbeHash:5`+`Len:10`).
- ≤4.22: global `TNameEntryArray`=`TStaticIndirectArrayThreadSafeRead<FNameEntry, 2M, 16384>` (4M in 4.22). ≥4.23: `FNamePool` lazy singleton via `GetNamePool()`; `FNamePoolShards`=16 shipping/1024 case-preserving; `FNameBlockOffsets`=65536 entries/block; decode: `Block=Id>>16`, `Offset=Id&0xFFFF`; probe via `FNameHash`.
- `AppendString`/`ToString` declared NameTypes.h (~581–596 in 4.16; 463/502/556 in 5.0). `WITH_CASE_PRESERVING_NAME` defaults `WITH_EDITORONLY_DATA` → off in shipping. `UE_FNAME_OUTLINE_NUMBER` (5.1+, default 0): when set, `Number` not stored.

## 4. Object array (GObjects)
- `FUObjectArray` global `GUObjectArray` (extern UObjectArray.h: 4.16:879, 4.21:…, 4.23:1136, 4.26:1181, 5.0:1227, 5.2:1239, 5.4:1388), defined UObjectArray.cpp (not in tree).
- ≤4.16: flat `FFixedUObjectArray` (no `NumElementsPerChunk`). ≥4.21: chunked `FChunkedFixedUObjectArray` (`typedef TUObjectArray`), `NumElementsPerChunk`=64*1024=65536.
- `FUObjectItem`: `Object`(UObjectBase*,8) `Flags`(i32) `ClusterRootIndex`(i32) `SerialNumber`(i32) [+`StatID` conditional]. `IndexToObject(Index)` returns `&ObjObjects[Index]`; `ObjectToIndex` reads `Object->InternalIndex`.
- Index→item: `Item = GUObjectArray.IndexToObject(Index)`; object→index: `obj->InternalIndex`.

## 5. Script / VM
- `FFrame` (Stack.h): `Node`(UFunction*) `Object`(UObject*) `Code`(uint8*) `Locals`(uint8*) `MostRecentProperty`(F/UProperty*) `MostRecentPropertyAddress`(uint8*) [+`MostRecentPropertyContainer` 5.2+] `FlowStack`(TArray<CodeSkipSizeType,TInlineAllocator<8>>,16) `PreviousFrame`(FFrame*) `OutParms`(FOutParmRec*) `PropertyChainForCompiledIn`(F/UField*) `CurrentNativeFunction`(UFunction*) [+`CachedThreadVirtualStackAllocator`/`PreviousTrackingFrame`/`bAbortingExecution`/`DepthCounter` conditional] `bArrayContextFailed`(bool).
- `FNativeFuncPtr` = `void (*)(UObject* Context, FFrame& TheStack, RESULT_DECL)`. `GNatives` = `FNativeFuncPtr GNatives[EX_Max]` (ScriptCore.cpp: 4.16:74, 5.0:88, 5.4:90; 5.2 location UNKNOWN).
- exec macros: `P_GET_PROPERTY`/`P_FINISH`/`P_NATIVE_BEGIN/END` (≤4.26 ScriptMacros.h); 5.2+ `DECLARE_FUNCTION(exec…)` block Object.h:~1470-1647. `EX_*` enum Script.h (~242 in 5.0).
- `UObject::ProcessEvent(UFunction*, void* Parms)` — native dispatch via `Function->Func` + exec thunks; impl ScriptCore.cpp (4.16:1137, 4.26:1822, 5.0:1837; .cpp not in tree). `UFunction::Invoke` present all versions. No `UFunction::Exec` member; no `UObject`-level `ExecFunction`.

## 6. Pointers
- `FWeakObjectPtr`: `ObjectIndex`(i32) `ObjectSerialNumber`(i32) (=8 bytes). `TWeakObjectPtr<T>` wrapper; resolves via `GUObjectArray.IndexToObject` + serial check. `InvalidWeakObjectIndex=0`.
- `TLazyObjectPtr<T>`→`FLazyObjectPtr`→`TPersistentObjectPtr<FUniqueObjectGuid>`; `FUniqueObjectGuid.Guid`(FGuid).
- `FSoftObjectPath`: ≤5.0 `AssetPathName`(FName)+`SubPathString`(FString); ≥5.1 `AssetPath`(`FTopLevelAssetPath`)+`SubPathString`(FString) (`AssetPathName` accessor deprecated 5.1). `TSoftObjectPtr<T>`/`TSoftClassPtr<T>` wrap it.
- `TSubclassOf<T>`: `TClassType* Class`(private). `TScriptInterface<T>`/`FScriptInterface`: `ObjectPointer`(UObject*)+`InterfacePointer`(void*). `FObjectPtr`/`TObjectPtr`(5.x): `Handle`(FObjectHandle); `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` defaults `WITH_EDITORONLY_DATA` → off shipping.

## 7. Math / containers (shipping)
- `FVector`/`FRotator`/`FQuat`/`FTransform`: float (≤4.x) → double (5.0+, Large World Coordinates via `UE_DECLARE_LWC_TYPE`/`MathFwd.h` aliases). 5.4 estimate: runtime C++ float (LWC double shader-only).
- `FLinearColor` float R,G,B,A (16B). `FColor` uint8 B,G,R,A (4B, little-endian MSVC). `FGuid` uint32 A,B,C,D (16B).
- `TArray`: `AllocatorInstance`+`ArrayNum`+`ArrayMax` (data via allocator). `TSparseArray`: Data+`AllocationFlags`+`FirstFreeIndex`+`NumFreeIndices`. `TSetElement`:`{Key,HashNextId}`; hash table of ids. `FString`=`TArray<TCHAR>`. `FText`: `TextData`(`TSharedRef<ITextData>`)+`Flags`(u32).
- `FMalloc` virtual order: `Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize, Trim, SetupTLSCachesOnCurrentThread` (MemoryBase.h:78–147). `GMalloc` extern. `FMemory::*` inline wrappers to `GMalloc`.

## 8. Engine framework (key server members, 4.23 confirmed; others line-shift)
- `AActor`: `Role`/`RemoteRole`(ENetRole), `Owner`(AActor*, ReplicatedUsing), `Instigator`(APawn*), `bReplicates`(u8:1), `bNetLoadOnClient`, `bAlwaysRelevant`, `bOnlyRelevantToOwner`, `bNetUseOwnerRelevancy`, `NetUpdateFrequency`(float), `NetPriority`(float), `NetCullDistanceSquared`(float), `NetDormancy`(ENetDormancy). `ENetDormancy`: DORM_Never/Awake/DormantAll/DormantPartial/Initial/DORM_MAX. `SetNetDormancy` Actor.h:2186. `IsRelevancyOwnerFor` Actor.h:2115.
- `UWorld`: `PersistentLevel`(ULevel*), `GameState`(AGameStateBase*), `AuthorityGameMode`(AGameModeBase*), `NetDriver`(UNetDriver*), `LevelCollections`.
- `FActorSpawnParameters` (World.h:492–514): `Name`(FName) `Template`(AActor*) `Owner`(AActor*) `Instigator`(APawn*) `OverrideLevel`(ULevel*) `SpawnCollisionHandlingOverride` `bRemoteOwned`(u8:1).
- `UWorld::SpawnActor(UClass*,FVector*,FRotator*,FActorSpawnParameters&)` + transform overload + `SpawnActorDeferred`. `UWorld::Listen(FURL&)` present (World.h:2895, 4.23).
- `AGameModeBase`: `InitGame(MapName,Options,ErrorMessage)` :61, `PreLogin(Options,Address,UniqueId,ErrorMessage)` :285, `Login(NewPlayer,RemoteRole,Portal,Options,UniqueId,ErrorMessage)` :305, `PostLogin(NewPlayer)` :308, `HandleStartingNewPlayer(NewPlayer)` :340 [BNSE], `RestartPlayer(NewPlayer)` :414, `SpawnDefaultPawnFor(NewPlayer,StartSpot)` :431 [BNSE], `StartPlay()` :155. `AGameMode`: `ReadyToStartMatch()` :92 [BNSE], `StartMatch()` :55, `EndMatch()` :59, `Tick(DeltaSeconds)` :243. 4.24 adds `InitGameState()` :68, `RestartPlayerAtPlayerStart()` :418, `RestartPlayerAtTransform()` :422.

## 9. Networking flow (classic / replication-graph / Iris)
- Listen: `UWorld::Listen` → `UNetDriver::InitListen` → `UIpNetDriver::InitListen` (listen socket). `UNetConnection` added to `Driver.ClientConnections`.
- Control channel: `UControlChannel`; `NMT_*` handshake (enum location UNKNOWN; classic order Hello→LoadMap→…→client-ready; capture at runtime). `NotifyAcceptedConnection`/`NotifyAcceptingChannel` (World.h:3149–3150, 4.23).
- Replicate: `UNetDriver::ServerReplicateActors` → per relevant actor `UActorChannel::ReplicateActor` → `FRepLayout` property rep → `UNetConnection::SendRawBunch`. Relevancy owner-based (`IsRelevancyOwnerFor`); dormancy `ENetDormancy`/`SetNetDormancy`.
- Tick: `UNetDriver::TickFlush`/`PostTickFlush` → `ServerReplicateActors` → channel flush → `SendRawBunch`.
- Replication Graph (4.20+): `ServerReplicateActors` delegates to `UReplicationGraph` nodes (actor list, always-relevant, connection, dormancy, grid, per-connection). Entry points NOT extracted.
- Iris (5.3+, experimental): CVar `net.Iris.UseIrisReplication` (IrisConfig.cpp:10–17). `UReplicationSystem`/`UObjectReplicationBridge`/`UNetObjectFilter`/`UNetBlobHandler`. `RegisterReplicationFragments` virtual (`#if UE_WITH_IRIS`). Legacy `ServerReplicateActors` bypassed but kept. Blobs shipped via `SendRawBunch`.

## 10. Console / tick
- `IConsoleManager::FindConsoleVariable(Name, bTrackFrequentCalls=true)` (IConsoleManager.h:648, 4.23) → `IConsoleVariable*`. Registration via `RegisterConsoleVariable`. `GEngine->Exec`/`UEngine::Exec` not located (UNKNOWN).
- `UObject::ProcessConsoleExec(Cmd,Ar,Executor)` inline → `CallFunctionByNameWithArguments`.
- `UEngine::GetMaxTickRate(DeltaTime, bAllowFrameRateSmoothing=true)` (Engine.h:1796 4.16; :2100 4.23). `UEngine::Tick(DeltaSeconds,bIdleMode)` PURE_VIRTUAL (Engine.h:2063) → world tick + `TickFlush`.

## 11. GAS (partial)
`UAbilitySystemComponent` under `Plugins/Runtime/GameplayAbilities` (absent ≤4.24, present not extracted 4.26+). `FGameplayAbilitySpec`, `FGameplayAbilitySpecHandle`, `FGameplayAbilitySpecContainer`, `FActiveGameplayEffectsContainer`, `GiveAbility`/`GiveAbilityAndActivateOnce`/`TryActivateAbility`/`InternalTryActivateAbility`, `UGameplayAbility`, `FGameplayTag`(`TagName`), `FGameplayTagContainer`(`GameplayTags`), `FGameplayEffectSpec` — NOT extracted (UNKNOWN). Runtime check: `UClass::FuncMap` → `GiveAbility` UFunction → `Func`; walk `UStruct` property chain for `ActivatableAbilities`.

## 12. Version-detection anchors (build fingerprinting)
Read `Build\Build.version` (Major.Minor.Patch + BranchName + CompatibleChangelist). Structural: `FName` pool vs table (≥4.23 vs ≤4.22); `FSoftObjectPath.AssetPath` vs `AssetPathName` (≥5.1 vs ≤5.0); `FVector` double (5.0+); `UObjectBase.ClassPrivate` `TNonAccessTrackedObjectPtr` (5.4+); `UObject::RegisterReplicationFragments` virtual (5.3+); `UStruct.ChildProperties` (4.26+; migration at 4.25); `FNamePoolShards` 1024 (5.0).

## 13. Pitfalls (summary)
- Inline: `GetClass/GetOuter/GetFName/GetUniqueID`, `ProcessConsoleExec`, `FMemory::*` wrappers, flag helpers — no symbol; read members / hook `GMalloc` or vtable.
- `ensure()` out in shipping; `check()` stays.
- Conditional members shrink shipping objects: `StatID`, `FName.DisplayIndex`, `ObjectListInternalIndex`.
- `#if WITH_ENGINE` GetWorld; editor-only virtuals excluded in shipping (slot count lower than header count).
- `FName` 8 bytes shipping; `FSoftObjectPath` form changed at 5.1; `FVector` double at 5.0; `ClassPrivate` non-tracking at 5.4.
- Fortnite fork may change anything → `unknown, verify at runtime`.

## 14. Unknowns (must verify at runtime) — see UNKNOWN.md
.cpp bodies/signatures not in header-only tree: `ProcessEvent` impl, `StaticFindObject`/`StaticLoadObject`, `SpawnActor` impl, net driver/channel virtuals & `NMT_*`, `FRepLayout`, GameMode cpp bodies, GAS functions, `FEngineVersion`/`GEngineVersion`, cpp literal anchors. `AActor`/`UNetDriver`/`UNetConnection`/`UWorld`/`UEngine`/`UAbilitySystemComponent` vtables NOT extracted. Per-group unknowns listed in UNKNOWN.md.

## 15. Suggested runtime verification routine
1. Find `GUObjectArray`; confirm `FUObjectItem.Object/Flags/ClusterRootIndex/SerialNumber` on a known object.
2. `UObject::StaticClass` → `UClass`; walk `FuncMap`; confirm `ProcessEvent`/`StaticFindObject`/`SpawnActor`; read `Func`.
3. Confirm `UStruct.ChildProperties` presence (4.26+ boundary).
4. Confirm `FName` size (8 shipping) and pool vs table (4.23 boundary).
5. Confirm `FVector` float vs double via `UStruct.PropertiesSize` of a vector struct.
6. Confirm `net.Iris.UseIrisReplication` CVar → Iris on/off.
7. Any mismatch vs this pack = fork change; re-derive per build.
