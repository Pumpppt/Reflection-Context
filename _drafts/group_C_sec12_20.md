# GROUP C SECTIONS 12-20 (4.23, 4.24)

Source roots:
- 4.23: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.23\UnrealEngine-4.23\Engine
- 4.24: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-4.24\UnrealEngine-4.24\Engine
Config: Win64 Shipping (UE_BUILD_SHIPPING=1). Pointers 8 bytes.

## 4.23

### 12. Containers/math

| Type | Members (decl) | File:line |
|------|----------------|-----------|
| TArray | Data via `AllocatorInstance.GetAllocation()`; `Num() -> ArrayNum`; `Max() -> ArrayMax` (private `int32 ArrayNum; int32 ArrayMax;`) | Containers/Array.h:546-560 (GetData), members ~520-530 |
| TSparseArray | `Data` (TArray<FElementOrFreeListLink>), `AllocationFlags` (FBitArray), `FirstFreeIndex` (int32), `NumFreeIndices` (int32) | Containers/SparseArray.h:1055-1065 |
| TSetElement | `Value` (ElementType), `HashNextId` (mutable FSetElementId), `HashIndex` (mutable int32) | Containers/Set.h:153-159 |
| FString | wraps `TArray<TCHAR>` (FStringData / allocator-backed) | Containers/UnrealString.h (FString) |
| FText | `TextData` (TSharedRef<ITextData>), `Flags` (uint32) | Internationalization/Text.h:724-727 |
| FGuid | `A, B, C, D` (uint32) | Misc/Guid.h:333-342 |
| FVector | `X, Y, Z` (float) | Math/Vector.h:34-40 |
| FRotator | `Pitch, Yaw, Roll` (float) | Math/Rotator.h:22-28 |
| FQuat | `X, Y, Z, W` (float) | Math/Quat.h:33-42 |
| FTransform (non-vectorized) | `Rotation` (FQuat), `Translation` (FVector), `Scale3D` (FVector) | Math/TransformNonVectorized.h:34-38 |
| FTransform (vectorized) | `Rotation, Translation, Scale3D` (VectorRegister each) | Math/TransformVectorized.h:42-46 |
| FLinearColor | `R, G, B, A` (float) | Math/Color.h:33-36 |
| FColor | `B, G, R, A` (uint8, little-endian) | Math/Color.h:422-425 |
| FMalloc (virtual order) | `Malloc`, `Realloc`, `Free`, `QuantizeSize`, `GetAllocationSize` | HAL/MemoryBase.h:82-119 |
| FMemory (static wrappers) | `Memmove, Memcmp, Memset, Memzero, Memcpy, BigBlockMemcpy, StreamingMemcpy, Memswap, SystemMalloc, SystemFree, Malloc, Realloc, Free, GetAllocSize, QuantizeSize, Trim` | HAL/UnrealMemory.h:84-219 |

Notes: `FString` is allocator-backed TArray<TCHAR> (no fixed member list exposed). `FTransform` uses VectorRegister under SIMD; logical members are Rotation FQuat / Translation FVector / Scale3D FVector.

### 13. Engine framework key members

AActor (GameFramework/Actor.h):
- `RemoteRole` (TEnumAsByte<ENetRole>, accessed as NetRole) :366; `Role` :448
- `bReplicates` (uint8 bit) :292; `bNetLoadOnClient` :195; `bOnlyRelevantToOwner` :154; `bNetUseOwnerRelevancy` :199
- `NetUpdateFrequency` (float) :486; `NetPriority` (float) :494; `NetCullDistanceSquared` (float) :478
- `NetDormancy` (TEnumAsByte<ENetDormancy>) :452
- `Owner` (AActor*) :431; `Instigator` (APawn*) :548; `bHidden` (uint8 bit) :142

ULevel: `Actors` (TArray<AActor*>) — Engine/Level.h:377

UWorld (Engine/World.h):
- `PersistentLevel` (ULevel*) :870; `GameState` (AGameStateBase*) :1160; `AuthorityGameMode` (AGameModeBase*) :1156
- `NetDriver` (UNetDriver*) :874; `LevelCollections` (FLevelCollection) :1176; `OwningGameInstance` (UGameInstance*) :1207

UGameInstance (Engine/GameInstance.h): `LocalPlayers` (TArray<ULocalPlayer*>) :141; `WorldContext` (FWorldContext) :124

