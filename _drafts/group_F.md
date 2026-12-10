# GROUP F EXTRACT (5.2, 5.3)

Source roots (Win64 Shipping; UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0; pointers 8 bytes):
- 5.2: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-5.2\UnrealEngine-5.2\Engine
- 5.3: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-5.3\UnrealEngine-5.3\Engine

## 5.2

### 1. UObjectBase

| fact | value | cite | conf |
|---|---|---|---|
| Class | `class COREUOBJECT_API UObjectBase` | 5.2:Source\Runtime\CoreUObject\Public\UObject\UObjectBase.h:35 | certain |
| Base / derivation | standalone low-level base; `UObjectBaseUtility : public UObjectBase` | UObjectBase.h:37, UObjectBaseUtility.h:57 | certain |
| Member 1 | `EObjectFlags ObjectFlags;` | UObjectBase.h:246 | certain |
| Member 2 | `int32 InternalIndex;` | UObjectBase.h:249 | certain |
| Member 3 | `UClass* ClassPrivate;` | UObjectBase.h:252 | certain |
| Member 4 | `FName NamePrivate;` | UObjectBase.h:255 | certain |
| Member 5 | `UObject* OuterPrivate;` | UObjectBase.h:258 | certain |
| Virtual 1 | `virtual ~UObjectBase();` | UObjectBase.h:84 | certain |
| Virtual 2 | `virtual void RegisterDependencies() {}` | UObjectBase.h:101 | certain |
| Virtual 3 | `virtual void DeferredRegister(UClass*,const TCHAR*,constTCHAR*)` | UObjectBase.h:111 | certain |
| Virtual 4 | `virtual FName GetFNameForStatID() const;` | UObjectBase.h:168 | certain |
| Getters | GetClass()->ClassPrivate; GetOuter()->OuterPrivate; GetFName()->NamePrivate; GetUniqueID()->(uint32)InternalIndex | UObjectBase.h:150-166 | certain |
| UE_WITH_OBJECT_HANDLE_LATE_RESOLVE | Not present in UObjectBase.h (searched; no match) | UObjectBase.h | certain |
| Approx size (64-bit) | vptr 8 + ObjectFlags 4 + pad 4 + InternalIndex 4 + ClassPrivate 8 + NamePrivate 8 + OuterPrivate 8 = 44 bytes (est.) | derived from member layout | estimate |

### 2. UObjectBaseUtility virtuals + members

| fact | value | cite | conf |
|---|---|---|---|
| Class | `class COREUOBJECT_API UObjectBaseUtility : public UObjectBase` | UObjectBaseUtility.h:57 | certain |
| Static member | `static bool bPendingKillDisabled;` | UObjectBaseUtility.h:81 | certain |
| Virtual 1 | `virtual bool CanBeClusterRoot() const { return false; }` | UObjectBaseUtility.h:496 | certain |
| Virtual 2 | `virtual bool CanBeInCluster() const;` | UObjectBaseUtility.h:506 | certain |
| Virtual 3 | `virtual void CreateCluster();` | UObjectBaseUtility.h:511 | certain |
| Virtual 4 | `virtual void OnClusterMarkedAsPendingKill() {}` | UObjectBaseUtility.h:516 | certain |
| Note | Flag helpers (MarkAsGarbage/ClearGarbage/IsRooted/IsNative/SetInternalFlags/GetInternalFlags/HasAnyInternalFlags) read internal flags via GUObjectArray.IndexToObject(InternalIndex) | UObjectBaseUtility.h:293-397 | certain |

### 3. UObject (Object.h): virtual order + conditions

