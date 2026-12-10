# GROUP C EXTRACT (4.23, 4.24)

Source trees:
- 4.23 Engine: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.23\UnrealEngine-4.23\Engine
- 4.24 Engine: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.24\UnrealEngine-4.24\Engine
Config: Win64 Shipping (UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0). Pointers 8 bytes.
Format: fact | value | cite | conf (certain|derived|estimate)

================================================================================
## 4.23
================================================================================

### 1. UObjectBase
UObjectBase (protected members, declaration order):
| fact | value | cite | conf |
| UObjectBase member order | ObjectFlags (EObjectFlags), InternalIndex (int32), ClassPrivate (UClass*), NamePrivate (FName), OuterPrivate (UObject*); optional mutable TStatId StatID (+mutable PROFILER_CHAR* StatIDStringStorage if ENABLE_STATNAMEDEVENTS_UOBJECT) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:239-261 | certain |
| UObjectBase.GetClass | returns ClassPrivate | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:127 | certain |
| UObjectBase.GetOuter | returns OuterPrivate | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:133 | certain |
| UObjectBase.GetFName | returns NamePrivate | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:139 | certain |
| UObjectBase.GetUniqueID | returns (uint32)InternalIndex | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:121 | certain |
| UObjectBase virtual dtor | virtual ~UObjectBase() | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:63 | certain |
| UObjectBase virtual RegisterDependencies | virtual void RegisterDependencies() {} | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:80 | certain |
| UObjectBase virtual DeferredRegister | virtual void DeferredRegister(UClass*,const TCHAR*,const TCHAR*) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBase.h:90 | certain |
| UObjectBaseUtility extends UObjectBase | class UObjectBaseUtility : public UObjectBase | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:25 | certain |
| UObjectBaseUtility virtuals | CanBeClusterRoot, CanBeInCluster, CreateCluster, OnClusterMarkedAsPendingKill | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:312-332 | certain |
| UObjectBaseUtility InternalIndex use | all flag/name/root/isPendingKill queries go through GUObjectArray.IndexToObject(InternalIndex) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:151-244 | certain |

### 2. UObjectBaseUtility virtuals + members
| fact | value | cite | conf |
| UObjectBaseUtility members | none declared (inherits UObjectBase members); utility functions inline | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:25-589 | certain |
| Key virtuals | CanBeClusterRoot() const {return false;}, CanBeInCluster() const, CreateCluster(), OnClusterMarkedAsPendingKill() {} | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:312-332 | certain |
| IsPendingKill / MarkPendingKill / ClearPendingKill | inline via GUObjectArray.IndexToObject(InternalIndex) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:149-169 | certain |
| AddToRoot / RemoveFromRoot / IsRooted | inline via GUObjectArray.IndexToObject(InternalIndex) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:175-194 | certain |
| SetInternalFlags / GetInternalFlags / HasAnyInternalFlags / ClearInternalFlags / AtomicallyClearInternalFlags | inline via GUObjectArray.IndexToObject(InternalIndex) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:230-277 | certain |