UEngine (Engine/Engine.h): `GameViewport`, `EngineClients`, `NetDriver`, `ViewFamilies`, `TextureStreaming`, etc. (large; see Engine.h:300-700)

ULocalPlayer (Engine/LocalPlayer.h): `ViewportClient` (UGameViewportClient*) :180; `Origin` :183; `Size` :186; `LastViewLocation` :189; `ControllerId` :212; `CachedUniqueNetId` :176

UGameEngine (Engine/GameEngine.h): `GameInstance` (UGameInstance*) :36; `MaxDeltaTime` :29; `ServerFlushLogInterval` :33

FActorSpawnParameters members in order (World.h:492-538): `Name`, `Template`, `Owner`, `Instigator`, `OverrideLevel`, `SpawnCollisionHandlingOverride`, `bRemoteOwned:1`, `bNoFail:1`, `bDeferConstruction:1`, `bAllowDuringConstructionScript:1`, `[bTemporaryEditorActor:1, bHideFromSceneOutliner:1 (editor-only)]`, `ObjectFlags` (EObjectFlags)

UWorld::SpawnActor signatures (World.h:2948-2999):
- `AActor* SpawnActor( UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters() );` (2948)
- `AActor* SpawnActor( UClass* Class, FTransform const* Transform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters());` (2958)
- `AActor* SpawnActorAbsolute( UClass* Class, FTransform const& AbsoluteTransform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters());` (~2970)
- Templated `SpawnActor<T>` overloads; `SpawnActorDeferred` (3034)

UWorld::Listen: exists — `bool Listen( FURL& InURL );` (World.h:2895)

### 14. Networking

UNetDriver (Engine/NetDriver.h):
- `ServerConnection` (UNetConnection*) :694; `ClientConnections` (TArray<UNetConnection*>) :698; `MappedClientConnections` (FConnectionMap) :704
- `NetDriverName` (FName) :755; `World` (UWorld*) :728 (no `WorldContext` member on UNetDriver)
- `InitListen` (PURE_VIRTUAL) :1123; `ServerReplicateActors` :1177; `TickFlush` :1213

UIpNetDriver (Plugins/Online/OnlineSubsystemUtils/.../Classes/IpNetDriver.h):
- `Socket` (FSocket*) :43 (the listen socket; no `ListenSocket` member named as such)
- `InitListen` override :52 `virtual bool InitListen( FNetworkNotify* InNotify, FURL& LocalURL, bool bReuseAddressAndPort, FString& Error )`

UNetConnection (Engine/NetConnection.h):
- `State` (EConnectionState) :327; `Channels` / `OpenChannels` (TArray<UChannel*>) :265, :445
- `SendRawBunch` : `ENGINE_API int32 SendRawBunch( FOutBunch& Bunch, bool InAllowMerge );` :975 (NetConnection.h); def NetConnection.cpp:2447

UChannel (Engine/Channel.h): `Connection` (UNetConnection*), `ChIndex` (int32), `OpenTime`, `bClosed`, `bPendingClose`

UControlChannel (Engine/ControlChannel.h): `bNeedsEndingInspection`; `QueuedMessages` (TArray<FQueuedControlMessage>); `MAX_QUEUED_CONTROL_MESSAGES` = 32768

UActorChannel (Engine/ActorChannel.h): `Actor` (AActor*), `ActualRemoteRole`, `Connection`, `Channel`, `ReplicationFlags`; `ReplicateActor` defined in DataChannel.cpp:2730 `int64 UActorChannel::ReplicateActor()` (decl ActorChannel.h)

NMT_* enum (Engine/Public/Net/DataChannel.h:397-437), ordered values:
- NMT_Hello=0, NMT_Welcome=1, NMT_Upgrade=2, NMT_Challenge=3, NMT_Netspeed=4, NMT_Login=5, NMT_Failure=6, NMT_Join=9, NMT_JoinSplit=10, NMT_Skip=12, NMT_Abort=13, NMT_PCSwap=15, NMT_ActorChannelFailure=16, NMT_DebugText=17, NMT_NetGUIDAssign=18, NMT_SecurityViolation=19, NMT_GameSpecific=20, NMT_EncryptionAck=21, NMT_BeaconWelcome=25, NMT_BeaconJoin=26, NMT_BeaconAssignGUID=27, NMT_BeaconNetGUIDAck=28

