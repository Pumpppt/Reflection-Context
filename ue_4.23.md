# ue_4.23.md — Unreal Engine 4.23 (group C)

Build: Major=4 Minor=23 Patch=1, CompatibleChangelist=8386587, BranchName="++UE4+Release-4.23". Tree: `UnrealEngine-4.23\UnrealEngine-4.23\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 4.22 (confirmed from source)
- Names: FName pool (`FNamePool`) replaces old `GNames` table — lazy singleton via `GetNamePool()` (`static uint8 NamePoolData[sizeof(FNamePool)]`, UnrealNames.cpp:890-906). `FNamePoolShards` = 16 shipping / 1024 case-preserving (UnrealNames.cpp:400-406). `FNameEntryHeader`: `bIsWide:1` + (`Len:15` if case-preserving else `LowercaseProbeHash:5` + `Len:10`) (NameTypes.h:157-164). `FNameEntry`: optional `ComparisonId` + Header + `AnsiName/WideName[1024]` (NAME_SIZE=1024). `FName` shipping = `ComparisonIndex`(FNameEntryId uint32) + `Number`(uint32) = 8 bytes; `DisplayIndex` only `#if WITH_CASE_PRESERVING_NAME`. Decode: `FNameHash` (CityHash64) → shard/slot probe; header bits used for probe culling. `WITH_CASE_PRESERVING_NAME` defaults `WITH_EDITORONLY_DATA` → off in shipping.
- `UStruct` (Class.h:269-292): `SuperStruct`, `Children`(UField*), `PropertiesSize`, `MinAlignment`, `Script`(TArray<uint8> by value), `PropertyLink`(FProperty*), `RefLink`, `DestructorLink`, `PostConstructLink`(FProperty*), `ScriptObjectReferences`(TArray<UObject*>). `ChildProperties` still ABSENT. `ScriptObjectReferences` present (added 4.20? confirmed present in 4.23).
- `UFunction` (Class.h:1409-1437): `FunctionFlags`(EFunctionFlags), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(FProperty*), `Func`(FNativeFuncPtr private). `Invoke` present.
- `UClass` (Class.h:2229-2354): `ClassFlags`(EClassFlags), `ClassCastFlags`(EClassCastFlags), `ClassWithin`(UClass*), `ClassConfigName`(FName), `ClassReps`(TArray<FRepRecord>), `NetFields`(TArray<UField*>), `ClassDefaultObject`(UObject*), `FuncMap`(TMap<FName,UFunction*>), `SuperFuncMap`/`SuperFuncMapLock`, `Interfaces`, `ReferenceTokenStream`, `NativeFunctionLookupTable`.
- `UProperty` base (UnrealType.h:88-109): same as 4.21 but `RepLinkNext`/etc are `FProperty*`. `EPropertyFlags`/`EFunctionFlags`/`EClassCastFlags`/`EClassFlags` full tables cited (ENUMS_C.json).
- `UObjectArray`: chunked `FChunkedFixedUObjectArray` (`typedef TUObjectArray`); `NumElementsPerChunk`=64*1024=65536 (UObjectArray.h:336). `FUObjectItem`: `Object`/`Flags`/`ClusterRootIndex`/`SerialNumber`. `GUObjectArray` extern at UObjectArray.h:1136. `IndexToObject` at :669. `FUObjectArray` members: `ObjFirstGCIndex`, `ObjLastNonGCIndex`, `MaxObjectsNotConsideredByGC`, `OpenForDisregardForGC`, `ObjObjects`, `ObjObjectsCritical`, `ObjAvailableList`, listeners, `MasterSerialNumber`.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber`; `FSoftObjectPath` `AssetPathName`(FName)+`SubPathString`(FString). `TWeakObjectPtr`/`TLazyObjectPtr`/`TSoftObjectPtr`/`TSubclassOf`/`TScriptInterface` not fully located (UNKNOWN).
- `FFrame` (Stack.h:87-110): same member order as 4.21/4.22. `FNativeFuncPtr`/`GNatives`/exec macros not located (UNKNOWN). `ProcessEvent(UFunction*, void* Parms)` at Object.h:1152. `UFunction::Invoke` present.

## Engine framework (key members confirmed)
`AActor`: `Role`/`RemoteRole`(ENetRole) Actor.h:448/366, `Owner`(AActor*, ReplicatedUsing) :431, `Instigator`(APawn*) :548, `bReplicates`(uint8:1) :292, `bNetLoadOnClient` :195, `bAlwaysRelevant` :158, `bOnlyRelevantToOwner` :154, `bNetUseOwnerRelevancy` :199, `NetUpdateFrequency`(float) :486, `NetPriority` :494, `NetCullDistanceSquared` :478, `NetDormancy`(ENetDormancy) :452. `UWorld`: `PersistentLevel`(ULevel*) World.h:906, `AuthorityGameMode`(AGameModeBase*) :1197, `GameState`(AGameStateBase*) :1201, `LevelCollections`(TArray<FLevelCollection>) :1217, `NetDriver`(UNetDriver*) :689. `FActorSpawnParameters` (World.h:492-514): `Name`(FName), `Template`(AActor*), `Owner`(AActor*), `Instigator`(APawn*), `OverrideLevel`(ULevel*), `SpawnCollisionHandlingOverride`, `bRemoteOwned`(uint8:1). `UWorld::SpawnActor` signatures (World.h:2948-2949,2958,2969,3034). `UWorld::Listen(FURL&)` present (World.h:2895).
`ENetDormancy` (EngineTypes.h:2833): `DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX`. `AActor::SetNetDormancy` Actor.h:2186. `AActor::IsRelevancyOwnerFor` Actor.h:2115.
`AGameModeBase::InitGame(MapName,Options,ErrorMessage)` GameModeBase.h:61; `PreLogin(Options,Address,UniqueId,ErrorMessage)` :285; `Login(NewPlayer,RemoteRole,Portal,Options,UniqueId,ErrorMessage)` :305; `PostLogin(NewPlayer)` :308; `HandleStartingNewPlayer(NewPlayer)` :340; `RestartPlayer(NewPlayer)` :414; `SpawnDefaultPawnFor(NewPlayer,StartSpot)` :431; `StartPlay()` :155. `AGameMode::ReadyToStartMatch()` GameMode.h:92; `StartMatch()` :55; `EndMatch()` :59; `Tick(DeltaSeconds)` :243.

## Networking (partial)
`UNetDriver`: `ServerConnection`(UNetConnection*) NetDriver.h:694. `UNetConnection`: `Driver`(UNetDriver*) NetConnection.h:253, `OpenChannels`(TArray<UChannel*>) :265. `UChannel`: `Connection`(UNetConnection*) Channel.h:59. `UActorChannel`/`UControlChannel` headers present. `NMT_*` enum NOT located (only references in comments). `FNetViewer` forward-declared Actor.h:33 (full struct unknown). `FActorPriority` ctors NetDriver.h:504-505 (members not fully read). `FNetworkObjectInfo` NetworkObjectList.h:15 (FNetworkObjectList not located). `FRepLayout` not located. `InitListen`/`TickFlush`/`PostTickFlush`/`ServerReplicateActors`/`ReplicateActor`/`SendRawBunch` signatures NOT located (UNKNOWN). Relevancy: `AActor::IsRelevancyOwnerFor` (owner-based). Dormancy: `ENetDormancy`/`SetNetDormancy`. Listen/accept: `UWorld::NotifyAcceptingConnection`/`NotifyAcceptedConnection` declared World.h:3149-3150 (impl not verified). `UIpNetDriver`/`InitListen` location UNKNOWN.

## Console / tick
`IConsoleManager::FindConsoleVariable(Name, bTrackFrequentCalls=true)` IConsoleManager.h:648 (`IConsoleVariable` :265). `UObject::ProcessConsoleExec` inline Object.h:1195. `UEngine::Tick(DeltaSeconds, bIdleMode)` PURE_VIRTUAL Engine.h:2063. `UEngine::GetMaxTickRate(DeltaTime, bAllowFrameRateSmoothing=true)` Engine.h:2100. `UWorld::Tick` not located. `GEngine->Exec`/`UEngine::Exec` not located. `FConsoleVariableBase` type absent (only `FConsoleVariable` template). `GEngineVersion` absent from engine tree (uses `FEngineVersion::Current()`).

## GAS
`Plugins/Runtime/GameplayAbilities` not located (absent in 4.23 per extraction) → UNKNOWN.

## Misc (not located)
`UCharacterMovementComponent`/`ServerMove_Implementation`/`FSavedMove`, `UGameplayStatics`, `UKismetSystemLibrary`, `UDataTable`/`UCurveTable`, `UPlayerInput`, `ULevelStreaming`/`UWorld::UpdateLevelStreaming`, `FTimerManager`/`FTSTicker`, `FSocket`/`ISocketSubsystem`/`FInternetAddr`, `FEngineVersion`/`FApp::GetBuildVersion`/`ENGINE_VERSION_*` macros — all UNKNOWN.

## Anchors (partial)
`ProcessEvent` Object.h:1152 (impl .cpp unknown); `StaticFindObject`/`StaticLoadObject` unknown; `UWorld::SpawnActor` World.h decl (cpp unknown); `FMemory::Malloc` unknown; net driver/channel/GameMode cpp anchors unknown; `FindConsoleVariable` IConsoleManager.h:648; `UEngine::GetMaxTickRate` Engine.h:2100; `FEngineVersion` getters unknown. `ensure()` compiles out in shipping.

## Unknowns
Sections 6 (FFieldPathProperty), 9 (FNativeFuncPtr/GNatives/exec macros/ExecFunction), 10 (TWeakObjectPtr/TLazyObjectPtr/TSoftObjectPtr/TSubclassOf/TScriptInterface full), 12 (all containers/math), 14 (most networking virtuals/NMT/FRepLayout), 17 (all GAS), 18 (all misc), 19 (most anchors/impl), 20 (most structurals). See `UNKNOWN.md` with runtime checks.

## Deltas vs next (4.24)
4.24 is same generation (FName pool present). Header hash-compare: Stack.h & SoftObjectPath.h identical; UObjectBase.h/Object.h/NameTypes.h/UObjectArray.h/Class.h/UnrealType.h/WeakObjectPtr.h differ (line shifts only; semantics identical per draft). 4.24 adds `AGameModeBase::InitGameState()`, `RestartPlayerAtPlayerStart()`, `RestartPlayerAtTransform()`.
