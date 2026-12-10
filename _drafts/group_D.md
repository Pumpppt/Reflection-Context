# GROUP D EXTRACT (4.26)
## 4.26
Engine root: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.26\UnrealEngine-4.26\Engine
Config: Win64 Shipping (UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0). Pointers: 8 bytes.
Cite format: 4.26:<path-relative-to-Engine>:<line>. Conf: certain = read from source; derived = computed from source; unknown = not located.

### 1. UObjectBase
File: Runtime/CoreUObject/Public/UObject/UObjectBase.h
UObjectBase declaration (class UObjectBase : no base), no new virtuals besides dtor; members (protected/private, declaration order):

| fact | value | cite | conf |
|---|---|---|---|
| Base vptr | 8 bytes (Win64) | derived | certain |
| Member 1: ObjectFlags | EObjectFlags (4 bytes) | UObjectBase.h:214 | certain |
| Member 2: InternalIndex | int32 (4 bytes) | UObjectBase.h:217 | certain |
| Member 3: ClassPrivate | UClass* (8 bytes) | UObjectBase.h:220 | certain |
| Member 4: NamePrivate | FName (8 bytes shipping) | UObjectBase.h:223 | certain |
| Member 5: OuterPrivate | UObject* (8 bytes) | UObjectBase.h:226 | certain |
| Approx. sizeof | 40 bytes incl. vptr | derived | estimate |
| Virtual 1 | virtual ~UObjectBase() | UObjectBase.h:60 | certain |
| Virtual 2 | virtual void RegisterDependencies() (empty inline) | UObjectBase.h:77 | certain |
| Virtual 3 | virtual void DeferredRegister(UClass*, const TCHAR*, const TCHAR*) | UObjectBase.h:87 | certain |
| Note | No data members added by UObjectBaseUtility; all state via GUObjectArray.IndexToObject(InternalIndex) | UObjectBaseUtility.h:39-706 | certain |

UObjectBaseUtility virtuals (public unless noted):
| fact | value | cite | conf |
|---|---|---|---|
| Virtual 1 | virtual bool CanBeClusterRoot() const { return false; } | UObjectBaseUtility.h:338 | certain |
| Virtual 2 | virtual bool CanBeInCluster() const | UObjectBaseUtility.h:348 | certain |
| Virtual 3 | virtual void CreateCluster() | UObjectBaseUtility.h:353 | certain |
| Virtual 4 | virtual void OnClusterMarkedAsPendingKill() {} | UObjectBaseUtility.h:358 | certain |
| Members | none declared | UObjectBaseUtility.h | certain |

### 2. (merged into 1 above — see table)

### 3. UObject (Object.h) — full virtual order
File: Runtime/CoreUObject/Public/UObject/Object.h (class UObject : public UObjectBaseUtility; UObject adds NO member variables of its own)

Inherited virtuals (from UObjectBase/UObjectBaseUtility): ~UObjectBase (UObjectBase.h:60), RegisterDependencies (UObjectBase.h:77), DeferredRegister (UObjectBase.h:87), CanBeClusterRoot (UObjectBaseUtility.h:338), CanBeInCluster (UObjectBaseUtility.h:348), CreateCluster (UObjectBaseUtility.h:353), OnClusterMarkedAsPendingKill (UObjectBaseUtility.h:358).

UObject-declared virtuals in declaration order:

