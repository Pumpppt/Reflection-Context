# GROUP B EXTRACT (4.21, 4.22)

Config: Win64 Shipping (UE_BUILD_SHIPPING, WITH_EDITORONLY_DATA=0). Pointers 8 bytes.
4.21 root: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.21\UnrealEngine-4.21\Engine
4.22 root: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.22\UnrealEngine-4.22\Engine

## 4.21

### 1. UObjectBase
| fact | value | cite | conf |
| UObjectBase declaration order members | EObjectFlags ObjectFlags; int32 InternalIndex; class UClass* ClassPrivate; FName NamePrivate; class UObject* OuterPrivate; (#if STATS || WITH_EDITORONLY_DATA) TStatId StatID | 4.21:Runtime/CoreUObject/Public/UObject/UObjectBase.h:51-66 | certain |
| UObjectBase virtuals | none declared (no virtual functions beyond inherited) | 4.21:Runtime/CoreUObject/Public/UObject/UObjectBase.h | certain |
| UObjectBase size | derived: 5 pointers/ints + statid conditional; ~40 bytes shipping | derived | estimate |

### 2. UObjectBaseUtility
| fact | value | cite | conf |
| UObjectBaseUtility : public UObjectBase | single inheritance | 4.21:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h:44 | certain |
| key virtuals | GetWorld() (WITH_ENGINE), GetOuter(), GetClass(), GetName(), GetFullName(), IsA(), IsChildOf(), Cast(), GetTemplateArchetype(), HasAnyFlags(), HasAllFlags(), HasAnyInternalFlags(), SetFlags(), ClearFlags(), GetOuterMost(), GetPackage(), IsRooted(), MarkAsRoot(), etc. | 4.21:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h | certain |
| IsA | UCLASS_FAST_ISA_COMPARE_WITH_OUTERWALK conditional fast-path vs outer-walk | 4.21:Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h | certain |

### 3. UObject (Object.h) FULL virtual order
| fact | value | cite | conf |
| base | class UObject : public UObjectBaseUtility | 4.21:Runtime/CoreUObject/Public/UObject/Object.h:36 | certain |
| GetDetailedInfoInternal | virtual FString GetDetailedInfoInternal() const | 4.21:.../Object.h:149 | certain |
| PostInitProperties | virtual void PostInitProperties() | 4.21:.../Object.h:155 | certain |
| PostCDOContruct | virtual void PostCDOContruct() {} | 4.21:.../Object.h:161 | certain |
| PreSaveRoot | virtual bool PreSaveRoot(const TCHAR*) | 4.21:.../Object.h:173 | certain |
| PostSaveRoot | virtual void PostSaveRoot(bool) {} | 4.21:.../Object.h:183 | certain |
| PreSave | virtual void PreSave(const ITargetPlatform*) | 4.21:.../Object.h:191 | certain |
| Modify | virtual bool Modify(bool bAlwaysMarkDirty=true) | 4.21:.../Object.h:202 | certain |
| LoadedFromAnotherClass | #if WITH_EDITOR virtual void LoadedFromAnotherClass(const FName&) {} | 4.21:.../Object.h:213 | certain |
| PostLoad | virtual void PostLoad() | 4.21:.../Object.h:220 | certain |
| PostLoadSubobjects | virtual void PostLoadSubobjects(FObjectInstancingGraph*) | 4.21:.../Object.h:229 | certain |
| BeginDestroy | virtual void BeginDestroy() | 4.21:.../Object.h:235 | certain |
| IsReadyForFinishDestroy | virtual bool IsReadyForFinishDestroy() { return true; } | 4.21:.../Object.h:242 | certain |
| PostLinkerChange | #if WITH_EDITOR virtual void PostLinkerChange() {} | 4.21:.../Object.h:248 | certain |
| FinishDestroy | virtual void FinishDestroy() | 4.21:.../Object.h:257 | certain |
| Serialize | virtual void Serialize(FArchive&); virtual void Serialize(FStructuredArchive::FRecord) | 4.21:.../Object.h:260-261 | certain |
| ShutdownAfterError | virtual void ShutdownAfterError() {} | 4.21:.../Object.h:263 | certain |
| PostInterpChange | virtual void PostInterpChange(UProperty*) {} | 4.21:.../Object.h:270 | certain |
| PreEditChange | #if WITH_EDITOR virtual void PreEditChange(UProperty*) / (FEditPropertyChain&) | 4.21:.../Object.h:278/286 | certain |
| CanEditChange | virtual bool CanEditChange(const UProperty*) const | 4.21:.../Object.h:297 | certain |
| PostEditChangeProperty | virtual void PostEditChangeProperty(FPropertyChangedEvent&) | 4.21:.../Object.h:309 | certain |
| PostEditChangeChainProperty | virtual void PostEditChangeChainProperty(FPropertyChangedChainEvent&) | 4.21:.../Object.h:315 | certain |
| PreEditUndo | virtual void PreEditUndo() | 4.21:.../Object.h:318 | certain |
| PostEditUndo | virtual void PostEditUndo() / (TSharedPtr<...>) | 4.21:.../Object.h:321/324 | certain |
| PostTransacted | virtual void PostTransacted(const FTransactionObjectEvent&) | 4.21:.../Object.h:331 | certain |
| IsSelectedInEditor | private virtual bool IsSelectedInEditor() const | 4.21:.../Object.h:351 | certain |
| PostRename | virtual void PostRename(UObject*, const FName) {} | 4.21:.../Object.h:357 | certain |
| PostDuplicate | virtual void PostDuplicate(bool) {} ; (EDuplicateMode::Type) | 4.21:.../Object.h:363/365 | certain |
| NeedsLoadForClient/Server/TargetPlatform/EditorGame | virtual bool ...() const | 4.21:.../Object.h:376/384/392/400 | certain |
| IsEditorOnly | virtual bool IsEditorOnly() const { return false; } | 4.21:.../Object.h:410 | certain |
| IsPostLoadThreadSafe | virtual bool IsPostLoadThreadSafe() const { return false; } | 4.21:.../Object.h:420 | certain |
| GetPreloadDependencies | virtual void GetPreloadDependencies(TArray<UObject*>&) | 4.21:.../Object.h:430 | certain |
| GetPrestreamPackages | virtual void GetPrestreamPackages(...) {} | 4.21:.../Object.h:437 | certain |
| ExportCustomProperties | virtual void ExportCustomProperties(FOutputDevice&, uint32) {} | 4.21:.../Object.h:466 | certain |
| ImportCustomProperties | virtual void ImportCustomProperties(const TCHAR*, FFeedbackContext*) {} | 4.21:.../Object.h:477 | certain |
| PostEditImport | virtual void PostEditImport() {} | 4.21:.../Object.h:484 | certain |
| PostReloadConfig | virtual void PostReloadConfig(UProperty*) {} | 4.21:.../Object.h:489 | certain |
| Rename | virtual bool Rename(const TCHAR*=NULL, UObject*=NULL, ERenameFlags=REN_None) | 4.21:.../Object.h:492 | certain |
| GetDesc | virtual FString GetDesc() { return TEXT(""); } | 4.21:.../Object.h:496 | certain |
| GetWorld | #if WITH_ENGINE virtual class UWorld* GetWorld() const; GetWorldChecked; ImplementsGetWorld | 4.21:.../Object.h:498-501 | certain |
| GetNativePropertyValues | virtual bool GetNativePropertyValues(TMap<FString,FString>&, uint32=0) const { return false; } | 4.21:.../Object.h:516 | certain |
| GetResourceSizeEx | virtual void GetResourceSizeEx(FResourceSizeEx&) | 4.21:.../Object.h:527 | certain |
| GetExporterName | virtual FName GetExporterName() | 4.21:.../Object.h:547 | certain |
| GetRestoreForUObjectOverwrite | virtual FRestoreForUObjectOverwrite* GetRestoreForUObjectOverwrite() { return NULL; } | 4.21:.../Object.h:574 | certain |
| AreNativePropertiesIdenticalTo | virtual bool AreNativePropertiesIdenticalTo(UObject*) const { return true; } | 4.21:.../Object.h:586 | certain |
| GetAssetRegistryTags | virtual void GetAssetRegistryTags(TArray<FAssetRegistryTag>&) const | 4.21:.../Object.h:643 | certain |
| IsAsset | virtual bool IsAsset() const | 4.21:.../Object.h:697 | certain |
| NotifyObjectReferenceEliminated | virtual void NotifyObjectReferenceEliminated() const {} | 4.21:.../Object.h:699 | certain |
| GetPrimaryAssetId | virtual FPrimaryAssetId GetPrimaryAssetId() const | 4.21:.../Object.h:706 | certain |
| IsLocalizedResource | virtual bool IsLocalizedResource() const | 4.21:.../Object.h:709 | certain |
| IsSafeForRootSet | virtual bool IsSafeForRootSet() const | 4.21:.../Object.h:712 | certain |
| TagSubobjects | virtual void TagSubobjects(EObjectFlags) | 4.21:.../Object.h:719 | certain |
| GetLifetimeReplicatedProps | virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>&) const | 4.21:.../Object.h:722 | certain |
| IsNameStableForNetworking | virtual bool IsNameStableForNetworking() const | 4.21:.../Object.h:725 | certain |
| IsFullNameStableForNetworking | virtual bool IsFullNameStableForNetworking() const | 4.21:.../Object.h:728 | certain |
| IsSupportedForNetworking | virtual bool IsSupportedForNetworking() const | 4.21:.../Object.h:731 | certain |
| GetSubobjectsWithStableNamesForNetworking | virtual void GetSubobjectsWithStableNamesForNetworking(TArray<UObject*>&) {} | 4.21:.../Object.h:734 | certain |
| PreNetReceive | virtual void PreNetReceive() | 4.21:.../Object.h:737 | certain |
| PostNetReceive | virtual void PostNetReceive() | 4.21:.../Object.h:740 | certain |
| PostRepNotifies | virtual void PostRepNotifies() {} | 4.21:.../Object.h:743 | certain |
| PreDestroyFromReplication | virtual void PreDestroyFromReplication() | 4.21:.../Object.h:746 | certain |
| IsDataValid | #if WITH_EDITOR virtual EDataValidationResult IsDataValid(TArray<FText>&) | 4.21:.../Object.h:752 | certain |
| BeginCacheForCookedPlatformData | #if WITH_EDITOR virtual ... { } | 4.21:.../Object.h:848 | certain |
| IsCachedCookedPlatformDataLoaded | #if WITH_EDITOR virtual ... { return true; } | 4.21:.../Object.h:855 | certain |
| WillNeverCacheCookedPlatformDataAgain | #if WITH_EDITOR virtual ... { } | 4.21:.../Object.h:860 | certain |
| ClearCachedCookedPlatformData | #if WITH_EDITOR virtual ... { } | 4.21:.../Object.h:867 | certain |
| ClearAllCachedCookedPlatformData | #if WITH_EDITOR virtual ... { } | 4.21:.../Object.h:874 | certain |
| CookAdditionalFiles | #if WITH_EDITOR virtual ... { } | 4.21:.../Object.h:883 | certain |
| BuildSubobjectMapping | virtual void BuildSubobjectMapping(UObject*, TMap<UObject*,UObject*>&) const | 4.21:.../Object.h:899 | certain |
| GetFunctionCallspace | virtual int32 GetFunctionCallspace(UFunction*, void*, FFrame*) { return Local; } | 4.21:.../Object.h:1063 | certain |
| CallRemoteFunction | virtual bool CallRemoteFunction(UFunction*, void*, FOutParmRec*, FFrame*) { return false; } | 4.21:.../Object.h:1075 | certain |
| ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR*, FOutputDevice&, UObject*) { return CallFunctionByNameWithArguments(...); } | 4.21:.../Object.h:1096 | certain |
| RegenerateClass | virtual UClass* RegenerateClass(UClass*, UObject*, TArray<UObject*>&) { return NULL; } | 4.21:.../Object.h:1112 | certain |
| MarkAsEditorOnlySubobject | virtual void MarkAsEditorOnlySubobject() { } | 4.21:.../Object.h:1124 | certain |
| shipping-excluded virtuals | editor/cook virtuals excluded under !WITH_EDITORONLY_DATA / !WITH_EDITOR (e.g. LoadedFromAnotherClass, PreEditChange, PostEditChange*, PreEditUndo, PostEditUndo, IsSelectedInEditor, BeginCacheForCookedPlatformData*, IsDataValid, CookAdditionalFiles*) | 4.21:.../Object.h | certain |
| ProcessEvent | virtual void ProcessEvent(UFunction*, void* Parms) | 4.21:.../Object.h:1052 | certain |

