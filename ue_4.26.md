# ue_4.26.md — Unreal Engine 4.26 (group D)

Build: Major=4 Minor=26 Patch=2, CompatibleChangelist=14830424, BranchName="++UE4+Release-4.26". Tree: `UnrealEngine-4.26\UnrealEngine-4.26\Engine\`. Used also for 4.26.1 (patch branch not listed; same branch).

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Object system (see `LAYOUTS_D.json`, `ENUMS_D.json`, `VTABLES.md`)
- `UObjectBase`: `ObjectFlags`(EObjectFlags,4), `InternalIndex`(int32,4), `ClassPrivate`(UClass*,8), `NamePrivate`(FName,8), `OuterPrivate`(UObject*,8); `StatID`/`StatIDStringStorage` conditional. Size ≈ 40 bytes shipping (derived). Base virtuals: `~UObjectBase`(0), `RegisterDependencies`(1), `DeferredRegister`(2).
- `UObject` (Object.h): full 90-slot virtual order extracted. `ProcessEvent(UFunction*, void* Parms)` at Object.h:1202 ≈ shipping slot 79 (`derived`, verify at runtime). `GetFunctionCallspace`≈80, `CallRemoteFunction`≈81, `ProcessConsoleExec`≈82, `GetWorld` `#if WITH_ENGINE`≈50, `PostLoad`≈17. Editor-only virtuals excluded in shipping. `GetWorld`/`GetWorldChecked`/`ImplementsGetWorld` under `#if WITH_ENGINE` block (:574-586).
- `UStruct` (Class.h:304-344): `SuperStruct`(UStruct*), `Children`(UField*), `ChildProperties`(FField*,8) — PRESENT (migration done), `PropertiesSize`, `MinAlignment`, `Script`(TArray<uint8> by value), `PropertyLink`/`RefLink`/`DestructorLink`/`PostConstructLink`(FProperty*), `ScriptAndPropertyObjectReferences`(TArray<UObject*>), `UnresolvedScriptProperties`, `PropertyWrappers`(editor), `FieldPathSerialNumber`(editor), `UnversionedSchema`. No `FieldSize`; `ScriptObjectReferences` renamed.
- `UFunction` (Class.h:1719-1876): `FunctionFlags`(EFunctionFlags), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(FProperty*), `Func`(FNativeFuncPtr private), `EventGraphFunction`/`EventGraphCallOffset`(conditional). `Invoke` present (Class.cpp:5577). No `UFunction::Exec` member.
- `UClass` (Class.h:2556-3241): `ClassConstructor`/`ClassVTableHelperCtorCaller`/`ClassAddReferencedObjects`(fn ptrs), `ClassUnique`(uint32:31), `bCooked`(uint32:1), `ClassFlags`(EClassFlags), `ClassCastFlags`(EClassCastFlags), `ClassWithin`(UClass*), `ClassGeneratedBy`(UObject*), `FirstOwnedClassRep`(int32), `ClassReps`(TArray<FRepRecord>), `NetFields`(TArray<UField*>), `ClassDefaultObject`(UObject*), `SparseClassData`/`SparseClassDataStruct`(protected), `CppTypeInfo`(editor), `FuncMap`(TMap<FName,UFunction*>), `SuperFuncMap`/`SuperFuncMapLock`, `Interfaces`, `ReferenceTokenStream`, `NativeFunctionLookupTable`. `NumReplicatedProperties` NOT a direct member.
- `UPackage` (Package.h): own members `bDirty`, `Guid`(FGuid), `PersistentGuid`(editor), `FileName`(FName), `LinkerLoad`(FLinkerLoad*), `FileSize`(uint64), etc.
- `FField`/`FProperty` PRESENT in 4.26 (contrary to earlier assumption): `FField` (Field.h:351-385): `ClassPrivate`(FFieldClass*), `Owner`(FFieldVariant), `Next`(FField*), `NamePrivate`(FName), `FlagsPrivate`(EObjectFlags). `FProperty` (UnrealType.h:101-127): `ArrayDim`/`ElementSize`/`PropertyFlags`(uint64)/`RepIndex`(uint16)/`BlueprintReplicationCondition`(private)/`Offset_Internal`(int32 private)/`RepNotifyFunc`(FName)/`PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(FProperty*)/`AssociatedField`(editor). Subclass extras: `UBoolProperty` FieldSize/ByteOffset/ByteMask/FieldMask; `UArrayProperty` Inner; `UMapProperty` KeyProp/ValueProp/MapLayout; `USetProperty` ElementProp/SetLayout; `UDelegateProperty`/`UMulticastDelegateProperty` SignatureFunction; `FFieldPathProperty` PropertyClass(FFieldClass*); `UMulticastInline/SparseDelegateProperty` exist, no extra data members.
- `UObjectArray`: chunked `FChunkedFixedUObjectArray` (`typedef TUObjectArray`); `NumElementsPerChunk`=64*1024=65536 (UObjectArray.h:363). `FUObjectItem`: `Object`/`Flags`/`ClusterRootIndex`/`SerialNumber`/`StatID`(conditional). `GUObjectArray` extern at UObjectArray.h:1181. `IndexToObject` at :701-727.
- Names: `FName` shipping = `ComparisonIndex`(FNameEntryId uint32)+`Number`(uint32)=8 bytes; `DisplayIndex` if `WITH_CASE_PRESERVING_NAME` (off in shipping). `FNameEntryHeader`: `bIsWide:1` + (`Len:15` if CPN else `LowercaseProbeHash:5`+`Len:10`). NAME_SIZE=1024. `FNamePool`: shards 1024 CPN / 16 shipping; `FNameBlockOffsets`=65536 entries/block. Decode: Block=Id>>16, Offset=Id&0xFFFF.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber`; `FLazyObjectPtr`/`TPersistentObjectPtr` (WeakPtr/ObjectID/TagAtLastTest); `FSoftObjectPath` `AssetPathName`(FName)+`SubPathString`(FString); `TSoftObjectPtr` wraps `FSoftObjectPtr`; `TSubclassOf` `TClassType* Class`(private); `TScriptInterface` `ObjectPointer`+`InterfacePointer`.
- `FFrame` (Stack.h:88-111): `Node`/`Object`/`Code`/`Locals`/`MostRecentProperty`/`MostRecentPropertyAddress`/`FlowStack`(`TArray<CodeSkipSizeType,TInlineAllocator<8>>`)/`PreviousFrame`/`OutParms`/`PropertyChainForCompiledIn`/`CurrentNativeFunction`/`bArrayContextFailed`. `FNativeFuncPtr` = `void (*)(UObject* Context, FFrame& TheStack, RESULT_DECL)` (CoreNative.h:16). `GNatives` = `FNativeFuncPtr GNatives[EX_Max]` (ScriptCore.cpp:74). `ProcessEvent` impl ScriptCore.cpp:1822. `Invoke` Class.cpp:5577. exec macros `P_GET_PROPERTY`/`P_GET_PROPERTY_REF`/`P_FINISH`/`P_NATIVE_BEGIN/END` (ScriptMacros.h:44,48,94,100-101). No `UFunction::Exec`; no `UObject`-level `ExecFunction`.
- Enums (ENUMS_D.json): full `EClassFlags`/`EObjectFlags`/`EInternalObjectFlags`/`EPropertyFlags`/`EFunctionFlags`/`EClassCastFlags` tables cited. `RF_HasExternalPackage` added to EObjectFlags. `EClassCastFlags` adds `FFieldPathProperty`(0x10000000000000).

