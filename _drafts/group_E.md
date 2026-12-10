# GROUP E EXTRACT (5.0, 5.1)
Source extraction from Unreal Engine source trees. Config: Win64 Shipping (UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0). Pointers 8 bytes.
Cite format: `5.x:<path>:<line>`. Confidence: certain|derived|estimate.
Not found items marked UNKNOWN per rules.

## 5.0

### 1. UObjectBase
File: `Runtime/CoreUObject/Public/UObject/UObjectBase.h` (class at :20)

| fact | value | cite | conf |
|---|---|---|---|
| Base class | `class COREUOBJECT_API UObjectBase` | 5.0:Runtime/CoreUObject/Public/UObject/UObjectBase.h:20 | certain |
| Member 1: ObjectFlags | `EObjectFlags ObjectFlags` | 5.0:.../UObjectBase.h:215 | certain |
| Member 2: InternalIndex | `int32 InternalIndex` | 5.0:.../UObjectBase.h:218 | certain |
| Member 3: ClassPrivate | `UClass* ClassPrivate` | 5.0:.../UObjectBase.h:221 | certain |
| Member 4: NamePrivate | `FName NamePrivate` | 5.0:.../UObjectBase.h:224 | certain |
| Member 5: OuterPrivate | `UObject* OuterPrivate` | 5.0:.../UObjectBase.h:227 | certain |
| Virtual 1 (dtor) | `virtual ~UObjectBase()` | 5.0:.../UObjectBase.h:61 | certain |
| Virtual 2 | `virtual void RegisterDependencies() {}` | 5.0:.../UObjectBase.h:78 | certain |
| Virtual 3 | `virtual void DeferredRegister(UClass*, const TCHAR*, const TCHAR*)` | 5.0:.../UObjectBase.h:88 | certain |
| UE_WITH_OBJECT_HANDLE_LATE_RESOLVE | NOT present in UObjectBase.h. Defined `#define UE_WITH_OBJECT_HANDLE_LATE_RESOLVE WITH_EDITORONLY_DATA` in ObjectHandle.h:13 | 5.0:.../UObject/ObjectHandle.h:13 | certain |
| GetUniqueID | returns `(uint32)InternalIndex` | 5.0:.../UObjectBase.h:119-122 | certain |

### 2. UObjectBaseUtility
File: `Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h` (class at :39)

| fact | value | cite | conf |
|---|---|---|---|
| Base class | `class COREUOBJECT_API UObjectBaseUtility : public UObjectBase` | 5.0:.../UObjectBaseUtility.h:39 | certain |
| Member | `static bool bPendingKillDisabled` | 5.0:.../UObjectBaseUtility.h:63 | certain |
| Virtual 1 | `virtual bool CanBeClusterRoot() const { return false; }` | 5.0:.../UObjectBaseUtility.h:465 | certain |
| Virtual 2 | `virtual bool CanBeInCluster() const` | 5.0:.../UObjectBaseUtility.h:475 | certain |
| Virtual 3 | `virtual void CreateCluster()` | 5.0:.../UObjectBaseUtility.h:480 | certain |
| Virtual 4 | `virtual void OnClusterMarkedAsPendingKill() {}` | 5.0:.../UObjectBaseUtility.h:485 | certain |

### 3. UObject (Object.h)
File: `Runtime/CoreUObject/Public/UObject/Object.h` (class at :51, 1704 lines)