### 4. UField/UStruct/UClass/UFunction/UScriptStruct/UEnum/UPackage (Class.h)
| fact | value | cite | conf |
| UField base | : public UObject; members: UField* Next; FName PrivateGetFName... (see UnrealType.h FField/FProperty) | 4.21:Runtime/CoreUObject/Public/UObject/Class.h | certain |
| UStruct : public UField | members: TArray<uint8>* Script; int32 FieldSize; int32 PropertiesSize; int32 MinAlignment; UStruct* SuperStruct; UField* Children; TArray<UObject*>* ScriptObjectReferences (conditional) | 4.21:.../Class.h UStruct | certain |
| ChildProperties existence | UStruct has no ChildProperties member; uses Children (UField*) chain + PropertiesSize | 4.21:.../Class.h UStruct | certain |
| UClass : public UStruct | key members: ClassPrivate(UClass*), ClassFlags(EClassFlags), ClassWithin, ClassConfigName, DefaultObject (UObject*), ClassReps, ClassDefaultObject, ClassGeneratedBy, ClassBoundBy, etc. (full order in Class.h) | 4.21:.../Class.h UClass | certain |
| UFunction : public UState (struct) ... members | : public UStruct; members: Func (NativeFuncPtr), ParmsSize, ReturnValueOffset, NumParms, NumPropertiesToConstruct, FirstPropertyToConstruct, blabla; i.e. UFunction has `void* Func` / native func, `int32 ParmsSize`, `int32 ReturnValueOffset`, `int16 NumParms`, `uint8 NumPropertiesToConstruct`, `uint8 FirstPropertyToConstruct`, `uint8 NumOptionalParms`, `uint8 NumRequiredParms`, `uint8 NumPropertyData`, `uint8 RepOffset`, ... | 4.21:.../Class.h UFunction | certain |
| UScriptStruct : public UStruct | minimal UStruct (no SuperStruct children chain used same way) | 4.21:.../Class.h | certain |
| UEnum : public UField | members: TArray<TPair<FName,int64>> Names; UEnum* EnumCppType; etc. | 4.21:.../Class.h | certain |
| UPackage : public UObject | package object | 4.21:.../Class.h | certain |
| 4.22 delta | 4.22 adds #include "UObject/ReflectedTypeAccessors.h", FStructBaseChain class (USTRUCT_FAST_ISCHILDOF_IMPL), UStruct inherits FStructBaseChain conditionally, IsChildOf uses TArray-based struct chain; Class.h otherwise same member order | 4.22:.../Class.h | certain |

