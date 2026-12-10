# ue_4.16.md — Unreal Engine 4.16 (baseline, group A)

Build: `Build/Build.version` Major=4 Minor=16 Patch=3, CompatibleChangelist=3452394, IsPromotedBuild=1, BranchName=(empty). Tree: `UnrealEngine-4.16\UnrealEngine-4.16\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`, `STATS` off unless noted. Pointers 8 bytes.

## Object system (see `LAYOUTS_A.json`, `ENUMS_A.json`, `VTABLES.md`)
- `UObjectBase` members (order): `ObjectFlags`(EObjectFlags,4), `InternalIndex`(int32,4), `ClassPrivate`(UClass*,8), `NamePrivate`(FName,8), `OuterPrivate`(UObject*,8); `StatID`(TStatId) `#if STATS`. Size ≈ 40 bytes shipping (incl. vptr). `UObjectBaseUtility` adds no data members; 5 virtuals (slots 3-7).
- `UObject` (Object.h:35): no own data members. Virtuals start at slot 8. `ProcessEvent(UFunction*, void* Parms)` at Object.h:988 ≈ shipping slot 72 (`derived`, verify at runtime). `GetWorld` `#if WITH_ENGINE` ≈ slot 47. `ProcessConsoleExec` ≈ slot 75. Editor-only virtuals (PreEditChange*, PostEditChange*, BeginCacheForCookedPlatformData*, ...) excluded in shipping.
- `UStruct` (Class.h:264): `SuperStruct`, `Children`(UField*), `PropertiesSize`, `MinAlignment`, `Script`(TArray<uint8>), `PropertyLink`, `RefLink`, `DestructorLink`, `PostConstructLink`, `ScriptObjectReferences`. `ChildProperties` ABSENT (FField migration is 4.25+). `UField` base: `Next`(UField*,8).
- `UFunction` (Class.h:1297): `FunctionFlags`(uint32), `RepOffset`(uint16), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(UProperty*), `Func`(native, private). `Invoke` present.
- `UClass` (Class.h:2005): `ClassFlags`(uint32), `ClassCastFlags`(EClassCastFlags uint64), `ClassWithin`(UClass*), `ClassConfigName`(FName), `ClassDefaultObject`(UObject*), `ClassReps`(TArray<FRepRecord>), `NetFields`(TArray<UField*>), `FuncMap`(TMap<FName,UFunction*>), `Super` via `SuperStruct`.
- `UProperty` base (UnrealType.h:77): `ArrayDim`(int32), `ElementSize`(int32), `PropertyFlags`(uint64), `RepIndex`(uint16), `RepNotifyFunc`(FName), `Offset_Internal`(int32 private), `PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(UProperty*). Flags are `CPF_*` macros (no named EPropertyFlags enum in 4.16). `UBoolProperty` extra: `FieldSize`/`ByteOffset`/`ByteMask`/`FieldMask`(uint8). `FField`/`FProperty` ABSENT.
- `UObjectArray`: flat `FFixedUObjectArray` (typedef `TUObjectArray`); NO `NumElementsPerChunk`/chunked array yet. `FUObjectItem`: `Object`(UObjectBase*), `Flags`(int32), `ClusterRootIndex`(int32), `SerialNumber`(int32). `GUObjectArray` extern at UObjectArray.h:879. `IndexToObject` returns `&ObjObjects[Index]`.
- Names: old global table `TNameEntryArray`=`TStaticIndirectArrayThreadSafeRead<FNameEntry, 2M, 16384>`. `FName` shipping = `ComparisonIndex`(int32)+`Number`(uint32)=8 bytes; `DisplayIndex` only `#if WITH_CASE_PRESERVING_NAME` (off in shipping); else `CompositeComparisonValue`(uint64). `FNameEntry`: `Index`+`HashNext`(FNameEntry*)+`AnsiName/WideName[1024]`. `WITH_CASE_PRESERVING_NAME` defaults `WITH_EDITORONLY_DATA` → off in shipping. `AppendString`/`ToString` at NameTypes.h:581-596.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber`(int32 each). `TLazyObjectPtr`→`FLazyObjectPtr`→`TPersistentObjectPtr<FUniqueObjectGuid>` (FGuid). `FSoftObjectPath`/`TSoftObjectPtr` ABSENT (uses `FStringAssetReference`/`FAssetPtr`/`TAssetPtr`). `TScriptInterface`: `ObjectPointer`+`InterfacePointer`.
- Enums (ENUMS_A.json): full `EClassFlags`/`EObjectFlags`/`EInternalObjectFlags`/`EFunctionFlags`/`EPropertyFlags`/`EClassCastFlags` tables cited.