| fact | value | cite | conf |
|---|---|---|---|
| Base | `class COREUOBJECT_API UObject : public UObjectBaseUtility` | 5.0:.../Object.h:51 | certain |
| Virtual: GetDetailedInfoInternal | `virtual FString GetDetailedInfoInternal() const` | 5.0:.../Object.h:195 | certain |
| Virtual: PostInitProperties | `virtual void PostInitProperties()` | 5.0:.../Object.h:202 | certain |
| Virtual: PostReinitProperties | `virtual void PostReinitProperties()` | 5.0:.../Object.h:208 | certain |
| Virtual: PostCDOContruct | `virtual void PostCDOContruct()` | 5.0:.../Object.h:214 | certain |
| Virtual: PostCDOCompiled | `virtual void PostCDOCompiled()` | 5.0:.../Object.h:224 | certain |
| Virtual: PreSaveRoot (TCHAR) | `virtual bool PreSaveRoot(const TCHAR* Filename)` | 5.0:.../Object.h:230 | certain |
| Virtual: PreSaveRoot (ctx) | `virtual void PreSaveRoot(FObjectPreSaveRootContext)` | 5.0:.../Object.h:239 | certain |
| Virtual: PostSaveRoot (bool) | `virtual void PostSaveRoot(bool bCleanupIsRequired)` | 5.0:.../Object.h:242 | certain |
| Virtual: PostSaveRoot (ctx) | `virtual void PostSaveRoot(FObjectPostSaveRootContext)` | 5.0:.../Object.h:250 | certain |
| Virtual: PreSave (platform) | `virtual void PreSave(const ITargetPlatform* TargetPlatform)` | 5.0:.../Object.h:253 | certain |
| Virtual: PreSave (ctx) | `virtual void PreSave(FObjectPreSaveContext)` | 5.0:.../Object.h:261 | certain |
| Virtual: Modify | `virtual bool Modify(bool bAlwaysMarkDirty=true)` | 5.0:.../Object.h:273 | certain |
| Virtual: LoadedFromAnotherClass | `virtual void LoadedFromAnotherClass(const FName&)` | 5.0:.../Object.h:285 | certain |
| Virtual: ResolveSubobject | `virtual bool ResolveSubobject(const TCHAR*, UObject*&, bool)` | 5.0:.../Object.h:300 | certain |
| Virtual: IsReadyForAsyncPostLoad | `virtual bool IsReadyForAsyncPostLoad() const { return true; }` | 5.0:.../Object.h:305 | certain |
| Virtual: PostLoad | `virtual void PostLoad()` | 5.0:.../Object.h:311 | certain |
| Virtual: PostLoadSubobjects | `virtual void PostLoadSubobjects(FObjectInstancingGraph*)` | 5.0:.../Object.h:320 | certain |
| Virtual: BeginDestroy | `virtual void BeginDestroy()` | 5.0:.../Object.h:326 | certain |
| Virtual: IsReadyForFinishDestroy | `virtual bool IsReadyForFinishDestroy() { return true; }` | 5.0:.../Object.h:333 | certain |
| Virtual: PostLinkerChange | `virtual void PostLinkerChange() {}` | 5.0:.../Object.h:339 | certain |
| Virtual: FinishDestroy | `virtual void FinishDestroy()` | 5.0:.../Object.h:347 | certain |
| Virtual: Serialize (FArchive) | `virtual void Serialize(FArchive& Ar)` | 5.0:.../Object.h:353 | certain |
| Virtual: Serialize (FRecord) | `virtual void Serialize(FStructuredArchive::FRecord Record)` | 5.0:.../Object.h:354 | certain |
| Virtual: DeclareCustomVersions | `virtual void DeclareCustomVersions(FArchive& Ar)` | 5.0:.../Object.h:360 | certain |
| Virtual: ShutdownAfterError | `virtual void ShutdownAfterError() {}` | 5.0:.../Object.h:363 | certain |
| Virtual: PostInterpChange | `virtual void PostInterpChange(FProperty*) {}` | 5.0:.../Object.h:370 | certain |
| Virtual: PreEditChange (FProperty) | `virtual void PreEditChange(FProperty*)` | 5.0:.../Object.h:378 | certain |
| Virtual: PreEditChange (chain) | `virtual void PreEditChange(FEditPropertyChain&)` | 5.0:.../Object.h:386 | certain |
| Virtual: CanEditChange | `virtual bool CanEditChange(const FProperty*) const` | 5.0:.../Object.h:397 | certain |
| Virtual: PostEditChangeProperty | `virtual void PostEditChangeProperty(FPropertyChangedEvent&)` | 5.0:.../Object.h:409 | certain |
| Virtual: PostEditChangeChainProperty | `virtual void PostEditChangeChainProperty(FPropertyChangedChainEvent&)` | 5.0:.../Object.h:415 | certain |
| Virtual: PreEditUndo | `virtual void PreEditUndo()` | 5.0:.../Object.h:418 | certain |
| Virtual: PostEditUndo | `virtual void PostEditUndo()` | 5.0:.../Object.h:421 | certain |
| Virtual: PostEditUndo (annot) | `virtual void PostEditUndo(TSharedPtr<ITransactionObjectAnnotation>)` | 5.0:.../Object.h:424 | certain |
| Virtual: PostTransacted | `virtual void PostTransacted(const FTransactionObjectEvent&)` | 5.0:.../Object.h:431 | certain |
| Virtual: FactoryTransactionAnnotation | `virtual TSharedPtr<...> FactoryTransactionAnnotation(...) const { return nullptr; }` | 5.0:.../Object.h:442 | certain |
| Virtual: IsSelectedInEditor | `virtual bool IsSelectedInEditor() const` | 5.0:.../Object.h:450 | certain |
| Virtual: PostRename | `virtual void PostRename(UObject*, const FName) {}` | 5.0:.../Object.h:456 | certain |
| Virtual: PreDuplicate | `virtual void PreDuplicate(FObjectDuplicationParameters&) {}` | 5.0:.../Object.h:465 | certain |
| Virtual: PostDuplicate (bool) | `virtual void PostDuplicate(bool bDuplicateForPIE) {}` | 5.0:.../Object.h:471 | certain |
| Virtual: PostDuplicate (mode) | `virtual void PostDuplicate(EDuplicateMode::Type)` | 5.0:.../Object.h:472 | certain |
| Virtual: NeedsLoadForClient | `virtual bool NeedsLoadForClient() const` | 5.0:.../Object.h:483 | certain |
| Virtual: NeedsLoadForServer | `virtual bool NeedsLoadForServer() const` | 5.0:.../Object.h:491 | certain |
| Virtual: NeedsLoadForTargetPlatform | `virtual bool NeedsLoadForTargetPlatform(const ITargetPlatform*) const` | 5.0:.../Object.h:499 | certain |
| Virtual: NeedsLoadForEditorGame | `virtual bool NeedsLoadForEditorGame() const` | 5.0:.../Object.h:507 | certain |
| Virtual: IsEditorOnly | `virtual bool IsEditorOnly() const` | 5.0:.../Object.h:517 | certain |
| Virtual: HasNonEditorOnlyReferences | `virtual bool HasNonEditorOnlyReferences() const` | 5.0:.../Object.h:528 | certain |
| Virtual: IsPostLoadThreadSafe | `virtual bool IsPostLoadThreadSafe() const` | 5.0:.../Object.h:538 | certain |
| Virtual: IsDestructionThreadSafe | `virtual bool IsDestructionThreadSafe() const` | 5.0:.../Object.h:548 | certain |
| Virtual: GetPreloadDependencies | `virtual void GetPreloadDependencies(TArray<UObject*>&)` | 5.0:.../Object.h:555 | certain |
| Virtual: GetPrestreamPackages | `virtual void GetPrestreamPackages(TArray<UObject*>&)` | 5.0:.../Object.h:562 | certain |
| Virtual: MoveDataToSparseClassDataStruct | `virtual void MoveDataToSparseClassDataStruct() const {}` — `#if WITH_EDITOR` (:632-634) | 5.0:.../Object.h:633 | certain |
| Virtual: GetWorld | `virtual class UWorld* GetWorld() const` — `#if WITH_ENGINE` (:636-648) | 5.0:.../Object.h:641 | certain |
| GetWorldChecked | `class UWorld* GetWorldChecked(bool& bSupported) const` — `#if WITH_ENGINE` | 5.0:.../Object.h:644 | certain |
| ImplementsGetWorld | `bool ImplementsGetWorld() const` — `#if WITH_ENGINE` | 5.0:.../Object.h:647 | certain |
| Virtual: GetNativePropertyValues | `virtual bool GetNativePropertyValues(TMap<FString,FString>&, uint32=0) const` | 5.0:.../Object.h:662 | certain |
| Virtual: GetResourceSizeEx | `virtual void GetResourceSizeEx(FResourceSizeEx&)` | 5.0:.../Object.h:673 | certain |
| Virtual: GetExporterName | `virtual FName GetExporterName(void)` | 5.0:.../Object.h:693 | certain |
| Virtual: GetRestoreForUObjectOverwrite | `virtual FRestoreForUObjectOverwrite* GetRestoreForUObjectOverwrite()` | 5.0:.../Object.h:720 | certain |
| Virtual: AreNativePropertiesIdenticalTo | `virtual bool AreNativePropertiesIdenticalTo(UObject*) const` | 5.0:.../Object.h:732 | certain |
| Virtual: GetAssetRegistryTags | `virtual void GetAssetRegistryTags(TArray<FAssetRegistryTag>&) const` | 5.0:.../Object.h:798 | certain |
| Virtual: GetExternalActorExtendedAssetRegistryTags | `virtual void GetExternalActorExtendedAssetRegistryTags(...) {}` | 5.0:.../Object.h:805 | certain |
| Virtual: GetAssetRegistryTagMetadata | `virtual void GetAssetRegistryTagMetadata(TMap<FName,FAssetRegistryTagMetadata>&) const` | 5.0:.../Object.h:854 | certain |
| Virtual: IsAsset | `virtual bool IsAsset() const` | 5.0:.../Object.h:862 | certain |
| Virtual: GetPrimaryAssetId | `virtual FPrimaryAssetId GetPrimaryAssetId() const` | 5.0:.../Object.h:869 | certain |
| Virtual: IsLocalizedResource | `virtual bool IsLocalizedResource() const` | 5.0:.../Object.h:872 | certain |
| Virtual: IsSafeForRootSet | `virtual bool IsSafeForRootSet() const` | 5.0:.../Object.h:875 | certain |
| Virtual: TagSubobjects | `virtual void TagSubobjects(EObjectFlags)` | 5.0:.../Object.h:882 | certain |
| Virtual: GetLifetimeReplicatedProps | `virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>&) const` | 5.0:.../Object.h:885 | certain |
| Virtual: IsNameStableForNetworking | `virtual bool IsNameStableForNetworking() const` | 5.0:.../Object.h:888 | certain |
| Virtual: IsFullNameStableForNetworking | `virtual bool IsFullNameStableForNetworking() const` | 5.0:.../Object.h:891 | certain |
| Virtual: IsSupportedForNetworking | `virtual bool IsSupportedForNetworking() const` | 5.0:.../Object.h:894 | certain |
| Virtual: GetSubobjectsWithStableNamesForNetworking | `virtual void GetSubobjectsWithStableNamesForNetworking(TArray<UObject*>&) {}` | 5.0:.../Object.h:897 | certain |
| Virtual: PreNetReceive | `virtual void PreNetReceive()` | 5.0:.../Object.h:900 | certain |
| Virtual: PostNetReceive | `virtual void PostNetReceive()` | 5.0:.../Object.h:903 | certain |
| Virtual: PostRepNotifies | `virtual void PostRepNotifies() {}` | 5.0:.../Object.h:906 | certain |
| Virtual: PreDestroyFromReplication | `virtual void PreDestroyFromReplication()` | 5.0:.../Object.h:909 | certain |
| Virtual: IsDataValid | `virtual EDataValidationResult IsDataValid(TArray<FText>&)` | 5.0:.../Object.h:915 | certain |
| Virtual: BeginCacheForCookedPlatformData | `virtual void BeginCacheForCookedPlatformData(const ITargetPlatform*) {}` | 5.0:.../Object.h:1012 | certain |
| Virtual: IsCachedCookedPlatformDataLoaded | `virtual bool IsCachedCookedPlatformDataLoaded(const ITargetPlatform*) { return true; }` | 5.0:.../Object.h:1019 | certain |
| Virtual: WillNeverCacheCookedPlatformDataAgain | `virtual void WillNeverCacheCookedPlatformDataAgain() {}` | 5.0:.../Object.h:1024 | certain |
| Virtual: ClearCachedCookedPlatformData | `virtual void ClearCachedCookedPlatformData(const ITargetPlatform*) {}` | 5.0:.../Object.h:1031 | certain |
| Virtual: ClearAllCachedCookedPlatformData | `virtual void ClearAllCachedCookedPlatformData() {}` | 5.0:.../Object.h:1038 | certain |
| Virtual: CookAdditionalFiles | `virtual void CookAdditionalFiles(const TCHAR*, const ITargetPlatform*) {}` | 5.0:.../Object.h:1048 | certain |
| Virtual: CookAdditionalFilesOverride | `virtual void CookAdditionalFilesOverride(...)` | 5.0:.../Object.h:1075 | certain |
| Virtual: BuildSubobjectMapping | `virtual void BuildSubobjectMapping(UObject*, TMap<UObject*,UObject*>&) const` | 5.0:.../Object.h:1102 | certain |
| Virtual: GetConfigOverridePlatform | `virtual const TCHAR* GetConfigOverridePlatform() const { return nullptr; }` | 5.0:.../Object.h:1186 | certain |
| Shipping-excluded virtuals | Editor-only virtuals excluded in shipping (WITH_EDITORONLY_DATA=0): PreEditChange, PostEditChangeProperty, IsEditorOnly, HasNonEditorOnlyReferences, ExportCustomProperties, ImportCustomProperties, PostEditImport, etc. (guarded by `#if WITH_EDITOR`) | 5.0:.../Object.h | estimate |
| GetWorld build guard | `GetWorld()` only present `#if WITH_ENGINE` — excluded in non-engine builds | 5.0:.../Object.h:636-648 | certain |

