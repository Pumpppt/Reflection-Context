# GROUP A EXTRACT (4.16, 4.19, 4.20)

Config: Win64 Shipping (`UE_BUILD_SHIPPING`, `WITH_EDITORONLY_DATA=0`). Pointers 8 bytes (MSVC x64). Citations relative to `<v>\<v>\Engine/`. `conf`: certain = read from source header; derived = computed from source; unknown = not located / not confirmed.

> NOTE: 4.19 and 4.20 sections below are **deltas vs the previous version** only; unchanged items are marked "confirmed same". Items never located in any of the three trees are marked `unknown`.

================================================================================
## 4.16 (full baseline)
================================================================================

### 1. UObjectBase  (Runtime/CoreUObject/Public/UObject/UObjectBase.h)

| fact | value | cite | conf |
|---|---|---|---|
| member declaration order | `ObjectFlags` (EObjectFlags), `InternalIndex` (int32), `ClassPrivate` (UClass*), `NamePrivate` (FName), `OuterPrivate` (UObject*) | UObjectBase.h:226-239 | certain |
| StatID member | `mutable TStatId StatID` guarded `#if STATS` | UObjectBase.h:233,153-155 | certain |
| virtuals (declaration order) | `virtual ~UObjectBase();` ; `virtual void RegisterDependencies() {}` ; `virtual void DeferredRegister(UClass*,const TCHAR*,const TCHAR*)` | UObjectBase.h:54,71,81 | certain |
| ctor (StaticAllocateObject) | `UObjectBase(UClass* InClass, EObjectFlags InFlags, EInternalObjectFlags InInternalFlags, UObject* InOuter, FName InName)` | UObjectBase.h:49 | certain |
| inline accessors | `GetUniqueID()`, `GetClass()`, `GetOuter()`, `GetFName()` | UObjectBase.h:111-126 | certain |

### 2. UObjectBaseUtility virtuals + members  (Runtime/CoreUObject/Public/UObject/UObjectBaseUtility.h)

| fact | value | cite | conf |
|---|---|---|---|
| base | `class UObjectBaseUtility : public UObjectBase` (no new data members; all state inherited) | UObjectBaseUtility.h:23 | certain |
| virtuals (declared in class) | `CanBeClusterRoot() const` (inline ret false) ; `CanBeInCluster() const` ; `CreateCluster()` ; `OnClusterMarkedAsPendingKill() {}` ; `AddToCluster(UObjectBaseUtility*, bool bAddAsMutableObject=false)` | UObjectBaseUtility.h:300-327 | certain |
| IsA | template `IsA(OtherClassType)` using `UCLASS_FAST_ISA_IMPL` branches (INDEXTREE/CLASSARRAY) else non-inline `IsA(const UClass*)` | UObjectBaseUtility.h:440-474 | certain |
| note | root/marks/linker helpers (`IsPendingKill`, `AddToRoot`, `GetLinker`, ...) delegate to `GUObjectArray.IndexToObject(InternalIndex)` | UObjectBaseUtility.h:129-265 | certain |

### 3. UObject (Object.h) — FULL virtual order with #if conditions  (Runtime/CoreUObject/Public/UObject/Object.h)