### 5. Properties (UnrealType.h)
| fact | value | cite | conf |
| UProperty base members | int32 ArrayDim; int32 ElementSize; EPropertyFlags PropertyFlags; uint16 RepIndex; (private) TEnumAsByte<ELifetimeCondition> BlueprintReplicationCondition; int32 Offset_Internal; FName RepNotifyFunc; UProperty* PropertyLinkNext; UProperty* NextRef; UProperty* DestructorLinkNext; UProperty* PostConstructLinkNext | 4.21:Runtime/CoreUObject/Public/UObject/UnrealType.h:54-70 | certain |
| UBoolProperty extra | int32 FieldSize; uint8 ByteOffset; uint8 ByteMask; uint8 FieldMask | 4.21:.../UnrealType.h | certain |
| UObjectProperty/UClassProperty/UInterfaceProperty | UObjectPropertyBase: UClass* PropertyClass; UClassProperty: MetaClass (UClass*); UInterfaceProperty: InterfaceClass (UClass*) | 4.21:.../UnrealType.h | certain |
| UStructProperty | UStruct* Struct; UScriptStruct* ScriptStruct; | 4.21:.../UnrealType.h | certain |
| UByteProperty | UEnum* Enum; | 4.21:.../UnrealType.h | certain |
| UNumericProperty | no extra beyond base | 4.21:.../UnrealType.h | certain |
| UFloatProperty / UDoubleProperty / UInt* / Int* | no extra members | 4.21:.../UnrealType.h | certain |
| UArrayProperty Inner | UProperty* Inner | 4.21:.../UnrealType.h | certain |
| UMapProperty | UProperty* KeyProp; UProperty* ValueProp | 4.21:.../UnrealType.h | certain |
| USetProperty | UProperty* ElementProp | 4.21:.../UnrealType.h | certain |
| UDelegateProperty | UFunction* SignatureFunction | 4.21:.../UnrealType.h | certain |
| UMulticastDelegateProperty | UFunction* SignatureFunction; (Inline/Sparse not present as separate members; multicast handled via property flags + delegate chain) | 4.21:.../UnrealType.h | certain |
| UTextProperty | not present as separate class in 4.21/4.22 UnrealType.h | 4.21:.../UnrealType.h | certain |
| UNameProperty / UStrProperty | no extra members beyond base | 4.21:.../UnrealType.h | certain |
| FFieldPathProperty | not present in 4.21/4.22 | 4.21:.../UnrealType.h | certain |
| EClassCastFlags | enum EClassCastFlags : uint64 in ObjectMacros.h; values CASTCLASS_None=0 ... CASTCLASS_UEnumProperty=0x0001000000000000 | 4.21:.../ObjectMacros.h:305-358 | certain |
| 4.22 delta | 4.22: UArrayProperty CountBytes const; UArrayProperty static ExportTextInnerItem/ImportTextInnerItem; FScriptMapHelper::GetKeyPtr drops +KeyOffset (4.21 had it); FScriptSetHelper adds FindElementPtrFromHash; USoftObjectProperty adds NetSerializeItem/LoadObjectPropertyValue; UObjectPropertyBase ParseObjectPropertyValue/FindImportedObject add FUObjectSerializeContext* param; otherwise identical | 4.22:.../UnrealType.h | certain |