## Script / VM (see VTABLES.md)
`FFrame` (Stack.h:89-111): `Node`(UFunction*), `Object`(UObject*), `Code`(uint8*), `Locals`(uint8*), `MostRecentProperty`(UProperty*), `MostRecentPropertyAddress`(uint8*), `FlowStack`, `PreviousFrame`(FFrame*), `OutParms`(FOutParmRec*), `PropertyChainForCompiledIn`(UField*), `CurrentNativeFunction`(UFunction*), `bArrayContextFailed`. `FNativeFuncPtr` = `Native` typedef. `GNatives` in ScriptCore.cpp. `ProcessEvent` impl ScriptCore.cpp:1137. exec macros `P_GET_PROPERTY`/`P_FINISH`/`P_NATIVE_BEGIN/END` (locations partially confirmed).

## Engine framework (partial — see drafts group_A_sec12_20.md)
`AActor`: `Role`/`RemoteRole`(ENetRole), `Owner`(AActor*, ReplicatedUsing), `Instigator`(APawn*), `bReplicates`(uint8:1), `bNetLoadOnClient`, `bAlwaysRelevant`, `bOnlyRelevantToOwner`, `bNetUseOwnerRelevancy`, `NetUpdateFrequency`(float), `NetPriority`(float), `NetCullDistanceSquared`(float), `NetDormancy`(ENetDormancy). `UWorld`: `PersistentLevel`, `GameState`, `AuthorityGameMode`, `NetDriver`(UNetDriver*). `FActorSpawnParameters` members (World.h:492-514): `Name`(FName), `Template`(AActor*), `Owner`(AActor*), `Instigator`(APawn*), `OverrideLevel`(ULevel*), `SpawnCollisionHandlingOverride`, `bRemoteOwned`(uint8:1 private). `UWorld::SpawnActor` signatures (World.h:2948-2949...). `UWorld::Listen(FURL&)` present (World.h:2895).
`ENetDormancy` (EngineTypes.h:2833): `DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX`.
`AActor::SetNetDormancy(ENetDormancy)` at Actor.h:2186. `AActor::IsRelevancyOwnerFor(...)` at Actor.h:2115.

## Networking (partial)
`UNetDriver`: `ServerConnection`(UNetConnection*), `ClientConnections`(TArray<UNetConnection*>), `MappedClientConnections`(FConnectionMap). `UNetConnection`: `Driver`(UNetDriver*), `OpenChannels`(TArray<UChannel*>). `NMT_*` enum location not confirmed (UNKNOWN). `FRepLayout`/`FNetworkObjectList`/`FNetworkObjectInfo` locations not confirmed. Replication Graph plugin NOT present in 4.16 (appears 4.20).

## GameMode lifecycle (signatures confirmed)
`AGameModeBase::InitGame(MapName,Options,ErrorMessage)`, `PreLogin(Options,Address,UniqueId,ErrorMessage)`, `Login(NewPlayer,RemoteRole,Portal,Options,UniqueId,ErrorMessage)`, `PostLogin(NewPlayer)`, `HandleStartingNewPlayer(NewPlayer)`, `RestartPlayer(NewPlayer)`, `SpawnDefaultPawnFor(NewPlayer,StartSpot)`, `StartPlay()`. `AGameMode`: `ReadyToStartMatch()`, `StartMatch()`, `EndMatch()`, `Tick(DeltaSeconds)`. `ReadyToStartMatch/StartMatch/EndMatch/Tick` live on `AGameMode` (match-state owner), not `AGameModeBase`.

## Console / tick
`IConsoleManager::FindConsoleVariable(Name, bTrackFrequentCalls)` (HAL/IConsoleManager.h:648). `UEngine::GetMaxTickRate(DeltaTime, bAllowFrameRateSmoothing=true)` (Engine.h:1796). `UEngine::Tick(DeltaSeconds, bIdleMode)` PURE_VIRTUAL (Engine.h:2063). `UObject::ProcessConsoleExec` inline (Object.h:1032).

## Anchors (partial)
`ProcessEvent` ScriptCore.cpp:1137; `StaticFindObject`/`StaticFindObjectFast`/`StaticLoadObject` UObjectGlobals.h:188-221; `GetMaxTickRate` Engine.h:1796. `ensure()` compiles out in shipping (AssertionMacros.h:190, `#if !UE_BUILD_SHIPPING`).

## Unknowns (see UNKNOWN.md)
Sections 9 (full exec-macro/.cpp verification), 12 (TSet/TMap/FText details), 14 (NMT_*/FRepLayout/SendRawBunch/ReplicateActor cpp anchors), 17 (GAS absent in 4.16), 18 (FSavedMove/ServerMove cpp, FEngineVersion macros), 19 (most cpp literal strings), 20 (SpawnActor/TickFlush structurals).

## Deltas vs previous
None — 4.16 is the oldest on-disk baseline. 4.17/4.18 absent on disk; bounded by 4.16/4.19.
