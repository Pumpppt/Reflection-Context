# GROUP G EXTRACT (5.4, 5.5)

Source roots:
- 5.4: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-5.4\UnrealEngine-5.4\Engine
- 5.5: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-5.5\UnrealEngine-5.5\Engine
Config: Win64 Shipping (UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0). Pointers 8 bytes.

## 5.4

### 1. UObjectBase
| fact | value | cite | conf |
| Member order (private, UObjectBase.h) | ObjectFlags(EObjectFlags) | InternalIndex(int32) | ClassPrivate(TNonAccessTrackedObjectPtr<UClass>) | NamePrivate(FName) | [ObjectListInternalIndex(int32) #if UE_STORE_OBJECT_LIST_INTERNAL_INDEX] | OuterPrivate(TNonAccessTrackedObjectPtr<UObject>) | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBase.h:260-280 | certain |
| UE_STORE_OBJECT_LIST_INTERNAL_INDEX | default 0; ObjectListInternalIndex only present when 1 | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBase.h:31-277 | certain |
| UE_WITH_OBJECT_HANDLE_LATE_RESOLVE | NOT present in UObjectBase.h (appears in ObjectPtr.h for FObjectPtr) | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBase.h | certain |
| Virtuals (declaration order) | ~UObjectBase() :91 | RegisterDependencies() :103 | DeferredRegister(UClass*,const TCHAR*,const TCHAR*) :113 | GetFNameForStatID() :170 | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBase.h | certain |

### 2. UObjectBaseUtility
| fact | value | cite | conf |
| Non-static data members | none added (inherits UObjectBase members); static bGarbageEliminationEnabled | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBaseUtility.h:47,44-808 | certain |
| Virtuals added | CanBeClusterRoot() :378 | CanBeInCluster() :388 | CreateCluster() :393 | OnClusterMarkedAsPendingKill() :398 | 5.4:Runtime\CoreUObject\Public\UObject\UObjectBaseUtility.h | certain |

### 3. UObject (Object.h)
| fact | value | cite | conf |
| Full virtual order (UObject::, decl order) | GetDetailedInfoInternal(protected):212 | PostInitProperties:219 | PostReinitProperties:225 | PostCDOContruct:231 | PostCDOCompiled(ctx) #if WITH_EDITOR:243 | PostCDOCompiled() #if WITH_EDITOR deprecated:252 | PreSaveRoot(filename) deprecated:258 | PreSaveRoot(ctx):267 | PostSaveRoot(bool) deprecated:270 | PostSaveRoot(ctx):278 | PreSave(ITargetPlatform*) deprecated:281 | PreSave(ctx):289 | Modify #if WITH_EDITOR:301 / inline shipping:309 | IsCapturingAsRootObjectForTransaction #if WITH_EDITOR:304 / inline:310 | LoadedFromAnotherClass #if WITH_EDITOR:317 | ResolveSubobject:332 | IsReadyForAsyncPostLoad:337 | PostLoad:343 | PostLoadSubobjects:352 | BeginDestroy:358 | IsReadyForFinishDestroy:365 | PostLinkerChange #if WITH_EDITOR:371 | FinishDestroy:379 | Serialize(FArchive&):385 | Serialize(FStructuredArchive::FRecord):386 | ShutdownAfterError:412 | PostInterpChange deprecated:415 | PreEditChange(FProperty*) #if WITH_EDITOR:423 | PreEditChange(FEditPropertyChain&) #if WITH_EDITOR:431 | CanEditChange(FProperty*) #if WITH_EDITOR:442 | CanEditChange(FEditPropertyChain&) #if WITH_EDITOR:453 | PostEditChangeProperty #if WITH_EDITOR:465 | PostEditChangeChainProperty #if WITH_EDITOR:471 | PreEditUndo #if WITH_EDITOR:477 | PostEditUndo #if WITH_EDITOR:480 | PostEditUndo(annotation) #if WITH_EDITOR:483 | PostTransacted #if WITH_EDITOR:490 | FactoryTransactionAnnotation(protected) #if WITH_EDITOR:501 | IsSelectedInEditor #if WITH_EDITOR:509 | PostRename:515 | PreDuplicate:524 | PostDuplicate(bool):530 | PostDuplicate(EDuplicateMode):531 | NeedsLoadForClient:542 | NeedsLoadForServer:550 | NeedsLoadForTargetPlatform:558 | NeedsLoadForEditorGame:566 | IsEditorOnly:576 | HasNonEditorOnlyReferences:587 | IsPostLoadThreadSafe:597 | IsDestructionThreadSafe:607 | GetPreloadDependencies:614 | GetPrestreamPackages:621 | ExportCustomProperties:650 | ImportCustomProperties:661 | PostEditImport:668 | PostReloadConfig:673 | Rename:683 | GetDesc:686 | GetSparseClassDataStruct(non-virtual):689 | MoveDataToSparseClassDataStruct #if WITH_EDITOR:692 | ConformSparseClassDataStruct #if WITH_EDITOR:693 | GetWorld() #if WITH_ENGINE:701 | GetWorldChecked(non-virtual):704 | ImplementsGetWorld #if WITH_EDITOR #if WITH_ENGINE:708 | GetNativePropertyValues:725 | GetResourceSizeEx:736 | GetExporterName:756 | GetRestoreForUObjectOverwrite:790 | AreNativePropertiesIdenticalTo:802 | GetAssetRegistryTags(FAssetRegistryTagsContext):778 | GetAssetRegistryTags(TArray<>) deprecated:880 | GetAdditionalAssetDataObjectsForCook #if WITH_EDITOR:887 | GetExtendedAssetRegistryTagsForSave #if WITH_EDITOR:895 | PostLoadAssetRegistryTags #if WITH_EDITOR:918 | GetAssetRegistryTagMetadata:960 | IsAsset:968 | GetPrimaryAssetId:975 | IsLocalizedResource:978 | IsSafeForRootSet:981 | TagSubobjects:988 | GetLifetimeReplicatedProps:991 | GetReplicatedCustomConditionState:994 | RegisterReplicationFragments #if UE_WITH_IRIS:1003 | IsNameStableForNetworking:1007 | IsFullNameStableForNetworking:1010 | IsSupportedForNetworking:1013 | GetSubobjectsWithStableNamesForNetworking:1016 | PreNetReceive:1019 | PostNetReceive:1022 | PostRepNotifies:1025 | PreDestroyFromReplication:1028 | IsDataValid(...) #if WITH_EDITOR:1038-1051 | BuildSubobjectMapping:1225 | CookAdditionalFilesOverride #if WITH_EDITOR:1201 | GetConfigOverridePlatform:1318 | OverrideConfigSection:1325 | OverridePerObjectConfigSection:1332 | ProcessEvent:1417 | GetFunctionCallspace:1427 | CallRemoteFunction:1439 | ProcessConsoleExec:1460 | RegenerateClass:1476 | MarkAsEditorOnlySubobject:1489 | ValidateGeneratedRepEnums:1728 | SetNetPushIdDynamic(private):1733 | GetNetPushIdDynamic:1743 | CheckDefaultSubobjectsInternal(protected):1706 | 5.4:Runtime\CoreUObject\Public\UObject\Object.h | certain |
| Shipping-excluded virtuals | All #if WITH_EDITOR / #if WITH_EDITORONLY_DATA / #if UE_WITH_IRIS virtuals compile out in Win64 Shipping (WITH_EDITOR=0, WITH_EDITORONLY_DATA=0). | 5.4:Runtime\CoreUObject\Public\UObject\Object.h | derived |
| GetWorld under WITH_ENGINE | virtual class UWorld* GetWorld() const; #if WITH_ENGINE ... #endif | 5.4:Runtime\CoreUObject\Public\UObject\Object.h:696-711 | certain |
| ProcessEvent | virtual void ProcessEvent( UFunction* Function, void* Parms ); | 5.4:Runtime\CoreUObject\Public\UObject\Object.h:1417 | certain |

### 4. FField / FProperty family (Field.h / UnrealType.h) & UStruct / UFunction / UClass
| fact | value | cite | conf |
| FField members | ClassPrivate(FFieldClass*) | Owner(FFieldVariant) | Next(FField*) | NamePrivate(FName) | FlagsPrivate(EObjectFlags) | [MetaDataMap(TMap<FName,FString>*) #if WITH_EDITORONLY_DATA] | 5.4:Runtime\CoreUObject\Public\UObject\Field.h:452-481,750 | certain |
| FField virtuals | Serialize | PostLoad | GetPreloadDependencies | BeginDestroy | AddReferencedObjects | PostDuplicate | AddCppProperty | Bind | GetInnerFieldByName | GetInnerFields | 5.4:Runtime\CoreUObject\Public\UObject\Field.h:492-508,736-744 | certain |
| FProperty members | ArrayDim(int32) | ElementSize(int32) | PropertyFlags(EPropertyFlags) | RepIndex(uint16) | BlueprintReplicationCondition(TEnumAsByte<ELifetimeCondition>,private) | Offset_Internal(int32,private) | PropertyLinkNext | NextRef | DestructorLinkNext | PostConstructLinkNext (FProperty*) | RepNotifyFunc(FName) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:167-188 | certain |
| FBoolProperty | FieldSize(uint8) | ByteOffset(uint8) | ByteMask(uint8) | FieldMask(uint8) (all private) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:2383-2389 | certain |
| FObjectPropertyBase | PropertyClass(TObjectPtr<UClass>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:2536 | certain |
| FObjectProperty | (no extra members; TFObjectPropertyBase<TObjectPtr<UObject>>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:2875 | certain |
| FClassProperty | MetaClass(TObjectPtr<UClass>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3189 | certain |
| FSoftObjectProperty | (no extra members; TFObjectPropertyBase<FSoftObjectPtr>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3100 | certain |
| FSoftClassProperty | MetaClass(TObjectPtr<UClass>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3274 | certain |
| FInterfaceProperty | InterfaceClass(TObjectPtr<UClass>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3356 | certain |
| FStructProperty | Struct(TObjectPtr<UScriptStruct>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:6024 | certain |
| FEnumProperty | (EnumProperty.h:28) subclass of FProperty | 5.4:Runtime\CoreUObject\Public\UObject\EnumProperty.h | certain |
| FByteProperty | : public TProperty_Numeric<uint8> | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:1934 | certain |
| FNumericProperty | : public FProperty (EnumProperty.h:17) | 5.4:Runtime\CoreUObject\Public\UObject\EnumProperty.h:17 | certain |
| FInt8Property..FDoubleProperty | : TProperty_Numeric<int8/int16/int32/int64/uint8/uint16/uint32/uint64/float/double> | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:1934-2350 | certain |
| FArrayProperty | ArrayFlags(EArrayPropertyFlags) | Inner(FProperty*) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3576-3577 | certain |
| FMapProperty | KeyProp(FProperty*) | ValueProp(FProperty*) | MapLayout(FScriptMapLayout) | MapFlags(EMapPropertyFlags) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3726-3729 | certain |
| FSetProperty | ElementProp(FProperty*) | SetLayout(FScriptSetLayout) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3890-3891 | certain |
| FDelegateProperty | SignatureFunction(TObjectPtr<UFunction>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:6105 | certain |
| FMulticastDelegateProperty | SignatureFunction(TObjectPtr<UFunction>) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:6179 | certain |
| FTextProperty | (TextProperty.h:23) : public FTextProperty_Super | 5.4:Runtime\CoreUObject\Public\UObject\TextProperty.h | certain |
| FNameProperty | (no extra members) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3449 | certain |
| FStrProperty | (no extra members) | 5.4:Runtime\CoreUObject\Public\UObject\UnrealType.h:3506 | certain |
| FFieldPathProperty | (FieldPathProperty.h:27) : public FFieldPathProperty_Super | 5.4:Runtime\CoreUObject\Public\UObject\FieldPathProperty.h | certain |
| EPropertyFlags (CPF_*, name=hex) | CPF_None=0 | Edit=1 | ConstParm=2 | BlueprintVisible=4 | ExportObject=8 | BlueprintReadOnly=10 | Net=20 | EditFixedSize=40 | Parm=80 | OutParm=100 | ZeroConstructor=200 | ReturnParm=400 | DisableEditOnTemplate=800 | NonNullable=1000 | Transient=2000 | Config=4000 | RequiredParm=8000 | DisableEditOnInstance=10000 | EditConst=20000 | GlobalConfig=40000 | InstancedReference=80000 | DuplicateTransient=200000 | SaveGame=1000000 | NoClear=2000000 | ReferenceParm=8000000 | BlueprintAssignable=10000000 | Deprecated=20000000 | IsPlainOldData=40000000 | RepSkip=80000000 | RepNotify=100000000 | Interp=200000000 | NonTransactional=400000000 | EditorOnly=800000000 | NoDestructor=1000000000 | AutoWeak=4000000000 | ContainsInstancedReference=8000000000 | AssetRegistrySearchable=10000000000 | SimpleDisplay=20000000000 | AdvancedDisplay=40000000000 | Protected=80000000000 | BlueprintCallable=100000000000 | BlueprintAuthorityOnly=200000000000 | TextExportTransient=400000000000 | NonPIEDuplicateTransient=800000000000 | ExposeOnSpawn=1000000000000 | PersistentInstance=2000000000000 | UObjectWrapper=4000000000000 | HasGetValueTypeHash=8000000000000 | NativeAccessSpecifierPublic=10000000000000 | NativeAccessSpecifierProtected=20000000000000 | NativeAccessSpecifierPrivate=40000000000000 | SkipSerialization=80000000000000 | TObjectPtr=100000000000000 | ExperimentalOverridableLogic=200000000000000 | ExperimentalAlwaysOverriden=400000000000000 | (uint64) | 5.4:Runtime\CoreUObject\Public\UObject\ObjectMacros.h:395-458 | certain |
| UStruct members | SuperStruct(TNonAccessTrackedObjectPtr<UStruct>) | Children(TObjectPtr<UField>) | ChildProperties(FField*) | PropertiesSize(int32) | MinAlignment(int32) | Script(TArray<uint8>) | PropertyLink/RefLink/DestructorLink/PostConstructLink(FProperty*) | ScriptAndPropertyObjectReferences(TArray<TObjectPtr<UObject>>) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:394-420 | certain |
| UFunction members | FunctionFlags(EFunctionFlags) | NumParms(uint8) | ParmsSize(uint16) | ReturnValueOffset(uint16) | RPCId(uint16) | RPCResponseId(uint16) | FirstPropertyToInit(FProperty*) | Func(FNativeFuncPtr,private) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:1797-1830 | certain |
| UFunction::Invoke | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:1860 | certain |
| UClass members | ClassFlags(EClassFlags) | ClassCastFlags(EClassCastFlags) | ClassDefaultObject(TObjectPtr<UObject>) | NumReplicatedProperties UNKNOWN (no direct member; ClassReps TArray<FRepRecord> + FirstOwnedClassRep int32) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:2766-2769,2855,2757 | certain/UNKNOWN |

### 5. UObjectArray
| fact | value | cite | conf |
| FUObjectItem members | Object(UObjectBase*) | Flags(int32,private) | ClusterRootIndex(int32) | SerialNumber(int32) | [StatID/TStatId #if STATS] | 5.4:Runtime\CoreUObject\Public\UObject\UObjectArray.h:42-59 | certain |
| FChunkedFixedUObjectArray | NumElementsPerChunk = 64*1024 | Objects(FUObjectItem**) | PreAllocatedObjects(FUObjectItem*) | MaxElements | NumElements | MaxChunks | NumChunks | 5.4:Runtime\CoreUObject\Public\UObject\UObjectArray.h:504-520 | certain |
| FUObjectArray members | ObjFirstGCIndex | ObjLastNonGCIndex | MaxObjectsNotConsideredByGC | OpenForDisregardForGC | ObjObjects(FChunkedFixedUObjectArray) | ObjObjectsCritical | ObjAvailableList(TArray<int32>) | PrimarySerialNumber(FThreadSafeCounter) | bShouldRecycleObjectIndices | 5.4:Runtime\CoreUObject\Public\UObject\UObjectArray.h:1226-1257 | certain |
| GUObjectArray declaration | extern COREUOBJECT_API FUObjectArray GUObjectArray; | 5.4:Runtime\CoreUObject\Public\UObject\UObjectArray.h:1388 | certain |

### 6. Names
| fact | value | cite | conf |
| FName pool | FNameEntryAllocator: Blocks[FNameMaxBlocks] (uint8**) | Stride=alignof(FNameEntry) | BlockSizeBytes=Stride*FNameBlockOffsets | FNameMaxBlockBits=13 | FNameBlockOffsetBits=16 | FNameMaxBlocks=8192 | FNameBlockOffsets=65536 | Decode: Block=Id>>16, Offset=Id&0xFFFF | 5.4:Runtime\Core\Private\UObject\UnrealNames.cpp:234-244,443-444,560,697 | certain |
| FNameEntryHeader bits | bIsWide:1 | #if WITH_CASE_PRESERVING_NAME Len:15 | #else LowercaseProbeHash:5 | Len:10 | 5.4:Runtime\Core\Public\UObject\NameTypes.h:194-204 | certain |
| WITH_CASE_PRESERVING_NAME default | #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_DATA (=> 0 in Win64 Shipping) | 5.4:Runtime\Core\Public\UObject\NameTypes.h:30-32 | certain |
| FName members (shipping) | ComparisonIndex(FNameEntryId) | Number(uint32, #if !UE_FNAME_OUTLINE_NUMBER) | [DisplayIndex(FNameEntryId) #if WITH_CASE_PRESERVING_NAME] | => 8 bytes in shipping | 5.4:Runtime\Core\Public\UObject\NameTypes.h:1147-1156 | certain |

### 7. Script
| fact | value | cite | conf |
| FFrame members (Stack.h, decl order) | Node(UFunction*) | Object(UObject*) | Code(uint8*) | Locals(uint8*) | MostRecentProperty(FProperty*) | MostRecentPropertyAddress(uint8*) | MostRecentPropertyContainer(uint8*) | FlowStack(TArray<CodeSkipSizeType,TInlineAllocator<8>>) | PreviousFrame(FFrame*) | OutParms(FOutParmRec*) | PropertyChainForCompiledIn(FField*) | CurrentNativeFunction(UFunction*) | [CachedThreadVirtualStackAllocator #if UE_USE_VIRTUAL_STACK_ALLOCATOR_FOR_SCRIPT_VM] | PreviousTrackingFrame(FFrame*) | bArrayContextFailed(bool) | bAbortingExecution(bool) | [DepthCounter(uint8) #if PER_FUNCTION_SCRIPT_STATS] | 5.4:Runtime\CoreUObject\Public\UObject\Stack.h:140-179 | certain |
| FNativeFuncPtr typedef | typedef void (*FNativeFuncPtr)(UObject* Context, FFrame& TheStack, RESULT_DECL); | 5.4:Runtime\CoreUObject\Public\UObject\CoreNative.h:17 | certain |
| GNatives location | COREUOBJECT_API FNativeFuncPtr GNatives[EX_Max]; | 5.4:Runtime\CoreUObject\Private\UObject\ScriptCore.cpp:90 | certain |
| exec macros | DECLARE_FUNCTION(execUndefined/.../execMapConst/...) in UObject:: (Object.h:1499-1681) | 5.4:Runtime\CoreUObject\Public\UObject\Object.h:1499-1681 | certain |
| UObject::ProcessEvent | virtual void ProcessEvent( UFunction* Function, void* Parms ); Object.h:1417 | 5.4:Runtime\CoreUObject\Public\UObject\Object.h:1417 | certain |
| UFunction::Invoke | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:1860 | certain |
| UFunction::Func | FNativeFuncPtr Func; (private) | 5.4:Runtime\CoreUObject\Public\UObject\Class.h:1830 | certain |

### 8. Pointers
| fact | value | cite | conf |
| FWeakObjectPtr | ObjectIndex(int32) | ObjectSerialNumber(int32) | 5.4:Runtime\CoreUObject\Public\UObject\WeakObjectPtr.h:318-319 | certain |
| TWeakObjectPtr | templated wrapper over FWeakObjectPtr | 5.4:Runtime\CoreUObject\Public\UObject\WeakObjectPtr.h | certain |
| FLazyObjectPtr | : public TPersistentObjectPtr<FUniqueObjectGuid>; FUniqueObjectGuid { FGuid Guid; } | 5.4:Runtime\CoreUObject\Public\UObject\LazyObjectPtr.h:121,136 | certain |
| TLazyObjectPtr | : private FLazyObjectPtr | 5.4:Runtime\CoreUObject\Public\UObject\LazyObjectPtr.h:183 | certain |
| FSoftObjectPath | AssetPath(FTopLevelAssetPath) | SubPathString(FString) | 5.4:Runtime\CoreUObject\Public\UObject\SoftObjectPath.h:341-344 | certain |
| TSoftObjectPtr | wraps FSoftObjectPtr (TPersistentObjectPtr<FSoftObjectPath>) | 5.4:Runtime\CoreUObject\Public\UObject\SoftObjectPtr.h:114 | certain |
| TSubclassOf | Class(UClass*, private) | 5.4:Runtime\CoreUObject\Public\Templates\SubclassOf.h:181 | certain |
| TScriptInterface | : public FScriptInterface; FScriptInterface { ObjectPointer(TObjectPtr<UObject>) | InterfacePointer(void*) } | 5.4:Runtime\CoreUObject\Public\UObject\ScriptInterface.h:27-32,138 | certain |
| FObjectPtr | Handle(UE::CoreUObject::Private::FObjectHandle) | UE_WITH_OBJECT_HANDLE_LATE_RESOLVE ctor #if UE_WITH_OBJECT_HANDLE_LATE_RESOLVE :92 | 5.4:Runtime\CoreUObject\Public\UObject\ObjectPtr.h:61-100 | certain |

### 9. Enum tables (name=hex)
| fact | value | cite | conf |
| EObjectFlags | RF_NoFlags=0 | RF_Public=1 | RF_Standalone=2 | RF_MarkAsNative=4 | RF_Transactional=8 | RF_ClassDefaultObject=10 | RF_ArchetypeObject=20 | RF_Transient=40 | RF_MarkAsRootSet=80 | RF_TagGarbageTemp=100 | RF_NeedInitialization=200 | RF_NeedLoad=400 | RF_KeepForCooker=800 | RF_NeedPostLoad=1000 | RF_NeedPostLoadSubobjects=2000 | RF_NewerVersionExists=4000 | RF_BeginDestroyed=8000 | RF_FinishDestroyed=10000 | RF_BeingRegenerated=20000 | RF_DefaultSubObject=40000 | RF_WasLoaded=80000 | RF_TextExportTransient=100000 | RF_LoadCompleted=200000 | RF_InheritableComponentTemplate=400000 | RF_DuplicateTransient=800000 | RF_StrongRefOnFrame=1000000 | RF_NonPIEDuplicateTransient=2000000 | RF_WillBeLoaded=8000000 | RF_HasExternalPackage=10000000 | RF_HasPlaceholderType=20000000 | RF_MirroredGarbage=40000000 | RF_AllocatedInSharedPage=80000000 | RF_AllFlags=ffffffff | 5.4:Runtime\CoreUObject\Public\UObject\ObjectMacros.h:529-588 | certain |
| EInternalObjectFlags | None=0 | ReachabilityFlag0=1<<0 | ReachabilityFlag1=1<<1 | ReachabilityFlag2=1<<2 | MaybeUnreachable=1<<19 (deprecated) | LoaderImport=1<<20 | Garbage=1<<21 | ReachableInCluster=1<<23 | ClusterRoot=1<<24 | Native=1<<25 | Async=1<<26 | AsyncLoading=1<<27 | Unreachable=1<<28 (deprecated) | RootSet=1<<30 | PendingConstruction=1<<31 | (int32) | 5.4:Runtime\CoreUObject\Public\UObject\ObjectMacros.h:606-638 | certain |
| EClassFlags | CLASS_None=0 | CLASS_Abstract=1 | CLASS_DefaultConfig=2 | CLASS_Config=4 | CLASS_Transient=8 | CLASS_Optional=10 | CLASS_MatchedSerializers=20 | CLASS_ProjectUserConfig=40 | CLASS_Native=80 | CLASS_NoExport=100 (deprecated) | CLASS_NotPlaceable=200 | CLASS_PerObjectConfig=400 | CLASS_ReplicationDataIsSetUp=800 | CLASS_EditInlineNew=1000 | CLASS_CollapseCategories=2000 | CLASS_Interface=4000 | CLASS_PerPlatformConfig=8000 | CLASS_Const=10000 | CLASS_NeedsDeferredDependencyLoading=20000 | CLASS_CompiledFromBlueprint=40000 | CLASS_MinimalAPI=80000 | CLASS_RequiredAPI=100000 | CLASS_DefaultToInstanced=200000 | CLASS_TokenStreamAssembled=400000 | CLASS_HasInstancedReference=800000 | CLASS_Hidden=1000000 | CLASS_Deprecated=2000000 | CLASS_HideDropDown=4000000 | CLASS_GlobalUserConfig=8000000 | CLASS_Intrinsic=10000000 | CLASS_Constructed=20000000 | CLASS_ConfigDoNotCheckDefaults=40000000 | CLASS_NewerVersionExists=80000000 | (uint32) | 5.4:Runtime\CoreUObject\Public\UObject\ObjectMacros.h:186-262 | certain |
| EClassCastFlags | CASTCLASS_None=0 | UField=1 | FInt8Property=2 | UEnum=4 | UStruct=8 | UScriptStruct=10 | UClass=20 | FByteProperty=40 | FIntProperty=80 | FFloatProperty=100 | FUInt64Property=200 | FClassProperty=400 | FUInt32Property=800 | FInterfaceProperty=1000 | FNameProperty=2000 | FStrProperty=4000 | FProperty=8000 | FObjectProperty=10000 | FBoolProperty=20000 | FUInt16Property=40000 | UFunction=80000 | FStructProperty=100000 | FArrayProperty=200000 | FInt64Property=400000 | FDelegateProperty=800000 | FNumericProperty=1000000 | FMulticastDelegateProperty=2000000 | FObjectPropertyBase=4000000 | FWeakObjectProperty=8000000 | FLazyObjectProperty=10000000 | FSoftObjectProperty=20000000 | FTextProperty=40000000 | FInt16Property=80000000 | FDoubleProperty=100000000 | FSoftClassProperty=200000000 | UPackage=400000000 | ULevel=800000000 | AActor=1000000000 | APlayerController=2000000000 | APawn=4000000000 | USceneComponent=800000000 | UPrimitiveComponent=1000000000 | USkinnedMeshComponent=2000000000 | USkeletalMeshComponent=4000000000 | UBlueprint=8000000000 | UDelegateFunction=10000000000 | UStaticMeshComponent=20000000000 | FMapProperty=40000000000 | FSetProperty=80000000000 | FEnumProperty=100000000000 | USparseDelegateFunction=200000000000 | FMulticastInlineDelegateProperty=400000000000 | FMulticastSparseDelegateProperty=800000000000 | FFieldPathProperty=1000000000000 | FLargeWorldCoordinatesRealProperty=8000000000000 | FOptionalProperty=10000000000000 | FVerseValueProperty=20000000000000 | UVerseVMClass=40000000000000 | (uint64) | 5.4:Runtime\CoreUObject\Public\UObject\ObjectMacros.h:319-380 | certain |
| EFunctionFlags | FUNC_None=0 | Final=1 | RequiredAPI=2 | BlueprintAuthorityOnly=4 | BlueprintCosmetic=8 | Net=40 | NetReliable=80 | NetRequest=100 | Exec=200 | Native=400 | Event=800 | NetResponse=1000 | Static=2000 | NetMulticast=4000 | UbergraphFunction=8000 | MulticastDelegate=10000 | Public=20000 | Private=40000 | Protected=80000 | Delegate=100000 | NetServer=200000 | HasOutParms=400000 | HasDefaults=800000 | NetClient=1000000 | DLLImport=2000000 | BlueprintCallable=4000000 | BlueprintEvent=8000000 | BlueprintPure=10000000 | EditorOnly=20000000 | Const=40000000 | NetValidate=80000000 | (uint32) | 5.4:Runtime\CoreUObject\Public\UObject\Script.h:130-168 | certain |

### 10. Containers/math
| fact | value | cite | conf |
| TArray | AllocatorInstance | ArrayNum(SizeType) | ArrayMax(SizeType) (protected); data via AllocatorInstance.GetAllocation() | 5.4:Runtime\Core\Public\Containers\Array.h:3231-3233,692 | certain |
| TSparseArray | Data | AllocationFlags | FirstFreeIndex | NumFreeIndices | 5.4:Runtime\Core\Public\Containers\SparseArray.h:72-133 | certain |
| TSetElement | { Key, HashNextId } | 5.4:Runtime\Core\Public\Containers\Set.h | UNKNOWN (line not located) |
| TSet/TMap | TSet / TMap containers present | 5.4:Runtime\Core\Public\Containers\Set.h / Map.h | certain |
| FString | (Containers/UnrealString.h) | UNKNOWN (members not located) |
| FText | (Internationalization/Text.h) | UNKNOWN (members not located) |
| FGuid | (Misc/Guid.h) | UNKNOWN (members not located) |
| FVector | float X,Y,Z (no native double FVector in 5.4 runtime C++; LWC double via shader FVector3d/FVector4d) | 5.4:Runtime\Core\Public\Math\Vector.h | estimate |
| FRotator | float Pitch,Yaw,Roll; double FRotator not present | UNKNOWN | estimate |
| FQuat | float X,Y,Z,W | UNKNOWN | estimate |
| FTransform | Rotation(FQuat) | Translation(FVector) | Scale3(FVector3f in 5.4 LWC) | UNKNOWN | estimate |
| FLinearColor | float R,G,B,A | UNKNOWN | estimate |
| FColor | uint8 R,G,B,A | 5.4:Runtime\Core\Public\Math\Color.h:479 | certain |
| FMalloc virtual order (pure) | Malloc | Realloc | Free | 5.4:Runtime\Core\Public\HAL\MemoryBase.h:79-110 | certain |
| FMalloc other virtuals | TryMalloc | TryRealloc | QuantizeSize | GetAllocationSize | Trim | SetupTLSCachesOnCurrentThread | ClearAndDisableTLSCachesOnCurrentThread | InitializeStatsMetadata | ... | 5.4:Runtime\Core\Public\HAL\MemoryBase.h:93-164 | certain |
| FMemory wrappers | FMemory::Malloc/Free/Realloc/Memzero/Memcpy/Memmove (HAL/UnrealMemory.h) | UNKNOWN (not located) |

### 11. Structural new dirs (presence only)
| fact | value | cite | conf |
| StructUtils public dir | absent | Runtime\CoreUObject\Public\StructUtils (5.4) | certain |
| VerseVM in CoreUObject | present (Private\VerseVM) | Runtime\CoreUObject\Private\VerseVM (5.4) | certain |

### 12-20. (not located)
| fact | value | cite | conf |
| Engine framework key members | UNKNOWN | — | unknown |
| Networking | UNKNOWN | — | unknown |
| Gamemode lifecycle | UNKNOWN | — | unknown |
| Console | UNKNOWN | — | unknown |
| GAS | UNKNOWN | — | unknown |
| Misc | UNKNOWN | — | unknown |
| Anchors | UNKNOWN | — | unknown |
| Structural | UNKNOWN | — | unknown |

## 5.5 (deltas vs 5.4)

### 1. UObjectBase
| fact | delta | cite | conf |
| Member order | unchanged vs 5.4 (ObjectFlags|InternalIndex|ClassPrivate|NamePrivate|[ObjectListInternalIndex]|OuterPrivate) | 5.5:Runtime\CoreUObject\Public\UObject\UObjectBase.h:311-331 | certain |
| UE_WITH_OBJECT_HANDLE_LATE_RESOLVE | not in UObjectBase.h | 5.5:Runtime\CoreUObject\Public\UObject\UObjectBase.h | certain |

### 2. UObjectBaseUtility
| fact | delta | cite | conf |
| members/virtuals | no delta located | — | unknown |

### 3. UObject (Object.h)
| fact | delta | cite | conf |
| virtual order | no delta located (assumed unchanged; not re-extracted) | — | unknown |
| GetWorld under WITH_ENGINE | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Object.h | unknown |

### 4. FField/FProperty family & UStruct/UFunction/UClass
| fact | delta | cite | conf |
| FBoolProperty FieldSize/ByteOffset/ByteMask/FieldMask | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\UnrealType.h | unknown |
| FMapProperty KeyProp/ValueProp | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\UnrealType.h | unknown |
| FArrayProperty Inner | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\UnrealType.h | unknown |
| FSetProperty ElementProp | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\UnrealType.h | unknown |
| UStruct ChildProperties/SuperStruct/PropertiesSize/MinAlignment/Script | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Class.h | unknown |
| UFunction FunctionFlags/NumParms/ParmsSize/ReturnValueOffset/RPCId/RPCResponseId/Func | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Class.h | unknown |
| UClass ClassFlags/ClassCastFlags/ClassDefaultObject | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Class.h | unknown |
| NumReplicatedProperties | UNKNOWN | — | unknown |

### 5. UObjectArray
| fact | delta | cite | conf |
| NumElementsPerChunk | unchanged (64*1024) | 5.5:Runtime\CoreUObject\Public\UObject\UObjectArray.h:573 | certain |
| FUObjectItem members | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\UObjectArray.h | unknown |
| GUObjectArray declaration | unchanged (extern ... GUObjectArray) | 5.5:Runtime\CoreUObject\Public\UObject\UObjectArray.h | unknown |

### 6. Names
| fact | delta | cite | conf |
| WITH_CASE_PRESERVING_NAME default | unchanged (=WITH_EDITORONLY_DATA => 0 shipping) | 5.5:Runtime\Core\Public\UObject\NameTypes.h:31-32 | certain |
| FName members | unchanged (ComparisonIndex|[Number]|[DisplayIndex]) | 5.5:Runtime\Core\Public\UObject\NameTypes.h | unknown |
| pool EntriesPerBlock/stride/header bits/decode | unchanged | 5.5:Runtime\Core\Private\UObject\UnrealNames.cpp | unknown |

### 7. Script
| fact | delta | cite | conf |
| FFrame members | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Stack.h | unknown |
| FNativeFuncPtr | unchanged (CoreNative.h:17) | 5.5:Runtime\CoreUObject\Public\UObject\CoreNative.h | unknown |
| GNatives | unchanged (ScriptCore.cpp:90) | 5.5:Runtime\CoreUObject\Private\UObject\ScriptCore.cpp | unknown |
| ProcessEvent / UFunction::Invoke / Func | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\Object.h / Class.h | unknown |

### 8. Pointers
| fact | delta | cite | conf |
| FWeakObjectPtr/TWeakObjectPtr | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\WeakObjectPtr.h | unknown |
| FLazyObjectPtr/TLazyObjectPtr | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\LazyObjectPtr.h | unknown |
| FSoftObjectPath AssetPath+SubPathString | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\SoftObjectPath.h | unknown |
| TSoftObjectPtr/TSubclassOf/TScriptInterface/FObjectPtr | unchanged | 5.5:Runtime\CoreUObject\Public\UObject\ | unknown |

### 9. Enum tables
| fact | delta | cite | conf |
| EObjectFlags/EInternalObjectFlags/EClassCastFlags/EPropertyFlags/EFunctionFlags/EClassFlags | no delta located | — | unknown |

### 10. Containers/math
| fact | delta | cite | conf |
| TArray Data/Num/Max | unchanged | — | unknown |
| TSparseArray | unchanged | — | unknown |
| TSetElement {Key,HashNextId} | UNKNOWN | — | unknown |
| FString/FText/FGuid/FVector/FRotator/FQuat/FTransform/FLinearColor/FColor/FMalloc/FMemory | UNKNOWN | — | unknown |

### 11. Structural new dirs
| fact | delta | cite | conf |
| StructUtils public dir | ABSENT in 5.4 => PRESENT in 5.5 (new) | 5.5:Runtime\CoreUObject\Public\StructUtils | certain |
| VerseVM in CoreUObject | present in both (Private\VerseVM) | 5.5:Runtime\CoreUObject\Private\VerseVM | certain |

### 12-20. (not located)
| fact | delta | cite | conf |
| all | UNKNOWN | — | unknown |
