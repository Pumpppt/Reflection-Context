# PITFALLS.md — traps noticed during extraction

## Inlined / header-only functions (certain)
- `UObjectBase::GetClass/GetOuter/GetFName/GetUniqueID` are `FORCEINLINE` — no symbol to hook; read the member directly.
- `UObject::ProcessConsoleExec` is inline (calls `CallFunctionByNameWithArguments`).
- `UObjectBaseUtility` flag helpers (`IsPendingKill`, `AddToRoot`, `GetInternalFlags`, …) are inline and delegate via `GUObjectArray.IndexToObject(InternalIndex)`.
- `FMemory::Malloc/Realloc/Free` are inline wrappers to `GMalloc`; hook `GMalloc` or `FMalloc::Malloc` virtual instead.
- `FFrame` accessors inline; `ProcessEvent`/`Invoke` are real virtuals (hookable via vtable slot).
- `ensure()` compiles out in shipping (AssertionMacros.h `#if !UE_BUILD_SHIPPING`); `check()` stays (crash). Do not rely on `ensure` text in shipping.

## Conditional members (layout traps)
- `UObjectBase.StatID` / `StatIDStringStorage`: only `#if STATS || ENABLE_STATNAMEDEVENTS_UOBJECT`. Off in shipping → smaller object.
- `FName.DisplayIndex`: only `#if WITH_CASE_PRESERVING_NAME` (defaults `WITH_EDITORONLY_DATA` → off in shipping). Shipping `FName` = 8 bytes (`ComparisonIndex`+`Number`); editor = 12 bytes.
- `UObject.GetWorld`: `#if WITH_ENGINE` — present in game builds (on by default), absent in pure-CoreUObject builds.
- Editor-only `UObject` virtuals (`PreEditChange*`, `PostEditChange*`, `BeginCacheForCookedPlatformData*`, `IsDataValid`, `CookAdditionalFiles*`, …) are absent in shipping → vtable slot count lower than the raw declaration count. Count only shipping-visible virtuals when computing slots (VTABLES.md formula).
- `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` defaults `WITH_EDITORONLY_DATA` → off in shipping; affects `FObjectPtr`/`TObjectPtr` ctor only.
- `UE_STORE_OBJECT_LIST_INTERNAL_INDEX` (5.4+): adds `ObjectListInternalIndex` to `UObjectBase` only when =1 (default 0).
- `UE_FNAME_OUTLINE_NUMBER` (5.1+): when set, `FName.Number` is not stored (compile error); default 0.

## Version-specific quirks
- 4.16: flat `FFixedUObjectArray` (no chunking); no `FField`/`FProperty`/`FSoftObjectPath`/`TSoftObjectPath` (uses `FStringAssetReference`/`FAssetPtr`/`TAssetPtr`); `FName` uses `CompositeComparisonValue` when case-preserving off; old `GNames` table.
- 4.19: `FNameEntry.HashNext` → `TAtomic`; thread-safe name table.
- 4.21: `EPropertyFlags` becomes a named enum; `UProperty.Script` is a *pointer* `TArray<uint8>*` (4.23+ uses by-value `TArray<uint8>`).
- 4.22: `UStruct` gains `FStructBaseChain` (fast `IsChildOf`); `RF_StrongRefOnFrame`/`HadReferenceKilled` dropped from flags.
- 4.23: `FNamePool` replaces `GNames` table; `FNameEntryHeader` bit layout changes (`bIsWide` + `Len`/`LowercaseProbeHash`); `ScriptObjectReferences` present.
- 4.24: same generation as 4.23; adds `AGameModeBase::InitGameState`/`RestartPlayerAtPlayerStart`/`RestartPlayerAtTransform`.
- 4.26: `FField`/`FProperty` migration DONE (present in 4.26, absent in 4.24 → boundary 4.25, not on disk); `UStruct.ChildProperties(FField*)` present; `Script` by-value; `UProperty` derived from `FField`.
- 5.0: Large World Coordinates → `FVector`/`FRotator`/`FQuat`/`FTransform` double; `FNamePoolShards=1024`; `FSoftObjectPath` still `FName AssetPathName`; `UE_WITH_OBJECT_HANDLE_LATE_RESOLVE` defined (ObjectHandle.h:13).
- 5.1: `UE_FNAME_OUTLINE_NUMBER` macro; `EFindName` deprecated on Number ctors; `FSoftObjectPath.AccessPathName` deprecated (use `GetAssetPathName()`).
- 5.2: `UObjectBase::GetFNameForStatID` virtual added; `FSoftObjectPath.AssetPath` = `FTopLevelAssetPath` (5.1+); math types aliased double via MathFwd.h.
- 5.3: Iris (`net.Iris.UseIrisReplication`) experimental; `ServerReplicateActors` bypassed but kept; `RegisterReplicationFragments` virtual (`#if UE_WITH_IRIS`).
- 5.4: `UObjectBase.ClassPrivate`/`OuterPrivate` → `TNonAccessTrackedObjectPtr<>`; optional `ObjectListInternalIndex`; `FOptionalProperty`/`FVerseValueProperty`/`UVerseVMClass` cast flags (VerseVM); `StructUtils` absent.
- 5.5: `AActor::NetUpdateFrequency`/`MinNetUpdateFrequency` deprecated (accessors); `StructUtils` present.

## Fortnite-fork unknowns (verify at runtime)
Everything the Fortnite fork might change: class layout, stripped/custom logging, custom net driver, EAC, custom `UNetDriver`, stripped `ensure`/`UE_LOG`, renamed CVars, removed virtuals. Marked `unknown, verify at runtime` throughout; see `UNKNOWN.md` with a suggested runtime check per item.

## Calling-convention / x64 notes
- MSVC x64: `this` in RCX, args in RDX/R8/R9, floats in XMM0-3, return in RAX. `__cdecl` default. Virtual calls go through the vtable; `ProcessEvent`/`Invoke` are real virtuals (hookable). `PURE_VIRTUAL` bodies crash — don't call unimplemented ones.
- `UObject::ProcessEvent` param block: caller-allocated `Parms` sized by `UFunction.ParmsSize`; out-parms via `FOutParmRec` chain (`Property`, `PropAddr`, `NextOutParm`); return value at `ReturnValueOffset`.