FNetViewer (GameFramework/WorldSettings.h:229): `Connection`, `InViewer`, `ViewTarget`, `ViewLocation`, `ViewDir`; fwd-declared Actor.h:33

FReplicationFlags (Engine/EngineTypes.h:3398)

FActorPriority (Engine/NetDriver.h:491): `Priority` (float), `ActorInfo` (FNetworkObjectInfo*), `Channel` (UActorChannel*), `DestructionInfo`

FNetworkObjectInfo / FNetworkObjectList (Engine/NetworkObjectList.h): `FNetworkObjectInfo` :15 (`Actor`, `WeakActor`, `NextUpdateTime`, `LastNetReplicateTime`, `OptimalNetUpdateDelta`, `LastNetUpdateTime`, `DormantConnections`, `RecentlyDormantConnections`, `bPendingNetUpdate`, `bForceRelevantNextUpdate`, `bDirtyForReplay`, `ForceRelevantFrame`); `FNetworkObjectList` :113 (`FNetworkObjectSet`, `AddInitialObjects`, `FindOrAdd`, `Find`, `Remove`)

FRepLayout (Engine/Public/Net/RepLayout.h): fwd-declared :27; full struct in GameplayEffect-independent net layout code; located in Public/Net/RepLayout.h

Relevancy: `AActor::IsNetRelevantFor` — Actor.h:2093 (virtual); checks `Owner` among other relevance criteria.

Dormancy: `ENetDormancy` enum (Engine/EngineTypes.h:2833): `DORM_Never`, `DORM_Awake`, `DORM_DormantAll`, `DORM_DormantPartial`, `DORM_Initial`, `DORM_MAX`. `AActor::SetNetDormancy` declared Actor.h:2186 (def in Actor.cpp).

Listen/accept path:
- `UWorld::Listen` exists: `bool Listen( FURL& InURL );` (World.h:2895)
- `UIpNetDriver::InitListen`: IpNetDriver.h:52 (decl), IpNetDriver.cpp:484 (def)
- `NotifyAcceptingConnection` / `NotifyAcceptedConnection`: `FNetworkNotify` interface (Public/Delegates/NetworkDelegates.h:61, 68); implemented in `UWorld` (World.h:3148-3149; defs World.cpp:4687 NotifyAcceptingConnection, 4710 NotifyAcceptedConnection) and `UPendingNetGame` (Classes/Engine/PendingNetGame.h:83-84)

Replication Graph plugin: present — Plugins/Runtime/ReplicationGraph (replication graph source present). Entry points: `UReplicationGraph` (ReplicationGraph.h), `ServerReplicateActors` delegation (UNetDriver::ServerReplicateActors checks `ReplicationDriver`, NetworkDriver.cpp:4311-4314).

### 15. GameMode lifecycle signatures (GameFramework/GameModeBase.h, GameMode.h)

| Function | Signature | virtual? | File:line |
|----------|-----------|----------|-----------|
| InitGame | `virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage);` | virtual | GameModeBase.h:61 |
| PreLogin | `virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);` | virtual | GameModeBase.h:285 |
| Login | `virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);` | virtual | GameModeBase.h:305 |
| PostLogin | `virtual void PostLogin(APlayerController* NewPlayer);` | virtual | GameModeBase.h:308 |
| HandleStartingNewPlayer | `void HandleStartingNewPlayer(APlayerController* NewPlayer);` | non-virtual (calls _Implementation) | GameModeBase.h:340 |
| RestartPlayer | `virtual void RestartPlayer(AController* NewPlayer);` | virtual | GameModeBase.h:414 |
| SpawnDefaultPawnFor | `APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot);` | non-virtual | GameModeBase.h:431 |
| StartPlay | `virtual void StartPlay();` | virtual | GameModeBase.h:155 |
| ReadyToStartMatch | `bool ReadyToStartMatch();` (BlueprintNativeEvent) | non-virtual native | GameMode.h:92 (AGameMode) |
| StartMatch | `virtual void StartMatch();` | virtual | GameMode.h:55 (AGameMode) |
| EndMatch | `virtual void EndMatch();` | virtual | GameMode.h:59 (AGameMode) |
| Tick | `virtual void Tick(float DeltaSeconds) override;` | virtual | GameMode.h:243 (AGameMode) |

Match state: owned by `AGameModeBase` (`FName MatchState` + `SetMatchState`, GameMode.h:73-76), replicated through `AGameStateBase` (`AGameStateBase::MatchState`).