### 4. FField / FProperty family
Field.h: `Runtime/CoreUObject/Public/UObject/Field.h`; UnrealType.h: `Runtime/CoreUObject/Public/UObject/UnrealType.h`

| fact | value | cite | conf |
|---|---|---|---|
| FField: ClassPrivate | `FFieldClass* ClassPrivate` | 5.0:.../Field.h:379 | certain |
| FField: Owner | `FFieldVariant Owner` | 5.0:.../Field.h:399 | certain |
| FField: Next | `FField* Next` | 5.0:.../Field.h:402 | certain |
| FField: NamePrivate | `FName NamePrivate` | 5.0:.../Field.h:405 | certain |
| FField: FlagsPrivate | `EObjectFlags FlagsPrivate` | 5.0:.../Field.h:408 | certain |
| FField virtuals | Serialize :419, PostLoad :420, GetPreloadDependencies :421, BeginDestroy :422, AddReferencedObjects :423, AddCppProperty :433, Bind :434, PostDuplicate :443, GetInnerFieldByName :652, GetInnerFields :658 | 5.0:.../Field.h | certain |
| FProperty: ArrayDim | `int32 ArrayDim` | 5.0:.../UnrealType.h:183 | certain |
| FProperty: ElementSize | `int32 ElementSize` | 5.0:.../UnrealType.h:184 | certain |
| FProperty: PropertyFlags | `EPropertyFlags PropertyFlags` | 5.0:.../UnrealType.h:185 | certain |
| FProperty: RepIndex | `uint16 RepIndex` | 5.0:.../UnrealType.h:186 | certain |
| FProperty: Offset_Internal | `int32 Offset_Internal` (in-memory) | 5.0:.../UnrealType.h:192 | certain |
| FProperty: RepNotifyFunc | `FName RepNotifyFunc` | 5.0:.../UnrealType.h:195 | certain |
| FProperty: PropertyLinkNext | `FProperty* PropertyLinkNext` | 5.0:.../UnrealType.h:198 | certain |
| FProperty: NextRef | `FProperty* NextRef` | 5.0:.../UnrealType.h:200 | certain |
| FProperty: DestructorLinkNext | `FProperty* DestructorLinkNext` | 5.0:.../UnrealType.h:202 | certain |
| FProperty: PostConstructLinkNext | `FProperty* PostConstructLinkNext` | 5.0:.../UnrealType.h:204 | certain |
| FBoolProperty: FieldSize | `uint8 FieldSize` | 5.0:.../UnrealType.h:2016 | certain |
| FBoolProperty: ByteOffset | `uint8 ByteOffset` | 5.0:.../UnrealType.h:2018 | certain |
| FBoolProperty: ByteMask | `uint8 ByteMask` | 5.0:.../UnrealType.h:2020 | certain |
| FBoolProperty: FieldMask | `uint8 FieldMask` | 5.0:.../UnrealType.h:2022 | certain |
| FObjectPropertyBase: PropertyClass | `UClass* PropertyClass` | 5.0:.../UnrealType.h:2151 | certain |
| FObjectProperty | `class FObjectProperty : public TFObjectPropertyBase<UObject*>` | 5.0:.../UnrealType.h:2355 | certain |
| FClassProperty: MetaClass | `UClass* MetaClass` | 5.0:.../UnrealType.h:2616 | certain |
| FSoftObjectProperty | `class FSoftObjectProperty : public TFObjectPropertyBase<FSoftObjectPtr>` | 5.0:.../UnrealType.h:2537 | certain |
| FSoftClassProperty: MetaClass | `UClass* MetaClass` | 5.0:.../UnrealType.h:2725 | certain |
| FInterfaceProperty: InterfaceClass | `UClass* InterfaceClass` (super = TProperty<FScriptInterface,FProperty>) | 5.0:.../UnrealType.h:2796 | certain |
| FNameProperty | `class FNameProperty : public TProperty_WithEqualityAndSerializer<FName,FProperty>` (no extra members) | 5.0:.../UnrealType.h:2875 | certain |
| FStrProperty | `class FStrProperty : public TProperty_WithEqualityAndSerializer<FString,FProperty>` (no extra members) | 5.0:.../UnrealType.h:2919 | certain |
| FTextProperty | `class FTextProperty : public TProperty<FText,FProperty>` (no extra members) — separate file TextProperty.h | 5.0:.../UObject/TextProperty.h:12 | certain |
| FFieldPathProperty: PropertyClass | `FFieldClass* PropertyClass` — separate file FieldPathProperty.h | 5.0:.../UObject/FieldPathProperty.h:38 | certain |
| FArrayProperty: Inner | `FProperty* Inner` | 5.0:.../UnrealType.h:2979 | certain |
| FArrayProperty: ArrayFlags | `EArrayPropertyFlags ArrayFlags` | 5.0:.../UnrealType.h:2980 | certain |
| FMapProperty: KeyProp | `FProperty* KeyProp` | 5.0:.../UnrealType.h:3109 | certain |
| FMapProperty: ValueProp | `FProperty* ValueProp` | 5.0:.../UnrealType.h:3110 | certain |
| FMapProperty: MapLayout | `FScriptMapLayout MapLayout` | 5.0:.../UnrealType.h:3111 | certain |
| FMapProperty: MapFlags | `EMapPropertyFlags MapFlags` | 5.0:.../UnrealType.h:3112 | certain |
| FSetProperty: ElementProp | `FProperty* ElementProp` | 5.0:.../UnrealType.h:3255 | certain |
| FSetProperty: SetLayout | `FScriptSetLayout SetLayout` | 5.0:.../UnrealType.h:3256 | certain |
| FDelegateProperty: SignatureFunction | `UFunction* SignatureFunction` | 5.0:.../UnrealType.h:5166 | certain |
| FMulticastDelegateProperty: SignatureFunction | `UFunction* SignatureFunction` | 5.0:.../UnrealType.h:5228 | certain |
| FMulticastInlineDelegateProperty | `class FMulticastInlineDelegateProperty : public TProperty_MulticastDelegate<FMulticastScriptDelegate>` (no extra members) | 5.0:.../UnrealType.h:5335 | certain |
| FMulticastSparseDelegateProperty | `class FMulticastSparseDelegateProperty : public TProperty_MulticastDelegate<FSparseDelegate>` (no extra members) | 5.0:.../UnrealType.h:5376 | certain |
| FStructProperty: Struct | `UScriptStruct* Struct` | 5.0:.../UnrealType.h:5089 | certain |
| FNumericProperty | `class FNumericProperty : public FProperty` (no extra members) | 5.0:.../UnrealType.h:1290 | certain |
| FByteProperty | `class FByteProperty : public TProperty_Numeric<uint8>` | 5.0:.../UnrealType.h:1646 | certain |
| EPropertyFlags | `enum EPropertyFlags : uint64` (CPF_*, e.g. CPF_Net=0x20, CPF_RepNotify=0x100000000, CPF_AllFlags=0xFFFFFFFFFFFFFFFF) | 5.0:.../ObjectMacros.h:374 | certain |