| # | fact | value | cite | conf | shipping? |
|---|---|---|---|---|---|
| 1 | virtual | FString GetDetailedInfoInternal() const | Object.h:186 | certain | yes |
| 2 | virtual | void PostInitProperties() | Object.h:193 | certain | yes |
| 3 | virtual | void PostCDOContruct() {} | Object.h:199 | certain | yes |
| 4 | virtual | bool PreSaveRoot(const TCHAR* Filename) {return false;} | Object.h:210 | certain | yes |
| 5 | virtual | void PostSaveRoot(bool bCleanupIsRequired) {} | Object.h:221 | certain | yes |
| 6 | virtual | void PreSave(const ITargetPlatform* TargetPlatform) | Object.h:229 | certain | yes |
| 7 | virtual | bool Modify(bool bAlwaysMarkDirty=true) | Object.h:241 | certain | NO — WITH_EDITOR; shipping: FORCEINLINE bool Modify() {return false;} (Object.h:246) |
| 8 | virtual | void LoadedFromAnotherClass(const FName& OldClassName) {} | Object.h:253 | certain | NO — WITH_EDITOR |
| 9 | virtual | bool IsReadyForAsyncPostLoad() const {return true;} | Object.h:259 | certain | yes |
| 10 | virtual | void PostLoad() | Object.h:265 | certain | yes |
| 11 | virtual | void PostLoadSubobjects(FObjectInstancingGraph* OuterInstanceGraph) | Object.h:274 | certain | yes |
| 12 | virtual | void BeginDestroy() | Object.h:280 | certain | yes |
| 13 | virtual | bool IsReadyForFinishDestroy() {return true;} | Object.h:287 | certain | yes |
| 14 | virtual | void PostLinkerChange() {} | Object.h:293 | certain | NO — WITH_EDITOR |
| 15 | virtual | void FinishDestroy() | Object.h:301 | certain | yes |
| 16 | virtual | void Serialize(FArchive& Ar) | Object.h:307 | certain | yes |
| 17 | virtual | void Serialize(FStructuredArchive::FRecord Record) | Object.h:308 | certain | yes |
| 18 | virtual | void ShutdownAfterError() {} | Object.h:311 | certain | yes |
| 19 | virtual | void PostInterpChange(FProperty* PropertyThatChanged) {} | Object.h:318 | certain | yes |
| 20 | virtual | void PreEditChange(FProperty* PropertyAboutToChange) | Object.h:326 | certain | NO — WITH_EDITOR |
| 21 | virtual | void PreEditChange(FEditPropertyChain& PropertyAboutToChange) | Object.h:334 | certain | NO — WITH_EDITOR |
| 22 | virtual | bool CanEditChange(const FProperty* InProperty) const | Object.h:345 | certain | NO — WITH_EDITOR |
| 23 | virtual | void PostEditChangeProperty(FPropertyChangedEvent& PropertyChangedEvent) | Object.h:357 | certain | NO — WITH_EDITOR |
| 24 | virtual | void PostEditChangeChainProperty(FPropertyChangedChainEvent& PropertyChangedEvent) | Object.h:363 | certain | NO — WITH_EDITOR |
| 25 | virtual | void PreEditUndo() | Object.h:366 | certain | NO — WITH_EDITOR |
| 26 | virtual | void PostEditUndo() | Object.h:369 | certain | NO — WITH_EDITOR |
| 27 | virtual | void PostEditUndo(TSharedPtr<ITransactionObjectAnnotation>) | Object.h:372 | certain | NO — WITH_EDITOR |
| 28 | virtual | void PostTransacted(const FTransactionObjectEvent&) | Object.h:379 | certain | NO — WITH_EDITOR |
| 29 | virtual (protected) | TSharedPtr<ITransactionObjectAnnotation> FactoryTransactionAnnotation(...) const {return nullptr;} | Object.h:390 | certain | NO — WITH_EDITOR |
| 30 | virtual (private) | bool IsSelectedInEditor() const | Object.h:399 | certain | NO — WITH_EDITOR |
| 31 | virtual | void PostRename(UObject* OldOuter, const FName OldName) {} | Object.h:405 | certain | yes |
| 32 | virtual | void PreDuplicate(FObjectDuplicationParameters& DupParams) {} | Object.h:414 | certain | yes |
| 33 | virtual | void PostDuplicate(bool bDuplicateForPIE) {} | Object.h:420 | certain | yes |
| 34 | virtual | void PostDuplicate(EDuplicateMode::Type DuplicateMode) | Object.h:421 | certain | yes |
| 35 | virtual | bool NeedsLoadForClient() const | Object.h:432 | certain | yes |
| 36 | virtual | bool NeedsLoadForServer() const | Object.h:440 | certain | yes |
| 37 | virtual | bool NeedsLoadForTargetPlatform(const ITargetPlatform* TargetPlatform) const | Object.h:448 | certain | yes |
| 38 | virtual | bool NeedsLoadForEditorGame() const {return false;} | Object.h:456 | certain | yes |
| 39 | virtual | bool IsEditorOnly() const {return false;} | Object.h:466 | certain | yes |
| 40 | virtual | bool IsPostLoadThreadSafe() const {return false;} | Object.h:476 | certain | yes |
| 41 | virtual | bool IsDestructionThreadSafe() const | Object.h:486 | certain | yes |
| 42 | virtual | void GetPreloadDependencies(TArray<UObject*>& OutDeps) | Object.h:493 | certain | yes |
| 43 | virtual | void GetPrestreamPackages(TArray<UObject*>& OutPrestream) {} | Object.h:500 | certain | yes |
| 44 | virtual | bool Rename(const TCHAR* NewName=nullptr, UObject* NewOuter=nullptr, ERenameFlags Flags=REN_None) | Object.h:562 | certain | yes |
| 45 | virtual | FString GetDesc() {return TEXT("");} | Object.h:565 | certain | yes |
| 46 | virtual | UScriptStruct* GetSparseClassDataStruct() const | Object.h:568 | certain | yes |
| 47 | virtual | void MoveDataToSparseClassDataStruct() const {} | Object.h:571 | certain | NO — WITH_EDITOR |
| 48 | virtual | class UWorld* GetWorld() const | Object.h:579 | certain | NO — WITH_ENGINE (Object.h:574-586 block; GetWorldChecked/ImplementsGetWorld same block) |
| 49 | virtual | bool GetNativePropertyValues(TMap<FString,FString>&, uint32=0) const {return false;} | Object.h:600 | certain | yes |
| 50 | virtual | void GetResourceSizeEx(FResourceSizeEx&) | Object.h:611 | certain | yes |
| 51 | virtual | FName GetExporterName(void) {return FName(TEXT(""));} | Object.h:631 | certain | yes |
| 52 | virtual | FRestoreForUObjectOverwrite* GetRestoreForUObjectOverwrite() {return NULL;} | Object.h:658 | certain | yes |
| 53 | virtual | bool AreNativePropertiesIdenticalTo(UObject* Other) const {return true;} | Object.h:670 | certain | yes |
| 54 | virtual | void GetAssetRegistryTags(TArray<FAssetRegistryTag>& OutTags) const | Object.h:742 | certain | yes |
| 55 | virtual | void GetAssetRegistryTagMetadata(TMap<FName,FAssetRegistryTagMetadata>&) const | Object.h:788 | certain | NO — WITH_EDITOR (Object.h:747-793) |
| 56 | virtual | bool IsAsset() const | Object.h:796 | certain | yes |
| 57 | virtual | FPrimaryAssetId GetPrimaryAssetId() const | Object.h:803 | certain | yes |
| 58 | virtual | bool IsLocalizedResource() const | Object.h:806 | certain | yes |
| 59 | virtual | bool IsSafeForRootSet() const | Object.h:809 | certain | yes |
| 60 | virtual | void TagSubobjects(EObjectFlags NewFlags) | Object.h:816 | certain | yes |
| 61 | virtual | void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const | Object.h:819 | certain | yes |
| 62 | virtual | bool IsNameStableForNetworking() const | Object.h:822 | certain | yes |
| 63 | virtual | bool IsFullNameStableForNetworking() const | Object.h:825 | certain | yes |
| 64 | virtual | bool IsSupportedForNetworking() const | Object.h:828 | certain | yes |
| 65 | virtual | void GetSubobjectsWithStableNamesForNetworking(TArray<UObject*>& ObjList) {} | Object.h:831 | certain | yes |
| 66 | virtual | void PreNetReceive() | Object.h:834 | certain | yes |
| 67 | virtual | void PostNetReceive() | Object.h:837 | certain | yes |
| 68 | virtual | void PostRepNotifies() {} | Object.h:840 | certain | yes |
| 69 | virtual | void PreDestroyFromReplication() | Object.h:843 | certain | yes |
| 70 | virtual | EDataValidationResult IsDataValid(TArray<FText>& ValidationErrors) | Object.h:849 | certain | NO — WITH_EDITOR |
| 71 | virtual | void BeginCacheForCookedPlatformData(const ITargetPlatform*) {} | Object.h:946 | certain | NO — WITH_EDITOR |
| 72 | virtual | bool IsCachedCookedPlatformDataLoaded(const ITargetPlatform*) {return true;} | Object.h:953 | certain | NO — WITH_EDITOR |
| 73 | virtual | void WillNeverCacheCookedPlatformDataAgain() {} | Object.h:958 | certain | NO — WITH_EDITOR |
| 74 | virtual | void ClearCachedCookedPlatformData(const ITargetPlatform*) {} | Object.h:965 | certain | NO — WITH_EDITOR |
| 75 | virtual | void ClearAllCachedCookedPlatformData() {} | Object.h:972 | certain | NO — WITH_EDITOR |
| 76 | virtual (deprecated 4.23) | void CookAdditionalFiles(const TCHAR*, const ITargetPlatform*) {} | Object.h:982 | certain | NO — WITH_EDITOR |
| 77 | virtual (private) | void CookAdditionalFilesOverride(...) | Object.h:1009 | certain | NO — WITH_EDITOR |
| 78 | virtual | void BuildSubobjectMapping(UObject*, TMap<UObject*,UObject*>&) const | Object.h:1036 | certain | yes |
| 79 | virtual | const TCHAR* GetConfigOverridePlatform() const {return nullptr;} | Object.h:1110 | certain | yes |
| 80 | virtual | void OverridePerObjectConfigSection(FString& SectionName) {} | Object.h:1117 | certain | yes |
| 81 | virtual (protected) | bool CheckDefaultSubobjectsInternal() const | Object.h:1483 | certain | yes |
| 82 | virtual | void ProcessEvent(UFunction* Function, void* Parms) | Object.h:1202 | certain | yes |
| 83 | virtual | int32 GetFunctionCallspace(UFunction*, FFrame*) {return FunctionCallspace::Local;} | Object.h:1212 | certain | yes |
| 84 | virtual | bool CallRemoteFunction(UFunction*, void*, FOutParmRec*, FFrame*) {return false;} | Object.h:1224 | certain | yes |
| 85 | virtual | bool ProcessConsoleExec(const TCHAR*, FOutputDevice&, UObject* Executor) | Object.h:1245 | certain | yes |
| 86 | virtual | UClass* RegenerateClass(UClass*, UObject* PreviousCDO) {return NULL;} | Object.h:1261 | certain | yes |
| 87 | virtual | void MarkAsEditorOnlySubobject() {} | Object.h:1274 | certain | yes |
| 88 | virtual | void ValidateGeneratedRepEnums(const TArray<FRepRecord>&) const {} | Object.h:1505 | certain | yes |
| 89 | virtual (private) | void SetNetPushIdDynamic(const int32) {check(false);} | Object.h:1510 | certain | yes |
| 90 | virtual | int32 GetNetPushIdDynamic() const {return INDEX_NONE;} | Object.h:1520 | certain | yes |