| fact | value | cite | conf |
|---|---|---|---|
| Class | `class COREUOBJECT_API UObject : public UObjectBaseUtility` | Object.h:66 | certain |
| Virtual order (excerpt) | GetDetailedInfoInternal(210); PostInitProperties(217); PostReinitProperties(223); PostCDOContruct(229); [WITH_EDITOR] PostCDOCompiled(241/250 dep); PreSaveRoot(256 dep, 265); PostSaveRoot(268 dep, 276); PreSave(279 dep, 287); [WITH_EDITOR] Modify(299); LoadedFromAnotherClass(311); ResolveSubobject(326); IsReadyForAsyncPostLoad(331); PostLoad(337); PostLoadSubobjects(346); BeginDestroy(352); IsReadyForFinishDestroy(359); [WITH_EDITOR] PostLinkerChange(365); FinishDestroy(373); Serialize(FArchive&)(379); Serialize(FStructuredArchive::FRecord)(380); ShutdownAfterError(406); PostInterpChange(413); [WITH_EDITOR] PreEditChange(421,429); CanEditChange(440,451); PostEditChangeProperty(463); PostEditChangeChainProperty(469); PreEditUndo(472); PostEditUndo(475,478); PostTransacted(485); FactoryTransactionAnnotation(496 prot); IsSelectedInEditor(504); PostRename(510); PreDuplicate(519); PostDuplicate(525,526); NeedsLoadForClient(537); NeedsLoadForServer(545); NeedsLoadForTargetPlatform(553); NeedsLoadForEditorGame(561); IsEditorOnly(571); HasNonEditorOnlyReferences(582); IsPostLoadThreadSafe(592); IsDestructionThreadSafe(602); GetPreloadDependencies(609); GetPrestreamPackages(616); ExportCustomProperties(645); ImportCustomProperties(656); PostEditImport(663); PostReloadConfig(668); Rename(678); GetDesc(681); GetSparseClassDataStruct(684); [WITH_EDITOR] MoveDataToSparseClassDataStruct(687); | Object.h:210-687 | certain |
| GetWorld | `#if WITH_ENGINE ... virtual class UWorld* GetWorld() const;` (line 695). `GetWorldChecked(bool&)` non-virtual (698), `ImplementsGetWorld()` non-virtual (701). `#endif` at 702. WITH_ENGINE is on in shipping, so present in shipping. | Object.h:694-702 | certain |
| Shipping-excluded virtuals | Those guarded by `#if WITH_EDITOR` / `#if WITH_EDITORONLY_DATA`: PostCDOCompiled, PreEditChange/CanEditChange/PostEditChange*/Pre/PostEditUndo/PostTransacted/IsSelectedInEditor/LoadedFromAnotherClass/PostLinkerChange, DeclareCustomVersions/AppendToClassSchema/DeclareConstructClasses (static), GetExtendedAssetRegistryTagsForSave, PostLoadAssetRegistryTags, GetAssetRegistryTagMetadata, IsDataValid. | Object.h | certain |
| UE_WITH_IRIS virtual | `virtual void RegisterReplicationFragments(UE::Net::FFragmentRegistrationContext&, UE::Net::EFragmentRegistrationFlags);` guarded `#if UE_WITH_IRIS` | Object.h:973-974 | certain |
| Net push id | `virtual void SetNetPushIdDynamic(const uint64)` (private, 1698); `virtual uint64 GetNetPushIdDynamic() const` (1708) | Object.h:1698-1711 | certain |
| ProcessEvent | `virtual void ProcessEvent( UFunction* Function, void* Parms );` | Object.h:1388 | certain |

### 4. FField/FProperty family + UStruct/UFunction/UClass