### 4b. UStruct / UFunction / UClass
File: `Runtime/CoreUObject/Public/UObject/Class.h`

| fact | value | cite | conf |
|---|---|---|---|
| UStruct: SuperStruct | `UStruct* SuperStruct` | 5.0:.../Class.h:310 | certain |
| UStruct: Children | `UField* Children` | 5.0:.../Class.h:313 | certain |
| UStruct: ChildProperties | `FField* ChildProperties` (both Children and ChildProperties present) | 5.0:.../Class.h:316 | certain |
| UStruct: PropertiesSize | `int32 PropertiesSize` | 5.0:.../Class.h:319 | certain |
| UStruct: MinAlignment | `int32 MinAlignment` | 5.0:.../Class.h:321 | certain |
| UStruct: Script | `TArray<uint8> Script` | 5.0:.../Class.h:324 | certain |
| UStruct: PropertyLink | `FProperty* PropertyLink` | 5.0:.../Class.h:327 | certain |
| UStruct: RefLink | `FProperty* RefLink` | 5.0:.../Class.h:329 | certain |
| UStruct: DestructorLink | `FProperty* DestructorLink` | 5.0:.../Class.h:331 | certain |
| UStruct: PostConstructLink | `FProperty* PostConstructLink` | 5.0:.../Class.h:333 | certain |
| UFunction: FunctionFlags | `EFunctionFlags FunctionFlags` | 5.0:.../Class.h:1897 | certain |
| UFunction: NumParms | `uint8 NumParms` | 5.0:.../Class.h:1902 | certain |
| UFunction: ParmsSize | `uint16 ParmsSize` | 5.0:.../Class.h:1904 | certain |
| UFunction: ReturnValueOffset | `uint16 ReturnValueOffset` | 5.0:.../Class.h:1906 | certain |
| UFunction: RPCId | `uint16 RPCId` | 5.0:.../Class.h:1908 | certain |
| UFunction: RPCResponseId | `uint16 RPCResponseId` | 5.0:.../Class.h:1910 | certain |
| UFunction: FirstPropertyToInit | `FProperty* FirstPropertyToInit` | 5.0:.../Class.h:1913 | certain |
| UFunction: Func | `FNativeFuncPtr Func` (private) | 5.0:.../Class.h:1930 | certain |
| UFunction: RepIndex | NOT a member of UFunction in 5.0 (RepIndex lives on FProperty) | 5.0:.../Class.h | certain |
| UFunction::Invoke | `void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL)` | 5.0:.../Class.h:1960 | certain |
| UClass: ClassFlags | `EClassFlags ClassFlags` | 5.0:.../Class.h:2751 | certain |
| UClass: ClassCastFlags | `EClassCastFlags ClassCastFlags` | 5.0:.../Class.h:2754 | certain |
| UClass: ClassDefaultObject | `UObject* ClassDefaultObject` | 5.0:.../Class.h:2817 | certain |
| UClass: ClassConfigName | `FName ClassConfigName` | 5.0:.../Class.h:2780 | certain |
| UClass: NumReplicatedProperties | NOT a direct member; replication records are `TArray<FRepRecord> ClassReps` (:2783) | 5.0:.../Class.h:2783 | certain |
| UClass: ClassWithin | `UClass* ClassWithin` | 5.0:.../Class.h:2757 | certain |

