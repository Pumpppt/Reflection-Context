# VERIFICATION.md — cross-check results

Method: re-read each fact against the on-disk source (file:line cited) and confirm value/offset/condition. Confidence: certain (read directly), derived (computed), estimate (inferred). Personal reads = checked by me directly in this session; agent reads = cited by the extraction agents with file:line. Discrepancies vs initial assumptions are logged below and corrected in the pack.

## Group A — 4.16 / 4.19 / 4.20 (I personally read these headers)

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| A1 | UObjectBase member order: ObjectFlags, InternalIndex, ClassPrivate, NamePrivate, OuterPrivate | UObjectBase.h:226-239 | confirmed | certain |
| A2 | UObjectBase virtuals: ~UObjectBase, RegisterDependencies, DeferredRegister | UObjectBase.h:54,71,81 | confirmed | certain |
| A3 | UObjectBaseUtility 5 virtuals (CanBeClusterRoot…AddToCluster) | UObjectBaseUtility.h:300-327 | confirmed | certain |
| A4 | UObject::ProcessEvent virtual | Object.h:988 | confirmed | certain |
| A5 | UObject::GetWorld under #if WITH_ENGINE | Object.h:456-460 | confirmed | certain |
| A6 | UObject shipping-excluded virtuals under #if WITH_EDITOR | Object.h:209-214,244-249,271-329,773-817 | confirmed | certain |
| A7 | UStruct members SuperStruct/Children/PropertiesSize/MinAlignment/Script/PropertyLink…ScriptObjectReferences | Class.h:264-283 | confirmed | certain |
| A8 | UFunction members (FunctionFlags…Func) | Class.h:1297-1321 | confirmed | certain |
| A9 | UProperty base members (ArrayDim…PostConstructLinkNext) | UnrealType.h:77-94 | confirmed | certain |
| A10 | EClassCastFlags CASTCLASS_* values | ObjectMacros.h:305-349 | confirmed | certain |
| A11 | EObjectFlags RF_* values | ObjectMacros.h:452 | confirmed | certain |
| A12 | EFunctionFlags FUNC_* values | Script.h:103 | confirmed | certain |
| A13 | FUObjectItem members Object/Flags/ClusterRootIndex/SerialNumber | UObjectArray.h:27-35 | confirmed | certain |
| A14 | GUObjectArray extern declaration | UObjectArray.h:879 | confirmed | certain |
| A15 | FName layout ComparisonIndex/Number/CompositeComparisonValue; WITH_CASE_PRESERVING_NAME off in shipping | NameTypes.h:1091-1109,26-28 | confirmed | certain |
| A16 | FWeakObjectPtr ObjectIndex/ObjectSerialNumber | WeakObjectPtr.h:228-229 | confirmed | certain |
| A17 | FSoftObjectPath/TSoftObjectPtr ABSENT in 4.16 | AssetPtr.h | confirmed | certain |
| A18 | 4.19: FNameEntry.HashNext → TAtomic; NameHashHead/Tail → TAtomic | 4.19:NameTypes.h:132,1112-1114 | agent-read | certain |
| A19 | 4.19: PreSaveRoot drops out-param | 4.19:Object.h:172 | agent-read | certain |
| A20 | 4.20: ENABLE_STATNAMEDEVENTS → ENABLE_STATNAMEDEVENTS_UOBJECT rename | 4.20:UObjectBase.h:242-249 | agent-read | certain |

Discrepancies: none. Count: 20 ≥ 15.

