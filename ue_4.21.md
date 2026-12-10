# ue_4.21.md — Unreal Engine 4.21 (group B)

Build: Major=4 Minor=21 Patch=2, CompatibleChangelist=4541578, BranchName="++UE4+Release-4.21". Tree: `UnrealEngine-4.21\UnrealEngine-4.21\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Object system (see `LAYOUTS_B.json`, `ENUMS_B.json`, `VTABLES.md`)
- `UObjectBase`: `ObjectFlags`, `InternalIndex`, `ClassPrivate`, `NamePrivate`, `OuterPrivate`; `StatID` `#if STATS || WITH_EDITORONLY_DATA`. Size ≈ 44 bytes shipping (derived estimate). No own virtuals beyond bases.
- `UObject` (Object.h:36): full virtual order extracted (Object.h:149-1124). `ProcessEvent(UFunction*, void* Parms)` at Object.h:1052; `GetFunctionCallspace(UFunction*, void* Parameters, FFrame* Stack)` at :1063; `CallRemoteFunction(UFunction*, void*, FOutParmRec*, FFrame*)` at :1075; `ProcessConsoleExec` at :1096; `GetWorld` `#if WITH_ENGINE` at :498-501. Shipping-excluded virtuals under `#if WITH_EDITOR` (PreEditChange*, PostEditChange*, IsDataValid, BeginCacheForCookedPlatformData*, CookAdditionalFiles*, etc.). Slot mapping = 8 + position among shipping declarations (`derived`, verify at runtime).
- `UStruct`/`UFunction`/`UClass` (Class.h): `UStruct` has `Script`(TArray<uint8>*), `Children`(UField*), `PropertiesSize`, `MinAlignment`, `PropertyLink`, `RefLink`, `DestructorLink`, `PostConstructLink`, `ScriptObjectReferences`; `ChildProperties` ABSENT. `UFunction`: `FunctionFlags`(uint32), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(UProperty*), `Func`(void* native). `Invoke` present. `UClass`: `ClassFlags`(EClassFlags), `ClassCastFlags`, `ClassDefaultObject`(UObject*), `ClassConfigName`(FName), `ClassReps`, `NetFields`, `FuncMap`(TMap<FName,UFunction*>).
- `UProperty` base (UnrealType.h:54): `ArrayDim`(int32), `ElementSize`(int32), `PropertyFlags`(EPropertyFlags uint64), `RepIndex`(uint16), `BlueprintReplicationCondition`(ELifetimeCondition private), `Offset_Internal`(int32 private), `RepNotifyFunc`(FName), `PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(UProperty*). `UBoolProperty` extra: `FieldSize`/`ByteOffset`/`ByteMask`/`FieldMask`(uint8). `FField`/`FProperty` NOT present as distinct top-level classes (UProperty is the base). `FFieldPathProperty` absent.
- `UObjectArray`: `FChunkedFixedUObjectArray` used (`typedef TUObjectArray`); `NumElementsPerChunk`=64*1024=65536. `FUObjectItem`: `Object`/`Flags`/`ClusterRootIndex`/`SerialNumber`. `GUObjectArray` extern, defined in UObjectArray.cpp. `IndexToObject` returns `&ObjObjects[Index]`.
- Names: `FName` union `ComparisonIndex` / optional `DisplayIndex`(if CPN) / `Number`(uint32) / else `CompositeComparisonValue`(uint64). `FNameEntry`: `TAtomic<FNameEntry*> HashNext`, `Index`(NAME_INDEX), `AnsiName/WideName[1024]`. Global table `TNameEntryArray` max 2M names (4M in 4.22). `AppendString`/`ToString` declared NameTypes.h:660-674, impl UnrealNames.cpp. `WITH_CASE_PRESERVING_NAME` defaults `WITH_EDITORONLY_DATA` → off in shipping.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber`(int32). `TLazyObjectPtr`/`FLazyObjectPtr` (`FUniqueObjectGuid` wraps `FGuid`). `FSoftObjectPath`: `AssetPathName`(FName)+`SubPathString`(FString). `TSoftObjectPtr` wraps `FSoftObjectPtr`. `TScriptInterface`: `ObjectPointer`+`InterfacePointer`. `TSubclassOf` not located as separate header (unknown).
- Enums (ENUMS_B.json): full `EClassFlags`/`EObjectFlags`/`EInternalObjectFlags`/`EPropertyFlags`/`EFunctionFlags`/`EClassCastFlags` tables cited. `EPropertyFlags` is a named enum from 4.21+.