### 5. UObjectArray
File: `Runtime/CoreUObject/Public/UObject/UObjectArray.h`

| fact | value | cite | conf |
|---|---|---|---|
| FChunkedFixedUObjectArray | class at :365 | 5.0:.../UObjectArray.h:365 | certain |
| NumElementsPerChunk | `enum { NumElementsPerChunk = 64 * 1024; }` (= 65536) | 5.0:.../UObjectArray.h:369 | certain |
| FChunkedFixedUObjectArray: Objects | `FUObjectItem** Objects` | 5.0:.../UObjectArray.h:373 | certain |
| FChunkedFixedUObjectArray: PreAllocatedObjects | `FUObjectItem* PreAllocatedObjects` | 5.0:.../UObjectArray.h:375 | certain |
| FChunkedFixedUObjectArray: MaxElements | `int32 MaxElements` | 5.0:.../UObjectArray.h:377 | certain |
| FChunkedFixedUObjectArray: NumElements | `int32 NumElements` | 5.0:.../UObjectArray.h:379 | certain |
| FChunkedFixedUObjectArray: MaxChunks | `int32 MaxChunks` | 5.0:.../UObjectArray.h:381 | certain |
| FChunkedFixedUObjectArray: NumChunks | `int32 NumChunks` | 5.0:.../UObjectArray.h:383 | certain |
| FUObjectItem: Object | `UObjectBase* Object` | 5.0:.../UObjectArray.h:29 | certain |
| FUObjectItem: Flags | `int32 Flags` | 5.0:.../UObjectArray.h:31 | certain |
| FUObjectItem: ClusterRootIndex | `int32 ClusterRootIndex` | 5.0:.../UObjectArray.h:33 | certain |
| FUObjectItem: SerialNumber | `int32 SerialNumber` | 5.0:.../UObjectArray.h:35 | certain |
| FUObjectItem: StatID | `mutable TStatId StatID` (`#if STATS || ENABLE_STATNAMEDEVENTS_UOBJECT`) | 5.0:.../UObjectArray.h:39 | certain |
| FUObjectItem: StatIDStringStorage | `mutable PROFILER_CHAR* StatIDStringStorage` (`#if ENABLE_STATNAMEDEVENTS_UOBJECT`) | 5.0:.../UObjectArray.h:42 | certain |
| FUObjectArray: ObjFirstGCIndex | `int32 ObjFirstGCIndex` (private) | 5.0:.../UObjectArray.h:1076 | certain |
| FUObjectArray: ObjLastNonGCIndex | `int32 ObjLastNonGCIndex` (private) | 5.0:.../UObjectArray.h:1078 | certain |
| FUObjectArray: MaxObjectsNotConsideredByGC | `int32 MaxObjectsNotConsideredByGC` (private) | 5.0:.../UObjectArray.h:1080 | certain |
| FUObjectArray: OpenForDisregardForGC | `bool OpenForDisregardForGC` (private) | 5.0:.../UObjectArray.h:1083 | certain |
| FUObjectArray: ObjObjects | `TUObjectArray ObjObjects` (TUObjectArray = FChunkedFixedUObjectArray) | 5.0:.../UObjectArray.h:1071,1085 | certain |
| FUObjectArray: ObjObjectsCritical | `mutable FCriticalSection ObjObjectsCritical` | 5.0:.../UObjectArray.h:1087 | certain |
| GUObjectArray declaration | `extern COREUOBJECT_API FUObjectArray GUObjectArray;` | 5.0:.../UObjectArray.h:1227 | certain |
| IndexToObject | `FORCEINLINE FUObjectItem* IndexToObject(int32 Index)` | 5.0:.../UObjectArray.h:716 | certain |