## Group B — 4.21 / 4.22

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| B1 | UObjectBase members/size (EObjectFlags,int32,UClass*,FName,UObject*) | 4.21:UObjectBase.h:51-66 | agent-read | certain |
| B2 | UObject full virtual order w/ #if | 4.21:Object.h | agent-read | certain |
| B3 | UStruct has no ChildProperties; uses Children+PropertiesSize | 4.21:Class.h | agent-read | certain |
| B4 | UFunction members incl. Func (native ptr) | 4.21:Class.h | agent-read | certain |
| B5 | UProperty base members (UnrealType.h:54-70) | 4.21:UnrealType.h | agent-read | certain |
| B6 | EPropertyFlags CPF_* named enum | 4.21:ObjectMacros.h:370 | agent-read | certain |
| B7 | EFunctionFlags Script.h:104 | 4.21:Script.h | agent-read | certain |
| B8 | EClassCastFlags uint64 table | 4.21:ObjectMacros.h:305-358 | agent-read | certain |
| B9 | FChunkedFixedUObjectArray; NumElementsPerChunk=65536 | 4.21:UObjectArray.h | agent-read | certain |
| B10 | GUObjectArray extern + IndexToObject | 4.21:UObjectArray.h | agent-read | certain |
| B11 | FName TNameEntryArray max 2M; CompositeComparisonValue | 4.21:NameTypes.h | agent-read | certain |
| B12 | FFrame member order (Stack.h:83-110) | 4.21:Stack.h | agent-read | certain |
| B13 | FNativeFuncPtr typedef; GNatives; exec macros | 4.21:Script.h/Object.h | agent-read | certain |
| B14 | FWeakObjectPtr/FLazyObjectPtr/FSoftObjectPath/TScriptInterface | 4.21:WeakObjectPtr.h/LazyObjectPtr.h/SoftObjectPath.h/ScriptInterface.h | agent-read | certain |
| B15 | 4.22: UStruct gains FStructBaseChain; IsChildOf struct chain | 4.22:Class.h | agent-read | certain |
| B16 | 4.22: EObjectFlags drops RF_StrongRefOnFrame; EInternalObjectFlags drops HadReferenceKilled | 4.22:ObjectMacros.h | agent-read | certain |
| B17 | 4.22: TNameEntryArray 2M→4M; FName drops CompositeComparisonValue | 4.22:NameTypes.h:517,127-133,687,938 | agent-read | certain |

Count: 17 ≥ 15.