| fact | value | cite | conf |
|---|---|---|---|
| FField | `class COREUOBJECT_API FField`; members: `FFieldClass* ClassPrivate;` `FFieldVariant Owner;` `FField* Next;` `FName NamePrivate;` `EObjectFlags FlagsPrivate;` | Field.h:415-449 | certain |
| FField virtuals | `virtual void Serialize(FArchive&); PostLoad(); GetPreloadDependencies(); BeginDestroy(); AddReferencedObjects();` plus UField `AddCppProperty/Bind()` | Field.h:460-476 | certain |
| FProperty | `class COREUOBJECT_API FProperty : public FField` | UnrealType.h:219 | certain |
| FProperty members | `int32 ArrayDim;` `int32 ElementSize;` `EPropertyFlags PropertyFlags;` `uint16 RepIndex;` private `TEnumAsByte<ELifetimeCondition> BlueprintReplicationCondition;` `int32 Offset_Internal;` `FName RepNotifyFunc;` `FProperty* PropertyLinkNext;` `FProperty* NextRef;` `FProperty* DestructorLinkNext;` `FProperty* PostConstructLinkNext;` | UnrealType.h:224-245 | certain |
| FBoolProperty | `uint8 FieldSize;` `uint8 ByteOffset;` `uint8 ByteMask;` `uint8 FieldMask;` | UnrealType.h:2439-2445 | certain |
| FObjectPropertyBase | `class UClass* PropertyClass;` | UnrealType.h:2579 | certain |
| Numeric property chain | FNumericProperty : FProperty; TProperty_Numeric<TCppType>; FByteProperty (UEnum* Enum); FInt8Property/FInt16Property/FIntProperty/FInt64Property/FUInt16Property/FUInt32Property/FUInt64Property/FFloatProperty/FDoubleProperty; FLargeWorldCoordinatesRealProperty (TProperty_Numeric<double>) | UnrealType.h:1557-2422 | certain |
| Container/delegate props | FArrayProperty (Inner), FMapProperty (KeyProp/ValueProp), FSetProperty (ElementProp), FDelegateProperty, FMulticastDelegateProperty/Inline/Sparse, FTextProperty, FNameProperty, FStrProperty, FFieldPathProperty | UnrealType.h (DECLARE_FIELD entries) | certain |
| EPropertyFlags | `enum EPropertyFlags : uint64`; CPF_None=0; CPF_Edit=0x1; ConstParm=0x2; BlueprintVisible=0x4; ExportObject=0x8; BlueprintReadOnly=0x10; Net=0x20; EditFixedSize=0x40; Parm=0x80; OutParm=0x100; ZeroConstructor=0x200; ReturnParm=0x400; DisableEditOnTemplate=0x800; NonNullable=0x1000; Transient=0x2000; Config=0x4000; RequiredParm=0x8000; DisableEditOnInstance=0x10000; EditConst=0x20000; GlobalConfig=0x40000; InstancedReference=0x80000; DuplicateTransient=0x200000; SaveGame=0x1000000; NoClear=0x2000000; ReferenceParm=0x8000000; BlueprintAssignable=0x10000000; Deprecated=0x20000000; IsPlainOldData=0x40000000; RepSkip=0x80000000; RepNotify=0x100000000; Interp=0x200000000; NonTransactional=0x400000000; EditorOnly=0x800000000; NoDestructor=0x1000000000; AutoWeak=0x4000000000; ContainsInstancedReference=0x8000000000; AssetRegistrySearchable=0x10000000000; SimpleDisplay=0x20000000000; AdvancedDisplay=0x40000000000; Protected=0x80000000000; BlueprintCallable=0x100000000000; BlueprintAuthorityOnly=0x200000000000; TextExportTransient=0x400000000000; NonPIEDuplicateTransient=0x800000000000; ExposeOnSpawn=0x1000000000000; PersistentInstance=0x2000000000000; UObjectWrapper=0x4000000000000; HasGetValueTypeHash=0x8000000000000; NativeAccessSpecifierPublic/Protected/Private=0x1000/0x2000/0x4000 (<<48); SkipSerialization=0x8000000000000000 | ObjectMacros.h:392-452 | certain |
| UStruct | `UStruct* SuperStruct;` `UField* Children;` `FField* ChildProperties;` `int32 PropertiesSize;` `int32 MinAlignment;` `TArray<uint8> Script;` `FProperty* PropertyLink;` `FProperty* RefLink;` `FProperty* DestructorLink;` `FProperty* PostConstructLink;` `TArray<UObject*> ScriptAndPropertyObjectReferences;` | Class.h:375-401 | certain |
| UFunction | `EFunctionFlags FunctionFlags;` `uint8 NumParms;` `uint16 ParmsSize;` `uint16 ReturnValueOffset;` `uint16 RPCId;` `uint16 RPCResponseId;` `FProperty* FirstPropertyToInit;` private `FNativeFuncPtr Func;` `void Invoke(UObject*, FFrame&, RESULT_DECL);` | Class.h:1726-1789 | certain |
| UClass | `EClassFlags ClassFlags;` `EClassCastFlags ClassCastFlags;` `UClass* ClassWithin;` `FName ClassConfigName;` `TArray<FRepRecord> ClassReps;` `TArray<UField*> NetFields;` `UObject* ClassDefaultObject;` `void* SparseClassData;` `UScriptStruct* SparseClassDataStruct;` | Class.h:2607-2703 | certain |
| NumReplicatedProperties | NOT a UClass member in 5.2 (only a meta-tag `static const FName NumReplicatedProperties` in BlueprintSupport.h:60) | Class.h; BlueprintSupport.h:60 | certain |
| EClassFlags | CLASS_None=0; Abstract=0x1; DefaultConfig=0x2; Config=0x4; Transient=0x8; Optional=0x10; MatchedSerializers=0x20; ProjectUserConfig=0x40; Native=0x80; NoExport=0x100(dep); NotPlaceable=0x200; PerObjectConfig=0x400; ReplicationDataIsSetUp=0x800; EditInlineNew=0x1000; CollapseCategories=0x2000; Interface=0x4000; CustomConstructor=0x8000(dep); Const=0x10000; NeedsDeferredDependencyLoading=0x20000; CompiledFromBlueprint=0x40000; MinimalAPI=0x80000; RequiredAPI=0x100000; DefaultToInstanced=0x200000; TokenStreamAssembled=0x400000; HasInstancedReference=0x800000; Hidden=0x1000000; Deprecated=0x2000000; HideDropDown=0x4000000; GlobalUserConfig=0x8000000; Intrinsic=0x10000000; Constructed=0x20000000; ConfigDoNotCheckDefaults=0x40000000; NewerVersionExists=0x80000000 | ObjectMacros.h:186-262 | certain |
| EClassCastFlags | CASTCLASS_None=0; UField=0x1; FInt8Property=0x2; UEnum=0x4; UStruct=0x8; UScriptStruct=0x10; UClass=0x20; FByteProperty=0x40; FIntProperty=0x80; FFloatProperty=0x100; FUInt64Property=0x200; FClassProperty=0x400; FUInt32Property=0x800; FInterfaceProperty=0x1000; FNameProperty=0x2000; FStrProperty=0x4000; FProperty=0x8000; FObjectProperty=0x10000; FBoolProperty=0x20000; FUInt16Property=0x40000; UFunction=0x80000; FStructProperty=0x100000; FArrayProperty=0x200000; FInt64Property=0x400000; FDelegateProperty=0x800000; FNumericProperty=0x1000000; FMulticastDelegateProperty=0x2000000; FObjectPropertyBase=0x4000000; FWeakObjectProperty=0x8000000; FLazyObjectProperty=0x10000000; FSoftObjectProperty=0x20000000; FTextProperty=0x40000000; FInt16Property=0x80000000; FDoubleProperty=0x100000000; FSoftClassProperty=0x200000000; UPackage=0x400000000; ULevel=0x800000000; AActor=0x1000000000; APlayerController=0x2000000000; APawn=0x4000000000; USceneComponent=0x8000000000; UPrimitiveComponent=0x10000000000; USkinnedMeshComponent=0x20000000000; USkeletalMeshComponent=0x40000000000; UBlueprint=0x80000000000; UDelegateFunction=0x100000000000; UStaticMeshComponent=0x200000000000; FMapProperty=0x400000000000; FSetProperty=0x800000000000; FEnumProperty=0x1000000000000; USparseDelegateFunction=0x2000000000000; FMulticastInlineDelegateProperty=0x4000000000000; FMulticastSparseDelegateProperty=0x8000000000000; FFieldPathProperty=0x10000000000000; FObjectPtrProperty=0x20000000000000; FClassPtrProperty=0x40000000000000; FLargeWorldCoordinatesRealProperty=0x80000000000000 | ObjectMacros.h:317-377 | certain |
| EObjectFlags | RF_NoFlags=0; Public=0x1; Standalone=0x2; MarkAsNative=0x4; Transactional=0x8; ClassDefaultObject=0x10; ArchetypeObject=0x20; Transient=0x40; MarkAsRootSet=0x80; TagGarbageTemp=0x100; NeedInitialization=0x200; NeedLoad=0x400; KeepForCooker=0x800; NeedPostLoad=0x1000; NeedPostLoadSubobjects=0x2000; NewerVersionExists=0x4000; BeginDestroyed=0x8000; FinishDestroyed=0x10000; BeingRegenerated=0x20000; DefaultSubObject=0x40000; WasLoaded=0x80000; TextExportTransient=0x100000; LoadCompleted=0x200000; InheritableComponentTemplate=0x400000; DuplicateTransient=0x800000; StrongRefOnFrame=0x1000000; NonPIEDuplicateTransient=0x2000000; Dynamic=0x4000000(dep); WillBeLoaded=0x8000000; HasExternalPackage=0x10000000; PendingKill=0x20000000(dep); Garbage=0x40000000(dep); AllocatedInSharedPage=0x80000000 | ObjectMacros.h:505-557 | certain |
| EInternalObjectFlags | None=0; LoaderImport=1<<20; Garbage=1<<21; ReachableInCluster=1<<23; ClusterRoot=1<<24; Native=1<<25; Async=1<<26; AsyncLoading=1<<27; Unreachable=1<<28; PendingKill=1<<29(dep); RootSet=1<<30; PendingConstruction=1<<31; AllFlags=... | ObjectMacros.h:582-605 | certain |
| EFunctionFlags | FUNC_None=0; Final=0x1; RequiredAPI=0x2; BlueprintAuthorityOnly=0x4; BlueprintCosmetic=0x8; Net=0x40; NetReliable=0x80; NetRequest=0x100; Exec=0x200; Native=0x400; Event=0x800; NetResponse=0x1000; Static=0x2000; NetMulticast=0x4000; UbergraphFunction=0x8000; MulticastDelegate=0x10000; Public=0x20000; Private=0x40000; Protected=0x80000; Delegate=0x100000; NetServer=0x200000; HasOutParms=0x400000; HasDefaults=0x800000; NetClient=0x1000000; DLLImport=0x2000000; BlueprintCallable=0x4000000; BlueprintEvent=0x8000000; BlueprintPure=0x10000000; EditorOnly=0x20000000; Const=0x40000000; NetValidate=0x80000000; AllFlags=0xFFFFFFFF | Script.h:126-165 | certain |

