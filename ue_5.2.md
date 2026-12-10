# ue_5.2.md — Unreal Engine 5.2 (group F)

Build: Major=5 Minor=2 Patch=1, CompatibleChangelist=25360045, BranchName="UE5". Tree: `UnrealEngine-5.2\UnrealEngine-5.2\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Object system (see `LAYOUTS_F.json`, `ENUMS_F.json`, `VTABLES.md`)
- `UObjectBase`: `ObjectFlags`(EObjectFlags,4), `InternalIndex`(int32,4), `ClassPrivate`(UClass*,8), `NamePrivate`(FName,8), `OuterPrivate`(UObject*,8); `StatID` `#if STATS`. Size ≈ 44 bytes shipping (derived estimate). Virtuals: `~UObjectBase`(0), `RegisterDependencies`(1), `DeferredRegister`(2), `GetFNameForStatID`(3 — NEW in 5.2). `UObjectBaseUtility` adds 5 virtuals (slots 4-8). `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` NOT present in UObjectBase.h.
- `UObject` (Object.h:66): `GetWorld` `#if WITH_ENGINE` (~Object.h:695, present in shipping). `RegisterReplicationFragments(UE::Net::FFragmentRegistrationContext&, UE::Net::EFragmentRegistrationFlags)` `#if UE_WITH_IRIS` (Object.h:973-974). `SetNetPushIdDynamic`/`GetNetPushIdDynamic` (Object.h:1698-1711). `ProcessEvent(UFunction*, void* Parms)` at Object.h:1388. Full slot list not re-extracted; formula slot = 8 + position among shipping declarations (`derived`, verify at runtime).
- `UStruct` (Class.h:375-401): `SuperStruct`(UStruct*), `Children`(UField*), `ChildProperties`(FField*), `PropertiesSize`, `MinAlignment`, `Script`(TArray<uint8>), `PropertyLink`/`RefLink`/`DestructorLink`/`PostConstructLink`(FProperty*), `ScriptAndPropertyObjectReferences`(TArray<UObject*>).
- `UFunction` (Class.h:1726-1789): `FunctionFlags`(EFunctionFlags), `NumParms`(uint8), `ParmsSize`(uint16), `ReturnValueOffset`(uint16), `RPCId`(uint16), `RPCResponseId`(uint16), `FirstPropertyToInit`(FProperty*), `Func`(FNativeFuncPtr private). `Invoke` present. `NumReplicatedProperties` NOT a UClass member (meta-tag only in BlueprintSupport.h:60).
- `FProperty` base (UnrealType.h:224-245): `ArrayDim`/`ElementSize`/`PropertyFlags`(EPropertyFlags uint64)/`RepIndex`(uint16)/`BlueprintReplicationCondition`(private)/`Offset_Internal`(int32 private)/`RepNotifyFunc`(FName)/`PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`(FProperty*). `FField`: `ClassPrivate`(FFieldClass*)/`Owner`(FFieldVariant)/`Next`(FField*)/`NamePrivate`(FName)/`FlagsPrivate`(EObjectFlags) (Field.h:415-449).
- `UObjectArray`: chunked `FChunkedFixedUObjectArray`; `NumElementsPerChunk`=64*1024=65536 (UObjectArray.h:366). `FUObjectItem`: `Object`/`Flags`/`ClusterRootIndex`/`SerialNumber`/`StatID`(conditional). `GUObjectArray` extern UObjectArray.h:1239.
- Names: `FName` shipping = `ComparisonIndex`+`Number`=8 bytes; `DisplayIndex` if `WITH_CASE_PRESERVING_NAME` (off in shipping). `UE_FNAME_OUTLINE_NUMBER` not present (5.1+). `NAME_SIZE`=1024.
- Pointers: `FWeakObjectPtr` `ObjectIndex`/`ObjectSerialNumber` (InvalidWeakObjectIndex=0); `FLazyObjectPtr`/`TPersistentObjectPtr` (FUniqueObjectGuid wraps FGuid); `FSoftObjectPath` `AssetPath`(`FTopLevelAssetPath`)+`SubPathString`(FString) — `AssetPathName` FName accessor deprecated since 5.1; `TSoftObjectPtr`/`TSoftClassPtr` wrap `FSoftObjectPtr`; `TSubclassOf` `UClass*`; `TScriptInterface` `ObjectPointer`+`InterfacePointer`; `FObjectPtr`/`TObjectPtr` `Handle`(FObjectHandle).
- `FFrame` (Stack.h:105-144): `Node`/`Object`/`Code`/`Locals`/`MostRecentProperty`/`MostRecentPropertyAddress`/`MostRecentPropertyContainer`(uint8*, NEW)/`FlowStack`/`PreviousFrame`/`OutParms`/`PropertyChainForCompiledIn`/`CurrentNativeFunction`/`CachedThreadVirtualStackAllocator`(conditional)/`PreviousTrackingFrame`(FFrame*)/`bArrayContextFailed`/`bAbortingExecution`/`DepthCounter`(conditional). `FNativeFuncPtr` typedef (CoreNative.h/Script.h). `GNatives` declaration site NOT located (UNKNOWN). exec macros `DECLARE_FUNCTION` block Object.h:1470-1647. `ProcessEvent` Object.h:1388. `Invoke` Class.h:1789.
- Math: `using FVector = UE::Math::TVector<double>`; `FRotator`/`FQuat`/`FTransform` double (MathFwd.h:47,50,53,57). `FLinearColor` float RGBA; `FColor` uint8 BGRA.
- Enums (ENUMS_F.json): full `EClassFlags`/`EClassCastFlags`/`EPropertyFlags`/`EFunctionFlags`/`EObjectFlags`/`EInternalObjectFlags` tables cited. `EPropertyFlags` adds `NonNullable`/`RequiredParm`/`TObjectPtr`/`SkipSerialization`(high bit). `EClassCastFlags` adds `FObjectPtrProperty`/`FClassPtrProperty`/`FLargeWorldCoordinatesRealProperty`.

## Iris
NOT present in 5.2 (Iris under `Runtime/Experimental/Iris` starting 5.3). Classic `ServerReplicateActors` only.

## Engine framework / networking / console / GAS / misc / anchors
Not fully extracted for 5.2 (marked UNKNOWN/partial in drafts): `AActor`/`UWorld` net-role members, `FActorSpawnParameters`, `UWorld::SpawnActor`/`Listen`, `UNetDriver`/`UNetConnection`/`UActorChannel` members & virtuals, `NMT_*`, `FRepLayout`, relevancy/dormancy, `GameMode` lifecycle signatures, `IConsoleManager::FindConsoleVariable`, `UEngine::GetMaxTickRate`/`Tick`, `UAbilitySystemComponent`, `FGameplayAbilitySpec`, `FSavedMove`/`ServerMove`, `FEngineVersion`/`FApp::GetBuildVersion`, cpp literal anchors. `GNatives` unknown. `FConsoleVariableBase` absent. `GEngineVersion` no extern symbol. See `UNKNOWN.md` with runtime checks.

## Deltas vs next (5.3)
See `ue_5.3.md`. 5.3: Iris added (`UReplicationSystem`, `UObjectReplicationBridge`, `UNetObjectFilter`, `UNetBlobHandler`, CVar `net.Iris.UseIrisReplication`); `ServerReplicateActors` kept but bypassed when Iris on; core object layout identical to 5.2.