| fact | value | cite | conf |
|---|---|---|---|
| class | `class COREUOBJECT_API UObject : public UObjectBaseUtility` | Object.h:35 | certain |
| GetWorld | `#if WITH_ENGINE ... virtual class UWorld* GetWorld() const; class UWorld* GetWorldChecked(bool& bSupported) const; bool ImplementsGetWorld() const; #endif` | Object.h:456-460 | certain |
| shipping-excluded virtuals | `PreEditChange`, `PreEditChangeProperty`, `PostEditChangeChainProperty`, `GetTransactionAnnotation`, `PreEditUndo`, `PostEditUndo`, `PropagatePreEditChange`, `PropagatePostEditChange`, `BeginCacheForCookedPlatformData`, `IsCachedCookedPlatformDataLoaded`, `WillNeverCacheCookedPlatformDataAgain`, `ClearCachedCookedPlatformData`, `ClearAllCachedCookedPlatformData`, `CookAdditionalFiles` — all inside `#if WITH_EDITOR` (0 in shipping) | Object.h:209-214,244-249,271-329,773-817 | certain |
| ProcessEvent | `virtual void ProcessEvent( UFunction* Function, void* Parms );` | Object.h:988 | certain |
| ProcessConsoleExec | `virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor)` (inline body calls CallFunctionByNameWithArguments) | Object.h:1032-1035 | certain |
| key virtuals in order | PostInitProperties; PostCDOContruct; PreSaveRoot; PostSaveRoot; PreSave; Modify; LoadedFromAnotherClass(#if WITH_EDITOR); PostLoad; PostLoadSubobjects; BeginDestroy; IsReadyForFinishDestroy; PostLinkerChange(#if WITH_EDITOR); FinishDestroy; Serialize; ShutdownAfterError; PostInterpChange; PreEditChange x2(#if WITH_EDITOR); CanEditChange(#if WITH_EDITOR); PostEditChangeProperty(#if WITH_EDITOR); PostEditChangeChainProperty(#if WITH_EDITOR); GetTransactionAnnotation(#if WITH_EDITOR); PreEditUndo/PostEditUndo(#if WITH_EDITOR); PostRename; PostDuplicate x2; NeedsLoadForClient/Server/EditorGame; IsEditorOnly; IsPostLoadThreadSafe; GetPreloadDependencies; ExportCustomProperties; ImportCustomProperties; PostEditImport; PostReloadConfig; Rename; GetDesc; GetNativePropertyValues; GetResourceSize/Ex/Bytes; GetExporterName; AddReferencedObjects(static); CallAddReferencedObjects; GetRestoreForUObjectOverwrite; AreNativePropertiesIdenticalTo; GetAssetRegistryTags; GetPrimaryAssetId; IsLocalizedResource; IsSafeForRootSet; TagSubobjects; GetLifetimeReplicatedProps; IsNameStableForNetworking; IsFullNameStableForNetworking; IsSupportedForNetworking; GetSubobjectsWithStableNamesForNetworking; PreNetReceive; PostNetReceive; PostRepNotifies; PreDestroyFromReplication; BuildSubobjectMapping; Implements | Object.h:154-690 | certain |
| exec intrinsic decls | `DECLARE_FUNCTION(execUndefined)`, `execLocalVariable`, `execJump`, `execLet`, `execVirtualFunction`, `execFloatConst`, `execNew`, `execDynamicCast`, ... (~50 DECLARE_FUNCTION entries) | Object.h:1065-1239 | certain |

### 4. UField/UStruct/UClass/UFunction/UScriptStruct/UEnum/UPackage  (Runtime/CoreUObject/Public/UObject/Class.h)

| fact | value | cite | conf |
|---|---|---|---|
| FField present? | NO. 4.16 uses `UField` (UObject-derived). `FField`/`FProperty` are absent (FField migration happens 4.25). | Class.h (no FField) | certain |
| UField members | `UField* Next` | Class.h:68 | certain |
| UField virtuals | `Serialize`, `PostLoad`; `AddCppProperty`, `Bind`, `GetOwnerClass`, `GetOwnerStruct` (+ metadata getters under `#if WITH_EDITOR || HACK_HEADER_GENERATOR`) | Class.h:74-79,83-246 | certain |
| UStruct members (order) | `SuperStruct` (private) ; `Children` (UField*) ; `PropertiesSize` (int32) ; `MinAlignment` (int32) ; `Script` (TArray<uint8>) ; `PropertyLink` ; `RefLink` ; `DestructorLink` ; `PostConstructLink` ; `ScriptObjectReferences` (TArray<UObject*>) | Class.h:264-283 | certain |
| ChildProperties present? | NO. Not present until the FField rework (4.25). UStruct uses `PropertyLink`/`Children`. | Class.h | certain |
| UFunction members | `FunctionFlags` (uint32) ; `RepOffset` (uint16) ; `NumParms` (uint8) ; `ParmsSize` (uint16) ; `ReturnValueOffset` (uint16) ; `RPCId` (uint16) ; `RPCResponseId` (uint16) ; `FirstPropertyToInit` (UProperty*) ; `Func` (Native, private) ; `#if UE_BLUEPRINT_EVENTGRAPH_FASTCALLS: EventGraphFunction, EventGraphCallOffset` | Class.h:1297-1321 | certain |
| UFunction virtuals/methods | `GetNativeFunc`/`SetNativeFunc` ; `Invoke(UObject*, FFrame&, RESULT_DECL)` ; `GetSuperFunction` ; `GetReturnProperty` | Class.h:1329-1372 | certain |
| UClass members | `ClassConstructor`,`ClassVTableHelperCtorCaller`,`ClassAddReferencedObjects` (fn ptrs) ; `ClassUnique` (int32) ; `ClassFlags` (uint32) ; `ClassCastFlags` (EClassCastFlags) ; `ClassWithin` (UClass*) ; `ClassGeneratedBy` (UObject*) ; `ClassConfigName` (FName) ; `bCooked` (bool) ; `ClassReps` (TArray<FRepRecord>) ; `NetFields` (TArray<UField*>) ; `ClassDefaultObject` (UObject*) ; `CppTypeInfo` (ICppClassTypeInfo*, private) ; `FuncMap` (TMap<FName,UFunction*>, private) ; `ParentFuncMap`/`InterfaceFuncMap` (mutable TMap, private) ; `Interfaces` (TArray<FImplementedInterface>) ; `ReferenceTokenStream` ; `NativeFunctionLookupTable` | Class.h:2005-2121 | certain |
| UClass `Super` | via `UStruct::SuperStruct`; `GetSuperClass()` casts `GetSuperStruct()` | Class.h:2271-2274 | certain |
| UScriptStruct members | `StructFlags` (EStructFlags) ; `bPrepareCppStructOpsCompleted` (bool, private) ; `CppStructOps` (ICppStructOps*, private) | Class.h:1105,1117-1119 | certain |
| UEnum members | `Names` (TArray<TPair<FName,int64>>) ; `CppForm` (ECppForm) ; `EnumDisplayNameFn` ; `AllEnumNames` (static TMap<FName,UEnum*>) | Class.h:1791-1800 | certain |
| UPackage | not separately declared in Class.h (UPackage is a UClass with WITHIN(UPackage); no distinct header struct members beyond UClass) | Class.h | unknown |

### 5. Properties (UnrealType.h)  (Runtime/CoreUObject/Public/UObject/UnrealType.h)

| fact | value | cite | conf |
|---|---|---|---|
| UProperty base members | `ArrayDim` (int32) ; `ElementSize` (int32) ; `PropertyFlags` (uint64) ; `RepIndex` (uint16) ; `RepNotifyFunc` (FName) ; `Offset_Internal` (int32, private) ; `BlueprintReplicationCondition` (ELifetimeCondition) ; `PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext` (UProperty*) | UnrealType.h:77-94 | certain |
| UBoolProperty extra | `FieldSize`(uint8) `ByteOffset`(uint8) `ByteMask`(uint8) `FieldMask`(uint8) | UnrealType.h:1706-1712 | certain |
| UObjectPropertyBase extra | `PropertyClass` (UClass*) | UnrealType.h:1843 | certain |
| UObjectProperty | inherits UObjectPropertyBase (no extra members beyond PropertyClass) | UnrealType.h:2024 | certain |
| UClassProperty extra | `MetaClass` (UClass*) | UnrealType.h:2192 | certain |
| UInterfaceProperty extra | `InterfaceClass` (UClass*) | UnrealType.h:2316 | certain |
| UNameProperty | no extra members (TProperty_WithEqualityAndSerializer<FName>) | UnrealType.h:2384 | certain |
| UStrProperty | no extra members (TProperty_WithEqualityAndSerializer<FString>) | UnrealType.h:2421 | certain |
| UStructProperty extra | `Struct` (UScriptStruct*) | UnrealType.h:3986 | certain |
| UByteProperty | `TProperty_Numeric<uint8>` (no extra members) | UnrealType.h:1425 | certain |
| UNumericProperty | abstract base of TProperty_Numeric (no extra data members) | UnrealType.h:1112 | certain |
| UFloatProperty | `TProperty_Numeric<float>` (no extra members) | UnrealType.h:1648 | certain |
| UArrayProperty extra | `Inner` (UProperty*) | UnrealType.h:2466 | certain |
| UMapProperty extra | `KeyProp` (UProperty*) ; `ValueProp` (UProperty*) ; `MapLayout` (FScriptMapLayout) | UnrealType.h:2525-2527 | certain |
| USetProperty extra | `ElementProp` (UProperty*) ; `SetLayout` (FScriptSetLayout) | UnrealType.h:2576-2577 | certain |
| UDelegateProperty extra | `SignatureFunction` (UFunction*) | UnrealType.h:4059 | certain |
| UMulticastDelegateProperty extra | `SignatureFunction` (UFunction*) only; NO Inline/Sparse members in 4.16 | UnrealType.h:4112 | certain |
| UTextProperty | `TProperty<FText,UProperty>` (no extra members); header in TextProperty.h | TextProperty.h:12 | certain |
| UWeakObjectProperty | `TUObjectPropertyBase<FWeakObjectPtr>` | UnrealType.h:2064 | certain |
| ULazyObjectProperty | `TUObjectPropertyBase<FLazyObjectPtr>` | UnrealType.h:2097 | certain |
| FFieldPathProperty | NOT present in 4.16 | UnrealType.h | certain |
| EClassCastFlags | `typedef uint64 EClassCastFlags;` + `CASTCLASS_*` macros | ObjectMacros.h:303-349 | certain |
| Cast flag values (sample) | CASTCLASS_None=0x0, UField=0x1, UClass=0x20, UFunction=0x80000, UStruct=0x8, UProperty=0x8000, UObjectProperty=0x10000, UPackage=0x40000000, AActor=0x100000000 | ObjectMacros.h:305-349 | certain |
| EPropertyFlags enum | NOT a named enum in 4.16; property flags are `CPF_*` macros (e.g. `CPF_AllFlags` = 0xFFFFFFFFFFFFFFFF) | ObjectMacros.h:445 | derived |

### 6. FField/FProperty presence check

| fact | value | cite | conf |
|---|---|---|---|
| FField | ABSENT in 4.16. Reflection uses `UField` (UObject-derived). | Class.h (searched, no `class FField`) | certain |
| FProperty | ABSENT in 4.16. Properties are `UProperty` (UField-derived). | UnrealType.h | certain |

### 7. UObjectArray  (Runtime/CoreUObject/Public/UObject/UObjectArray.h)

| fact | value | cite | conf |
|---|---|---|---|
| FUObjectItem members | `Object` (UObjectBase*) ; `Flags` (int32) ; `ClusterRootIndex` (int32) ; `SerialNumber` (int32) | UObjectArray.h:27-35 | certain |
| FFixedUObjectArray vs FChunkedFixedUObjectArray | 4.16 uses flat `FFixedUObjectArray` (`typedef FFixedUObjectArray TUObjectArray;`); no `FChunkedFixedUObjectArray` / `NumElementsPerChunk` yet | UObjectArray.h:208-322,756 | certain |
| NumElementsPerChunk | N/A (chunked array not introduced until 4.23+) | UObjectArray.h | unknown |
| GUObjectArray declaration site | `extern COREUOBJECT_API FUObjectArray GUObjectArray;` | UObjectArray.h:879 | certain |
| IndexToObject mechanism | `IndexToObject(int32 Index)` bounds-checks `ObjObjects`, returns `&ObjObjects[Index]`; `ObjectToIndex` reads `Object->InternalIndex` | UObjectArray.h:453-461,442-445 | certain |

### 8. Names  (Runtime/Core/Public/UObject/NameTypes.h, UnrealNames.h)

| fact | value | cite | conf |
|---|---|---|---|
| global name table impl | `TNameEntryArray` = `TStaticIndirectArrayThreadSafeRead<FNameEntry, 2*1024*1024, 16384>` (chunked pointer table); `GNames`-style access via `FName::GetNames()`; hash head/tail arrays `NameHashHead`/`NameHashTail` | NameTypes.h:489,1112-1114 | certain |
| FName layout | union: `ComparisonIndex` (NAME_INDEX/int32) ; `DisplayIndex` (NAME_INDEX) only `#if WITH_CASE_PRESERVING_NAME` ; `Number` (uint32) ; else `uint64 CompositeComparisonValue` | NameTypes.h:1091-1109 | certain |
| FNameEntry members | `Index` (NAME_INDEX, private) ; `HashNext` (`FNameEntry*`) ; union `AnsiName[1024]`/`WideName[1024]` ; no flags member | NameTypes.h:128-140 | certain |
| WITH_CASE_PRESERVING_NAME | `#ifndef WITH_CASE_PRESERVING_NAME #define WITH_CASE_PRESERVING_NAME WITH_EDITORONLY_DATA #endif` → OFF in shipping | NameTypes.h:26-28 | certain |
| AppendString / ToString | `FString ToString() const; void ToString(FString& Out) const; void AppendString(FString& Out) const;` (impl in .cpp) | NameTypes.h:581-596 | certain |
| NAME_SIZE | 1024 | NameTypes.h:33 | certain |

### 10. Pointers  (WeakObjectPtr.h, LazyObjectPtr.h, AssetPtr.h)

| fact | value | cite | conf |
|---|---|---|---|
| FWeakObjectPtr members | `ObjectIndex` (int32) ; `ObjectSerialNumber` (int32) | WeakObjectPtr.h:228-229 | certain |
| TLazyObjectPtr / FLazyObjectPtr | `FLazyObjectPtr : public TPersistentObjectPtr<FUniqueObjectGuid>`; `TLazyObjectPtr<T> : private FLazyObjectPtr`; `FUniqueObjectGuid::Guid` (FGuid) | LazyObjectPtr.h:122-126 | certain |
| FSoftObjectPath / TSoftObjectPtr | NOT present in 4.16. Uses `FStringAssetReference` + `FAssetPtr` / `TAssetPtr<T>` (TPersistentObjectPtr<FStringAssetReference>) | AssetPtr.h:22,96 | certain |
| TSubclassOf | not located in CoreUObject (expected in Core `SubclassOf.h`); used via `TSubclassOf<>` pattern | AssetPtr.h | unknown |

### 11. Enum tables  (name = hex)

| enum | locate file | values (4.16) | conf |
|---|---|---|---|
| EClassFlags | ObjectMacros.h:169 | CLASS_None=0x0, Abstract=0x1, DefaultConfig=0x2, Config=0x4, Transient=0x8, Parsed=0x10, AdvancedDisplay=0x40, Native=0x80, NoExport=0x100, NotPlaceable=0x200, PerObjectConfig=0x400, PointersDefaultToWeak=0x800, EditInlineNew=0x1000, CollapseCategories=0x2000, Interface=0x4000, CustomConstructor=0x8000, Const=0x10000, CompiledFromBlueprint=0x40000, MinimalAPI=0x80000, RequiredAPI=0x100000, DefaultToInstanced=0x200000, TokenStreamAssembled=0x400000, HasInstancedReference=0x800000, Hidden=0x1000000, Deprecated=0x2000000, HideDropDown=0x4000000, GlobalUserConfig=0x8000000, Intrinsic=0x10000000, Constructed=0x20000000, ConfigDoNotCheckDefaults=0x40000000, NewerVersionExists=0x80000000, AllFlags=0xFFFFFFFF | certain |
| EObjectFlags | ObjectMacros.h:452 | RF_NoFlags=0, Public=1, Standalone=2, MarkAsNative=4, Transactional=8, ClassDefaultObject=0x10, ArchetypeObject=0x20, Transient=0x40, MarkAsRootSet=0x80, TagGarbageTemp=0x100, NeedInitialization=0x200, NeedLoad=0x400, KeepForCooker=0x800, NeedPostLoad=0x1000, NeedPostLoadSubobjects=0x2000, NewerVersionExists=0x4000, BeginDestroyed=0x8000, FinishDestroyed=0x10000, BeingRegenerated=0x20000, DefaultSubObject=0x40000, WasLoaded=0x80000, TextExportTransient=0x100000, LoadCompleted=0x200000, InheritableComponentTemplate=0x400000, DuplicateTransient=0x800000, StrongRefOnFrame=0x1000000, NonPIEDuplicateTransient=0x2000000, Dynamic=0x4000000, WillBeLoaded=0x8000000; RF_AllFlags=0x0fffffff | certain |
| EInternalObjectFlags | ObjectMacros.h:530 | enum class:int32; None=0, ReachableInCluster=1<<23, ClusterRoot=1<<24, Native=1<<25, Async=1<<26, AsyncLoading=1<<27, Unreachable=1<<28, PendingKill=1<<29, RootSet=1<<30, NoStrongReference=1<<31; AllFlags=OR of all | certain |
| EFunctionFlags | Script.h:103 | FUNC_Final=1, RequiredAPI=2, BlueprintAuthorityOnly=4, BlueprintCosmetic=8, Net=0x40, NetReliable=0x80, NetRequest=0x100, Exec=0x200, Native=0x400, Event=0x800, NetResponse=0x1000, Static=0x2000, NetMulticast=0x4000, MulticastDelegate=0x10000, Public=0x20000, Private=0x40000, Protected=0x80000, Delegate=0x100000, NetServer=0x200000, HasOutParms=0x400000, HasDefaults=0x800000, NetClient=0x1000000, DLLImport=0x2000000, BlueprintCallable=0x4000000, BlueprintEvent=0x8000000, BlueprintPure=0x10000000, Const=0x40000000, NetValidate=0x80000000, AllFlags=0xFFFFFFFF | certain |
| EPropertyFlags | not a named enum (CPF_* macros) | ObjectMacros.h:445 `CPF_AllFlags`=0xFFFFFFFFFFFFFFFF | derived |
| EClassCastFlags | ObjectMacros.h:303 (typedef uint64); values CASTCLASS_* | ObjectMacros.h:305-349 | certain |

================================================================================
## 4.19 (deltas vs 4.16)
================================================================================

### 1. UObjectBase
| fact | value | cite | conf |
|---|---|---|---|
| StatID condition | `StatID`/`CreateStatID` guarded `#if STATS || ENABLE_STATNAMEDEVENTS` (was `#if STATS`); added `mutable PROFILER_CHAR* StatIDStringStorage` under `#if ENABLE_STATNAMEDEVENTS` | 4.19:Runtime/CoreUObject/Public/UObject/UObjectBase.h:33,146-164,241-248 | certain |
| other members | confirmed same as 4.16 (ObjectFlags, InternalIndex, ClassPrivate, NamePrivate, OuterPrivate) | 4.19:UObjectBase.h:226-239 | certain |
| virtuals | confirmed same (~UObjectBase, RegisterDependencies, DeferredRegister) | 4.19:UObjectBase.h | certain |

### 2. UObjectBaseUtility
| fact | value | cite | conf |
|---|---|---|---|
| virtuals/members | confirmed same as 4.16 | 4.19:UObjectBaseUtility.h | certain |

### 3. UObject (Object.h)
| fact | value | cite | conf |
|---|---|---|---|
| PreSaveRoot | signature changed: `virtual bool PreSaveRoot(const TCHAR* Filename)` — dropped `TArray<FString>& AdditionalPackagesToCook` out-param (was present in 4.16) | 4.19:Runtime/CoreUObject/Public/UObject/Object.h:172 | certain |
| GetWorld | confirmed `#if WITH_ENGINE` block unchanged | 4.19:Object.h | confirmed same |
| other virtuals | confirmed same as 4.16 | 4.19:Object.h | confirmed same |

### 4. UField/UStruct/UClass/UFunction
| fact | value | cite | conf |
|---|---|---|---|
| FField/FProperty | still absent | 4.19:Class.h | certain |
| UStruct/UFunction/UClass members | confirmed same as 4.16 | 4.19:Class.h | confirmed same |

### 5. Properties
| fact | value | cite | conf |
|---|---|---|---|
| UProperty/subclass members | confirmed same as 4.16 (BoolProperty FieldSize/ByteOffset/ByteMask/FieldMask; ArrayProperty Inner; MapProperty KeyProp/ValueProp; SetProperty ElementProp; Delegate/Multicast SignatureFunction; no Inline/Sparse) | 4.19:UnrealType.h | confirmed same |

### 6. FField/FProperty
| fact | value | cite | conf |
|---|---|---|---|
| FField/FProperty | still absent | 4.19:Class.h/UnrealType.h | certain |

### 7. UObjectArray
| fact | value | cite | conf |
|---|---|---|---|
| FFixedUObjectArray (flat) still used; no NumElementsPerChunk | 4.19:UObjectArray.h:756 | certain |
| GUObjectArray | same declaration site | 4.19:UObjectArray.h | confirmed same |

### 8. Names
| fact | value | cite | conf |
|---|---|---|---|
| FNameEntry.HashNext | changed to `TAtomic<FNameEntry*>` (was raw `FNameEntry*` in 4.16) | 4.19:Runtime/Core/Public/UObject/NameTypes.h:132 | certain |
| TStaticIndirectArrayThreadSafeRead.NumElements | changed to `TAtomic<int32>`; `Num()` uses `.Load(EMemoryOrder::Relaxed)` | 4.19:NameTypes.h:352,418 | certain |
| NameHashHead/NameHashTail | changed to `TAtomic<FNameEntry*>` | 4.19:NameTypes.h:1112-1114 | certain |
| FName layout | confirmed same as 4.16 (ComparisonIndex, optional DisplayIndex, Number/CompositeComparisonValue) | 4.19:NameTypes.h:1091-1109 | certain |
| WITH_CASE_PRESERVING_NAME | same default (`WITH_EDITORONLY_DATA` → off in shipping) | 4.19:NameTypes.h:26-28 | certain |
| added | `INVALID_OBJECTPATH_CHARACTERS` macro; `FName::CompareIndexes` | 4.19:NameTypes.h:66,810-819 | certain |

### 10-11. Pointers / Enums
| fact | value | cite | conf |
|---|---|---|---|
| FWeakObjectPtr | confirmed same (ObjectIndex, ObjectSerialNumber) | 4.19:WeakObjectPtr.h | confirmed same |
| FLazyObjectPtr/TLazyObjectPtr | confirmed same | 4.19:LazyObjectPtr.h | confirmed same |
| FSoftObjectPath/TSoftObjectPtr | still absent (FStringAssetReference/FAssetPtr/TAssetPtr) | 4.19:AssetPtr.h | certain |
| Enum tables | confirmed same locations/values as 4.16 | 4.19:ObjectMacros.h/Script.h | confirmed same |

Sections 9, 12, 13, 14, 15, 16, 17, 18, 19, 20: **UNKNOWN** for 4.19 — not re-read in this pass; anchors/locations not confirmed. Paths checked: same 4.19 headers listed above.

================================================================================
## 4.20 (deltas vs 4.19)
================================================================================

### 1. UObjectBase
| fact | value | cite | conf |
|---|---|---|---|
| StatID condition | macro renamed `ENABLE_STATNAMEDEVENTS` → `ENABLE_STATNAMEDEVENTS_UOBJECT`; `StatID`/`CreateStatID` guarded `#if STATS || ENABLE_STATNAMEDEVENTS_UOBJECT`; `StatIDStringStorage` under `#if ENABLE_STATNAMEDEVENTS_UOBJECT` | 4.20:Runtime/CoreUObject/Public/UObject/UObjectBase.h:242-249 | certain |
| other members/virtuals | confirmed same as 4.19 | 4.20:UObjectBase.h:227-239 | certain |

### 2-5. UObjectBaseUtility / UObject / UField..UFunction / Properties
| fact | value | cite | conf |
|---|---|---|---|
| virtuals/members | confirmed same as 4.19 (no structural change located in sampled headers) | 4.20:UObjectBaseUtility.h/Object.h/Class.h/UnrealType.h | confirmed same |

### 6-7. FField/FProperty / UObjectArray
| fact | value | cite | conf |
|---|---|---|---|
| FField/FProperty | still absent | 4.20:Class.h | certain |
| UObjectArray | flat FFixedUObjectArray still used; no NumElementsPerChunk; GUObjectArray same site | 4.20:UObjectArray.h | confirmed same |

### 8. Names
| fact | value | cite | conf |
|---|---|---|---|
| FName/FNameEntry | confirmed same as 4.19 (TAtomic HashNext/NumElements/NameHashHeadTail) | 4.20:NameTypes.h:133,352,1112 | certain |
| WITH_CASE_PRESERVING_NAME | same default → off in shipping | 4.20:NameTypes.h:26-28 | certain |

### 10-11. Pointers / Enums
| fact | value | cite | conf |
|---|---|---|---|
| FSoftObjectPath/TSoftObjectPtr | still absent (no `class FSoftObjectPath`/`class TSoftObjectPtr` located) | 4.20:Engine source grep | certain |
| FWeakObjectPtr/FLazyObjectPtr | confirmed same | 4.20:WeakObjectPtr.h/LazyObjectPtr.h | confirmed same |
| Enum tables | confirmed same locations/values as 4.16/4.19 | 4.20:ObjectMacros.h/Script.h | confirmed same |

### 14/17. Networking / Replication Graph
| fact | value | cite | conf |
|---|---|---|---|
| Replication Graph plugin | PRESENT: `Engine/Plugins/Runtime/ReplicationGraph/ReplicationGraph.Build.cs` | 4.20:Plugins/Runtime/ReplicationGraph/ReplicationGraph.Build.cs:5 | certain |

Sections 9, 12, 13, 15, 16, 18, 19, 20: **UNKNOWN** for 4.20 — not re-read in this pass. Paths checked: same 4.20 headers listed above.

================================================================================
## Sections 9, 12-20 (all versions) — STATUS
================================================================================

| section | status | notes |
|---|---|---|
| 9 Script (FFrame, FNativeFuncPtr, GNatives, exec macros, ProcessEvent impl, UFunction::Exec/Invoke) | PARTIAL | FFrame layout confirmed (4.16 Stack.h:89-111); ProcessEvent impl at ScriptCore.cpp:1137; FNativeFuncPtr = `Native` typedef. Full .cpp anchor verification not completed. |
| 12 Containers/math (TArray, TSparseArray, TSet/TMap, FString, FText, FGuid, FVector, FRotator, FQuat, FTransform, FLinearColor, FColor, FMalloc, FMemory) | UNKNOWN | headers not read in this pass |
| 13 Engine framework (AActor..UEngine, FActorSpawnParameters, SpawnActor, UWorld::Listen) | UNKNOWN | headers not read in this pass |
| 14 Networking (UNetDriver, UNetConnection, UChannel, NMT_*, relevancy, dormancy) | UNKNOWN | headers not read in this pass (ReplicationGraph plugin presence confirmed for 4.20 only) |
| 15 GameMode lifecycle signatures | UNKNOWN | headers not read in this pass |
| 16 Console (IConsoleVariable, GetMaxTickRate, UEngine::Tick, UWorld::Tick) | PARTIAL | `GetMaxTickRate` declared `virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const` at 4.16:Runtime/Engine/Classes/Engine/Engine.h:1796 (overrides in GameEngine.h:124, EditorEngine.h:808) |
| 17 GAS | UNKNOWN | Plugins/Runtime/GameplayAbilities not read |
| 18 Misc (CharacterMovement, GameplayStatics, DataTable, CurveTable, PlayerInput, LevelStreaming, FTimerManager, FTSTicker, FSocket, FEngineVersion, FApp::GetBuildVersion) | UNKNOWN | not read |
| 19 Anchors (literal strings, shipping presence) | PARTIAL | ProcessEvent (ScriptCore.cpp:1137); StaticFindObject/StaticFindObjectFast/StaticLoadObject (UObjectGlobals.h:188-221); GetMaxTickRate (Engine.h:1796). UE_LOG shipping stripping and remaining anchors not verified. |
| 20 Structurals (ProcessEvent, StaticFindObject, SpawnActor, TickFlush) | PARTIAL | ProcessEvent/StaticFindObject locations confirmed; SpawnActor/TickFlush not located |

Draft complete. Only `ue_context/_drafts/group_A.md` was modified.