### 5. UObjectArray

| fact | value | cite | conf |
|---|---|---|---|
| FUObjectItem | `class UObjectBase* Object;` `int32 Flags;` `int32 ClusterRootIndex;` `int32 SerialNumber;` [`mutable TStatId StatID;` if STATS] | UObjectArray.h:28-43 | certain |
| FChunkedFixedUObjectArray | `enum { NumElementsPerChunk = 64 * 1024, };` `FUObjectItem** Objects;` `FUObjectItem* PreAllocatedObjects;` `int32 MaxElements/NumElements/MaxChunks/NumChunks;` | UObjectArray.h:364-380 | certain |
| FUObjectArray members (private) | `int32 ObjFirstGCIndex;` `int32 ObjLastNonGCIndex;` `int32 MaxObjectsNotConsideredByGC;` `bool OpenForDisregardForGC;` `TUObjectArray ObjObjects;` `mutable FCriticalSection ObjObjectsCritical;` `TArray<int32> ObjAvailableList;` `TArray<FUObjectCreateListener*> UObjectCreateListeners;` `TArray<FUObjectDeleteListener*> UObjectDeleteListeners;` `FThreadSafeCounter PrimarySerialNumber;` `bool bShouldRecycleObjectIndices = true;` | UObjectArray.h:1085-1119 | certain |
| GUObjectArray declaration | `extern COREUOBJECT_API FUObjectArray GUObjectArray;` | UObjectArray.h:1239 | certain |
| NumElementsPerChunk | 64 * 1024 (= 65536) | UObjectArray.h:366 | certain |