### 16. Console

IConsoleManager / IConsoleVariable / FConsoleVariableBase: HAL/IConsoleManager.h
- `IConsoleVariable` interface (GetInt/GetFloat/GetString/Set) :265-325
- `FConsoleVariableBase` — NOT present in 4.23 (only template `FConsoleVariable` at :1053 friend); UNKNOWN as a distinct type
- `FindConsoleVariable` : `virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0;` — IConsoleManager.h:648

`GEngine->Exec` → `UEngine::Exec` (Engine.h:1971): `virtual bool Exec( UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog ) override;`

`UObject::ProcessConsoleExec` (CoreUObject/Public/UObject/Object.h:1195): `virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor);`

`UEngine::Tick` (Engine.h:2063): `virtual void Tick( float DeltaSeconds, bool bIdleMode ) PURE_VIRTUAL(UEngine::Tick,);`

`UWorld::Tick` (World.h:2653): `void Tick( ELevelTick TickType, float DeltaSeconds );`

`UEngine::GetMaxTickRate` (Engine.h:2100): `virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const;`

### 17. GAS (Plugins/Runtime/GameplayAbilities)

UAbilitySystemComponent (Public/AbilitySystemComponent.h):
- `ActivatableAbilities` type `FGameplayAbilitySpecContainer`, member `ActivatableAbilities` :1404 (accessor `GetActivatableAbilities() -> ActivatableAbilities.Items` :974-981)
- `ActiveGameplayEffects` (`FActiveGameplayEffectsContainer`) :1560
- `GiveAbility` : `FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec& AbilitySpec);` :871
- `GiveAbilityAndActivateOnce` : `FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(const FGameplayAbilitySpec& AbilitySpec);` :874
- `TryActivateAbility` : `bool TryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, bool bAllowRemoteActivation = true);` :917
- `InternalTryActivateAbility` : `bool InternalTryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, FPredictionKey InPredictionKey = FPredictionKey(), UGameplayAbility ** OutInstancedAbility = nullptr, FOnGameplayAbilityEnded::FDelegate* OnGameplayAbilityEndedDelegate = nullptr, const FGameplayEventData* TriggerEventData = nullptr);` :1006

FGameplayAbilitySpec members in order (Public/GameplayAbilitySpec.h:215-310): `Handle`, `Ability` (UGameplayAbility*), `Level` (int32), `InputID` (int32), `SourceObject` (UObject*), `ActiveCount` (uint8), `InputPressed:1`, `RemoveAfterActivation:1`, `PendingRemove:1`, `ActivationInfo` (FGameplayAbilityActivationInfo), `NonReplicatedInstances` (TArray<UGameplayAbility*>), `ReplicatedInstances` (TArray<UGameplayAbility*>), `GameplayEffectHandle` (FActiveGameplayEffectHandle), `SetByCallerTagMagnitudes` (TMap<FGameplayTag,float>)

FGameplayAbilitySpecHandle: `Handle` (int32) (GameplayAbilitySpec.h:25-67)

FGameplayAbilitySpecContainer: `Items` (TArray<FGameplayAbilitySpec>), `Owner` (UAbilitySystemComponent*) (GameplayAbilitySpec.h:313-355)

FActiveGameplayEffectsContainer: `Owner` (UAbilitySystemComponent*), `OwnerIsNetAuthority` (bool), `OnActiveGameplayEffectRemovedDelegate` (GameplayEffect.h:1488)

FGameplayTag: `TagName` (FName) (Runtime/GameplayTags/Classes/GameplayTagContainer.h:250)

FGameplayTagContainer: `GameplayTags` (TArray<FGameplayTag>) (GameplayTagContainer.h:833)

FGameplayEffectSpec basics: Public/GameplayEffect.h:910 (Def, EffectContext, Duration, Period, SetByCaller magnitudes, modified attributes)

UGameplayAbility key members (Public/Abilities/GameplayAbility.h): `AbilitySpec` (FGameplayAbilitySpec*), instancing policy, activation info, etc.

### 18. Misc

UCharacterMovementComponent (GameFramework/CharacterMovementComponent.h):
- `Velocity` (FVector) :2719; `MaxWalkSpeed` (float) :253; `GroundFriction` (float) :243; `Acceleration` (FVector) :617; `MaxAcceleration` (float) :273