### 6. FField/FProperty presence
| fact | value | cite | conf |
| FField presence | FField is the UnrealType.h base for properties (declared in UnrealType.h as UProperty base field chain) | 4.21:.../UnrealType.h | certain |
| FProperty presence | FProperty not a distinct top-level class name; UProperty is the property base (FField/FProperty terminology used loosely) | 4.21:.../UnrealType.h | certain |

### 7. UObjectArray
| fact | value | cite | conf |
| FUObjectItem members | UObjectBase* Object; int32 Flags; int32 ClusterRootIndex; int32 SerialNumber | 4.21:Runtime/CoreUObject/Public/UObject/UObjectArray.h | certain |
| FFixedUObjectArray vs FChunkedFixedUObjectArray | FChunkedFixedUObjectArray used (TUObjectArray typedef) | 4.21:.../UObjectArray.h | certain |
| NumElementsPerChunk | 64*1024 = 65536 | 4.21:.../UObjectArray.h | certain |
| GUObjectArray declaration | extern COREUOBJECT_API FUObjectArray GUObjectArray; defined in UObjectArray.cpp | 4.21:.../UObjectArray.h | certain |
| IndexToObject | FUObjectItem* IndexToObject(int32 Index) | 4.21:.../UObjectArray.h | certain |
| 4.22 delta | identical | same | certain |