## Engine framework (partial)
`UWorld`: `PersistentLevel`(ULevel*) World.h:906, `AuthorityGameMode`(AGameModeBase*) :1197, `GameState`(AGameStateBase*) :1201, `LevelCollections` :1217, `NetDriver`(UNetDriver*). `AGameModeBase::InitGame(MapName,Options,ErrorMessage)` GameModeBase.h:61; `InitGameState()` :68; `PreInitializeComponents()` :471; `PostLogin(NewPlayer)` :312. `UWorld::SpawnActor` not fully verified for 4.26.

## Networking (partial)
`UNetDriver`: `ServerConnection`(UNetConnection*) NetDriver.h:773, `ClientConnections`(TArray<UNetConnection*>) :777, `MappedClientConnections`(FConnectionMap) :783. `UNetConnection`/`UPackageMap` present (members not verified). `InitListen`/`TickFlush`/`ServerReplicateActors`/`SendRawBunch`/`ReplicateActor` signatures NOT located (UNKNOWN). Replication Graph plugin present (Plugins/Runtime/ReplicationGraph) — entry points not extracted.

## Console
`UConsole` class at Console.h:62 (Exec not verified). `IConsoleManager`/`FindConsoleVariable` not verified for 4.26. `GEngine->Exec`/`UEngine::Exec`/`UEngine::Tick`/`GetMaxTickRate` not verified.

## GAS / Misc
`AbilitySystemComponent.h` present under Plugins/Runtime/GameplayAbilities (members not verified). `FEngineVersion`/`FApp::GetBuildVersion`/`GEngineVersion`/`ENGINE_VERSION_*` not verified (UNKNOWN).

## Unknowns
Sections 12-20 largely not verified for 4.26 (marked UNKNOWN with paths checked). See `UNKNOWN.md`.

## Deltas vs next (5.0)
See `ue_5.0.md`. Major: Large World Coordinates (FVector/FRotator/FQuat/FTransform → double), `FSoftObjectPath` stays `FName AssetPathName` (FTopLevelAssetPath comes 5.1), `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` defined (ObjectHandle.h:13), `FNamePoolShards`=1024.