ACharacter/UCharacterMovementComponent `ServerMove_Implementation` (CharacterMovementComponent.h:2295):
`virtual void ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode);`
(ACharacter::ServerMove_Implementation calls CharacterMovement->ServerMove_Implementation; see header comments :2285-2287)

FSavedMove → `FSavedMove_Character` (CharacterMovementComponent.h:2517): members include `CustomTimeDilation`, `JumpKeyHoldTime`, `MovementMode`, `StartPackedMovementMode`, `StartLocation`, `StartVelocity`, `StartRotation`, `SavedLocation`, `SavedRotation`, `SavedVelocity`, `Acceleration`, `MaxSpeed`, `RootMotionMovement`, `SavedRootMotion`, etc. (:2545-2610)

UGameplayStatics key statics (Classes/Kismet/GameplayStatics.h):
- `GetActorOfClass` :90; `GetAllActorsOfClass` :99; `GetAllActorsOfClassWithTag` :127
- `GetPlayerController` :137; `GetPlayerControllerFromID` :141; `GetPlayerControllerID` :176
- `GetGameMode` :231 (`AGameModeBase*`); `GetGameState` :235 (`AGameStateBase*`)
- `BeginDeferredActorSpawnFromClass` :67

UKismetSystemLibrary (Classes/Kismet/KismetSystemLibrary.h):
- `GetPathName` :104; `GetDisplayName` :110; `PrintString` :363; `ExecuteConsoleCommand` :400; `QuitGame` :436; `Delay` :449; `K2_SetTimer` :650; `K2_SetTimerDelegate` :488

UDataTable: `RowStruct` (`UScriptStruct* RowStruct`) (Classes/Engine/DataTable.h:70); base row struct `FTableRowBase` :33

UCurveTable: `RowMap` (`TMap<FName, FRealCurve*>`), `CurveTableMode` (Classes/Engine/CurveTable.h:39-56)

UPlayerInput: `FKeyBind` {`Key`, `Command`, `Control`, `Shift`, `Alt`, `Cmd`, `bIgnoreCtrl`} (Classes/GameFramework/PlayerInput.h:29-60)

ULevelStreaming: `LoadedLevel` (ULevel*) :510; `PendingUnloadLevel` :514; `FolderPath` :520; `CachedWorldAssetPackageFName` :524; `CachedLoadedLevelPackageName` :527

`UWorld::UpdateLevelStreaming` (World.h:2465): `void UpdateLevelStreaming();`

FTimerManager (Engine/Public/TimerManager.h): `ActiveTimerHeap` :436; `PausedTimerSet` :438; `PendingTimerSet` :440; `ObjectToTimers` :442; `CurrentlyExecutingTimer` :448; `SetTimer/ClearTimer/PauseTimer` :191-291

FTimerHandle: `Handle` (int32) (Classes/Engine/EngineTypes.h:2904-2921)

FTicker (= FTSTicker in 4.23): `GetCoreTicker()`, `AddTicker`, `RemoveTicker`, `Tick(float)` (Core/Public/Containers/Ticker.h:24-108)

FSocket/ISocketSubsystem/FInternetAddr headers:
- `FSocket`: Sockets.h (Runtime/Sockets/Public/Sockets.h)
- `ISocketSubsystem`: SocketSubsystem.h / SocketSubsystemModule.h (`GetSocketSubsystem` :40)
- `FInternetAddr`: IPAddress.h (Runtime/Sockets/Public/IPAddress.h)

FEngineVersion / FEngineVersionBase (Core/Public/Misc/EngineVersionBase.h, EngineVersion.h):
- `FEngineVersionBase`: `Major` (uint16) :77, `Minor` :80, `Patch` :83, `Changelist` (uint32) :86 (protected); getters `GetMajor/GetMinor/GetPatch/GetChangelist` :39-59
- `FEngineVersion : public FEngineVersionBase`: adds `Branch` (FString) :58; `Current()` :194 (EngineVersion.cpp); `CompatibleWith()` :199

`FApp::GetBuildVersion`: `static const TCHAR* GetBuildVersion();` (Core/Public/Misc/App.h:58)

`GEngineVersion`: NOT present in Engine source (only in Programs/IOS/UDKRemote main.mm:13 `int GEngineVersion = 1;`); engine uses `FEngineVersion::Current()` instead — UNKNOWN for Engine tree