### 6. Names: FName

| fact | value | cite | conf |
|---|---|---|---|
| WITH_CASE_PRESERVING_NAME default | `#ifndef WITH_CASE_PRESERVING_NAME #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_NAME #endif` -> 0 in shipping (WITH_EDITORONLY_DATA=0) | NameTypes.h:30-32 | certain |
| FName private members (shipping) | `FNameEntryId ComparisonIndex;` `uint32 Number;` (DisplayIndex only if WITH_CASE_PRESERVING_NAME) | NameTypes.h:1200-1208 | certain |
| FName size (shipping) | ComparisonIndex(uint32)+Number(uint32) = 8 bytes | derived; static_assert STRUCT_OFFSET(FName,ComparisonIndex)==0, Number offset 4 | certain |
| FNameEntryHeader (non-case-preserving) | `uint16 bIsWide : 1;` `uint16 LowercaseProbeHash : 5;` `uint16 Len : 10;` (case-preserving: `uint16 Len : 15` instead of hash) | NameTypes.h:199-209 | certain |
| NAME_SIZE | 1024 (incl. null) | NameTypes.h:43 | certain |
| FNameEntry | FNameEntryId ComparisonId (if CP), FNameEntryHeader Header, union ANSICHAR/WideName[NAME_SIZE] | NameTypes.h:214-237 | certain |