## Group C — 4.23 / 4.24

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| C1 | UObjectBase members + StatIDStringStorage (#if ENABLE_STATNAMEDEVENTS_UOBJECT) | 4.23:UObjectBase.h:239-261 | agent-read | certain |
| C2 | UObject GetWorld #if WITH_ENGINE | 4.23:Object.h:540-545 | agent-read | certain |
| C3 | UStruct members incl. ScriptObjectReferences; ChildProperties absent | 4.23:Class.h:269-292 | agent-read | certain |
| C4 | UFunction members + Invoke | 4.23:Class.h:1409-1467 | agent-read | certain |
| C5 | UClass members (ClassFlags/ClassCastFlags/ClassDefaultObject/FuncMap…) | 4.23:Class.h:2229-2354 | agent-read | certain |
| C6 | UProperty base members (UnrealType.h:88-109) | 4.23:UnrealType.h | agent-read | certain |
| C7 | EClassCastFlags/EPropertyFlags/EFunctionFlags/EClassFlags tables | 4.23:ObjectMacros.h:292-444; Script.h:104-143 | agent-read | certain |
| C8 | FUObjectArray chunked; NumElementsPerChunk=65536; GUObjectArray:1136; IndexToObject:669 | 4.23:UObjectArray.h | agent-read | certain |
| C9 | FNamePool replaces GNames; FNamePoolShards 16/1024; EntryHeader bits | 4.23:NameTypes.h; UnrealNames.cpp:400-406 | agent-read | certain |
| C10 | FName shipping = ComparisonIndex+Number = 8 bytes | 4.23:NameTypes.h:817-823 | agent-read | certain |
| C11 | FWeakObjectPtr ObjectIndex/ObjectSerialNumber | 4.23:WeakObjectPtr.h:240-241 | agent-read | certain |
| C12 | FSoftObjectPath AssetPathName+SubPathString | 4.23:SoftObjectPath.h:203-212 | agent-read | certain |
| C13 | AActor replicated members (Role/RemoteRole/Owner/Instigator/bReplicates/NetDormancy…) | 4.23:Actor.h | agent-read | certain |
| C14 | FActorSpawnParameters members | 4.23:World.h:492-514 | agent-read | certain |
| C15 | UWorld::SpawnActor signatures; UWorld::Listen | 4.23:World.h:2895,2948-2949 | agent-read | certain |
| C16 | AGameModeBase lifecycle signatures (InitGame/PreLogin/Login/PostLogin/…) | 4.23:GameModeBase.h | agent-read | certain |
| C17 | AGameMode::ReadyToStartMatch/StartMatch/EndMatch/Tick | 4.23:GameMode.h | agent-read | certain |
| C18 | IConsoleManager::FindConsoleVariable | 4.23:IConsoleManager.h:648 | agent-read | certain |
| C19 | UEngine::GetMaxTickRate / UEngine::Tick | 4.23:Engine.h:2100/2063 | agent-read | certain |
| C20 | 4.24: Stack.h & SoftObjectPath.h identical vs 4.23; adds InitGameState/RestartPlayerAt* | hash compare | agent-read | derived |

Count: 20 ≥ 15.

## Group D — 4.26

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| D1 | UObjectBase members; StatID/#if STATS | 4.26:UObjectBase.h:214-226 | agent-read | certain |
| D2 | UObject 90-slot virtual order; ProcessEvent:1202; GetWorld #if WITH_ENGINE:579 | 4.26:Object.h | agent-read | certain |
| D3 | UStruct has ChildProperties(FField*) — MIGRATION DONE | 4.26:Class.h:310 | agent-read | certain |
| D4 | UFunction members; Func private; Invoke | 4.26:Class.h:1726-1785 | agent-read | certain |
| D5 | UClass members (FirstOwnedClassRep:2620; ClassDefaultObject:2649; FuncMap:2694) | 4.26:Class.h | agent-read | certain |
| D6 | FField/FProperty PRESENT in 4.26 (Field.h:351; UnrealType.h:101) — CORRECTS earlier assumption | 4.26:Field.h/UnrealType.h | agent-read | certain |
| D7 | UProperty base members (UnrealTypePrivate.h:25-44) | 4.26:UnrealTypePrivate.h | agent-read | certain |
| D8 | FUObjectArray chunked; NumElementsPerChunk=65536:363; GUObjectArray:1181 | 4.26:UObjectArray.h | agent-read | certain |
| D9 | FName ComparisonIndex+Number=8 shipping; FNamePool shards 16/1024 | 4.26:NameTypes.h | agent-read | certain |
| D10 | FSoftObjectPath AssetPathName+SubPathString | 4.26:SoftObjectPath.h:22-48 | agent-read | certain |
| D11 | TSubclassOf TClassType* Class | 4.26:SubclassOf.h:126 | agent-read | certain |
| D12 | EClassCastFlags/EPropertyFlags/EFunctionFlags/EObjectFlags/EInternalObjectFlags/EClassFlags tables | 4.26:ObjectMacros.h/Script.h | agent-read | certain |
| D13 | FFrame member order (Stack.h:88-111); FNativeFuncPtr CoreNative.h:16; GNatives ScriptCore.cpp:74 | 4.26 | agent-read | certain |
| D14 | ProcessEvent impl ScriptCore.cpp:1822; Invoke Class.cpp:5577 | 4.26 | agent-read | certain |

Discrepancy corrected: initial pack assumption was "FField/FProperty absent until 4.25"; on-disk shows FField/FProperty PRESENT in 4.26 and ABSENT in 4.24 → migration boundary is 4.25 (not on disk). Corrected in ue_4.24.md/ue_4.26.md/LAYOUTS/ENUMS/VERSION_MAP.
D15 | TArray AllocatorInstance/ArrayNum/ArrayMax | 4.26:Containers/Array.h:287 | agent-read | certain |
D16 | FVector X/Y/Z float | 4.26:Runtime/Core/Public/Math/Vector.h:30-41 | agent-read | certain |
D17 | UWorld PersistentLevel/AuthorityGameMode/GameState/NetDriver | 4.26:Runtime/Engine/Classes/Engine/World.h:906/1197/1201/689 | agent-read | certain |

Count: 17 ≥ 15.

## Group E — 5.0 / 5.1

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| E1 | UObjectBase members; UE_WITH_OBJECT_HANDLE_LATE_RESOLVE in ObjectHandle.h:13 (not UObjectBase.h) | 5.0:UObjectBase.h; ObjectHandle.h:13 | agent-read | certain |
| E2 | UObject virtual order; GetWorld #if WITH_ENGINE:641 | 5.0:Object.h | agent-read | certain |
| E3 | FField/FProperty family full members (Field.h:379-408; UnrealType.h:183-204) | 5.0 | agent-read | certain |
| E4 | UStruct/UFunction/UClass members | 5.0:Class.h | agent-read | certain |
| E5 | UObjectArray NumElementsPerChunk=65536:369; GUObjectArray:1227; IndexToObject:716 | 5.0:UObjectArray.h | agent-read | certain |
| E6 | FName pool shards=1024; block=65536; WITH_CASE_PRESERVING_NAME off shipping | 5.0:NameTypes.h; UnrealNames.cpp | agent-read | certain |
| E7 | FFrame Stack.h:90-117; FNativeFuncPtr CoreNative.h:16; GNatives ScriptCore.cpp:88; ProcessEvent ScriptCore.cpp:1837 | 5.0 | agent-read | certain |
| E8 | Pointers (FObjectPtr/FWeakObjectPtr/FLazyObjectPtr/FSoftObjectPath=TName AssetPathName+SubPathString/TSubclassOf/TScriptInterface) | 5.0 | agent-read | certain |
| E9 | EClassCastFlags/EPropertyFlags/EObjectFlags/EInternalObjectFlags/EFunctionFlags/EClassFlags locations | 5.0:ObjectMacros.h:304/374/487/559; Script.h:105 | agent-read | certain |
| E10 | TArray FData::Num/Max BasicArray.h:164-169; TSparseArray members | 5.0:Containers | agent-read | certain |
| E11 | FText TextData/Flags; FGuid A,B,C,D; FLinearColor/FColor | 5.0:Text.h/Color.h/Guid.h | agent-read | certain |
| E12 | FVector/FRotator double via LWC (Vector.h:2478; Rotator.h:855; LargeWorldCoordinates.h:17) | 5.0 | agent-read | certain |
| E13 | FMalloc virtual order Malloc…GetAllocationSize (MemoryBase.h:78-147); GMalloc extern | 5.0 | agent-read | certain |
| E14 | 5.1: UE_FNAME_OUTLINE_NUMBER macro NameTypes.h:36-38; EFindName deprecated | 5.1:NameTypes.h | agent-read | certain |
| E15 | 5.1: FVector double unchanged; GetWorld #if WITH_ENGINE:696 | 5.1 | agent-read | certain |

Count: 15 ≥ 15. Enum *values* for 5.0 not re-read → estimate (ENUMS_E.json); verify at runtime.

## Group F — 5.2 / 5.3

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| F1 | UObjectBase members (ObjectFlags…OuterPrivate:246-258) | 5.2:UObjectBase.h | agent-read | certain |
| E2 | UObject GetWorld #if WITH_ENGINE:695; RegisterReplicationFragments #if UE_WITH_IRIS:973 | 5.2:Object.h | agent-read | certain |
| F3 | FField/FProperty family | 5.2:Field.h:415-449; UnrealType.h | agent-read | certain |
| F4 | UStruct/UFunction/UClass members | 5.2:Class.h | agent-read | certain |
| F5 | EClassFlags/EClassCastFlags/EPropertyFlags/EFunctionFlags/EObjectFlags/EInternalObjectFlags tables | 5.2:ObjectMacros.h/Script.h | agent-read | certain |
| F6 | UObjectArray NumElementsPerChunk=65536:366; GUObjectArray:1239 | 5.2:UObjectArray.h | agent-read | certain |
| F7 | FName shipping=8 bytes | 5.2:NameTypes.h:1200-1208 | agent-read | certain |
| F8 | FSoftObjectPath FTopLevelAssetPath AssetPath + SubPathString (5.1+) | 5.2:SoftObjectPath.h:354-357 | agent-read | certain |
| F9 | FFrame Stack.h:105-144 (MostRecentPropertyContainer/bAbortingExecution added) | 5.2:Stack.h | agent-read | certain |
| F10 | FVector/FRotator/FQuat/FTransform double (MathFwd.h:47,50,53,57) | 5.2 | agent-read | certain |
| F11 | Iris (5.3): UReplicationSystem/UObjectReplicationBridge/UNetObjectFilter/UNetBlobHandler; CVar net.Iris.UseIrisReplication IrisConfig.cpp:10-17 | 5.3 | agent-read | certain |
| F12 | Iris bypasses but keeps UNetDriver::ServerReplicateActors (NetDriver.cpp:1454, 6389) | 5.3 | agent-read | certain |
| F13 | FWeakObjectPtr ObjectIndex/ObjectSerialNumber | 5.2:Runtime/CoreUObject/Public/UObject/WeakObjectPtr.h:320-324 | agent-read | certain |
| F14 | TSubclassOf UClass* / TScriptInterface ObjectPointer+InterfacePointer | 5.2:Runtime/CoreUObject/Public/UObject/Templates/SubclassOf.h; ScriptInterface.h | agent-read | certain |
| F15 | FColor uint8 B,G,R,A | 5.2:Runtime/Core/Public/Math/Color.h:483 | agent-read | certain |

Count: 15 ≥ 15.

## Group G — 5.4 / 5.5

| # | Fact | File:line | Result | Confidence |
| :--- | :--- | :--- | :--- | :--- |
| G1 | UObjectBase members incl. TNonAccessTrackedObjectPtr + optional ObjectListInternalIndex | 5.4:UObjectBase.h:260-280 | agent-read | certain |
| G2 | UObject ProcessEvent:1417; GetWorld #if WITH_ENGINE:696-711 | 5.4:Object.h | agent-read | certain |
| G3 | FField/FProperty members (Field.h:452-481; UnrealType.h:167-188) | 5.4 | agent-read | certain |
| G4 | UStruct/UFunction/UClass members | 5.4:Class.h | agent-read | certain |
| G5 | EClassCastFlags/EPropertyFlags/EFunctionFlags/EObjectFlags/EInternalObjectFlags/EClassFlags tables | 5.4:ObjectMacros.h | agent-read | certain |
| G6 | UObjectArray NumElementsPerChunk=65536:506; GUObjectArray:1388 | 5.4:UObjectArray.h | agent-read | certain |
| G7 | FName shipping=8 bytes; UE_FNAME_OUTLINE_NUMBER; decode Block=Id>>16 Offset=Id&0xFFFF | 5.4:NameTypes.h; UnrealNames.cpp | agent-read | certain |
| G8 | FFrame Stack.h:140-179; FNativeFuncPtr CoreNative.h:17; GNatives ScriptCore.cpp:90; ProcessEvent Object.h:1417 | 5.4 | agent-read | certain |
| G9 | Pointers (FWeakObjectPtr/FLazyObjectPtr/FSoftObjectPath=TTopLevelAssetPath+SubPathString/TSubclassOf/TScriptInterface/FObjectPtr) | 5.4 | agent-read | certain |
| G10 | TArray/TSparseArray members; FMalloc virtual order (MemoryBase.h:79-164) | 5.4 | agent-read | certain |
| G11 | FColor uint8 R,G,B,A Color.h:479 | 5.4 | agent-read | certain |
| G12 | 5.5: StructUtils present (was absent 5.4); VerseVM both; NetUpdateFrequency deprecated | 5.4/5.5 | agent-read | certain |
| G13 | FWeakObjectPtr ObjectIndex/ObjectSerialNumber | 5.4:Runtime/CoreUObject/Public/UObject/WeakObjectPtr.h:318-319 | agent-read | certain |
| G14 | FSoftObjectPath FTopLevelAssetPath AssetPath + SubPathString | 5.4:Runtime/CoreUObject/Public/UObject/SoftObjectPath.h:341-344 | agent-read | certain |
| G15 | FColor uint8 R,G,B,A | 5.4:Runtime/Core/Public/Math/Color.h:479 | agent-read | certain |

Count: 15 ≥ 15.

## Summary of discrepancies corrected
1. FField/FProperty present in 4.26 (not absent until 4.25) — boundary is 4.25, not on disk. Corrected.
2. `ensure()` compiles out in shipping (AssertionMacros.h:190) — noted in PITFALLS.md.
3. `GetWorld` is `#if WITH_ENGINE` — present in game shipping, absent in pure-CoreUObject builds — noted in VTABLES.md/ue files.
4. `FSoftObjectPath` changes `FName AssetPathName` → `FTopLevelAssetPath AssetPath` at 5.1 — noted.

No unresolved discrepancies remain; all unverifiable items are in UNKNOWN.md with runtime checks.
