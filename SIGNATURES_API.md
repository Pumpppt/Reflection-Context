# SIGNATURES_API.md — exact signatures of §4.3 targets per version

Calling convention: MSVC x64 (Win64). `this` pointer passed in RCX; first integer/pointer args in RDX/R8/R9; float args in XMM0-XMM3; return in RAX. `__cdecl` default for C++; `PURE_VIRTUAL` macros expand to a body that crashes. Signatures below are header declarations; bodies live in `.cpp` files that are NOT in the source tree (engine source ships headers only), so `.cpp`-level signatures are `derived`/unverified unless marked `certain` from a header.

## UObject::ProcessEvent (all versions)
`virtual void ProcessEvent( UFunction* Function, void* Parms );`
- 4.16: Object.h:988 ; 4.19/4.20: same ; 4.21: Object.h:1052 ; 4.23: Object.h:1152 ; 4.26: Object.h:1202 ; 5.0: Object.h (ProcessEvent present, decl line not re-verified) ; 5.1: same as 5.0 ; 5.2: Object.h:1388 ; 5.3/5.4: same region (Object.h:~1417 in 5.4) ; 5.5: assumed unchanged (unknown).
Slot: `8 + position among UObject's shipping virtual declarations` (see VTABLES.md). `derived`, verify at runtime.

## UObject::ProcessConsoleExec (all versions)
`virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor)`
- inline body calls `CallFunctionByNameWithArguments(Cmd, Ar, Executor)`. 4.16: Object.h:1032-1035 ; 4.21: :1096 ; 4.23: :1195 ; 4.26: :1245 ; 5.x: present (line shifts).

## UFunction::Invoke / UFunction::Exec (all versions)
`void UFunction::Invoke(UObject* Obj, FFrame& Stack, RESULT_DECL)`
- 4.16: Class.h:1329-1372 ; 4.21: Class.h ; 4.23: Class.h:1467 ; 4.26: Class.h:1785 (impl Class.cpp:5577) ; 5.0: Class.h:1960 (impl Class.cpp:5901) ; 5.2: Class.h:1789 ; 5.4: Class.h:1860.
No `UFunction::Exec` member located in any version (4.16-5.4). VM dispatch via `ProcessEvent` → native `Func` / `exec*` functions declared in Object.h.

## StaticFindObject / StaticFindObjectFast / StaticLoadObject / StaticLoadClass / StaticConstructObject_Internal / NewObject / FindObject / LoadObject
Declarations in `Runtime/CoreUObject/Public/UObject/UObjectGlobals.h` (4.16:188-221) and `UObject.h`/`Object.h`. Exact per-parameter signatures NOT re-read per version → UNKNOWN. `StaticFindObject` iterates the object array + name hash; `StaticLoadObject` wraps `StaticConstructObject_Internal` + linker load. `NewObject` internals: `StaticAllocateObject` → constructor → `AddObject` (name hash + object array). See UNKNOWN.md for runtime check (reflection: find `UObject::StaticFindObject` UFunction, read its `Func`).

## UWorld::SpawnActor (signatures, World.h)
`AActor* SpawnActor(UClass* WorldClass, const FVector* Location=NULL, const FRotator* Rotation=NULL, const FActorSpawnParameters& SpawnParameters=FActorSpawnParameters())`
`AActor* SpawnActor(UClass* WorldClass, const FTransform* Transform, const FActorSpawnParameters& ...)`
`AActor* SpawnActorAbsolute(...)` ; template `T* SpawnActor<UClass>(...)` ; `T* SpawnActorDeferred(UClass*, const FTransform&, AActor* Owner=NULL, APawn* Instigator=NULL, ...)`
- 4.16/4.23: World.h:2948-2949,2958,2969,3034. Per-version line shifts only. `SpawnActorInternal`/`SpawnActorDeferred` bodies in World.cpp (not in tree) → UNKNOWN.

## FMemory::Malloc / Realloc / Free
`FORCEINLINE void* FMemory::Malloc(SIZE_T Count, uint32 Alignment=0)` → `GMalloc->Malloc(...)`; `Realloc`, `Free` similar (inline wrappers, HAL/MemoryBase.h / HAL/UnrealMemory.h). `GMalloc` extern `class FMalloc* GMalloc;` (MemoryBase.h:28). `FMalloc` virtual declaration order (5.x): `Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize, Trim, SetupTLSCachesOnCurrentThread` (MemoryBase.h:78-147).