Shipping-excluded virtuals: all WITH_EDITOR ones (Modify, LoadedFromAnotherClass, PostLinkerChange, PreEditChange x2, CanEditChange, PostEditChangeProperty, PostEditChangeChainProperty, PreEditUndo, PostEditUndo x2, PostTransacted, FactoryTransactionAnnotation, IsSelectedInEditor, MoveDataToSparseClassDataStruct, GetAssetRegistryTagMetadata, IsDataValid, BeginCacheForCookedPlatformData/IsCached/WillNever/Clear/ClearAll/CookAdditionalFiles/CookAdditionalFilesOverride). WITH_ENGINE-excluded in shipping game builds without engine: GetWorld, GetWorldChecked, ImplementsGetWorld (Object.h:574-586). GetWorld implementation: ScriptCore.cpp — UObject::ProcessEvent at ScriptCore.cpp:1822.

### 4. UField/UStruct/UClass/UFunction/UScriptStruct/UEnum/UPackage (Class.h, Package.h)

UField (Class.h:64-256): public UObject; single member:
| fact | value | cite | conf |
|---|---|---|---|
| Member | UField* Next (next field in linked list) | Class.h:72 | certain |
| Virtuals | Serialize, PostLoad, NeedsLoadForClient, NeedsLoadForServer, AddCppProperty, Bind | Class.h:78-85 | certain |
| Editor-only virtuals | GetAssociatedFField/SetAssociatedFField (WITH_EDITORONLY_DATA) | Class.h:250-254 | certain |

UStruct (Class.h:292-608): public UField [, private FStructBaseChain if USTRUCT_FAST_ISCHILDOF_IMPL==USTRUCT_ISCHILDOF_STRUCTARRAY]. Members declaration order:

| fact | value | cite | conf |
|---|---|---|---|
| Member 1 | UStruct* SuperStruct | Class.h:304 | certain |
| Member 2 | UField* Children | Class.h:307 | certain |
| Member 3 | FField* ChildProperties | Class.h:310 | certain |
| Member 4 | int32 PropertiesSize | Class.h:313 | certain |
| Member 5 | int32 MinAlignment | Class.h:315 | certain |
| Member 6 | TArray<uint8> Script (by value, not pointer) | Class.h:318 | certain |
| Member 7 | FProperty* PropertyLink | Class.h:321 | certain |
| Member 8 | FProperty* RefLink | Class.h:323 | certain |
| Member 9 | FProperty* DestructorLink | Class.h:325 | certain |
| Member 10 | FProperty* PostConstructLink | Class.h:327 | certain |
| Member 11 | TArray<UObject*> ScriptAndPropertyObjectReferences | Class.h:330 | certain |
| Member 12 | FUnresolvedScriptPropertiesArray* UnresolvedScriptProperties | Class.h:334 | certain |
| Member 13 | TArray<UPropertyWrapper*> PropertyWrappers | Class.h:338 | certain | NO — WITH_EDITORONLY_DATA |
| Member 14 | int32 FieldPathSerialNumber | Class.h:340 | certain | NO — WITH_EDITORONLY_DATA |
| Member 15 | const FUnversionedStructSchema* UnversionedSchema = nullptr | Class.h:344 | certain |
| Note | No FieldSize member; no ScriptObjectReferences member (named ScriptAndPropertyObjectReferences) | Class.h:304-344 | certain |
| ChildProperties existence | PRESENT: FField* ChildProperties at Class.h:310 | Class.h:310 | certain |

UStruct virtuals: Serialize x2, PostLoad, FinishDestroy, RegisterDependencies, AddReferencedObjects(static), GetPreloadDependencies, TagSubobjects, AddCppProperty, Link, SerializeBin, SerializeTaggedProperties, InitializeStruct, DestroyStruct, CustomFindProperty, SerializeExpr, GetPrefixCPP, IsChildOf, SetSuperStruct, IsStructTrashed, FindPropertyNameFromGuid/FindPropertyGuidFromName/ArePropertyGuidsAvailable (protected).

UFunction (Class.h:1719-1876): public UStruct. Members declaration order:

| fact | value | cite | conf |
|---|---|---|---|
| Member 1 | EFunctionFlags FunctionFlags | Class.h:1727 | certain |
| Member 2 | uint8 NumParms | Class.h:1732 | certain |
| Member 3 | uint16 ParmsSize | Class.h:1734 | certain |
| Member 4 | uint16 ReturnValueOffset | Class.h:1736 | certain |
| Member 5 | uint16 RPCId | Class.h:1738 | certain |
| Member 6 | uint16 RPCResponseId | Class.h:1740 | certain |
| Member 7 | FProperty* FirstPropertyToInit | Class.h:1743 | certain |
| Member 8 | UFunction* EventGraphFunction | Class.h:1747 | certain | UE_BLUEPRINT_EVENTGRAPH_FASTCALLS |
| Member 9 | int32 EventGraphCallOffset | Class.h:1750 | certain | UE_BLUEPRINT_EVENTGRAPH_FASTCALLS |
| Member 10 (private) | FNativeFuncPtr Func | Class.h:1755 | certain |
| Getter/Setter | GetNativeFunc/SetNativeFunc | Class.h:1763-1776 | certain |
| Method | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL) — PRESENT | Class.h:1785; impl Class.cpp:5577 | certain |
| Note | No UFunction::Exec member found in 4.26; VM dispatch via UObject::ProcessEvent -> native Func pointer / exec* functions declared in Object.h | Object.h:1284-1454 | certain |
| GetSuperFunction | UStruct* GetInheritanceSuper() const override {return nullptr;} | Class.h:1802 | certain |

UScriptStruct (Class.h:993-1710): public UStruct. Extra members: EStructFlags StructFlags (1511), bool bPrepareCppStructOpsCompleted (1523), ICppStructOps* CppStructOps (1525).

UEnum (Class.h:1933-2435): public UField. Members: FString CppType (1948); protected: TArray<TPair<FName,int64>> Names (2388), ECppForm CppForm (2391), EEnumFlags EnumFlags (2394), FEnumDisplayNameFn EnumDisplayNameFn (2397); static TMap<FName,UEnum*> AllEnumNames (2400).

UClass (Class.h:2556-3241): public UStruct. Members declaration order:

| fact | value | cite | conf |
|---|---|---|---|
| Member 1 | ClassConstructorType ClassConstructor | Class.h:2570 | certain |
| Member 2 | ClassVTableHelperCtorCallerType ClassVTableHelperCtorCaller | Class.h:2571 | certain |
| Member 3 | ClassAddReferencedObjectsType ClassAddReferencedObjects | Class.h:2573 | certain |
| Member 4 | uint32 ClassUnique:31 (mutable) | Class.h:2576 | certain |
| Member 5 | uint32 bCooked:1 | Class.h:2579 | certain |
| Member 6 | EClassFlags ClassFlags | Class.h:2582 | certain |
| Member 7 | EClassCastFlags ClassCastFlags | Class.h:2585 | certain |
| Member 8 | UClass* ClassWithin | Class.h:2588 | certain |
| Member 9 | UObject* ClassGeneratedBy | Class.h:2591 | certain |
| Member 10 | FField* PropertiesPendingDestruction | Class.h:2595 | certain | WITH_EDITORONLY_DATA |
| Member 11 | FName ClassConfigName | Class.h:2611 | certain |
| Member 12 | TArray<FRepRecord> ClassReps | Class.h:2614 | certain |
| Member 13 | TArray<UField*> NetFields | Class.h:2617 | certain |
| Member 14 | int32 FirstOwnedClassRep = 0 | Class.h:2620 | certain |
| Member 15 | UObject* ClassDefaultObject | Class.h:2649 | certain |
| Member 16 (protected) | void* SparseClassData | Class.h:2654 | certain |
| Member 17 (protected) | UScriptStruct* SparseClassDataStruct | Class.h:2658 | certain |
| Member 18 | TOptional<FCppClassTypeInfo> CppTypeInfo (private) | Class.h:2690 | certain | WITH_EDITOR |
| Member 19 (private) | TMap<FName,UFunction*> FuncMap | Class.h:2694 | certain |
| Member 20 (private) | mutable TMap<FName,UFunction*> SuperFuncMap | Class.h:2697 | certain |
| Member 21 (private) | mutable FRWLock SuperFuncMapLock | Class.h:2700 | certain |
| Member 22 | TArray<FImplementedInterface> Interfaces | Class.h:2707 | certain |
| Member 23 | FGCReferenceTokenStream ReferenceTokenStream | Class.h:2710 | certain |
| Member 24 | FCriticalSection ReferenceTokenStreamCritical | Class.h:2712 | certain |
| Member 25 | TArray<FNativeFunctionLookup> NativeFunctionLookupTable | Class.h:2715 | certain |

UPackage (Package.h:96-649): public UObject. Members declaration order:

| fact | value | cite | conf |
|---|---|---|---|
| Member 1 | uint8 bDirty:1 | Package.h:140 | certain |
| Member 2 | uint8 bLoadedByEditorPropertiesOnly:1 | Package.h:144 | certain | WITH_EDITORONLY_DATA |
| Member 3 | uint8 bIsCookedForEditor:1 | Package.h:151 | certain | WITH_EDITORONLY_DATA |
| Member 4 | mutable uint8 bHasBeenFullyLoaded:1 | Package.h:155 | certain |
| Member 5 | uint8 bCanBeImported:1 | Package.h:163 | certain |
| Member 6 | float LoadTime | Package.h:167 | certain |
| Member 7 | FName FolderName | Package.h:171 | certain | WITH_EDITORONLY_DATA |
| Member 8 | FGuid Guid | Package.h:175 | certain |
| Member 9 | FGuid PersistentGuid | Package.h:179 | certain | WITH_EDITORONLY_DATA |
| Member 10 | TArray<int32> ChunkIDs | Package.h:182 | certain |
| Member 11 | uint32 PackageFlagsPrivate | Package.h:201 | certain |
| Member 12 | FPackageId PackageId | Package.h:204 | certain |
| Member 13 | int32 PIEInstanceID | Package.h:208 | certain |
| Member 14 | FName FileName | Package.h:211 | certain |
| Member 15 | FLinkerLoad* LinkerLoad | Package.h:214 | certain |
| Member 16 | int32 LinkerPackageVersion | Package.h:217 | certain |
| Member 17 | int32 LinkerLicenseeVersion | Package.h:220 | certain |
| Member 18 | FCustomVersionContainer LinkerCustomVersion | Package.h:223 | certain |
| Member 19 | uint64 FileSize | Package.h:226 | certain |
| Member 20 | TUniquePtr<FThumbnailMap> ThumbnailMap | Package.h:230 | certain | WITH_EDITORONLY_DATA |
| Member 21 | UMetaData* MetaData | Package.h:233 | certain | WITH_EDITORONLY_DATA |
| Member 22 | TUniquePtr<FWorldTileInfo> WorldTileInfo | Package.h:237 | certain |

### 5. Properties (UnrealType.h / UnrealTypePrivate.h)