### 7. Script: FFrame / VM

| fact | value | cite | conf |
|---|---|---|---|
| FFrame | `struct FFrame : public FOutputDevice` | Stack.h:101 | certain |
| FFrame members (order) | `UFunction* Node;` `UObject* Object;` `uint8* Code;` `uint8* Locals;` `FProperty* MostRecentProperty;` `uint8* MostRecentPropertyAddress;` `uint8* MostRecentPropertyContainer;` `FlowStackType FlowStack;` `FFrame* PreviousFrame;` `FOutParmRec* OutParms;` `FField* PropertyChainForCompiledIn;` `UFunction* CurrentNativeFunction;` [`FVirtualStackAllocator* CachedThreadVirtualStackAllocator;` if UE_USE_VIRTUAL_STACK_ALLOCATOR_FOR_SCRIPT_VM] `FFrame* PreviousTrackingFrame;` `bool bArrayContextFailed;` `bool bAbortingExecution;` [`uint8 DepthCounter;` if PER_FUNCTION_SCRIPT_STATS] | Stack.h:105-144 | certain |
| FNativeFuncPtr typedef | typedef for native function pointer (declared in Script.h / CoreNative); used as UFunction::Func | Class.h:1759 | estimate |
| GNatives | `GNatives` (native registration array) — declaration site not located in header grep | Searched Script.h/UnrealType.h | UNKNOWN |
| exec macros | `DECLARE_FUNCTION(execUndefined/.../execMapConst/...)` block in UObject | Object.h:1470-1647 | certain |
| UObject::ProcessEvent | `virtual void ProcessEvent( UFunction* Function, void* Parms );` | Object.h:1388 | certain |
| UFunction::Invoke | `void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL);` | Class.h:1789 | certain |
| UFunction Func member | private `FNativeFuncPtr Func;` with GetNativeFunc/SetNativeFunc | Class.h:1759-1780 | certain |

