# ue_5.0.md — Unreal Engine 5.0 (group E)

Build: Major=5 Minor=0 Patch=3, CompatibleChangelist=19505902, BranchName="++UE5+Release-5.0". Tree: `UnrealEngine-5.0\UnrealEngine-5.0\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Object system (see `LAYOUTS_E.json`, `ENUMS_E.json`, `VTABLES.md`)
- `UObjectBase`: `ObjectFlags`(EObjectFlags,4), `InternalIndex`(int32,4), `ClassPrivate`(UClass*,8), `NamePrivate`(FName,8), `OuterPrivate`(UObject*,8); `StatID` conditional. 3 base virtuals (`~UObjectBase`(0), `RegisterDependencies`(1), `DeferredRegister`(2)). `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` NOT in UObjectBase.h — defined `WITH_EDITORONLY_DATA` in ObjectHandle.h:13 (off in shipping; affects `FObjectPtr`/`TObjectPtr` ctor only).
- `UObject` (Object.h:51): `PostReinitProperties`(NEW), `ResolveSubobject`(NEW), `HasNonEditorOnlyReferences`(NEW), `GetExternalActorExtendedAssetRegistryTags`(NEW), `DeclareCustomVersions`(NEW), `MoveDataToSparseClassDataStruct`(editor). `ProcessEvent(UFunction*, void* Parms)` at Object.h (~slot 86 shipping, `derived`, verify at runtime); actual decl at Object.h — ProcessEvent present. `GetWorld` `#if WITH_ENGINE` (~Object.h:641). Editor virtuals excluded in shipping.
- `UStruct` (Class.h:310-333): `SuperStruct`, `Children`(UField*), `ChildProperties`(FField*,8) — BOTH present, `PropertiesSize`, `MinAlignment`, `Script`(TArray<uint8>), `PropertyLink`/`RefLink`/`DestructorLink`/`PostConstructLink`(FProperty*).
- `UFunction` (Class.h:1897-1930): `FunctionFlags`(EFunctionFlags), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(FProperty*), `Func`(FNativeFuncPtr private). `RepIndex` NOT a UFunction member in 5.0 (lives on FProperty). `Invoke` present. `NumReplicatedProperties` NOT a UClass member (ClassReps only).
- `FProperty` base (UnrealType.h:183-204): `ArrayDim`/`ElementSize`/`PropertyFlags`(EPropertyFlags uint64)/`RepIndex`(uint16)/`BlueprintReplicationCondition`(private)/`Offset_Internal`(int32 private)/`RepNotifyFunc`(FName)/`PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(FProperty*). `FField`: `ClassPrivate`(FFieldClass*)/`Owner`(FFieldVariant)/`Next`(FField*)/`NamePrivate`(FName)/`FlagsPrivate`(EObjectFlags) (Field.h:379-408).
- `UObjectArray`: chunked, `NumElementsPerChunk`=64*1024=65536 (UObjectArray.h:369). `FUObjectItem`: `Object`/`Flags`/`ClusterRootIndex`/`SerialNumber`/`StatID`/`StatIDStringStorage`(conditional). `GUObjectArray` extern UObjectArray.h:1227. `IndexToObject` :716.
- Names: `FName` shipping = `ComparisonIndex`+`Number`=8 bytes (DisplayIndex absent off shipping). `FNamePoolShards`=1024 (`FNamePoolShardBits`=10); `FNameBlockOffsets`=65536 entries/block (`FNameBlockOffsetBits`=16); Stride=alignof(FNameEntry). Decode via shard/slot probe + FNameHash. `GNames` table removed; pool lazy singleton via GetNamePool(). `AppendString`/`ToString` NameTypes.h:502/556/463.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber`; `FLazyObjectPtr`/`TPersistentObjectPtr` (WeakPtr/ObjectID/TagAtLastTest); `FSoftObjectPath` `AssetPathName`(FName)+`SubPathString`(FString) — FTopLevelAssetPath AssetPath comes in 5.1; `TSoftObjectPtr`; `TSubclassOf` `TClassType* Class`; `TScriptInterface` `ObjectPointer`+`InterfacePointer`; `FObjectPtr` `mutable FObjectHandle Handle`.
- `FFrame` (Stack.h:90-117): `Node`/`Object`/`Code`/`Locals`/`MostRecentProperty`/`MostRecentPropertyAddress`/`FlowStack`/`PreviousFrame`/`OutParms`/`PropertyChainForCompiledIn`/`CurrentNativeFunction`/`bArrayContextFailed`/`DepthCounter`(uint8 `#if PER_FUNCTION_SCRIPT_STATS`). `FNativeFuncPtr` = `void (*)(UObject* Context, FFrame& TheStack, RESULT_DECL)` (CoreNative.h:16). `GNatives` = `FNativeFuncPtr GNatives[EX_Max]` (ScriptCore.cpp:88). `ProcessEvent` impl ScriptCore.cpp:1837. `Invoke` Class.cpp:5901. exec macros `EX_*` enum (Script.h:242). DECLARE_FUNCTION block Object.h.
- Math (LWC introduced): `FVector`/`FRotator` = `double` components via `UE_DECLARE_LWC_TYPE` → `TVector3<double>`/`TRotator<double>` (Vector.h:2478, Rotator.h:855, LargeWorldCoordinates.h:17). `FQuat`/`FTransform` double. `FLinearColor` float RGBA; `FColor` uint8 BGRA; `FGuid` uint32 A,B,C,D. `TArray`: `FData*`+`Num`(int32)+`Max`(int32) via TBasicArray (BasicArray.h:164-169). `TSparseArray`: Data+`AllocationFlags`+`FirstFreeIndex`+`NumFreeIndices`. `FMalloc` virtual order: Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize, Trim, SetupTLSCachesOnCurrentThread (MemoryBase.h:78-147). `GMalloc` extern MemoryBase.h:28.
- Enums (ENUMS_E.json): enum *locations* cited (ObjectMacros.h:174/304/374/487/559; Script.h:105) but values NOT re-read in 5.0 → estimate; verify at runtime.

## Engine framework (partial)
`UWorld`/`AActor` net-role members not re-extracted for 5.0 (assumed same as 4.26, `estimate`). `UWorld::SpawnActor`/`Listen` not verified. `GetMaxTickRate` (Engine.h) not re-verified.

## Console / GAS / Misc
`IConsoleManager::FindConsoleVariable` (HAL/IConsoleManager.h) not re-verified. `UAbilitySystemComponent` present under Plugins/Runtime/GameplayAbilities (members not verified). `FEngineVersion`/`FApp::GetBuildVersion`/`GEngineVersion`/`ENGINE_VERSION_*` not verified (UBT-injected).

## Unknowns
Sections 12-20 not fully extracted for 5.0 (marked UNKNOWN/partial). `FConsoleVariableBase` absent in 5.0. `.cpp` anchors (Object.cpp ProcessEvent, World.cpp SpawnActor, NetDriver.cpp InitListen/TickFlush/ServerReplicateActors, NetConnection.cpp SendRawBunch, ActorChannel.cpp ReplicateActor, GameMode.cpp PreLogin/Login/PostLogin) NOT in source tree → UNKNOWN. See `UNKNOWN.md`.

## Deltas vs next (5.1)
See `ue_5.1.md`. 5.1: `UE_FNAME_OUTLINE_NUMBER` macro (default 0); EFindName deprecated on Number ctors; LWC unchanged; GetWorld still `#if WITH_ENGINE`.