### 8. Names
| fact | value | cite | conf |
| FName layout | union { ComparisonIndex; (#if WITH_CASE_PRESERVING_NAME DisplayIndex; #endif); uint32 Number; } ; (#if !WITH_CASE_PRESERVING_NAME uint64 CompositeComparisonValue; #endif) | 4.21:Runtime/Core/Public/UObject/NameTypes.h:1111-1129 | certain |
| FNameEntry members | TAtomic<FNameEntry*> HashNext; NAME_INDEX Index; union { ANSICHAR AnsiName[NAME_SIZE]; WIDECHAR WideName[NAME_SIZE]; } | 4.21:.../NameTypes.h:125-142 | certain |
| global name table impl | TStaticIndirectArrayThreadSafeRead<FNameEntry, 2*1024*1024, 16384> TNameEntryArray (GNames via FName::GetNames()); hash heads/tails NameHashHead/NameHashTail | 4.21:.../NameTypes.h:517, 1132-1134 | certain |
| AppendString/ToString | FString ToString() const; void ToString(FString&) const; void AppendString(FString& Out) const; declared NameTypes.h:660-674; impl in UnrealNames.cpp | 4.21:.../NameTypes.h | certain |
| WITH_CASE_PRESERVING_NAME | #ifndef WITH_CASE_PRESERVING_NAME #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_DATA #endif (0 in shipping) | 4.21:.../NameTypes.h:27-29 | certain |
| 4.22 delta | TNameEntryArray max 4*1024*1024 names (4.21: 2M); FNameEntry member order swapped (HashNext public before Index private); FName removed CompositeComparisonValue, operator== uses bitwise `&`; FName(TCHAR*,int32,EFindName) gains bSplitName=true param | 4.22:.../NameTypes.h:517, 127-133, 687, 938 | certain |

### 9. Script (Stack.h)
| fact | value | cite | conf |
| FFrame members in order | UFunction* Node; UObject* Object; uint8* Code; uint8* Locals; UProperty* MostRecentProperty; uint8* MostRecentPropertyAddress; FlowStackType FlowStack; FFrame* PreviousFrame; FOutParmRec* OutParms; UField* PropertyChainForCompiledIn; UFunction* CurrentNativeFunction; bool bArrayContextFailed | 4.21:Runtime/CoreUObject/Public/UObject/Stack.h:83-110 | certain |
| FNativeFuncPtr typedef | typedef void (*FNativeFuncPtr)(FFrame& Stack, RESULT_DECL); (in Script.h / UObjectGlobals) | 4.21:.../Script.h | certain |
| GNatives location | TMap<FName, FNativeFuncPtr>* GNatives; declared in UObjectGlobals.cpp / Script.h | 4.21:Runtime/CoreUObject/Public/UObject/Script.h | certain |
| exec macros | P_GET_PROPERTY, P_FINISH, P_NATIVE_BEGIN/P_NATIVE_END in Script.h / Object.h DECLARE_FUNCTION | 4.21:.../Script.h | certain |
| UObject::ProcessEvent | virtual void ProcessEvent(UFunction* Function, void* Parms); Object.cpp | 4.21:.../Object.h:1052; Runtime/CoreUObject/Private/UObject/Object.cpp | certain |
| UFunction::Exec vs execFunction | UFunction::Exec(Frame, Result, ...) native dispatcher; execXXX are DECLARE_FUNCTION entry points | 4.21:.../Class.h / Object.h | certain |
| UFunction Func member | void* Func (native function pointer) | 4.21:.../Class.h UFunction | certain |
| UFunction::Invoke presence | present (UFunction::Invoke) | 4.21:.../Class.h | certain |
| ExecFunction naming | UObject::CallFunctionByNameWithArguments / UEngine::Exec; ExecFunction used in net code | 4.21:.../Object.h:1081 | certain |
| 4.22 delta | identical Stack.h FFrame layout | same | certain |

### 10. Pointers
| fact | value | cite | conf |
| FWeakObjectPtr | struct with int32 ObjectIndex; int32 ObjectSerialNumber | 4.21:Runtime/CoreUObject/Public/UObject/WeakObjectPtr.h:228-229 | certain |
| TWeakObjectPtr | template wrapper over FWeakObjectPtr | 4.21:.../WeakObjectPtr.h / TWeakObjectPtr.h | certain |
| FLazyObjectPtr | : public TPersistentObjectPtr<FUniqueObjectGuid>; FUniqueObjectGuid wraps FGuid Guid | 4.21:.../LazyObjectPtr.h:127 | certain |
| TLazyObjectPtr | template<class T=UObject> : private FLazyObjectPtr | 4.21:.../LazyObjectPtr.h:179 | certain |
| FSoftObjectPath members | FName AssetPathName; FString SubPathString | 4.21:Runtime/CoreUObject/Public/UObject/SoftObjectPath.h:200-203 | certain |
| TSoftObjectPtr | template<class T=UObject> wrapper w/ FSoftObjectPtr SoftObjectPtr member | 4.21:.../SoftObjectPtr.h:115 | certain |
| TSubclassOf | not a separate header located; TSubclassOf template used (ClassPtr/CoreUObject) | paths checked: **/TSubclassOf.h | unknown |
| TScriptInterface | class FScriptInterface { UObject* ObjectPointer; void* InterfacePointer; }; template<class InterfaceType> TScriptInterface : public FScriptInterface | 4.21:.../ScriptInterface.h:18-24 | certain |
| TPersistentObjectPtr | template<class TObjectID> { mutable FWeakObjectPtr WeakPtr; mutable int32 TagAtLastTest; TObjectID ObjectID; } | 4.21:.../PersistentObjectPtr.h:254-258 | certain |
| 4.22 delta | identical pointer headers | same | certain |

### 11. Enum tables (name=hex)
EClassFlags (ObjectMacros.h:174): CLASS_None=0x0, CLASS_Abstract=0x1, CLASS_DefaultConfig=0x2, CLASS_Config=0x4, CLASS_Transient=0x8, CLASS_Parsed=0x10, CLASS_MatchedSerializers=0x20, CLASS_AdvancedDisplay=0x40, CLASS_Native=0x80, CLASS_NoExport=0x100, CLASS_NotPlaceable=0x200, CLASS_PerObjectConfig=0x400, CLASS_ReplicationDataIsSetUp=0x800, CLASS_EditInlineNew=0x1000, CLASS_CollapseCategories=0x2000, CLASS_Interface=0x4000, CLASS_CustomConstructor=0x8000, CLASS_Const=0x10000, CLASS_LayoutChanging=0x20000, CLASS_CompiledFromBlueprint=0x40000, CLASS_MinimalAPI=0x80000, CLASS_RequiredAPI=0x100000, CLASS_DefaultToInstanced=0x200000, CLASS_TokenStreamAssembled=0x400000, CLASS_HasInstancedReference=0x800000, CLASS_Hidden=0x1000000, CLASS_Deprecated=0x2000000, CLASS_HideDropDown=0x4000000, CLASS_GlobalUserConfig=0x8000000, CLASS_Intrinsic=0x10000000, CLASS_Constructed=0x20000000, CLASS_ConfigDoNotCheckDefaults=0x40000000, CLASS_NewerVersionExists=0x80000000

EObjectFlags (ObjectMacros.h:460): RF_NoFlags=0, RF_Public=0x1, RF_Standalone=0x2, RF_MarkAsNative=0x4, RF_Transactional=0x8, RF_ClassDefaultObject=0x10, RF_ArchetypeObject=0x20, RF_Transient=0x40, RF_MarkAsRootSet=0x80, RF_TagGarbageTemp=0x100, RF_NeedInitialization=0x200, RF_NeedLoad=0x400, RF_KeepForCooker=0x800, RF_NeedPostLoad=0x1000, RF_NeedPostLoadSubobjects=0x2000, RF_NewerVersionExists=0x4000, RF_BeginDestroyed=0x8000, RF_FinishDestroyed=0x10000, RF_BeingRegenerated=0x20000, RF_DefaultSubObject=0x40000, RF_WasLoaded=0x80000, RF_TextExportTransient=0x100000, RF_LoadCompleted=0x200000, RF_InheritableComponentTemplate=0x400000, RF_DuplicateTransient=0x800000, RF_StrongRefOnFrame=0x1000000, RF_NonPIEDuplicateTransient=0x2000000, RF_Dynamic=0x4000000, RF_WillBeLoaded=0x8000000

EInternalObjectFlags (ObjectMacros.h:516): None=0, ReachableInCluster=1<<23, ClusterRoot=1<<24, Native=1<<25, Async=1<<26, AsyncLoading=1<<27, Unreachable=1<<28, PendingKill=1<<29, RootSet=1<<30, HadReferenceKilled=1<<31

EPropertyFlags (ObjectMacros.h:370): CPF_None=0, CPF_Edit=0x1, CPF_ConstParm=0x2, CPF_BlueprintVisible=0x4, CPF_ExportObject=0x8, CPF_BlueprintReadOnly=0x10, CPF_Net=0x20, CPF_EditFixedSize=0x40, CPF_Parm=0x80, CPF_OutParm=0x100, CPF_ZeroConstructor=0x200, CPF_ReturnParm=0x400, CPF_DisableEditOnTemplate=0x800, CPF_Transient=0x2000, CPF_Config=0x4000, CPF_DisableEditOnInstance=0x10000, CPF_EditConst=0x20000, CPF_GlobalConfig=0x40000, CPF_InstancedReference=0x80000, CPF_DuplicateTransient=0x200000, CPF_SubobjectReference=0x400000, CPF_SaveGame=0x1000000, CPF_NoClear=0x2000000, CPF_ReferenceParm=0x8000000, CPF_BlueprintAssignable=0x10000000, CPF_Deprecated=0x20000000, CPF_IsPlainOldData=0x40000000, CPF_RepSkip=0x80000000, CPF_RepNotify=0x100000000, CPF_Interp=0x200000000, CPF_NonTransactional=0x400000000, CPF_EditorOnly=0x800000000, CPF_NoDestructor=0x1000000000, CPF_AutoWeak=0x4000000000, CPF_ContainsInstancedReference=0x8000000000, CPF_AssetRegistrySearchable=0x10000000000, CPF_SimpleDisplay=0x20000000000, CPF_AdvancedDisplay=0x40000000000, CPF_Protected=0x80000000000, CPF_BlueprintCallable=0x100000000000, CPF_BlueprintAuthorityOnly=0x200000000000, CPF_TextExportTransient=0x400000000000, CPF_NonPIEDuplicateTransient=0x800000000000, CPF_ExposeOnSpawn=0x1000000000000, CPF_PersistentInstance=0x2000000000000, CPF_UObjectWrapper=0x4000000000000, CPF_HasGetValueTypeHash=0x8000000000000, CPF_NativeAccessSpecifierPublic=0x10000000000000, CPF_NativeAccessSpecifierProtected=0x20000000000000, CPF_NativeAccessSpecifierPrivate=0x40000000000000, CPF_SkipSerialization=0x80000000000000

EFunctionFlags (Script.h:104): FUNC_None=0, FUNC_Final=0x1, FUNC_RequiredAPI=0x2, FUNC_BlueprintAuthorityOnly=0x4, FUNC_BlueprintCosmetic=0x8, FUNC_Net=0x40, FUNC_NetReliable=0x80, FUNC_NetRequest=0x100, FUNC_Exec=0x200, FUNC_Native=0x400, FUNC_Event=0x800, FUNC_NetResponse=0x1000, FUNC_Static=0x2000, FUNC_NetMulticast=0x4000, FUNC_UbergraphFunction=0x8000, FUNC_MulticastDelegate=0x10000, FUNC_Public=0x20000, FUNC_Private=0x40000, FUNC_Protected=0x80000, FUNC_Delegate=0x100000, FUNC_NetServer=0x200000, FUNC_HasOutParms=0x400000, FUNC_HasDefaults=0x800000, FUNC_NetClient=0x1000000, FUNC_DLLImport=0x2000000, FUNC_BlueprintCallable=0x4000000, FUNC_BlueprintEvent=0x8000000, FUNC_BlueprintPure=0x10000000, FUNC_EditorOnly=0x20000000, FUNC_Const=0x40000000

EClassCastFlags (ObjectMacros.h:305): CASTCLASS_None=0 ... CASTCLASS_UObject=0x10000, CASTCLASS_UFunction=0x80000, CASTCLASS_UClass=0x20, CASTCLASS_AActor=0x10000000000, etc. (full uint64 table above)

4.22 enum delta: EObjectFlags drops RF_StrongRefOnFrame (0x1000000); EInternalObjectFlags drops HadReferenceKilled (1<<31), adds `//~ UnusedFlag = 1 << 31` comment; AllFlags excludes HadReferenceKilled. EClassFlags/EPropertyFlags/EFunctionFlags/EClassCastFlags unchanged.

## 4.22 (deltas vs 4.21)
| fact | value | cite | conf |
| overall | 4.22 core-uobject structure identical to 4.21 except noted deltas | both | certain |
| UObjectBaseUtility | IsA simplified: UCLASS_FAST_ISA_COMPARE_WITH_OUTERWALK fast path removed; IsChildOfWorkaround added; GetParentNativeClass added; USE_LIGHTWEIGHT_UOBJECT_STATS_FOR_HITCH_DETECTION added | 4.22:.../UObjectBaseUtility.h | certain |
| NameTypes | TNameEntryArray max 4M names (was 2M); FNameEntry member order swapped; FName CompositeComparisonValue removed; operator== bitwise &; FName ctor bSplitName param | 4.22:.../NameTypes.h:517,127-133,687,938 | certain |
| Class.h | FStructBaseChain added (USTRUCT_FAST_ISCHILDOF_IMPL); UStruct conditional inheritance; IsChildOf uses struct chain; extra #include ReflectedTypeAccessors.h / FallbackStruct.h | 4.22:.../Class.h | certain |
| UnrealType.h | UArrayProperty CountBytes const; GetKeyPtr drops +KeyOffset; FScriptSetHelper::FindElementPtrFromHash added; UObjectPropertyBase serialize-context param; USoftObjectProperty NetSerializeItem/LoadObjectPropertyValue | 4.22:.../UnrealType.h | certain |
| EObjectFlags | RF_StrongRefOnFrame removed | 4.22:.../ObjectMacros.h | certain |
| EInternalObjectFlags | HadReferenceKilled removed; UnusedFlag=1<<31 comment | 4.22:.../ObjectMacros.h | certain |
| sections 12-20 | not re-verified for 4.22; assume unchanged vs 4.21 unless listed above | — | estimate |

### 12-20 (4.21) — not fully verified (marked UNKNOWN where not read)
| section | status | paths checked | conf |
| 12 Containers/math | UNKNOWN (TArray Data/Num/Max, TSparseArray, TSet/TMap, FString, FText, FGuid, FVector/FRotator/FQuat/FTransform/FLinearColor/FColor, FMalloc virtuals, FMemory) | Source/Runtime/Core/Public/Containers/*, Math/*, Hal/* | unknown |
| 13 Engine framework | UNKNOWN (AActor/APawn/... net role members, FActorSpawnParameters, UWorld::SpawnActor, UWorld::Listen) | Source/Runtime/Engine/Classes/Engine/*Actor*.h, World.h | unknown |
| 14 Networking | CoreNetTypes.h ELifetimeCondition read; UNetDriver/UIpNetDriver/UNetConnection/UChannel/UActorChannel/UControlChannel UNKNOWN; NMT_* UNKNOWN | Source/Runtime/CoreUObject/Public/UObject/CoreNetTypes.h read; NetDriver.h/ActorChannel.h located not read | unknown (partial) |
| 15 GameMode lifecycle | UNKNOWN | Source/Runtime/Engine/Classes/GameFramework/*Mode*.h | unknown |
| 16 Console | IConsoleManager/IConsoleVariable/FindConsoleVariable read (HAL/IConsoleManager.h); GEngine->Exec, UEngine::Exec/Tick/GetMaxTickRate, UWorld::Tick UNKNOWN | Source/Runtime/Core/Public/HAL/IConsoleManager.h read | partial |
| 17 GAS | UNKNOWN | Plugins/Runtime/GameplayAbilities/* | unknown |
| 18 Misc | UNKNOWN | Source/Runtime/Engine/Classes/Engine/*.h | unknown |
| 19 Anchors | UNKNOWN (cpp literal strings: Object.cpp ProcessEvent, World.cpp SpawnActor, NetDriver.cpp InitListen/TickFlush/ServerReplicateActors, NetConnection.cpp SendRawBunch, ActorChannel.cpp ReplicateActor, GameMode.cpp PreLogin/Login/PostLogin, etc.) | not read | unknown |
| 20 Structurals | UNKNOWN | — | unknown |

---

Draft written: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\ue_context\_drafts\group_B.md