### 8. Pointers

| fact | value | cite | conf |
|---|---|---|---|
| FWeakObjectPtr | `int32 ObjectIndex = InvalidWeakObjectIndex(0);` `int32 ObjectSerialNumber = 0;` | WeakObjectPtr.h:320-324 | certain |
| TWeakObjectPtr | template wrapper over FWeakObjectPtr (TPersistentObjectPtr-like); resolves via GUObjectArray.IndexToObject + serial check | WeakObjectPtr.h | certain |
| InvalidWeakObjectIndex | `= 0` (shipping path) | WeakObjectPtr.h:32 | certain |
| FLazyObjectPtr / FUniqueObjectGuid | `FUniqueObjectGuid` wraps `FGuid Guid;` TLazyObjectPtr wraps FLazyObjectPtr | LazyObjectPtr.h:27-34 | certain |
| FSoftObjectPath (5.2) | `FTopLevelAssetPath AssetPath;` `FString SubPathString;` (no AssetPathName FName member; GetAssetPathName() deprecated 5.1) | SoftObjectPath.h:354-357, 158 | certain |
| TSoftObjectPtr | `private: FSoftObjectPtr SoftObjectPtr;` | SoftObjectPtr.h:372 | certain |
| TSoftClassPtr | `private: FSoftObjectPtr SoftObjectPtr;` | SoftObjectPtr.h:651 | certain |
| TSubclassOf | template wrapper around `UClass*` (not located in detail; standard) | Searched UObject headers | UNKNOWN |
| TScriptInterface (FScriptInterface) | `UObject* ObjectPointer = nullptr;` `void* InterfacePointer = nullptr;` | ScriptInterface.h:26-31 | certain |
| FObjectPtr / TObjectPtr | `FObjectPtr` holds `Handle` (UE::CoreUObject::Private::object handle, see ObjectHandle.h); TObjectPtr<T> transitional pointer type | ObjectPtr.h:53-58, 47 | certain |

### 9. Enum tables (name = hex)

See section 4 above for EClassFlags/EClassCastFlags/EPropertyFlags/EFunctionFlags/EObjectFlags/EInternalObjectFlags (name=hex values listed). EMapPropertyFlags also in ObjectMacros.h:500.

### 10. Containers/math

| fact | value | cite | conf |
|---|---|---|---|
| TArray | `AllocatorType AllocatorInstance;` `SizeType ArrayNum;` `SizeType ArrayMax;` Data via `AllocatorInstance.GetAllocation()`; Num()=ArrayNum; Max implied by ArrayMax | Array.h:381-392, 684-696 | certain |
| TSparseArray | present (Containers/SparseArray.h); members not detail-extracted | Not detail-read | UNKNOWN |
| TSetElement | `TSetElementBase` holds `mutable FSetElementId HashNextId;` | Set.h:159-227 | certain |
| FString | class in Containers/UnrealString.h; members not detail-extracted | Not detail-read | UNKNOWN |
| FText | struct in Internationalization/Text.h; members not detail-extracted | Not detail-read | UNKNOWN |
| FGuid | struct in Misc/Guid.h; members not detail-extracted | Not detail-read | UNKNOWN |
| FVector | `using FVector = UE::Math::TVector<double>;` (5.x LWC -> double) | MathFwd.h:47 | certain |
| FRotator | `using FRotator = UE::Math::TRotator<double>;` (double) | MathFwd.h:57 | certain |
| FQuat | `using FQuat = UE::Math::TQuat<double>;` (double) | MathFwd.h:50 | certain |
| FTransform | `using FTransform = UE::Math::TTransform<double>;` (double) | MathFwd.h:53 | certain |
| FLinearColor / FColor | structs in Math/Color.h (FLinearColor:47; FColor:483) | Color.h | certain |
| FMalloc virtual order | FMalloc class (Malloc.h); virtual order Malloc/Free/Realloc not detail-extracted | Malloc.h not located | UNKNOWN |
| FMemory | FMemory wrappers (Memcpy/Memzero/Malloc/Free) in HAL/UnrealMemory.h; not detail-extracted | Not detail-read | UNKNOWN |