`FNetworkVersion` (Core/Public/Misc/NetworkVersion.h:53): `GetLocalNetworkVersion` :75, `GetEngineNetworkProtocolVersion` :65, `GetGameNetworkProtocolVersion` :66, `IsNetworkCompatible` :86

`ENGINE_VERSION_*` macros: NOT in Build.h (Build.h has UE_BUILD_* config macros). Version macros `ENGINE_MAJOR_VERSION`/`ENGINE_MINOR_VERSION`/`ENGINE_PATCH_VERSION` are defined by BuildSettings/UBT (BuildSettings.Build.cs:14-15) and consumed in EngineVersion.cpp:11; not as public macros in Build.h — UNKNOWN as Build.h macros.

### 19. Anchors (literal strings + file:line + shipping presence)

Shipping rules (Build.h): `DO_CHECK=0` in shipping (check/checkf/ensure compiled out unless editor); `USE_LOGGING_IN_SHIPPING=0` (UE_LOG stripped unless `WITH_EDITOR` shipping or `ALLOW_CONSOLE_IN_SHIPPING`).

| Anchor | Function def | Literal string(s) + file:line | Shipping |
|--------|--------------|-------------------------------|----------|
| ProcessEvent | `UObject::ProcessEvent` ScriptCore.cpp:1748 | `checkf("%s  Function: '%s'")` :1750; `checkf("Cannot call UnrealScript ... while PostLoading")` :1751; `UE_LOG(LogScriptCore, Warning, "Cannot call UnrealScript ... while stopped at a breakpoint.")` :1781 | checkf stripped; UE_LOG stripped (editor-only logging) |
| StaticFindObjectFast | `StaticFindObjectFast` UObjectGlobals.cpp:277 | `UE_LOG(LogUObjectGlobals, Fatal, "Illegal call to StaticFindObjectFast() while serializing...")` :281 | stripped |
| StaticFindObject | `StaticFindObject` UObjectGlobals.cpp:299 | `UE_LOG(LogUObjectGlobals, Fatal, "Illegal call to StaticFindObject() while serializing object data!")` :305 | stripped |
| StaticLoadObject | `StaticLoadObject` UObjectGlobals.cpp:882 | `UE_LOG(LogUObjectGlobals, Warning, "Calling StaticLoadObject(...) during PostLoad ... may result in hitches")` :887 | stripped |
| UWorld::SpawnActor | decl World.h:2948 (def templated/inline) | no literal strings in def | n/a |
| FMemory::Malloc | wrapper `GMalloc->Malloc` UnrealMemory.h | no literal strings | n/a |
| UNetDriver::InitListen | `UIpNetDriver::InitListen` IpNetDriver.cpp:484 | `UE_LOG(LogNet, Warning, "Failed to init net driver ListenURL: %s: %s")` :488; `UE_LOG(LogNet, Log, "%s IpNetDriver listening on port %i")` :498 | stripped |
| UNetDriver::TickFlush | `UNetDriver::TickFlush` NetworkDriver.cpp:502 | `UE_LOG(LogNetTraffic, Verbose, "%s replicated %d actors")` :523 | stripped |
| ServerReplicateActors | `UNetDriver::ServerReplicateActors` NetworkDriver.cpp:4292 | `check( World )` :4316 | check stripped |
| UNetConnection::SendRawBunch | `UNetConnection::SendRawBunch` NetConnection.cpp:2447 | `check(!Bunch.ReceivedAck)` :2450; `check(!Bunch.IsError())` :2451 | stripped |
| UActorChannel::ReplicateActor | `UActorChannel::ReplicateActor` DataChannel.cpp:2730 | `check(Actor)` :2735; `check(!Closing)` :2736; `check(Connection)` :2737; `check(ActorWorld)` :2741 | stripped |
| UWorld::NotifyAcceptingConnection | `UWorld::NotifyAcceptingConnection` World.cpp:4687 | `UE_LOG(LogNet, Log, "NotifyAcceptingConnection: Client refused")` :4693; `"Server %s refused"` :4699; `"Server %s accept"` :4705 | stripped |
| UWorld::NotifyAcceptedConnection | `UWorld::NotifyAcceptedConnection` World.cpp:4710 | (no literal at def) | n/a |
| AGameModeBase::PreLogin | GameModeBase.cpp:625 | `TEXT("incompatible_unique_net_id")` :635 | not stripped (TEXT constant) |
| AGameModeBase::Login | GameModeBase.cpp:641 | `UE_LOG(LogGameMode, Log, "Login: Couldn't spawn player controller of class %s")` :653 | stripped |
| AGameModeBase::PostLogin | GameModeBase.cpp:950 | no literal strings | n/a |
| AGameModeBase::SpawnDefaultPawnFor | `SpawnDefaultPawnFor_Implementation` GameModeBase.cpp:1151 | no literal strings | n/a |
| AGameModeBase::ReadyToStartMatch | `ReadyToStartMatch_Implementation` GameMode.cpp:180 (AGameMode) | n/a | n/a |
| UAbilitySystemComponent::GiveAbility | AbilitySystemComponent_Abilities.cpp:232 | `check(Spec.Ability)` :234; `check(IsOwnerActorAuthoritative())` :235 | stripped |
| UAbilitySystemComponent::InternalTryActivateAbility | AbilitySystemComponent_Abilities.cpp:1132 | `ABILITY_LOG(Warning, "InternalTryActivateAbility called with invalid Handle!...")` :1140; `"valid handle but no matching ability..."` :1147 | ABILITY_LOG stripped |
| UEngine::GetMaxTickRate | `UEngine::GetMaxTickRate` UnrealEngine.cpp:8692 | no literal UE_LOG (uses CVars) | n/a |
| FindConsoleVariable | `FConsoleManager::FindConsoleVariable` ConsoleManager.cpp:1002 | no literal strings | n/a |
| FEngineVersion::Current | `FEngineVersion::Current` EngineVersion.cpp:194 | `return CurrentVersion;` :196 | n/a |
| FEngineVersion getters | `GetMajor/GetMinor/GetPatch` EngineVersionBase.h:42-57 | inline getters | n/a |

