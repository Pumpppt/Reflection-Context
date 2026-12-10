# DIFFS.md — changes between consecutive engine versions

Sorted by system. Version pairs: A→B means B relative to A. Confidence certain (read) unless marked derived/estimate. Empty = no structural change located.

## Object system (CoreUObject)

| System | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| UObjectBase members | same | same | same | same | same | same | same | same | same | +GetFNameForStatID virtual | same | +ObjectListInternalIndex (optional); ClassPrivate/OuterPrivate → TNonAccessTrackedObjectPtr | same |
| UObjectBase StatID guard | #if STATS→STATS\|ENABLE_STATNAMEDEVENTS; +StatIDStringStorage | macro rename →ENABLE_STATNAMEDEVENTS_UOBJECT | same | same | same | same | same | same | same | same | same | same | same |
| UObject virtual order | PreSaveRoot drops out-param | same | EPropertyFlags named enum | same | GetWorld line shift (#if WITH_ENGINE) | same (line shifts) | 90-slot order; ProcessEvent:1202; GetWorld:579 | +PostReinitProperties/ResolveSubobject/HasNonEditorOnlyReferences/DeclareCustomVersions/MoveDataToSparseClassDataStruct(editor) | same | +GetFNameForStatID | same | same | same |
| UStruct | same | same | same | +FStructBaseChain; IsChildOf struct chain | ScriptObjectReferences present; Script by-value TArray<uint8> | same | ChildProperties(FField*) present; ScriptAndPropertyObjectReferences rename; no FieldSize | same | same | same | same | SuperStruct/Children → TNonAccessTrackedObjectPtr/TObjectPtr<UField> | same |
| UFunction | same | same | same | same | members same; Invoke | same | same | same | same | same | same | same | same |
| UProperty base | same | same | EPropertyFlags becomes named enum (CPF_*) | same | RepLinkNext→FProperty* | same | FProperty present (UnrealTypePrivate.h); Migration DONE | same | same | same | same | BlueprintReplicationCondition private TEnumAsByte | same |
| FField/FProperty | absent | absent | absent | absent | absent | absent | PRESENT in 4.26 (absent 4.24 → boundary 4.25) | same | same | same | same | +FOptionalProperty/FVerseValueProperty cast flags | same |
| UObjectArray | flat FFixedUObjectArray | same | chunked FChunkedFixedUObjectArray; NumElementsPerChunk=65536 | same | same | same | same | same | same | same | same | same | same |
| Names | FNameEntry.HashNext/NameHashHead/Tail → TAtomic; TNameEntryArray.NumElements TAtomic | same | same | TNameEntryArray 2M→4M; FNameEntry order swapped; drops CompositeComparisonValue; operator== bitwise &; ctor bSplitName | FNamePool replaces GNames table; FNameEntryHeader bits (bIsWide/Len or LowercaseProbeHash+Len); FNamePoolShards 16/1024 | same | same | FNamePoolShards=1024; block=65536; GNames removed | UE_FNAME_OUTLINE_NUMBER macro (default 0); EFindName deprecated on Number ctors | same | same | FNameMaxBlockBits=13; MaxBlocks=8192 | same |
| Pointers | same | same | same | same | same | same | same | FSoftObjectPath stays FName AssetPathName; FObjectPtr Handle | same | FSoftObjectPath → FTopLevelAssetPath AssetPath (AssetPathName deprecated) | same | same | same |

## Enums (ENUMS_*.json)

| Enum | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| EClassFlags | same | same | same | same | same | same | same | same | same | same | same | same | same |
| EObjectFlags | same | same | same | drops RF_StrongRefOnFrame | same | same | +RF_HasExternalPackage | +RF_PendingKill/RF_Garbage deprecated | same | +Dynamic deprecated | same | +RF_HasPlaceholderType/RF_MirroredGarbage | same |
| EInternalObjectFlags | same | same | same | drops HadReferenceKilled | same | same | same | reworked (Garbage/PendingKill deprecated) | same | +LoaderImport/PendingConstruction | same | ReachabilityFlag0/1/2; MaybeUnreachable deprecated | same |
| EPropertyFlags | CPF macros (no named enum) | same | named enum added | same | same | same | same | same | same | +NonNullable/RequiredParm | same | +TObjectPtr/Experimental* bits | same |
| EFunctionFlags | same | same | same | same | +NetValidate | same | same | same | same | same | same | same | same |
| EClassCastFlags | same | same | same | same | same | same | +FFieldPathProperty | same | same | +FObjectPtrProperty/FClassPtrProperty/FLargeWorldCoordinatesRealProperty | same | +FOptionalProperty/FVerseValueProperty/UVerseVMClass | same |

## Script / VM

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| FFrame | same | same | same | same | same | same | same | +DepthCounter | same | +MostRecentPropertyContainer/bAbortingExecution | same | same | same |
| FNativeFuncPtr | Native typedef | same | same | same | same | same | void(*)(UObject*,FFrame&,RESULT_DECL) | same | same | same | same | same | same |
| GNatives | ScriptCore.cpp:74 | same | same | same | same | same | ScriptCore.cpp:74 | ScriptCore.cpp:88 | same | location UNKNOWN | same | ScriptCore.cpp:90 | same |
| ProcessEvent impl | ScriptCore.cpp:1137 | same | Object.cpp | same | Object.h:1152 | same | ScriptCore.cpp:1822 | ScriptCore.cpp:1837 | same | Object.h:1388 | same | Object.h:1417 | same |
| Invoke | Class.h | same | Class.h | same | Class.h:1467 | same | Class.cpp:5577 | Class.cpp:5901 | same | Class.h:1789 | same | Class.h:1860 | same |

## Containers / math

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| FVector/FRotator/FQuat/FTransform | float | same | float | same | float | same | float | double (LWC) | same (double) | same (double, MathFwd.h) | same | float estimate (LWC shader-only) | same |
| FMalloc virtual order | same | same | same | same | same | same | same | Malloc…GetAllocationSize | same | same | same | Malloc/Realloc/Free…Trim/SetupTLSCaches | same |

## Engine framework

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AActor net-role members | same | same | same | same | confirmed (Actor.h:154-494) | same | same | same | same | same | same | same | NetUpdateFrequency/MinNetUpdateFrequency deprecated |
| UWorld members | same | same | same | same | PersistentLevel/GameState/AuthorityGameMode/NetDriver/LevelCollections | same | same | same | same | same | same | same | same |
| FActorSpawnParameters | same | same | same | same | confirmed (World.h:492-514) | same | same | same | same | same | same | same | same |
| UWorld::SpawnActor / Listen | same | same | same | same | confirmed (World.h:2895,2948-2949) | same | same | same | same | same | same | same | same |
| GameMode lifecycle | same | same | same | same | confirmed (GameModeBase.h/GameMode.h) | +InitGameState/RestartPlayerAtPlayerStart/RestartPlayerAtTransform | same | same | same | same | same | same | same |

## Networking

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Replication Graph | absent | present (4.20) | same | same | same | same | same | same | same | same | same | same | same |
| Iris | absent | absent | absent | absent | absent | absent | absent | absent | absent | absent | present (experimental) | same | same |
| net.Iris.UseIrisReplication CVar | — | — | — | — | — | — | — | — | — | — | IrisConfig.cpp:10-17 | same | same |

## Console / tick

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GetMaxTickRate | Engine.h:1796 | same | same | same | Engine.h:2100 | same | same | same | same | same | same | same | same |
| UEngine::Tick | PURE_VIRTUAL Engine.h:2063 | same | same | same | same | same | same | same | same | same | same | same | same |
| FindConsoleVariable | IConsoleManager.h:648 | same | same | same | same | same | same | same | same | same | same | same | same |

## GAS

| Item | 4.16→4.19 | 4.19→4.20 | 4.20→4.21 | 4.21→4.22 | 4.22→4.23 | 4.23→4.24 | 4.24→4.26 | 4.26→5.0 | 5.0→5.1 | 5.1→5.2 | 5.2→5.3 | 5.3→5.4 | 5.4→5.5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GameplayAbilities plugin | absent | absent | absent | absent | absent/not located | absent | present (not extracted) | present (not extracted) | same | same | same | same | same |

## Notes
- 4.17/4.18 absent on disk → 4.16→4.19 diff spans two steps; 4.25 absent → 4.24→4.26 diff spans the FField migration (boundary 4.25).
- 4.26.1 = same branch as 4.26 (patch, CompatibleChangelist 14830424).
- All "same" = confirmed same via header read or hash-compare where noted; un-re-verified sections marked UNKNOWN in per-version files.