### 6. Names
File: `Runtime/Core/Public/UObject/NameTypes.h`; pool impl in `Runtime/Core/Private/UObject/UnrealNames.cpp`

| fact | value | cite | conf |
|---|---|---|---|
| WITH_CASE_PRESERVING_NAME default | `#ifndef WITH_CASE_PRESERVING_NAME #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_DATA #endif` → 0 in shipping | 5.0:.../NameTypes.h:30 | certain |
| FNameEntryHeader: bIsWide | `uint16 bIsWide : 1` | 5.0:.../NameTypes.h:167 | certain |
| FNameEntryHeader: Len (case-preserving) | `uint16 Len : 15` (`#if WITH_CASE_PRESERVING_NAME`) | 5.0:.../NameTypes.h:169 | certain |
| FNameEntryHeader: LowercaseProbeHash (else) | `uint16 LowercaseProbeHash : 5` + `uint16 Len : 10` (`#else`) | 5.0:.../NameTypes.h:172-173 | certain |
| FNameEntry: Header | `FNameEntryHeader Header` | 5.0:.../NameTypes.h:186 | certain |
| FNameEntry: ComparisonId | `FNameEntryId ComparisonId` (`#if WITH_CASE_PRESERVING_NAME`) | 5.0:.../NameTypes.h:184 | certain |
| FName: ComparisonIndex | `FNameEntryId ComparisonIndex` | 5.0:.../NameTypes.h:922 | certain |
| FName: DisplayIndex | `FNameEntryId DisplayIndex` (`#if WITH_CASE_PRESERVING_NAME`) | 5.0:.../NameTypes.h:925 | certain |
| FName: Number | `uint32 Number` | 5.0:.../NameTypes.h:928 | certain |
| FName members (shipping) | WITH_CASE_PRESERVING_NAME=0 → FName stores ComparisonIndex + Number only (2 members, 8 bytes); DisplayIndex ABSENT | 5.0:.../NameTypes.h:30,922-928 | derived |
| FName pool: FNamePoolShards | `FNamePoolShards = 1 << FNamePoolShardBits` = 1024 (`FNamePoolShardBits=10`) | 5.0:.../UnrealNames.cpp:462-467 | certain |
| FNameEntryAllocator: Stride | `enum { Stride = alignof(FNameEntry); }` | 5.0:.../UnrealNames.cpp:277 | certain |
| FNameEntryAllocator: BlockSizeBytes | `enum { BlockSizeBytes = Stride * FNameBlockOffsets; }` | 5.0:.../UnrealNames.cpp:278 | certain |
| FNameBlockOffsets | `static constexpr uint32 FNameBlockOffsetBits = 16; FNameBlockOffsets = 1 << 16` (= 65536 entries/block) | 5.0:.../UnrealNames.cpp:181-183 | certain |
| FNAME_BLOCK_ALIGNMENT | `FPlatformMemory::GetConstants().PageSize` | 5.0:.../UnrealNames.cpp:42 | certain |
| FName entry storage | AnsiName[NAME_SIZE] / WideName[NAME_SIZE] union, NAME_SIZE=1024 | 5.0:.../NameTypes.h:36,189-191 | certain |
| AppendString / ToString | `void AppendString(FString&) const`, `FString ToString() const`, `void ToString(FString&) const` | 5.0:.../NameTypes.h:502,556,463 | certain |

### 7. Script
File: `Runtime/CoreUObject/Public/UObject/Stack.h`; `CoreNative.h`; `ScriptCore.cpp`; `Class.cpp`

| fact | value | cite | conf |
|---|---|---|---|
| FFrame: Node | `UFunction* Node` | 5.0:.../Stack.h:90 | certain |
| FFrame: Object | `UObject* Object` | 5.0:.../Stack.h:91 | certain |
| FFrame: Code | `uint8* Code` | 5.0:.../Stack.h:92 | certain |
| FFrame: Locals | `uint8* Locals` | 5.0:.../Stack.h:93 | certain |
| FFrame: MostRecentProperty | `FProperty* MostRecentProperty` | 5.0:.../Stack.h:95 | certain |
| FFrame: MostRecentPropertyAddress | `uint8* MostRecentPropertyAddress` | 5.0:.../Stack.h:96 | certain |
| FFrame: FlowStack | `FlowStackType FlowStack` (`TArray<CodeSkipSizeType,TInlineAllocator<8>>`) | 5.0:.../Stack.h:70,99 | certain |
| FFrame: PreviousFrame | `FFrame* PreviousFrame` | 5.0:.../Stack.h:102 | certain |
| FFrame: OutParms | `FOutParmRec* OutParms` | 5.0:.../Stack.h:105 | certain |
| FFrame: PropertyChainForCompiledIn | `FField* PropertyChainForCompiledIn` | 5.0:.../Stack.h:108 | certain |
| FFrame: CurrentNativeFunction | `UFunction* CurrentNativeFunction` | 5.0:.../Stack.h:111 | certain |
| FFrame: bArrayContextFailed | `bool bArrayContextFailed` | 5.0:.../Stack.h:113 | certain |
| FFrame: DepthCounter | `uint8 DepthCounter` (`#if PER_FUNCTION_SCRIPT_STATS`) | 5.0:.../Stack.h:117 | certain |
| FNativeFuncPtr typedef | `typedef void (*FNativeFuncPtr)(UObject* Context, FFrame& TheStack, RESULT_DECL);` | 5.0:.../CoreNative.h:16 | certain |
| GNatives | `COREUOBJECT_API FNativeFuncPtr GNatives[EX_Max];` | 5.0:.../ScriptCore.cpp:88 | certain |
| exec macros | `EX_*` enum (e.g. EX_PushExecutionFlow=0x4C) in Script.h | 5.0:.../Script.h:242 | certain |
| UObject::ProcessEvent | `void UObject::ProcessEvent(UFunction* Function, void* Parms)` | 5.0:.../ScriptCore.cpp:1837 | certain |
| UFunction::Invoke | `void UFunction::Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL)` | 5.0:.../Class.cpp:5901 | certain |