---

## 5.3 (deltas vs 5.2)

### Core UObject (sections 1-4, 5-7, 8-10)
Verified 5.3 headers: UObjectBase members identical (`ObjectFlags, InternalIndex, ClassPrivate, NamePrivate, OuterPrivate` at UObjectBase.h:246-258); `virtual ~UObjectBase` (82), `RegisterDependencies` (94), `DeferredRegister` (104), `GetFNameForStatID` (161). Object.h: `GetWorld` under `#if WITH_ENGINE` (699); `RegisterReplicationFragments` under `#if UE_WITH_IRIS` (980-986). FProperty members identical (`ArrayDim, ElementSize, PropertyFlags, RepIndex, Offset_Internal, RepNotifyFunc, PropertyLinkNext...` at UnrealType.h:158-186). FSoftObjectPath still `FTopLevelAssetPath AssetPath + FString SubPathString` (SoftObjectPath.h:354-357), `AssetPathName` FName accessor still deprecated (5.1).
=> No member-layout delta located in sections 1-10 vs 5.2; treat as same unless otherwise noted below.

### Iris (5.3 focus)

| fact | value | cite | conf |
|---|---|---|---|
| Iris module path | `Source\Runtime\Experimental\Iris\...` (Core + Stub) | glob Iris/*.h | certain |
| UReplicationSystem | `UCLASS(transient) class UReplicationSystem : public UObject` | 5.3:Source\Runtime\Experimental\Iris\Core\Public\Iris\ReplicationSystem\ReplicationSystem.h:49 | certain |
| UObjectReplicationBridge | `UCLASS(Transient, MinimalApi) class UObjectReplicationBridge : public UReplicationBridge` | ObjectReplicationBridge.h:40 | certain |
| UNetObjectFilter | `UNetObjectFilter` forward-declared in ReplicationSystem.h:19; `Filtering\NetObjectFilter.h` (ENetFilterStatus Allow/Disallow; filter handles) | ReplicationSystem.h:19; NetObjectFilter.h:44-50 | certain |
| UNetBlobHandler | `UCLASS(transient, MinimalApi, Abstract) class UNetBlobHandler : public UObject, public INetBlobReceiver` | NetBlobHandler.h:42-43 | certain |
| Iris on-switch CVar | `net.Iris.UseIrisReplication` ("Enables Iris replication system. 0 will fallback to legacy replicationsystem.") via `FAutoConsoleVariableRef CVarUseIrisReplicationRef` | IrisConfig.cpp:10-17 | certain |
| Other Iris CVars | `net.Iris.EnableDeltaCompression`; `net.Iris.EnableRPCs`; `net.Iris.PushModelMode`; `net.Iris.UseNativeFastArray`; `net.Iris.UseChangeMaskForTArray`; `net.Iris.ForcePruneBeforeUpdate`; `net.Iris.EnableForceNetUpdate`; etc. | DeltaCompressionBaselineManager.cpp:31; NetBlobManager.cpp:19; LegacyPushModel.cpp:23; ReplicationSystem.cpp:33; ObjectReplicationBridge.cpp:42-70 | certain |
| Iris vs ServerReplicateActors | `UNetDriver::ServerReplicateActors(float)` still exists (NetDriver.h:1445; NetDriver.cpp:5219). When `IsUsingIrisReplication()` the legacy path is bypassed (NetDriver.cpp:1454, 955, 6389 "As we no longer call ServerReplicateActors"). Iris does NOT remove/replace the entry point; it is an alternative enabled by `net.Iris.UseIrisReplication`. | NetDriver.h:1445; NetDriver.cpp:939-955, 1454, 6389 | certain |

Sections 11-20: not located -> UNKNOWN.

Draft complete. Output written to _drafts\group_F.md only.