In 4.26 property classes live in Runtime/CoreUObject/Public/UObject/UnrealTypePrivate.h (included by UnrealType.h). UProperty base (UnrealTypePrivate.h:17-183), public UField:

| fact | value | cite | conf |
|---|---|---|---|
| Member 1 | int32 ArrayDim | UnrealTypePrivate.h:25 | certain |
| Member 2 | int32 ElementSize | UnrealTypePrivate.h:26 | certain |
| Member 3 | EPropertyFlags PropertyFlags | UnrealTypePrivate.h:27 | certain |
| Member 4 | uint16 RepIndex | UnrealTypePrivate.h:28 | certain |
| Member 5 | TEnumAsByte<ELifetimeCondition> BlueprintReplicationCondition | UnrealTypePrivate.h:30 | certain |
| Member 6 | int32 Offset_Internal | UnrealTypePrivate.h:33 | certain |
| Member 7 | FName RepNotifyFunc | UnrealTypePrivate.h:35 | certain |
| Member 8 | UProperty* PropertyLinkNext | UnrealTypePrivate.h:38 | certain |
| Member 9 | UProperty* NextRef | UnrealTypePrivate.h:40 | certain |
| Member 10 | UProperty* DestructorLinkNext | UnrealTypePrivate.h:42 | certain |
| Member 11 | UProperty* PostConstructLinkNext | UnrealTypePrivate.h:44 | certain |
| Member 12 | FField* AssociatedField | UnrealTypePrivate.h:178 | certain | WITH_EDITORONLY_DATA |

Subclass extra members:

| fact | value | cite | conf |
|---|---|---|---|
| UNumericProperty | no extra members (abstract) | UnrealTypePrivate.h:185-196 | certain |
| UByteProperty | UEnum* Enum | UnrealTypePrivate.h:205 | certain |
| UBoolProperty | uint8 FieldSize | UnrealTypePrivate.h:363 | certain |
| UBoolProperty | uint8 ByteOffset | UnrealTypePrivate.h:365 | certain |
| UBoolProperty | uint8 ByteMask | UnrealTypePrivate.h:367 | certain |
| UBoolProperty | uint8 FieldMask | UnrealTypePrivate.h:369 | certain |
| UObjectPropertyBase | UClass* PropertyClass | UnrealTypePrivate.h:429 | certain |
| UObjectProperty | no extra | UnrealTypePrivate.h:454-467 | certain |
| UWeakObjectProperty / ULazyObjectProperty / USoftObjectProperty | no extra (inherit PropertyClass) | UnrealTypePrivate.h:469-510 | certain |
| UClassProperty | UClass* MetaClass | UnrealTypePrivate.h:519 | certain |
| USoftClassProperty | UClass* MetaClass | UnrealTypePrivate.h:562 | certain |
| UInterfaceProperty | UClass* InterfaceClass | UnrealTypePrivate.h:603 | certain |
| UNameProperty | no extra | UnrealTypePrivate.h:639-653 | certain |
| UStrProperty | no extra | UnrealTypePrivate.h:655-669 | certain |
| UStructProperty | UScriptStruct* Struct | UnrealTypePrivate.h:740 | certain |
| UArrayProperty | UProperty* Inner | UnrealTypePrivate.h:678 | certain |
| UMapProperty | UProperty* KeyProp | UnrealTypePrivate.h:703 | certain |
| UMapProperty | UProperty* ValueProp | UnrealTypePrivate.h:704 | certain |
| UMapProperty | FScriptMapLayout MapLayout | UnrealTypePrivate.h:705 | certain |
| USetProperty | UProperty* ElementProp | UnrealTypePrivate.h:722 | certain |
| USetProperty | FScriptSetLayout SetLayout | UnrealTypePrivate.h:723 | certain |
| UDelegateProperty | UFunction* SignatureFunction | UnrealTypePrivate.h:758 | certain |
| UMulticastDelegateProperty | UFunction* SignatureFunction (CLASS_Abstract) | UnrealTypePrivate.h:778-797 | certain |
| UMulticastInlineDelegateProperty | no extra | UnrealTypePrivate.h:799-814 | certain |
| UMulticastSparseDelegateProperty | no extra | UnrealTypePrivate.h:816-831 | certain |
| UEnumProperty | UNumericProperty* UnderlyingProp | UnrealTypePrivate.h:846 | certain |
| UEnumProperty | UEnum* Enum | UnrealTypePrivate.h:847 | certain |
| UTextProperty | no extra | UnrealTypePrivate.h:850-865 | certain |
| FFieldPathProperty | PRESENT: class FFieldPathProperty : public TProperty<FFieldPath,FProperty>; extra member FFieldClass* PropertyClass | FieldPathProperty.h:13,38 | certain |
| Delegate Inline/Sparse | UMulticastInlineDelegateProperty and UMulticastSparseDelegateProperty exist; no separate "Inline"/"Sparse" data members | UnrealTypePrivate.h:799-831 | certain |

EClassCastFlags: enum EClassCastFlags : uint64, ObjectMacros.h:293-350; values: CASTCLASS_None=0, UField=0x1, FInt8Property=0x2, UEnum=0x4, UStruct=0x8, UScriptStruct=0x10, UClass=0x20, FByteProperty=0x40, FIntProperty=0x80, FFloatProperty=0x100, FUInt64Property=0x200, FClassProperty=0x400, FUInt32Property=0x800, FInterfaceProperty=0x1000, FNameProperty=0x2000, FStrProperty=0x4000, FProperty=0x8000, FObjectProperty=0x10000, FBoolProperty=0x20000, FUInt16Property=0x40000, UFunction=0x80000, FStructProperty=0x100000, FArrayProperty=0x200000, FInt64Property=0x400000, FDelegateProperty=0x800000, FNumericProperty=0x1000000, FMulticastDelegateProperty=0x2000000, FObjectPropertyBase=0x4000000, FWeakObjectProperty=0x8000000, FLazyObjectProperty=0x10000000, FSoftObjectProperty=0x20000000, FTextProperty=0x40000000, FInt16Property=0x80000000, FDoubleProperty=0x100000000, FSoftClassProperty=0x200000000, UPackage=0x400000000, ULevel=0x800000000, AActor=0x1000000000, APlayerController=0x2000000000, APawn=0x4000000000, USceneComponent=0x8000000000, UPrimitiveComponent=0x10000000000, USkinnedMeshComponent=0x20000000000, USkeletalMeshComponent=0x40000000000, UBlueprint=0x80000000000, UDelegateFunction=0x100000000000, UStaticMeshComponent=0x200000000000, FMapProperty=0x400000000000, FSetProperty=0x800000000000, FEnumProperty=0x1000000000000, USparseDelegateFunction=0x2000000000000, FMulticastInlineDelegateProperty=0x4000000000000, FMulticastSparseDelegateProperty=0x8000000000000, FFieldPathProperty=0x100000000000000. CASTCLASS_AllFlags = 0xFFFFFFFFFFFFFFFF (ObjectMacros.h:352).