## Script / VM
`FFrame` (Stack.h:83-110): `Node`, `Object`, `Code`, `Locals`, `MostRecentProperty`, `MostRecentPropertyAddress`, `FlowStack`, `PreviousFrame`, `OutParms`, `PropertyChainForCompiledIn`, `CurrentNativeFunction`, `bArrayContextFailed`. `FNativeFuncPtr` = `void (*)(FFrame& Stack, RESULT_DECL)`. `GNatives` in Script.h/UObjectGlobals. exec macros `P_GET_PROPERTY`/`P_FINISH`/`P_NATIVE_BEGIN/END`. `UObject::ProcessEvent` in Object.cpp. `UFunction::Invoke` present. `ExecFunction` naming via `CallFunctionByNameWithArguments`/`UEngine::Exec`.

## Engine framework (partial)
`AActor`: `Role`/`RemoteRole`, `Owner`, `Instigator`, `bReplicates`, `bNetLoadOnClient`, `bAlwaysRelevant`, `bOnlyRelevantToOwner`, `bNetUseOwnerRelevancy`, `NetUpdateFrequency`, `NetPriority`, `NetCullDistanceSquared`, `NetDormancy`(ENetDormancy). `UWorld`: `PersistentLevel`, `GameState`, `AuthorityGameMode`, `NetDriver`. `FActorSpawnParameters` (World.h:492-514): `Name`(FName), `Template`, `Owner`, `Instigator`, `OverrideLevel`, `SpawnCollisionHandlingOverride`, `bRemoteOwned`. `UWorld::SpawnActor` signatures (World.h:2948-2949...). `UWorld::Listen(FURL&)` present.
`ENetDormancy`: `DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX`. `AActor::SetNetDormancy`. `AActor::IsRelevancyOwnerFor`.

## Networking (partial)
`UNetDriver`: `ServerConnection`, `ClientConnections`(TArray<UNetConnection*>), `MappedClientConnections`. `UNetConnection`: `Driver`, `OpenChannels`. `NMT_*` enum location UNKNOWN. `FRepLayout`/`FNetworkObjectList`/`FNetworkObjectInfo` locations UNKNOWN. Replication Graph plugin NOT present (appears 4.20).

## GameMode lifecycle
`AGameModeBase`: `InitGame`, `PreLogin`, `Login`, `PostLogin`, `HandleStartingNewPlayer`, `RestartPlayer`, `SpawnDefaultPawnFor`, `StartPlay`. `AGameMode`: `ReadyToStartMatch`, `StartMatch`, `EndMatch`, `Tick`. Match-state owner = `AGameMode`.

## Console / tick
`IConsoleManager::FindConsoleVariable` (HAL/IConsoleManager.h:648). `UEngine::GetMaxTickRate(DeltaTime, bAllowFrameRateSmoothing=true)` (Engine.h:1796). `UEngine::Tick` PURE_VIRTUAL. `UObject::ProcessConsoleExec` inline.

## Unknowns
Sections 12 (TSet/TMap/FText/FGuid details), 14 (NMT_*/FRepLayout/SendRawBunch/ReplicateActor cpp anchors), 17 (GAS absent), 18 (FSavedMove/ServerMove cpp, FEngineVersion macros), 19 (most cpp literal strings — `ensure()` compiles out in shipping), 20 (SpawnActor/TickFlush structurals). `FConsoleVariableBase` type absent (only `FConsoleVariable` template). `GEngineVersion` absent from engine tree (uses `FEngineVersion::Current()`).

## Deltas vs next (4.22)
4.22: UStruct gains `FStructBaseChain` (fast IsChildOf); `TNameEntryArray` max 2M→4M names; `FNameEntry` member order swapped; `FName` loses `CompositeComparisonValue`, `operator==` uses bitwise `&`; `EObjectFlags` drops `RF_StrongRefOnFrame`; `EInternalObjectFlags` drops `HadReferenceKilled`; `UArrayProperty::CountBytes const`; `FScriptSetHelper::FindElementPtrFromHash` added. See `ue_4.22.md`.