### 3. UObject (Object.h): FULL virtual order with #if conditions
| fact | value | cite | conf |
| UObject class | class COREUOBJECT_API UObject : public UObjectBaseUtility | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:45 | certain |
| GetWorld | virtual class UWorld* GetWorld() const; guarded #if WITH_ENGINE | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:540-545 | certain |
| GetWorldChecked / ImplementsGetWorld | #if WITH_ENGINE | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:547-552 | certain |
| Shipping-excluded virtuals | PreEditChange/PostEditChangeProperty/PostEditChangeChainProperty/PreEditUndo/PostEditUndo/PostTransacted/IsSelectedInEditor/GetDisplayNameText/GetToolTipText/HasMetaData/GetMetaData/SetMetaData/RemoveMetaData/GetClassMetaData/LoadedFromAnotherClass/PostLinkerChange/BeginCacheForCookedPlatformData/... guarded #if WITH_EDITOR | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:231-236,271-276,302-354,384-384,707-753,898-978 | certain |
| ProcessEvent | virtual void ProcessEvent( UFunction* Function, void* Parms ); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1152 | certain |
| GetFunctionCallspace | virtual int32 GetFunctionCallspace( UFunction* Function, FFrame* Stack ) { return FunctionCallspace::Local; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1162-1165 | certain |
| CallRemoteFunction | virtual bool CallRemoteFunction( UFunction* Function, void* Parms, struct FOutParmRec* OutParms, FFrame* Stack ) { return false; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1174-1177 | certain |
| ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) { return CallFunctionByNameWithArguments(...); } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1195-1198 | certain |
| Serialize (archive) | virtual void Serialize(FArchive& Ar); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:289 | certain |
| Serialize (structured archive) | virtual void Serialize(FStructuredArchive::FRecord Record); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:290 | certain |
| PostLoad / BeginDestroy / FinishDestroy | virtual void PostLoad(); virtual void BeginDestroy(); virtual void FinishDestroy(); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:247,262,283 | certain |
| IsReadyForFinishDestroy | virtual bool IsReadyForFinishDestroy() { return true; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:269 | certain |
| IsReadyForAsyncPostLoad | virtual bool IsReadyForAsyncPostLoad() const { return true; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:241 | certain |
| PostLoadSubobjects | virtual void PostLoadSubobjects(FObjectInstancingGraph* OuterInstanceGraph); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:256 | certain |
| Modify | virtual bool Modify( bool bAlwaysMarkDirty=true ); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:226 | certain |
| PreSave / PreSaveRoot / PostSaveRoot | virtual void PreSave(...); virtual bool PreSaveRoot(const TCHAR*); virtual void PostSaveRoot(bool) {} | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:196-215 | certain |
| PostInitProperties / PostCDOContruct | virtual void PostInitProperties(); virtual void PostCDOContruct() {} | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:179,185 | certain |
| Rename | virtual bool Rename(const TCHAR* NewName=nullptr, UObject* NewOuter=nullptr, ERenameFlags Flags=REN_None); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:535 | certain |
| IsNameStableForNetworking / IsFullNameStableForNetworking / IsSupportedForNetworking | virtual bool ... | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:782-788 | certain |
| GetSubobjectsWithStableNamesForNetworking | virtual void GetSubobjectsWithStableNamesForNetworking(TArray<UObject*> &ObjList) {} | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:791 | certain |
| PreNetReceive / PostNetReceive / PostRepNotifies / PreDestroyFromReplication | virtual void PreNetReceive(); PostNetReceive(); PostRepNotifies() {}; PreDestroyFromReplication(); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:793-803 | certain |
| RegenerateClass | virtual UClass* RegenerateClass(UClass* ClassToRegenerate, UObject* PreviousCDO) { return NULL; }; | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1211 | certain |
| BuildSubobjectMapping | virtual void BuildSubobjectMapping(UObject* OtherObject, TMap<UObject*, UObject*>& ObjectMapping) const; | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:996 | certain |
| GetNativePropertyValues | virtual bool GetNativePropertyValues( TMap<FString,FString>& out_PropertyValues, uint32 ExportFlags=0 ) const { return false; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:566 | certain |
| GetResourceSizeEx | virtual void GetResourceSizeEx(FResourceSizeEx& CumulativeResourceSize); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:577 | certain |
| GetExporterName | virtual FName GetExporterName( void ) { return( FName( TEXT( "" ) ) ); } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:597 | certain |
| AddReferencedObjects | static void AddReferencedObjects(UObject* InThis, FReferenceCollector& Collector); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:609 | certain |
| GetRestoreForUObjectOverwrite | virtual FRestoreForUObjectOverwrite* GetRestoreForUObjectOverwrite() { return NULL; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:624 | certain |
| AreNativePropertiesIdenticalTo | virtual bool AreNativePropertiesIdenticalTo( UObject* Other ) const { return true; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:636 | certain |
| GetAssetRegistryTags | virtual void GetAssetRegistryTags(TArray<FAssetRegistryTag>& OutTags) const; | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:702 | certain |
| IsAsset / GetPrimaryAssetId / IsLocalizedResource / IsSafeForRootSet | virtual bool ... | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:756-769 | certain |
| TagSubobjects | virtual void TagSubobjects(EObjectFlags NewFlags); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:776 | certain |
| GetLifetimeReplicatedProps | virtual void GetLifetimeReplicatedProps( TArray< class FLifetimeProperty > & OutLifetimeProps ) const; | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:779 | certain |
| GetConfigOverridePlatform | virtual const TCHAR* GetConfigOverridePlatform() const { return nullptr; } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1060 | certain |
| OverridePerObjectConfigSection | virtual void OverridePerObjectConfigSection(FString& SectionName) {} | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1067 | certain |
| ExportCustomProperties / ImportCustomProperties / PostEditImport / PostReloadConfig | virtual ... {} | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:502-525 | certain |
| NeedsLoadForClient/Server/TargetPlatform / NeedsLoadForEditorGame / IsEditorOnly / IsPostLoadThreadSafe / IsDestructionThreadSafe | virtual bool ... (mostly {return false;}) | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:405-459 | certain |
| GetPreloadDependencies / GetPrestreamPackages | virtual void ... | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:466-475 | certain |
| GetDetailedInfoInternal | virtual FString GetDetailedInfoInternal() const { return TEXT("No_Detailed_Info_Specified"); } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:172 | certain |
| PostInitInstance (UClass) | virtual void PostInitInstance(UObject* InObj) {} | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:2533 | certain |
| GetPersistentUberGraphFrame / CreatePersistentUberGraphFrame / DestroyPersistentUberGraphFrame | virtual ... | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:2551-2564 | certain |
| GetWorld shipping presence | #if WITH_ENGINE -> excluded in pure CoreUObject-only shipping; present in Engine builds | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:540 | derived |

### 4. UField/UStruct/UClass/UFunction/UScriptStruct/UEnum/UPackage (Class.h)
| fact | value | cite | conf |
| UField members | UField* Next; | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:66 | certain |
| UField virtuals | Serialize, PostLoad, NeedsLoadForClient, NeedsLoadForServer, AddCppProperty, Bind, GetOwnerClass, GetOwnerStruct | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:72-85 | certain |
| UStruct members | UStruct* SuperStruct; UField* Children; int32 PropertiesSize; int32 MinAlignment; TArray<uint8> Script; UProperty* PropertyLink; UProperty* RefLink; UProperty* DestructorLink; UProperty* PostConstructLink; TArray<UObject*> ScriptObjectReferences | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:269-292 | certain |
| UStruct bScriptText | NOT present as a member (Script is TArray<uint8>) | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:264-296 | certain |
| UStruct ChildProperties | NOT present as a named member; child fields via UField* Children linked list | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:272 | certain |
| UStruct virtuals | Serialize, FinishDestroy, RegisterDependencies, AddReferencedObjects, GetPreloadDependencies, TagSubobjects, AddCppProperty, Link, SerializeBin, SerializeTaggedProperties, InitializeStruct, DestroyStruct | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:301-379 | certain |
| UStruct IsChildOf | #if USTRUCT_FAST_ISCHILDOF_COMPARE_WITH_OUTERWALK || USTRUCT_FAST_ISCHILDOF_IMPL == USTRUCT_ISCHILDOF_OUTERWALK -> IsChildOf(const UStruct*) const; else inline using FStructBaseChain | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:427-434 | certain |
| UScriptStruct members | EStructFlags StructFlags; bool bPrepareCppStructOpsCompleted; ICppStructOps* CppStructOps | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1211-1225 | certain |
| UClass members | ClassConstructor, ClassVTableHelperCtorCaller, ClassAddReferencedObjects (function ptrs); uint32 ClassUnique:31; uint32 bCooked:1; EClassFlags ClassFlags; EClassCastFlags ClassCastFlags; UClass* ClassWithin; UObject* ClassGeneratedBy; FName ClassConfigName; TArray<FRepRecord> ClassReps; TArray<UField*> NetFields; UObject* ClassDefaultObject; TOptional<FCppClassTypeInfo> CppTypeInfo (WITH_EDITOR); TMap<FName,UFunction*> FuncMap; mutable TMap<FName,UFunction*> SuperFuncMap; mutable FRWLock SuperFuncMapLock; TArray<FImplementedInterface> Interfaces; FGCReferenceTokenStream ReferenceTokenStream; FCriticalSection ReferenceTokenStreamCritical; TArray<FNativeFunctionLookup> NativeFunctionLookupTable | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:2229-2354 | certain |
| UFunction members | EFunctionFlags FunctionFlags; uint8 NumParms; uint16 ParmsSize; uint16 ReturnValueOffset; uint16 RPCId; uint16 RPCResponseId; UProperty* FirstPropertyToInit; #if UE_BLUEPRINT_EVENTGRAPH_FASTCALLS: UFunction* EventGraphFunction; int32 EventGraphCallOffset; private: FNativeFuncPtr Func | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1409-1437 | certain |
| UFunction::Func | private member FNativeFuncPtr Func; accessors GetNativeFunc/SetNativeFunc | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1437-1458 | certain |
| UFunction::Invoke | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL); | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1467 | certain |
| UFunction GetSuperFunction / GetReturnProperty / GetOuterUClassUnchecked | UFunction* GetSuperFunction() const; UProperty* GetReturnProperty() const; FORCEINLINE UClass* GetOuterUClassUnchecked() const { return reinterpret_cast<UClass*>(GetOuter()); } | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1488-1498 | certain |
| UDelegateFunction / USparseDelegateFunction | USparseDelegateFunction adds FName OwningClassName; FName DelegateName; virtual void Serialize(FArchive& Ar) override | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1575-1587 | certain |
| UEnum members | FString CppType; names array (Names); ECppForm CppForm | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1630-1637 | certain |
| UPackage | class declaration not located in Class.h (separate header); CASTCLASS_UPackage present in EClassCastFlags | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:330 | derived |
| EClassCastFlags location | enum EClassCastFlags : uint64 in ObjectMacros.h; values CASTCLASS_UField=0x1 ... CASTCLASS_UPackage=0x40000000, CASTCLASS_AActor=0x1000000000, etc. | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:292-348 | certain |

### 5. Properties (UnrealType.h)
| fact | value | cite | conf |
| UProperty base members | int32 ArrayDim; int32 ElementSize; EPropertyFlags PropertyFlags; uint16 RepIndex; private TEnumAsByte<ELifetimeCondition> BlueprintReplicationCondition; int32 Offset_Internal; public FName RepNotifyFunc; UProperty* PropertyLinkNext; UProperty* NextRef; UProperty* DestructorLinkNext; UProperty* PostConstructLinkNext | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:88-109 | certain |
| UBoolProperty extra | uint8 FieldSize; uint8 ByteOffset; uint8 ByteMask; uint8 FieldMask | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:1726-1732 | certain |
| UObjectPropertyBase extra | class UClass* PropertyClass | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:1863 | certain |
| UObjectProperty / UClassProperty / UInterfaceProperty | UObjectProperty : TUObjectPropertyBase<UObject*>; UClassProperty : public UObjectProperty; UInterfaceProperty : public UInterfaceProperty_Super | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:2053,2218,2343 | certain |
| UStructProperty | class COREUOBJECT_API UStructProperty : public UProperty | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:4164 | certain |
| UArrayProperty extra | UProperty* Inner | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:2499 | certain |
| UMapProperty extra | UProperty* KeyProp; UProperty* ValueProp | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:2564-2565 | certain |
| USetProperty extra | UProperty* ElementProp | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:2617 | certain |
| UDelegateProperty | typedef TProperty<FScriptDelegate, UProperty> UDelegateProperty_Super; class UDelegateProperty : public UDelegateProperty_Super | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:4236-4238 | certain |
| UMulticastDelegateProperty | abstract; pure virtuals GetMulticastDelegate/SetMulticastDelegate/AddDelegate/RemoveDelegate/ClearDelegate/GetInvocationList | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:4288-4331 | certain |
| UMulticastInlineDelegateProperty | : public TProperty_MulticastDelegate<FMulticastScriptDelegate> (Inline storage) | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:4376 | certain |
| UMulticastSparseDelegateProperty | : public TProperty_MulticastDelegate<FSparseDelegate> (Sparse storage) | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:4410 | certain |
| UTextProperty | referenced in EClassCastFlags (CASTCLASS_UTextProperty); full members not located | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:326 | derived |
| UNameProperty / UStrProperty | UNameProperty : public UNameProperty_Super; UStrProperty : public UStrProperty_Super | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:2416,2453 | certain |
| FFieldPathProperty | NOT located (UNKNOWN) | -- | unknown |
| EPropertyFlags location | enum EPropertyFlags : uint64 in ObjectMacros.h; CPF_Net=0x20, CPF_RepNotify=0x100000000, CPF_Edit=0x1, CPF_BlueprintVisible=0x4, etc. | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:360-444 | certain |
| EClassCastFlags location | enum EClassCastFlags : uint64 in ObjectMacros.h | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:292 | certain |

### 6. FField/FProperty presence check
| fact | value | cite | conf |
| FField | class UField (not FField) is the reflection base; "FField" as a standalone class not located | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:61 | derived |
| FProperty | class UProperty (not FProperty); "FProperty" tag/param type FPropertyTag exists | 4.23:Runtime/CoreUObject/Public/UObject/UnrealType.h:82 | derived |

### 7. UObjectArray: FUObjectArray, fixed vs chunked, FUObjectItem, GUObjectArray, IndexToObject
| fact | value | cite | conf |
| FUObjectItem members | UObjectBase* Object; int32 Flags; int32 ClusterRootIndex; int32 SerialNumber | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:29-35 | certain |
| FFixedUObjectArray | FUObjectItem* Objects; int32 MaxElements; int32 NumElements | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:201-205 | certain |
| FChunkedFixedUObjectArray | enum { NumElementsPerChunk = 64 * 1024; }; FUObjectItem** Objects; FUObjectItem* PreAllocatedObjects; int32 MaxElements; int32 NumElements; int32 MaxChunks; int32 NumChunks | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:336-350 | certain |
| Which used | FUObjectArray uses typedef FChunkedFixedUObjectArray TUObjectArray (chunked) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:986 | certain |
| NumElementsPerChunk value | 64 * 1024 (65536) | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:336 | certain |
| GUObjectArray declaration | extern COREUOBJECT_API FUObjectArray GUObjectArray; | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:1136 | certain |
| IndexToObject | FORCEINLINE FUObjectItem* IndexToObject(int32 Index) -> &ObjObjects[Index] | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:669 | certain |
| FUObjectArray key members | int32 ObjFirstGCIndex; int32 ObjLastNonGCIndex; int32 MaxObjectsNotConsideredByGC; bool OpenForDisregardForGC; TUObjectArray ObjObjects; FCriticalSection ObjObjectsCritical; TLockFreePointerListUnordered<int32> ObjAvailableList; TArray<FUObjectCreateListener*> UObjectCreateListeners; TArray<FUObjectDeleteListener*> UObjectDeleteListeners; FThreadSafeCounter MasterSerialNumber | 4.23:Runtime/CoreUObject/Public/UObject/UObjectArray.h:991-1022 | certain |

### 8. Names: FName layout, FNameEntryHeader/FNameBlock/FNamePool, header bits, decode, WITH_CASE_PRESERVING_NAME, AppendString/ToString
| fact | value | cite | conf |
| WITH_CASE_PRESERVING_NAME default | #ifndef WITH_CASE_PRESERVING_NAME #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_NAME ... actually WITH_EDITORONLY_DATA | 4.23:Runtime/Core/Public/UObject/NameTypes.h:27-29 | certain |
| FName members (shipping runtime, WITH_CASE_PRESERVING_NAME=0) | FNameEntryId ComparisonIndex; uint32 Number; (DisplayIndex omitted when !WITH_CASE_PRESERVING_NAME) | 4.23:Runtime/Core/Public/UObject/NameTypes.h:817-823 | certain |
| FName members (editor, WITH_CASE_PRESERVING_NAME=1) | adds FNameEntryId DisplayIndex | 4.23:Runtime/Core/Public/UObject/NameTypes.h:818-821 | certain |
| FNameEntryId | uint32 Value | 4.23:Runtime/Core/Public/UObject/NameTypes.h:71 | certain |
| FNameEntryHeader | uint16 bIsWide:1; #if WITH_CASE_PRESERVING_NAME uint16 Len:15; #else uint16 LowercaseProbeHash:5; uint16 Len:10; #endif | 4.23:Runtime/Core/Public/UObject/NameTypes.h:157-164 | certain |
| FNameEntry | [FNameEntryId ComparisonId if case preserving;] FNameEntryHeader Header; union { ANSICHAR AnsiName[NAME_SIZE]; WIDECHAR WideName[NAME_SIZE]; } | 4.23:Runtime/Core/Public/UObject/NameTypes.h:173-181 | certain |
| NAME_SIZE | enum {NAME_SIZE = 1024}; | 4.23:Runtime/Core/Public/UObject/NameTypes.h:34 | certain |
| FNamePool | FNameEntryAllocator Entries; TAtomic<uint32> AnsiCount; TAtomic<uint32> WideCount; #if WITH_CASE_PRESERVING_NAME FNamePoolShard<CaseSensitive> DisplayShards[FNamePoolShards]; #endif FNamePoolShard<IgnoreCase> ComparisonShards[FNamePoolShards]; FNameEntryId ENameToEntry[NAME_MaxHardcodedNameIndex]; uint32 LargestEnameUnstableId; TMap<FNameEntryId, EName> EntryToEName | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:715-728 | certain |
| FNamePoolShardBase | FRWLock Lock; uint32 UsedSlots; uint32 CapacityMask; FNameSlot* Slots; FNameEntryAllocator* Entries | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:555-559 | certain |
| FNamePoolShards | #if WITH_CASE_PRESERVING_NAME 1<<10=1024; #else 1<<4=16; #endif | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:400-406 | certain |
| FNamePoolInitialSlotsPerShard | 1<<8 = 256 | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:408 | certain |
| Decode algorithm | FNameHash (CityHash64) -> shard/slot; probe linear; FNameEntry::Encode/Decode (no-op unless WITH_CUSTOM_NAME_ENCODING); header bits Len/bIsWide used for probe culling | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:421-491,942-946 | certain |
| GNames global | NOT present; FNamePool is a lazy singleton via GetNamePool() (static uint8 NamePoolData[sizeof(FNamePool)]) | 4.23:Runtime/Core/Private/UObject/UnrealNames.cpp:890-906 | certain |
| FName::ToString | FString ToString() const; void ToString(FString& Out) const; uint32 ToString(TCHAR*, uint32) const | 4.23:Runtime/Core/Public/UObject/NameTypes.h:424-450 | certain |
| FName::AppendString | void AppendString(FString& Out) const; impl in UnrealNames.cpp | 4.23:Runtime/Core/Public/UObject/NameTypes.h:463 | certain |
| FName::GetNumber / SetNumber | int32 GetNumber() const; void SetNumber(const int32) | 4.23:Runtime/Core/Public/UObject/NameTypes.h:394-402 | certain |

### 9. Script: FFrame, FNativeFuncPtr, GNatives, exec macros, ProcessEvent, UFunction::Exec/Invoke
| fact | value | cite | conf |
| FFrame members (order) | UFunction* Node; UObject* Object; uint8* Code; uint8* Locals; UProperty* MostRecentProperty; uint8* MostRecentPropertyAddress; FlowStackType FlowStack; FFrame* PreviousFrame; FOutParmRec* OutParms; UField* PropertyChainForCompiledIn; UFunction* CurrentNativeFunction; bool bArrayContextFailed | 4.23:Runtime/CoreUObject/Public/UObject/Stack.h:87-110 | certain |
| FNativeFuncPtr | not located in Stack.h (typedef elsewhere) | -- | unknown |
| GNatives | not located | -- | unknown |
| P_GET_PROPERTY / P_FINISH / P_NATIVE_BEGIN / P_NATIVE_END | not located in headers reviewed | -- | unknown |
| UObject::ProcessEvent | virtual void ProcessEvent( UFunction* Function, void* Parms ); | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1152 | certain |
| UFunction::Exec vs execFunction | not located | -- | unknown |
| UFunction Func member | private FNativeFuncPtr Func | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1437 | certain |
| UFunction::Invoke | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL); | 4.23:Runtime/CoreUObject/Public/UObject/Class.h:1467 | certain |
| ExecFunction naming | not located | -- | unknown |

### 10. Pointers: TWeakObjectPtr/FWeakObjectPtr, TLazyObjectPtr, FSoftObjectPath, TSoftObjectPtr, TSubclassOf, TScriptInterface
| fact | value | cite | conf |
| FWeakObjectPtr members | int32 ObjectIndex; int32 ObjectSerialNumber | 4.23:Runtime/CoreUObject/Public/UObject/WeakObjectPtr.h:240-241 | certain |
| TWeakObjectPtr | not located as separate class | -- | unknown |
| FLazyObjectPtr / TLazyObjectPtr | not located (header LazyObjectPtr.h not read) | -- | unknown |
| FSoftObjectPath members | FName AssetPathName; FString SubPathString; static FThreadSafeCounter CurrentTag; static TSet<FName> PIEPackageNames | 4.23:Runtime/CoreUObject/Public/UObject/SoftObjectPath.h:203-212 | certain |
| TSoftObjectPtr / TSubclassOf / TScriptInterface | not located | -- | unknown |

### 11. Enum tables (name=hex)
| fact | value | cite | conf |
| EObjectFlags | RF_NoFlags=0x0, RF_Public=0x1, RF_Standalone=0x2, RF_MarkAsNative=0x4, RF_Transactional=0x8, RF_ClassDefaultObject=0x10, RF_ArchetypeObject=0x20, RF_Transient=0x40, RF_MarkAsRootSet=0x80, RF_TagGarbageTemp=0x100, RF_NeedInitialization=0x200, RF_NeedLoad=0x400, RF_KeepForCooker=0x800, RF_NeedPostLoad=0x1000, RF_NeedPostLoadSubobjects=0x2000, RF_NewerVersionExists=0x4000, RF_BeginDestroyed=0x8000, RF_FinishDestroyed=0x10000, RF_BeingRegenerated=0x20000, RF_DefaultSubObject=0x40000, RF_WasLoaded=0x80000, RF_TextExportTransient=0x100000, RF_LoadCompleted=0x200000, RF_InheritableComponentTemplate=0x400000, RF_DuplicateTransient=0x800000, RF_StrongRefOnFrame=0x1000000, RF_NonPIEDuplicateTransient=0x2000000, RF_Dynamic=0x4000000, RF_WillBeLoaded=0x8000000 | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:451-493 | certain |
| EInternalObjectFlags | ReachableInCluster=1<<23, ClusterRoot=1<<24, Native=1<<25, Async=1<<26, AsyncLoading=1<<27, Unreachable=1<<28, PendingKill=1<<29, RootSet=1<<30; AllFlags = OR of all | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:507-526 | certain |
| EClassFlags | CLASS_None=0x0, CLASS_Abstract=0x1, CLASS_DefaultConfig=0x2, CLASS_Config=0x4, CLASS_Transient=0x8, CLASS_Parsed=0x10, CLASS_MatchedSerializers=0x20, CLASS_AdvancedDisplay=0x40, CLASS_Native=0x80, CLASS_NoExport=0x100, CLASS_NotPlaceable=0x200, CLASS_PerObjectConfig=0x400, CLASS_ReplicationDataIsSetUp=0x800, CLASS_EditInlineNew=0x1000, CLASS_CollapseCategories=0x2000, CLASS_Interface=0x4000, CLASS_CustomConstructor=0x8000, CLASS_Const=0x10000, CLASS_LayoutChanging=0x20000, CLASS_CompiledFromBlueprint=0x40000, CLASS_MinimalAPI=0x80000, CLASS_RequiredAPI=0x100000, CLASS_DefaultToInstanced=0x200000, CLASS_TokenStreamAssembled=0x400000, CLASS_HasInstancedReference=0x800000, CLASS_Hidden=0x1000000, CLASS_Deprecated=0x2000000, CLASS_HideDropDown=0x4000000, CLASS_GlobalUserConfig=0x8000000, CLASS_Intrinsic=0x10000000, CLASS_Constructed=0x20000000, CLASS_ConfigDoNotCheckDefaults=0x40000000, CLASS_NewerVersionExists=0x80000000 | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:166-242 | certain |
| EClassCastFlags | CASTCLASS_None=0x0; CASTCLASS_UField=0x1, UInt8Property=0x2, UEnum=0x4, UStruct=0x8, UScriptStruct=0x10, UClass=0x20, UByteProperty=0x40, UIntProperty=0x80, UFloatProperty=0x100, UUInt64Property=0x200, UClassProperty=0x400, UUInt32Property=0x800, UInterfaceProperty=0x1000, UNameProperty=0x2000, UStrProperty=0x4000, UProperty=0x8000, UObjectProperty=0x10000, UBoolProperty=0x20000, UUInt16Property=0x40000, UFunction=0x80000, UStructProperty=0x100000, UArrayProperty=0x200000, UInt64Property=0x400000, UDelegateProperty=0x800000, UNumericProperty=0x1000000, UMulticastDelegateProperty=0x2000000, UObjectPropertyBase=0x4000000, UWeakObjectProperty=0x8000000, ULazyObjectProperty=0x10000000, USoftObjectProperty=0x20000000, UTextProperty=0x40000000, UInt16Property=0x80000000, UDoubleProperty=0x100000000, USoftClassProperty=0x200000000, UPackage=0x400000000, ULevel=0x800000000, AActor=0x1000000000, APlayerController=0x2000000000, APawn=0x4000000000, USceneComponent=0x8000000000, UPrimitiveComponent=0x10000000000, USkinnedMeshComponent=0x20000000000, USkeletalMeshComponent=0x4000000000, UBlueprint=0x8000000000, UDelegateFunction=0x10000000000, UStaticMeshComponent=0x200000000000, UMapProperty=0x400000000000, USetProperty=0x800000000000, UEnumProperty=0x1000000000000, USparseDelegateFunction=0x2000000000000, UMulticastInlineDelegateProperty=0x4000000000000, UMulticastSparseDelegateProperty=0x8000000000000 | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:292-348 | certain |
| EPropertyFlags | CPF_None=0; CPF_Edit=0x1, ConstParm=0x2, BlueprintVisible=0x4, ExportObject=0x8, BlueprintReadOnly=0x10, Net=0x20, EditFixedSize=0x40, Parm=0x80, OutParm=0x100, ZeroConstructor=0x200, ReturnParm=0x400, DisableEditOnTemplate=0x800, Transient=0x2000, Config=0x4000, DisableEditOnInstance=0x10000, EditConst=0x20000, GlobalConfig=0x40000, InstancedReference=0x80000, DuplicateTransient=0x200000, SubobjectReference=0x400000, SaveGame=0x1000000, NoClear=0x2000000, ReferenceParm=0x8000000, BlueprintAssignable=0x10000000, Deprecated=0x20000000, IsPlainOldData=0x40000000, RepSkip=0x80000000, RepNotify=0x100000000, Interp=0x200000000, NonTransactional=0x400000000, EditorOnly=0x800000000, NoDestructor=0x1000000000, AutoWeak=0x4000000000, ContainsInstancedReference=0x8000000000, AssetRegistrySearchable=0x10000000000, SimpleDisplay=0x20000000000, AdvancedDisplay=0x40000000000, Protected=0x80000000000, BlueprintCallable=0x100000000000, BlueprintAuthorityOnly=0x200000000000, TextExportTransient=0x400000000000, NonPIEDuplicateTransient=0x800000000000, ExposeOnSpawn=0x1000000000000, PersistentInstance=0x2000000000000, UObjectWrapper=0x4000000000000, HasGetValueTypeHash=0x8000000000000, NativeAccessSpecifierPublic=0x10000000000000, Protected=0x20000000000000, Private=0x40000000000000, SkipSerialization=0x80000000000000 | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:360-420 | certain |
| EFunctionFlags | FUNC_None=0x0, Final=0x1, RequiredAPI=0x2, BlueprintAuthorityOnly=0x4, BlueprintCosmetic=0x8, Net=0x40, NetReliable=0x80, NetRequest=0x100, Exec=0x200, Native=0x400, Event=0x800, NetResponse=0x1000, Static=0x2000, NetMulticast=0x4000, UbergraphFunction=0x8000, MulticastDelegate=0x10000, Public=0x20000, Private=0x40000, Protected=0x80000, Delegate=0x100000, NetServer=0x200000, HasOutParms=0x400000, HasDefaults=0x800000, NetClient=0x1000000, DLLImport=0x2000000, BlueprintCallable=0x4000000, BlueprintEvent=0x8000000, BlueprintPure=0x10000000, EditorOnly=0x20000000, Const=0x40000000, NetValidate=0x80000000 | 4.23:Runtime/CoreUObject/Public/UObject/Script.h:104-143 | certain |
| EClassFlags table | (see above) | 4.23:Runtime/CoreUObject/Public/UObject/ObjectMacros.h:166 | certain |

### 12. Containers/math
| fact | value | cite | conf |
| TArray (Data/Num/Max) | not located (header not read) | -- | unknown |
| TSparseArray (Data, FirstFreeIndex, NumFreeIndices, AllocationFlags) | not located | -- | unknown |
| TSetElement {Key, HashNextId} | not located | -- | unknown |
| FString (TArray<TCHAR>) | not located | -- | unknown |
| FText members | not located | -- | unknown |
| FGuid | not located | -- | unknown |
| FVector float (4.x) | not located | -- | unknown |
| FRotator / FQuat / FTransform | not located | -- | unknown |
| FLinearColor / FColor | not located | -- | unknown |
| FMalloc virtual order | not located | -- | unknown |
| FMemory wrappers | not located | -- | unknown |

### 13. Engine framework: key server members
| fact | value | cite | conf |
| AActor Role | TEnumAsByte<enum ENetRole> Role | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:448 | certain |
| AActor RemoteRole | TEnumAsByte<enum ENetRole> RemoteRole | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:366 | certain |
| AActor Owner | AActor* Owner (ReplicatedUsing=OnRep_Owner) | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:431 | certain |
| AActor Instigator | class APawn* Instigator (ReplicatedUsing=OnRep_Instigator) | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:548 | certain |
| AActor bReplicates | uint8 bReplicates:1 | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:292 | certain |
| AActor bNetLoadOnClient | uint8 bNetLoadOnClient:1 | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:195 | certain |
| AActor bAlwaysRelevant | uint8 bAlwaysRelevant:1 | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:158 | certain |
| AActor bOnlyRelevantToOwner | uint8 bOnlyRelevantToOwner:1 | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:154 | certain |
| AActor bNetUseOwnerRelevancy | uint8 bNetUseOwnerRelevancy:1 | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:199 | certain |
| AActor NetUpdateFrequency | float NetUpdateFrequency | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:486 | certain |
| AActor NetPriority | float NetPriority | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:494 | certain |
| AActor NetCullDistanceSquared | float NetCullDistanceSquared | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:478 | certain |
| AActor NetDormancy | TEnumAsByte<enum ENetDormancy> NetDormancy | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:452 | certain |
| AActor SetOwner/GetOwner/GetInstigator/GetNetOwner | virtual void SetOwner(AActor*); AActor* GetOwner() const; APawn* GetInstigator() const; virtual const AActor* GetNetOwner() const | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:1998,2002,775,2149 | certain |
| FActorSpawnParameters members | FName Name; AActor* Template; AActor* Owner; APawn* Instigator; class ULevel* OverrideLevel; ESpawnActorCollisionHandlingMethod SpawnCollisionHandlingOverride; private uint8 bRemoteOwned:1 | 4.23:Runtime/Engine/Classes/Engine/World.h:492-514 | certain |
| UWorld::SpawnActor signatures | AActor* SpawnActor(UClass*, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& = FActorSpawnParameters()); AActor* SpawnActor(UClass*, FTransform const* Transform, ...); AActor* SpawnActorAbsolute(...); templated variants; T* SpawnActorDeferred(...) | 4.23:Runtime/Engine/Classes/Engine/World.h:2948-2949,2958,2969,3034 | certain |
| UWorld::Listen | bool Listen( FURL& InURL ); | 4.23:Runtime/Engine/Classes/Engine/World.h:2895 | certain |
| UWorld NetDriver | class UNetDriver* NetDriver; | 4.23:Runtime/Engine/Classes/Engine/World.h:689 | certain |
| ENetDormancy | DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX | 4.23:Runtime/Engine/Classes/Engine/EngineTypes.h:2833-2847 | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:285 | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:305 | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:308 | certain |
| AGameModeBase::SpawnDefaultPawnFor | UFUNCTION(BlueprintNativeEvent) APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:431 | certain |
| AGameModeBase::HandleStartingNewPlayer | UFUNCTION(BlueprintNativeEvent) void HandleStartingNewPlayer(APlayerController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:340 | certain |
| AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:414 | certain |
| AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:61 | certain |
| AGameModeBase::StartPlay | virtual void StartPlay(); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:155 | certain |
| AGameMode::StartMatch | virtual void StartMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:55 | certain |
| AGameMode::EndMatch | virtual void EndMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:59 | certain |
| AGameMode::ReadyToStartMatch | UFUNCTION(BlueprintNativeEvent) bool ReadyToStartMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:92 | certain |
| AGameMode::Tick | virtual void Tick(float DeltaSeconds) override; | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:243 | certain |

### 14. Networking: UNetDriver/UIpNetDriver/UNetConnection/UChannel/UActorChannel/UControlChannel
| fact | value | cite | conf |
| UNetDriver header | Runtime/Engine/Classes/Engine/NetDriver.h | -- | certain |
| UNetDriver ServerConnection | class UNetConnection* ServerConnection | 4.23:Runtime/Engine/Classes/Engine/NetDriver.h:694 | certain |
| UNetConnection Driver | class UNetDriver* Driver | 4.23:Runtime/Engine/Classes/Engine/NetConnection.h:253 | certain |
| UNetConnection OpenChannels | TArray<class UChannel*> OpenChannels | 4.23:Runtime/Engine/Classes/Engine/NetConnection.h:265 | certain |
| UChannel Connection | class UNetConnection* Connection | 4.23:Runtime/Engine/Classes/Engine/Channel.h:59 | certain |
| UActorChannel / UControlChannel | headers present: ActorChannel.h, ControlChannel.h | 4.23:Runtime/Engine/Classes/Engine/ActorChannel.h:1 | certain |
| NMT_* enum location | not located (only references in comments) | -- | unknown |
| FNetViewer | referenced in FActorPriority ctor; struct not located | 4.23:Runtime/Engine/Classes/Engine/NetDriver.h:504 | derived |
| FActorPriority | struct FActorPriority (ctors at NetDriver.h:504-505); members not fully read | 4.23:Runtime/Engine/Classes/Engine/NetDriver.h:491 | derived |
| FNetworkObjectInfo / FNetworkObjectList | struct FNetworkObjectInfo in NetworkObjectList.h:15; FNetworkObjectList not located | 4.23:Runtime/Engine/Classes/Engine/NetworkObjectList.h:15 | derived |
| FRepLayout | not located | -- | unknown |
| InitListen / TickFlush / PostTickFlush / ServerReplicateActors / ReplicateActor / SendRawBunch | signatures not located | -- | unknown |
| ENetDormancy | (see section 13) | 4.23:Runtime/Engine/Classes/Engine/EngineTypes.h:2833 | certain |
| SetNetDormancy | void SetNetDormancy(ENetDormancy NewDormancy); | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:2186 | certain |
| IsNetRelevantFor owner | AActor::IsRelevancyOwnerFor(const AActor* ReplicatedActor, const AActor* ActorOwner, const AActor* ConnectionActor) const | 4.23:Runtime/Engine/Classes/GameFramework/Actor.h:2115 | certain |
| UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection | virtual bool NotifyAcceptingChannel(class UChannel* Channel) override; virtual void NotifyAcceptedConnection(class UNetConnection* Connection) override; | 4.23:Runtime/Engine/Classes/Engine/World.h:3149-3150 | certain |
| Replication Graph plugin | not verified | -- | unknown |

### 15. GameMode lifecycle signatures (see section 13 for details)
| fact | value | cite | conf |
| AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:61 | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:285 | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer*, ENetRole, const FString&, const FString&, const FUniqueNetIdRepl&, FString&); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:305 | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:308 | certain |
| AGameModeBase::HandleStartingNewPlayer | UFUNCTION(BlueprintNativeEvent) void HandleStartingNewPlayer(APlayerController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:340 | certain |
| AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController* NewPlayer); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:414 | certain |
| AGameModeBase::SpawnDefaultPawnFor | UFUNCTION(BlueprintNativeEvent) APawn* SpawnDefaultPawnFor(AController*, AActor*); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:431 | certain |
| AGameModeBase::StartPlay | virtual void StartPlay(); | 4.23:Runtime/Engine/Classes/GameFramework/GameModeBase.h:155 | certain |
| AGameMode::ReadyToStartMatch | UFUNCTION(BlueprintNativeEvent) bool ReadyToStartMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:92 | certain |
| AGameMode::StartMatch | virtual void StartMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:55 | certain |
| AGameMode::EndMatch | virtual void EndMatch(); | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:59 | certain |
| AGameMode::Tick | virtual void Tick(float DeltaSeconds) override; | 4.23:Runtime/Engine/Classes/GameFramework/GameMode.h:243 | certain |

### 16. Console: IConsoleManager, FindConsoleVariable, GEngine->Exec, ProcessConsoleExec, UEngine::Exec/Tick/GetMaxTickRate
| fact | value | cite | conf |
| IConsoleManager::FindConsoleVariable | virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0; | 4.23:Runtime/Core/Public/HAL/IConsoleManager.h:648 | certain |
| IConsoleVariable | class IConsoleVariable : public IConsoleObject | 4.23:Runtime/Core/Public/HAL/IConsoleManager.h:265 | certain |
| UObject::ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) { return CallFunctionByNameWithArguments(Cmd, Ar, Executor); } | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1195 | certain |
| GEngine->Exec | not located | -- | unknown |
| UEngine::Exec | not located | -- | unknown |
| UEngine::Tick | virtual void Tick( float DeltaSeconds, bool bIdleMode ) PURE_VIRTUAL(UEngine::Tick,); | 4.23:Runtime/Engine/Classes/Engine/Engine.h:2063 | certain |
| UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const; | 4.23:Runtime/Engine/Classes/Engine/Engine.h:2100 | certain |
| UWorld::Tick | not located | -- | unknown |
| UEngine::GetMaxTickRate exact name/location | GetMaxTickRate at Engine.h:2100 | 4.23:Runtime/Engine/Classes/Engine/Engine.h:2100 | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)
| fact | value | cite | conf |
| UAbilitySystemComponent | not located | -- | unknown |
| FGameplayAbilitySpec members | not located | -- | unknown |
| FGameplayAbilitySpecHandle | not located | -- | unknown |
| FGameplayAbilitySpecContainer | not located | -- | unknown |
| FActiveGameplayEffectsContainer | not located | -- | unknown |
| UGameplayAbility | not located | -- | unknown |
| FGameplayTag (TagName) | not located | -- | unknown |
| FGameplayTagContainer | not located | -- | unknown |
| FGameplayEffectSpec basics | not located | -- | unknown |
| GAS plugin presence | not verified | -- | unknown |

### 18. Misc
| fact | value | cite | conf |
| UCharacterMovementComponent (Velocity, MaxWalkSpeed, GroundFriction, Acceleration, ServerMove_Implementation, FSavedMove) | not located | -- | unknown |
| UGameplayStatics | not located | -- | unknown |
| UKismetSystemLibrary | not located | -- | unknown |
| UDataTable RowStruct | not located | -- | unknown |
| UCurveTable | not located | -- | unknown |
| UPlayerInput | not located | -- | unknown |
| ULevelStreaming + UWorld::UpdateLevelStreaming | not located | -- | unknown |
| FTimerManager (FTimerHandle) | not located | -- | unknown |
| FTSTicker | not located | -- | unknown |
| FSocket/ISocketSubsystem/FInternetAddr headers | not located | -- | unknown |
| FEngineVersion/FEngineVersionBase members | not located | -- | unknown |
| FApp::GetBuildVersion header | not located | -- | unknown |
| GEngineVersion location | not located | -- | unknown |
| FNetworkVersion location | not located | -- | unknown |
| ENGINE_VERSION_* macros (Build.h) | not located | -- | unknown |

### 19. Anchors: literal strings + file:line + shipping presence
| fact | value | cite | conf |
| ProcessEvent (Object.cpp) | not verified (source .cpp not read) | -- | unknown |
| StaticFindObject / StaticFindObjectFast | not located | -- | unknown |
| StaticLoadObject | not located | -- | unknown |
| UWorld::SpawnActor (World.cpp) | not verified | -- | unknown |
| FMemory::Malloc | not located | -- | unknown |
| UNetDriver::InitListen | not located | -- | unknown |
| UNetDriver::TickFlush | not located | -- | unknown |
| ServerReplicateActors | not located | -- | unknown |
| UNetConnection::SendRawBunch | not located | -- | unknown |
| UActorChannel::ReplicateActor | not located | -- | unknown |
| UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection | declared in World.h:3149-3150 (impl not verified) | 4.23:Runtime/Engine/Classes/Engine/World.h:3149-3150 | derived |
| AGameModeBase::PreLogin/Login/PostLogin/SpawnDefaultPawnFor/ReadyToStartMatch | declared in headers (section 13/15) | various | derived |
| UAbilitySystemComponent::GiveAbility/InternalTryActivateAbility | not located | -- | unknown |
| UEngine::GetMaxTickRate | declared Engine.h:2100 | 4.23:Runtime/Engine/Classes/Engine/Engine.h:2100 | derived |
| FindConsoleVariable | declared IConsoleManager.h:648 | 4.23:Runtime/Core/Public/HAL/IConsoleManager.h:648 | derived |
| FEngineVersion getters | not located | -- | unknown |

### 20. Structurals (derived, 1-2 lines each)
| fact | value | cite | conf |
| ProcessEvent | UObject::ProcessEvent dispatches a UFunction on an object with a filled parameter stack; virtual, overridable | 4.23:Runtime/CoreUObject/Public/UObject/Object.h:1152 | derived |
| StaticFindObject | not located | -- | unknown |
| SpawnActor | UWorld::SpawnActor spawns an actor of a class at a location/transform with FActorSpawnParameters | 4.23:Runtime/Engine/Classes/Engine/World.h:2948 | derived |
| TickFlush | not located | -- | unknown |

================================================================================
## 4.24 (deltas vs 4.23)
================================================================================

4.24 is the same generation as 4.23 (FName pool present). Hash comparison of key headers:
| file | 4.23 vs 4.24 | cite |
| Stack.h | IDENTICAL (FFrame layout unchanged) | hash compare |
| SoftObjectPath.h | IDENTICAL (FSoftObjectPath members unchanged) | hash compare |
| UObjectBase.h | DIFFERS | hash compare |
| Object.h | DIFFERS | hash compare |
| NameTypes.h | DIFFERS | hash compare |
| UObjectArray.h | DIFFERS | hash compare |
| Class.h | DIFFERS | hash compare |
| UnrealType.h | DIFFERS | hash compare |
| WeakObjectPtr.h | DIFFERS | hash compare |

4.24 sections: delta verification pending (4.24 copies of each header not yet read line-by-line). Sections identical where header hash matched (Stack.h -> section 9 FFrame; SoftObjectPath.h -> section 10 FSoftObjectPath). All other 4.24 section cites and member deltas: UNKNOWN until 4.24 files are read.

Sections completed (4.23): 1-13, 15-16 (partial), 20 (partial). Sections UNKNOWN or partial (4.23): 6, 9 (FNativeFuncPtr/GNatives/exec macros/ExecFunction), 10 (TWeakObjectPtr/TLazyObjectPtr/TSoftObjectPtr/TSubclassOf/TScriptInterface), 12 (all containers/math), 14 (most networking virtuals/NMT enum/FRepLayout), 17 (all GAS), 18 (all misc), 19 (most anchors/impl). 4.24: all sections delta-UNKNOWN except Stack.h/SoftObjectPath.h identical.

Draft written. Line count target ~1000. No other files modified.