### 6. FField / FProperty presence check (expect absent — actual: PRESENT)

| fact | value | cite | conf |
|---|---|---|---|
| FField | PRESENT: class COREUOBJECT_API FField (base of reflection data); members ClassPrivate (FFieldClass*), Owner (FFieldVariant), Next (FField*), NamePrivate (FName), FlagsPrivate (EObjectFlags) | Field.h:351-385 | certain |
| FProperty | PRESENT: class COREUOBJECT_API FProperty : public FField; members ArrayDim, ElementSize, PropertyFlags, RepIndex, BlueprintReplicationCondition (private), Offset_Internal, RepNotifyFunc, PropertyLinkNext, NextRef, DestructorLinkNext, PostConstructLinkNext | UnrealType.h:101-127 | certain |
| Conclusion | FField/FProperty reflection layer exists in 4.26 (WITH_EDITORONLY_DATA bridge to UField/UProperty); not absent | Field.h:351; UnrealType.h:101 | certain |

### 7. UObjectArray
File: Runtime/CoreUObject/Public/UObject/UObjectArray.h

| fact | value | cite | conf |
|---|---|---|---|
| FUObjectItem members | UObjectBase* Object; int32 Flags; int32 ClusterRootIndex; int32 SerialNumber; (+ mutable TStatId StatID; + mutable PROFILER_CHAR* StatIDStringStorage if STATS/ENABLE_STATNAMEDEVENTS_UOBJECT) | UObjectArray.h:29-39 | certain |
| FFixedUObjectArray | FUObjectItem* Objects; int32 MaxElements; int32 NumElements (flat array) | UObjectArray.h:228-232 | certain |
| FChunkedFixedUObjectArray | enum { NumElementsPerChunk = 64 * 1024 }; FUObjectItem** Objects; FUObjectItem* PreAllocatedObjects; int32 MaxElements; NumElements; MaxChunks; NumChunks | UObjectArray.h:361-377 | certain |
| Array used by FUObjectArray | typedef FChunkedFixedUObjectArray TUObjectArray (chunked, not flat) | UObjectArray.h:1025 | certain |
| NumElementsPerChunk value | 64 * 1024 (65536) | UObjectArray.h:363 | certain |
| GUObjectArray declaration | extern COREUOBJECT_API FUObjectArray GUObjectArray; | UObjectArray.h:1181 | certain |
| IndexToObject | FORCEINLINE FUObjectItem* IndexToObject(int32 Index) — bounds check against ObjObjects.Num(); also IndexToObject(Index, bool bEvenIfPendingKill) | UObjectArray.h:701-727 | certain |
| FUObjectArray private members | ObjFirstGCIndex, ObjLastNonGCIndex, MaxObjectsNotConsideredByGC, bool OpenForDisregardForGC, TUObjectArray ObjObjects, FCriticalSection ObjObjectsCritical, TLockFreePointerListUnordered<int32> ObjAvailableList, FThreadSafeCounter ObjAvailableCount, listener arrays, FThreadSafeCounter MasterSerialNumber | UObjectArray.h:1030-1061 | certain |

### 8. Names
File: Runtime/Core/Public/UObject/NameTypes.h

| fact | value | cite | conf |
|---|---|---|---|
| FName private members | FNameEntryId ComparisonIndex; (FNameEntryId DisplayIndex; if WITH_CASE_PRESERVING_NAME) uint32 Number | NameTypes.h:911-917 | certain |
| FName size (shipping) | 8 bytes (ComparisonIndex 4 + Number 4; WITH_CASE_PRESERVING_NAME defaults to WITH_EDITORONLY_DATA => 0 in shipping) | NameTypes.h:28-30, 911-917 | certain |
| FName size (case preserving) | 12 bytes (ComparisonIndex, DisplayIndex, Number) | NameTypes.h:911-917 | derived |
| FScriptName | FNameEntryId ComparisonIndex; FNameEntryId DisplayIndex; uint32 Number | NameTypes.h:391-395 | certain |
| FMinimalName | FNameEntryId Index; int32 Number | NameTypes.h:356-358 | certain |
| FNameEntryHeader | uint16 bIsWide:1; (WITH_CASE_PRESERVING_NAME: uint16 Len:15) else (uint16 LowercaseProbeHash:5; uint16 Len:10) | NameTypes.h:166-173 | certain |
| FNameEntry | (FNameEntryId ComparisonId if WITH_CASE_PRESERVING_NAME), FNameEntryHeader Header, union { ANSICHAR AnsiName[NAME_SIZE]; WIDECHAR WideName[NAME_SIZE]; } | NameTypes.h:182-190 | certain |
| NAME_SIZE | 1024 | NameTypes.h:35 | certain |
| Decode from ComparisonIndex | FNameEntryId is the name-table id; resolved via FName::GetEntry(FNameEntryId) / name pool shards (FNamePool); ComparisonId used for comparison when case preserving | NameTypes.h:880; Field.h | certain |
| WITH_CASE_PRESERVING_NAME effect | default = WITH_EDITORONLY_NAME... actually WITH_EDITORONLY_DATA; off in Win64 Shipping -> no DisplayIndex, case-insensitive compare on ComparisonIndex | NameTypes.h:28-30 | certain |
| AppendString | void AppendString(FString& Out) const ; void AppendString(FStringBuilderBase& Out) const | NameTypes.h:495,502 | certain |
| ToString | FString ToString() const; void ToString(FString&) const; void ToString(FStringBuilderBase&) const; uint32 ToString(TCHAR*, uint32) const | NameTypes.h:449-482 | certain |

### 9. Script
File: Runtime/CoreUObject/Public/UObject/Stack.h; CoreNative.h; ScriptMacros.h; ScriptCore.cpp; Class.cpp