UE_LOG shipping stripping: `USE_LOGGING_IN_SHIPPING=0` (Build.h:179-180); in non-editor shipping, UE_LOG compiled out. `check`/`checkf`/`ensure` compiled out when `DO_CHECK=0` (Build.h:239-255) unless `WITH_EDITOR`.

### 20. Structurals (derived, 1-2 lines each)

- ProcessEvent: `UObject` dispatches a `UFunction` call natively or via script frame; derived — ScriptCore.cpp:1748.
- StaticFindObject: locates an optional `UObject` by class/package/name (no fatal if missing); derived — UObjectGlobals.cpp:299.
- SpawnActor: spawns an actor from a `UClass` at a transform with `FActorSpawnParameters`; derived — World.h:2948.
- TickFlush: flushes net driver outgoing bunches, drives `ServerReplicateActors` on server; derived — NetworkDriver.cpp:502.
- SendRawBunch: serializes one `FOutBunch` header+payload and writes to the connection send buffer; derived — NetConnection.cpp:2447.

## 4.24 (deltas vs 4.23)

All sections 12-14, 16-20: **no semantic delta** vs 4.23 (identical member names/types/order/signatures; only source line numbers shifted). FConsoleVariableBase remains absent. GEngineVersion remains absent from Engine tree. ENGINE_VERSION_* macros remain BuildSettings/UBT-defined, not in Build.h.

### 15. GameMode lifecycle — 4.24 additions (GameModeBase.h)

New in 4.24 vs 4.23:
- `virtual void InitGameState();` — GameModeBase.h:68 (4.23: absent)
- `virtual void RestartPlayerAtPlayerStart(AController* NewPlayer, AActor* StartSpot);` — GameModeBase.h:418 (4.23: absent)
- `virtual void RestartPlayerAtTransform(AController* NewPlayer, const FTransform& SpawnTransform);` — GameModeBase.h:422 (4.23: absent)

All other 4.23 Section 15 signatures unchanged in 4.24 (InitGame:61, PreLogin:285, Login:305, PostLogin:308, HandleStartingNewPlayer:340, RestartPlayer:414, SpawnDefaultPawnFor:431, StartPlay:155); `ReadyToStartMatch`/`StartMatch`/`EndMatch`/`Tick` remain on `AGameMode` (GameMode.h).

Sections completed (4.23): 12, 13, 14, 15, 16, 17, 18, 19, 20.
Sections UNKNOWN (4.23): FConsoleVariableBase (type absent), GEngineVersion (absent from Engine tree), ENGINE_VERSION_* macros (not in Build.h).