### 8. Pointers
File: `Runtime/CoreUObject/Public/UObject/ObjectPtr.h`, `WeakObjectPtr.h`, `LazyObjectPtr.h`, `PersistentObjectPtr.h`, `SoftObjectPath.h`, `SoftObjectPtr.h`, `Templates/SubclassOf.h`, `UObject/ScriptInterface.h`

| fact | value | cite | conf |
|---|---|---|---|
| FObjectPtr: Handle | `mutable FObjectHandle Handle` (private) | 5.0:.../ObjectPtr.h:164 | certain |
| FWeakObjectPtr: ObjectIndex | `int32 ObjectIndex` | 5.0:.../WeakObjectPtr.h:254 | certain |
| FWeakObjectPtr: ObjectSerialNumber | `int32 ObjectSerialNumber` | 5.0:.../WeakObjectPtr.h:255 | certain |
| TWeakObjectPtr<T> | template wrapper over FWeakObjectPtr | 5.0:.../WeakObjectPtr.h | certain |
| FLazyObjectPtr | `struct FLazyObjectPtr : public TPersistentObjectPtr<FUniqueObjectGuid>` | 5.0:.../LazyObjectPtr.h:127 | certain |
| TLazyObjectPtr<T> | `template<class T=UObject> struct TLazyObjectPtr : private FLazyObjectPtr` | 5.0:.../LazyObjectPtr.h:172 | certain |
| TPersistentObjectPtr: ObjectID | `TObjectID ObjectID` | 5.0:.../PersistentObjectPtr.h:249 | certain |
| TPersistentObjectPtr: WeakPtr | `mutable FWeakObjectPtr WeakPtr` | 5.0:.../PersistentObjectPtr.h:245 | certain |
| TPersistentObjectPtr: TagAtLastTest | `mutable int32 TagAtLastTest` | 5.0:.../PersistentObjectPtr.h:247 | certain |
| FSoftObjectPath: AssetPathName | `FName AssetPathName` (NOT FTopLevelAssetPath in 5.0) | 5.0:.../SoftObjectPath.h:252 | certain |
| FSoftObjectPath: SubPathString | `FString SubPathString` | 5.0:.../SoftObjectPath.h:255 | certain |
| FSoftObjectPtr | `struct FSoftObjectPtr : public TPersistentObjectPtr<FSoftObjectPath>` | 5.0:.../SoftObjectPtr.h:22 | certain |
| TSoftObjectPtr<T> | template (constructor takes FSoftObjectPath) | 5.0:.../SoftObjectPtr.h:150 | certain |
| TSubclassOf<T>: Class | `TClassType* Class` (private) | 5.0:.../Templates/SubclassOf.h:161 | certain |
| TScriptInterface<T> | `template<typename InterfaceType> class TScriptInterface : public FScriptInterface` | 5.0:.../ScriptInterface.h:134 | certain |
| FScriptInterface: ObjectPointer | `UObject* ObjectPointer` | 5.0:.../ScriptInterface.h:25 | certain |
| FScriptInterface: InterfacePointer | `void* InterfacePointer` | 5.0:.../ScriptInterface.h:30 | certain |
| FObjectHandle | handle type used by FObjectPtr/TObjectPtr (ObjectPtr.h) | 5.0:.../ObjectPtr.h | certain |

### 9. Enum tables (name = hex)
File: `Runtime/CoreUObject/Public/UObject/ObjectMacros.h`, `Script.h`

| fact | value | cite | conf |
|---|---|---|---|
| EClassCastFlags | `enum` (CASTCLASS_* : uint64, e.g. CASTCLASS_None=0x0, CASTCLASS_UField=0x1, ..., CASTCLASS_AllFlags=0xFFFFFFFFFFFFFFFF) | 5.0:.../ObjectMacros.h:304 | certain |
| EClassCastFlags location | ObjectMacros.h (CASTCLASS enum) | 5.0:.../ObjectMacros.h:304 | certain |
| EPropertyFlags | `enum EPropertyFlags : uint64` (CPF_*; CPF_AllFlags=0xFFFFFFFFFFFFFFFF) | 5.0:.../ObjectMacros.h:374 | certain |
| EObjectFlags | `enum EObjectFlags` (RF_*; RF_AllFlags=0xffffffff; RF_PendingKill=0x20000000 deprecated, RF_Garbage=0x40000000 deprecated) | 5.0:.../ObjectMacros.h:487 | certain |
| EInternalObjectFlags | `enum class EInternalObjectFlags : int32` (None=0, Garbage=1<<21, PendingKill=1<<29 deprecated, RootSet=1<<30, ...) | 5.0:.../ObjectMacros.h:559 | certain |
| EFunctionFlags | `enum EFunctionFlags : uint32` (FUNC_Net=0x40, FUNC_Native=0x400, FUNC_Event=0x800, FUNC_NetMulticast=0x4000, FUNC_NetValidate=0x80000000) | 5.0:.../Script.h:105 | certain |
| EClassFlags | `enum EClassFlags` (CLASS_Abstract=0x1, CLASS_Native=0x80, CLASS_NoExport=0x100) | 5.0:.../ObjectMacros.h:174 | certain |

### 10. Containers / math