| fact | value | cite | conf |
|---|---|---|---|
| FFrame members order | UFunction* Node; UObject* Object; uint8* Code; uint8* Locals; FProperty* MostRecentProperty; uint8* MostRecentPropertyAddress; FlowStackType FlowStack; FFrame* PreviousFrame; FOutParmRec* OutParms; FField* PropertyChainForCompiledIn; UFunction* CurrentNativeFunction; bool bArrayContextFailed | Stack.h:88-111 | certain |
| FlowStackType | TArray<CodeSkipSizeType, TInlineAllocator<8>> | Stack.h:68 | certain |
| FOutParmRec | FProperty* Property; uint8* PropAddr; FOutParmRec* NextOutParm | Stack.h:75-77 | certain |
| FNativeFuncPtr typedef | typedef void (*FNativeFuncPtr)(UObject* Context, FFrame& TheStack, RESULT_DECL); | CoreNative.h:16 | certain |
| GNatives | COREUOBJECT_API FNativeFuncPtr GNatives[EX_Max]; | ScriptCore.cpp:74 | certain |
| exec macros | P_GET_PROPERTY, P_GET_PROPERTY_REF, P_FINISH, P_NATIVE_BEGIN, P_NATIVE_END | ScriptMacros.h:44,48,94,100-101 | certain |
| UObject::ProcessEvent | virtual void ProcessEvent(UFunction* Function, void* Parms) | Object.h:1202 | certain |
| UObject::ProcessEvent impl | void UObject::ProcessEvent(UFunction*, void*) — native dispatch via Function->Func | ScriptCore.cpp:1822 | certain |
| UFunction::Exec | NO UFunction::Exec member in 4.26 (only FLinkerManager::Exec/FScriptAuditExec::Exec elsewhere) | Class.h; Class.cpp | certain |
| UFunction::Invoke | void Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL) PRESENT | Class.h:1785; impl Class.cpp:5577 | certain |
| UFunction Func member | private FNativeFuncPtr Func | Class.h:1755 | certain |
| ExecFunction naming | No UObject-level ExecFunction in 4.26 (FVectorVMExecFunction is VectorVM-only; delegate macros use ExecFunction param) | Class.h; Object.h; Delegate.h:229 | certain |
| DECLARE_FUNCTION | static void func(UObject* Context, FFrame& Stack, RESULT_DECL) | ObjectMacros.h:644 | certain |

### 10. Pointers
| fact | value | cite | conf |
|---|---|---|---|
| FWeakObjectPtr | int32 ObjectIndex; int32 ObjectSerialNumber | WeakObjectPtr.h:238-239 | certain |
| TWeakObjectPtr | template wrapper over FWeakObjectPtr (see WeakObjectPtr.h) | WeakObjectPtr.h | certain |
| FLazyObjectPtr | struct FLazyObjectPtr : public TPersistentObjectPtr<FUniqueObjectGuid> | LazyObjectPtr.h:127 | certain |
| TPersistentObjectPtr members | FWeakObjectPtr WeakPtr; TObjectID ObjectID; uint32 TagAtLastTest (declaration order WeakPtr, ObjectID, TagAtLastTest per constructor init) | PersistentObjectPtr.h:33-35,46-49 | certain |
| TLazyObjectPtr<T> | private : FLazyObjectPtr; no extra data members | LazyObjectPtr.h:167-310 | certain |
| FUniqueObjectGuid | FGuid Guid | LazyObjectPtr.h:25 | certain |
| FSoftObjectPath members | FName AssetPathName; FString SubPathString | SoftObjectPath.h:22-48 | certain |
| FSoftObjectPtr | struct FSoftObjectPtr : public TPersistentObjectPtr<FSoftObjectPath>; no extra data members | SoftObjectPtr.h:22-28 | certain |
| TSoftObjectPtr | alias/templated usage of FSoftObjectPtr | SoftObjectPtr.h | certain |
| TSubclassOf | single member TClassType* Class (private) | SubclassOf.h:126 | certain |
| TScriptInterface / FScriptInterface | FScriptInterface: UObject* ObjectPointer; void* InterfacePointer; TScriptInterface<InterfaceType> : public FScriptInterface (no extra members) | ScriptInterface.h:24-29,122 | certain |

### 11. Enum tables (name = hex)

EObjectFlags (ObjectMacros.h:475-518): RF_NoFlags=0x00000000, RF_Public=0x00000001, RF_Standalone=0x00000002, RF_MarkAsNative=0x00000004, RF_Transactional=0x00000008, RF_ClassDefaultObject=0x00000010, RF_ArchetypeObject=0x00000020, RF_Transient=0x00000040, RF_MarkAsRootSet=0x00000080, RF_TagGarbageTemp=0x00000100, RF_NeedInitialization=0x00000200, RF_NeedLoad=0x00000400, RF_KeepForCooker=0x00000800, RF_NeedPostLoad=0x00001000, RF_NeedPostLoadSubobjects=0x00002000, RF_NewerVersionExists=0x00004000, RF_BeginDestroyed=0x00008000, RF_FinishDestroyed=0x00010000, RF_BeingRegenerated=0x00020000, RF_DefaultSubObject=0x00040000, RF_WasLoaded=0x00080000, RF_TextExportTransient=0x00100000, RF_LoadCompleted=0x00200000, RF_InheritableComponentTemplate=0x00400000, RF_DuplicateTransient=0x00800000, RF_StrongRefOnFrame=0x01000000, RF_NonPIEDuplicateTransient=0x02000000, RF_Dynamic=0x04000000, RF_WillBeLoaded=0x08000000, RF_HasExternalPackage=0x10000000. RF_AllFlags=0x1fffffff.

EInternalObjectFlags (ObjectMacros.h:532-551): None=0, ReachableInCluster=1<<23 (0x00800000), ClusterRoot=1<<24 (0x01000000), Native=1<<25 (0x02000000), Async=1<<26 (0x04000000), AsyncLoading=1<<27 (0x08000000), Unreachable=1<<28 (0x10000000), PendingKill=1<<29 (0x20000000), RootSet=1<<30 (0x40000000). AllFlags=OR of all.

EClassCastFlags (ObjectMacros.h:293-350): see section 5 table (uint64 values; CASTCLASS_AllFlags=0xFFFFFFFFFFFFFFFF).