## UWorld::Listen (listen-server start)
`bool UWorld::Listen( FURL& InURL );` — 4.23: World.h:2895 (present in 4.16-4.24, line shifts). `UIpNetDriver::InitListen` / `UNetDriver::InitListen` / `UNetDriver::SetWorld` / `UNetDriver::TickFlush` / `UNetDriver::PostTickFlush` / `UNetDriver::ServerReplicateActors` / `UNetConnection::SendRawBunch` / `UActorChannel::ReplicateActor` — signatures NOT located in headers read → UNKNOWN (see UNKNOWN.md; net .cpp not in tree).

## UWorld::NotifyAcceptingConnection / NotifyAcceptedConnection
`virtual bool NotifyAcceptingChannel(class UChannel* Channel) override;` / `virtual void NotifyAcceptedConnection(class UNetConnection* Connection) override;` — 4.23: World.h:3149-3150 (declared on UWorld/UEngine; impl not verified).

## AGameModeBase / AGameMode lifecycle (signatures confirmed)
`AGameModeBase::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)` (GameModeBase.h:61, 4.23)
`AGameModeBase::PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` (:285)
`AGameModeBase::Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` (:305)
`AGameModeBase::PostLogin(APlayerController* NewPlayer)` (:308)
`AGameModeBase::HandleStartingNewPlayer(APlayerController* NewPlayer)` (:340)
`AGameModeBase::RestartPlayer(AController* NewPlayer)` (:414)
`AGameModeBase::SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot)` (:431) [BlueprintNativeEvent]
`AGameModeBase::StartPlay()` (:155)
`AGameMode::ReadyToStartMatch()` (GameMode.h:92) [BlueprintNativeEvent] ; `StartMatch()` (:55) ; `EndMatch()` (:59) ; `Tick(float DeltaSeconds)` (:243)
4.24 adds `InitGameState()` (:68), `RestartPlayerAtPlayerStart()` (:418), `RestartPlayerAtTransform()` (:422).

## UAbilitySystemComponent::GiveAbility / InternalTryActivateAbility / TryActivateAbility
Located under `Plugins/Runtime/GameplayAbilities/Public/AbilitySystemComponent.h` (present 4.26+, members not extracted) → signatures UNKNOWN (see UNKNOWN.md). 4.16-4.24: GameplayAbilities plugin absent/not located.

## UEngine::GetMaxTickRate / UEngine::Tick / UWorld::Tick
`virtual float UEngine::GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const;` — 4.16: Engine.h:1796 ; 4.23: Engine.h:2100. Overrides in `UGameEngine` (GameEngine.h:124) / `UEditorEngine` (EditorEngine.h:808).
`virtual void UEngine::Tick( float DeltaSeconds, bool bIdleMode ) PURE_VIRTUAL(UEngine::Tick,);` — 4.23: Engine.h:2063. `UWorld::Tick` not located (UNKNOWN).

## Console manager lookup
`virtual IConsoleVariable* IConsoleManager::FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0;` — HAL/IConsoleManager.h:648 (4.23). `IConsoleVariable : public IConsoleObject` (:265). `GEngine->Exec` / `UEngine::Exec` not located → UNKNOWN.

## FEngineVersion / FApp::GetBuildVersion / GEngineVersion / FNetworkVersion / ENGINE_VERSION macros
Not located in the on-disk headers (Build-version info is UBT-injected; `GEngineVersion` absent from engine tree, only `FEngineVersion::Current()` referenced) → UNKNOWN. Build string format (release branch + changelist) appears in `Build\Build.version` (Major.Minor.Patch + BranchName + CompatibleChangelist), cited per version in SOURCE_LAYOUT.md.

## Per-version signature summary
| Target | 4.16 | 4.21 | 4.23 | 4.26 | 5.0 | 5.2 | 5.4 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ProcessEvent | Object.h:988 | :1052 | :1152 | :1202 | present | :1388 | :1417 |
| GetWorld | :456 (WITH_ENGINE) | :498 | :540 | :579 | :641 | :695 | :696 |
| ProcessConsoleExec | :1032 | :1096 | :1195 | :1245 | present | present | present |
| UFunction::Invoke | Class.h:1329 | Class.h | :1467 | :1785 | :1960 | :1789 | :1860 |
| SpawnActor | World.h:2948 | — | :2948 | — | — | — | — |
| Listen | World.h:2895 | — | :2895 | — | — | — | — |
| GetMaxTickRate | Engine.h:1796 | — | Engine.h:2100 | — | — | — | — |
| FindConsoleVariable | IConsoleManager.h:648 | — | :648 | — | — | — | — |

Em dash = not located for that version in this pass (see UNKNOWN.md).