| fact | value | cite | conf |
|---|---|---|---|
| TArray: Data | `FData* Data` (TBasicArray) | 5.0:.../Containers/BasicArray.h:169 | certain |
| TArray: FData::Num | `int32 Num` | 5.0:.../Containers/BasicArray.h:164 | certain |
| TArray: FData::Max | `int32 Max` | 5.0:.../Containers/BasicArray.h:165 | certain |
| TSparseArray: Data | inherited from TArray | 5.0:.../Containers/SparseArray.h | certain |
| TSparseArray: AllocationFlags | `AllocationBitArrayType AllocationFlags` | 5.0:.../Containers/SparseArray.h:1127 | certain |
| TSparseArray: FirstFreeIndex | `int32 FirstFreeIndex` | 5.0:.../Containers/SparseArray.h:1130 | certain |
| TSparseArray: NumFreeIndices | `int32 NumFreeIndices` | 5.0:.../Containers/SparseArray.h:1133 | certain |
| TSetElement | `TSetElementBase` holds `mutable FSetElementId HashNextId`; element stored as `Value` | 5.0:.../Containers/Set.h:173-192,227 | certain |
| FString | `TArray<TCHAR>` | 5.0:.../Containers/UnrealString.h | estimate |
| FText: TextData | `TSharedRef<ITextData, ESPMode::ThreadSafe> TextData` | 5.0:.../Internationalization/Text.h:760 | certain |
| FText: Flags | `uint32 Flags` | 5.0:.../Internationalization/Text.h:763 | certain |
| FGuid | `struct FGuid` with `uint32 A,B,C,D` | 5.0:.../Misc/Guid.h:91,371-380 | certain |
| FVector | `double` components — `UE_DECLARE_LWC_TYPE(Vector, 3)` → `UE::Math::TVector3<double>` | 5.0:.../Math/Vector.h:2478; LargeWorldCoordinates.h:17 | certain |
| FRotator | `double` components — `UE_DECLARE_LWC_TYPE(Rotator, 3)` → `TRotator<double>` | 5.0:.../Math/Rotator.h:855 | certain |
| FColor | `union { struct{ uint8 B,G,R,A; }; uint32 AlignmentDummy; }` (little-endian MSVC) | 5.0:.../Math/Color.h:436 | certain |
| FLinearColor | `float R,G,B,A` | 5.0:.../Math/Color.h:34-37 | certain |
| FMalloc virtuals | Malloc(:86), TryMalloc(:92), Realloc(:97), TryRealloc(:104), Free(:109), QuantizeSize(:117), GetAllocationSize(:129), Trim(:137), SetupTLSCachesOnCurrentThread(:144) | 5.0:.../HAL/MemoryBase.h:78-147 | certain |
| GMalloc | `extern class FMalloc* GMalloc;` | 5.0:.../HAL/MemoryBase.h:28 | certain |
| FMemory wrappers | FMemory::Malloc/Free/Realloc inline wrappers dispatching to GMalloc | 5.0:.../HAL/MemoryBase.h | estimate |
| Large World Coordinates | 5.0 introduced LWC: FVector/FRotator double via `UE_DECLARE_LWC_TYPE`; component type alias `FLargeWorldCoordinatesReal` double | 5.0:.../Misc/LargeWorldCoordinates.h; NoExportTypes.h:481 | certain |

## 5.1 (deltas vs 5.0)
Engine root: `...\UnrealEngine-5.1\UnrealEngine-5.1\Engine`. Items verified identical to 5.0 are noted; unverified items marked UNKNOWN.

| fact | value | cite | conf |
|---|---|---|---|
| FVector double (LWC) | Unchanged: `UE_DECLARE_LWC_TYPE(Vector, 3)` → `TVector3<double>`; LargeWorldCoordinates.h identical to 5.0 | 5.1:.../Misc/LargeWorldCoordinates.h:17 | certain |
| FRotator double | Unchanged: `UE_DECLARE_LWC_TYPE(Rotator, 3)` → double | 5.1:.../Math/Rotator.h (LWC macro present) | estimate |
| UObjectBase members/order | Unchanged: ObjectFlags, InternalIndex, ClassPrivate, NamePrivate, OuterPrivate; virtuals ~UObjectBase, RegisterDependencies, DeferredRegister (line shifts only) | 5.1:.../UObjectBase.h:232-244,75,92,102 | certain |
| UE_WITH_OBJECT_HANDLE_LATE_RESOLVE | Unchanged: `#define UE_WITH_OBJECT_HANDLE_LATE_RESOLVE WITH_EDITORONLY_DATA` in ObjectHandle.h | 5.1:.../ObjectHandle.h | estimate |
| UObject::GetWorld | Unchanged: `#if WITH_ENGINE`, `virtual class UWorld* GetWorld() const` (line 696 vs 5.0 :641) | 5.1:.../Object.h:691-696 | certain |
| FName: UE_FNAME_OUTLINE_NUMBER | NEW macro (default 0): `#ifndef UE_FNAME_OUTLINE_NUMBER #define UE_FNAME_OUTLINE_NUMBER 0`. When set, `Number` not directly stored (compile error); FScriptName/FMemoryImageName refactored | 5.1:.../NameTypes.h:36-38,455-460 | certain |
| FName members | ComparisonIndex, Number(=NAME_NO_NUMBER_INTERNAL), DisplayIndex[WITH_CASE_PRESERVING_NAME]; same shipping layout as 5.0 (ComparisonIndex+Number) | 5.1:.../NameTypes.h:1098-1108 | certain |
| EFindName on Number ctors | Deprecated in 5.1 (`UE_DEPRECATED(5.1, "EFindName has been removed...")`) | 5.1:.../NameTypes.h:920-971 | certain |
| FField/FProperty family | UNKNOWN (not re-verified against 5.1 UnrealType.h/Field.h) | — | unknown |
| UStruct/UFunction/UClass | UNKNOWN (not re-verified against 5.1 Class.h) | — | unknown |
| UObjectArray | UNKNOWN (not re-verified against 5.1 UObjectArray.h) | — | unknown |
| Pointers (FObjectPtr/FWeakObjectPtr/FLazyObjectPtr/TSubclassOf/TScriptInterface/FSoftObjectPath) | UNKNOWN (not re-verified against 5.1) | — | unknown |
| Enum tables | UNKNOWN (not re-verified against 5.1 ObjectMacros.h/Script.h) | — | unknown |
| Containers/math | UNKNOWN (not re-verified against 5.1) | — | unknown |

Sections completed (5.0): 1-10 complete. Sections UNKNOWN (5.1): all except the deltas listed above.