EPropertyFlags (ObjectMacros.h:362-422): CPF_None=0, Edit=0x1, ConstParm=0x2, BlueprintVisible=0x4, ExportObject=0x8, BlueprintReadOnly=0x10, Net=0x20, EditFixedSize=0x40, Parm=0x80, OutParm=0x100, ZeroConstructor=0x200, ReturnParm=0x400, DisableEditOnTemplate=0x800, Transient=0x2000, Config=0x4000, DisableEditOnInstance=0x10000, EditConst=0x20000, GlobalConfig=0x40000, InstancedReference=0x80000, DuplicateTransient=0x200000, SaveGame=0x1000000, NoClear=0x2000000, ReferenceParm=0x8000000, BlueprintAssignable=0x10000000, Deprecated=0x20000000, IsPlainOldData=0x40000000, RepSkip=0x80000000, RepNotify=0x100000000, Interp=0x200000000, NonTransactional=0x400000000, EditorOnly=0x800000000, NoDestructor=0x1000000000, AutoWeak=0x4000000000, ContainsInstancedReference=0x8000000000, AssetRegistrySearchable=0x10000000000, SimpleDisplay=0x20000000000, AdvancedDisplay=0x40000000000, Protected=0x80000000000, BlueprintCallable=0x100000000000, BlueprintAuthorityOnly=0x200000000000, TextExportTransient=0x400000000000, NonPIEDuplicateTransient=0x800000000000, ExposeOnSpawn=0x1000000000000, PersistentInstance=0x2000000000000, UObjectWrapper=0x4000000000000, HasGetValueTypeHash=0x8000000000000, NativeAccessSpecifierPublic=0x10000000000000, NativeAccessSpecifierProtected=0x20000000000000, NativeAccessSpecifierPrivate=0x4000000000000, SkipSerialization=0x80000000000000. CPF_AllFlags=0xFFFFFFFFFFFFFFFF.

EFunctionFlags (Script.h:105-143): FUNC_None=0x00000000, Final=0x00000001, RequiredAPI=0x00000002, BlueprintAuthorityOnly=0x00000004, BlueprintCosmetic=0x00000008, Net=0x00000040, NetReliable=0x00000080, NetRequest=0x00000100, Exec=0x00000200, Native=0x00000400, Event=0x00000800, NetResponse=0x00001000, Static=0x00002000, NetMulticast=0x00004000, UbergraphFunction=0x00008000, MulticastDelegate=0x00010000, Public=0x00020000, Private=0x00040000, Protected=0x00080000, Delegate=0x00100000, NetServer=0x00200000, HasOutParms=0x00400000, HasDefaults=0x00800000, NetClient=0x01000000, DLLImport=0x02000000, BlueprintCallable=0x04000000, BlueprintEvent=0x08000000, BlueprintPure=0x10000000, EditorOnly=0x20000000, Const=0x40000000, NetValidate=0x80000000. FUNC_AllFlags=0xFFFFFFFF.

EClassFlags (ObjectMacros.h:167-242): CLASS_None=0x00000000, Abstract=0x00000001, DefaultConfig=0x00000002, Config=0x00000004, Transient=0x00000008, Parsed=0x00000010, MatchedSerializers=0x00000020, ProjectUserConfig=0x00000040, Native=0x00000080, NoExport=0x00000100, NotPlaceable=0x00000200, PerObjectConfig=0x00000400, ReplicationDataIsSetUp=0x00000800, EditInlineNew=0x00001000, CollapseCategories=0x00002000, Interface=0x00004000, CustomConstructor=0x00008000, Const=0x00010000, LayoutChanging=0x00020000, CompiledFromBlueprint=0x00040000, MinimalAPI=0x00080000, RequiredAPI=0x00100000, DefaultToInstanced=0x00200000, TokenStreamAssembled=0x00400000, HasInstancedReference=0x00800000, Hidden=0x01000000, Deprecated=0x02000000, HideDropDown=0x04000000, GlobalUserConfig=0x08000000, Intrinsic=0x10000000, Constructed=0x20000000, ConfigDoNotCheckDefaults=0x40000000, NewerVersionExists=0x80000000. CLASS_AllFlags=0xFFFFFFFFu.

### 12. Containers
| fact | value | cite | conf |
|---|---|---|---|
| TArray | class TArray<InElementType, InAllocator> at Containers/Array.h:287; private members ElementAllocatorType AllocatorInstance (2635), SizeType ArrayNum (2636), SizeType ArrayMax (2637); element data via allocator | Containers/Array.h | certain |
| TMap/TSet | present at Containers/Map.h, Containers/Set.h (members not verified) | Containers/Map.h; Containers/Set.h | estimate |
| FQueue | not located | checked Core/Public/Containers | unknown |

### 13. Math
| fact | value | cite | conf |
|---|---|---|---|
| FVector | struct FVector { float X; float Y; float Z; } | Math/Vector.h:30-41 | certain |
| FRotator/FQuat/FMatrix/FTransform | headers present (Rotator.h, Quat.h, Matrix.h, Transform.h); members not verified | Math/ | unknown |

### 14. Engine framework
| fact | value | cite | conf |
|---|---|---|---|
| UWorld | class ENGINE_API UWorld final : public UObject, public FNetworkNotify; members ULevel* PersistentLevel (906), AGameModeBase* AuthorityGameMode (1197), AGameStateBase* GameState (1201), TArray<FLevelCollection> LevelCollections (1217) | Engine/Classes/Engine/World.h | certain |
| AActor | class present at Engine/Classes/GameFramework/Actor.h; members not verified | Engine/Classes/GameFramework/Actor.h | unknown |
| AGameModeBase | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage) (61); virtual void InitGameState() (68); virtual void PreInitializeComponents() (471); virtual void PostLogin(APlayerController*) (312) | Engine/Classes/GameFramework/GameModeBase.h | certain |

### 15. Networking
| fact | value | cite | conf |
|---|---|---|---|
| UNetDriver | class at Engine/Classes/Engine/NetDriver.h; members UNetConnection* ServerConnection (773), TArray<UNetConnection*> ClientConnections (777), FConnectionMap MappedClientConnections (783) | Engine/Classes/Engine/NetDriver.h | certain |
| UNetConnection / UPackageMap | present; members not verified | Engine/Classes/Engine/ | unknown |

### 16. Gamemode lifecycle
Covered in 14 (AGameModeBase InitGame/InitGameState/PreInitializeComponents/PostLogin). Seamless travel: SetGameMode, HandleSeamlessTravelPlayer referenced in World.h. Not fully verified.

### 17. Console
| fact | value | cite | conf |
|---|---|---|---|
| UConsole | class ENGINE_API UConsole at Engine/Classes/Engine/Console.h:62; Exec() method not verified | Engine/Classes/Engine/Console.h | unknown |

### 18. GAS
| fact | value | cite | conf |
|---|---|---|---|
| AbilitySystemComponent | present at Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h; members not verified | Plugins/.../AbilitySystemComponent.h | unknown |

### 19. Misc
| fact | value | cite | conf |
|---|---|---|---|
| GEngine / FGuid / FDateTime / FTimespan | not verified in 4.26 tree | checked Core/Public | unknown |

### 20. Anchors / Structural
| fact | value | cite | conf |
|---|---|---|---|
| Anchors (UI) | not located | checked Engine/Source | unknown |
| FMemory/FPlatformMemory | present; not verified | Core/Public/HAL | unknown |

END OF GROUP D DRAFT