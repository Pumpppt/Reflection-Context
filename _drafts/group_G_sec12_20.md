# GROUP G SECTIONS 12-20 (5.4, 5.5)
## 5.4
### 12. Containers/math

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| TArray | private members: `AllocatorInstance` (ElementAllocatorType, holds data via GetAllocation()), `ArrayNum` (SizeType), `ArrayMax` (SizeType). No direct `Data` member; `GetData()` returns `AllocatorInstance.GetAllocation()`. `Num()` returns ArrayNum; `Max()` returns ArrayMax. | 5.4:Runtime/Core/Public/Containers/Array.h:3231-3233,807-821 | certain |
| TSparseArray | private members: `Data` (DataType=TArray<FElementOrFreeListLink,...>), `AllocationFlags` (AllocationBitArrayType=TBitArray<...>), `FirstFreeIndex` (int32), `NumFreeIndices` (int32). `Num()` = Data.Num()-NumFreeIndices. | 5.4:Runtime/Core/Public/Containers/SparseArray.h:1116-1126 | certain |
| TSetElement | `TSetElement<InElementType>` extends `TSetElementBase` which declares `ElementType Value`, `mutable FSetElementId HashNextId`, `mutable int32 HashIndex`. | 5.4:Runtime/Core/Public/Containers/Set.h:181-187,226-258 | certain |
| TMap | Built on TSet/TSparseArray of TPair; element storage exposed via `Pairs` (TSparseArray) in TMapBase/TSortableMapBase. | 5.4:Runtime/Core/Public/Containers/Map.h:422-446,1161-1162 | certain |
| FString | `TArray<TCHAR>`-derived string; data owned through the allocator (FStringData). | 5.4:Runtime/Core/Public/Containers/UnrealString.h | certain |
| FText | Text localization type; members internal/opaque in public header (no simple R/G/B style layout exposed). | 5.4:Runtime/Core/Public/Containers/UnrealString.h | estimate |
| FGuid | `uint32 A, B, C, D`. | 5.4:Runtime/Core/Public/Misc/Guid.h:108-130 | certain |
| FVector | `struct FVector { double V[3]; }` (X=V[0],Y=V[1],Z=V[2] by index). | 5.4:Runtime/Core/Public/Math/Vector.isph:42-45 | certain |
| FRotator | `TRotator<double>`: `double Pitch, Yaw, Roll`. | 5.4:Runtime/Core/Public/Math/Rotator.h:45-51 | certain |
| FQuat | `TQuat<double>`: `double X, Y, Z, W`. | 5.4:Runtime/Core/Public/Math/Quat.h:48-57 | certain |
| FTransform | `TTransform<double>`: `Rotation` (TQuat<double>/FQuat), `Translation` (TVector<double>), `Scale3D` (TVector<double>). | 5.4:Runtime/Core/Public/Math/TransformNonVectorized.h:49-53 | certain |
| FLinearColor | `float R, G, B, A` (union with RGBA[4]). | 5.4:Runtime/Core/Public/Math/Color.h:47-61 | certain |
| FColor | union `{ uint8 B, G, R, A; uint32 Bits; }`. | 5.4:Runtime/Core/Public/Math/Color.h:479-484 | certain |
| FMalloc | virtual declaration order: `Malloc`, `TryMalloc`, `Realloc`, `TryRealloc`, `Free`, `QuantizeSize`, `GetAllocationSize` (GetAllocationSize exists, has default body returning false). | 5.4:Runtime/Core/Public/HAL/MemoryBase.h:79-133 | certain |
| FMemory | static wrappers: `Malloc`, `Realloc`, `Free`, `GetAllocSize`, `QuantizeSize`, `Memcpy`, `Memzero`, `Memset`, `Memmove`, `Memcmp`, `Memswap`, etc. (delegates to FPlatformMemory). | 5.4:Runtime/Core/Public/HAL/UnrealMemory.h:212-230 | certain |

### 13. Engine framework key members

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| AActor | `ENetRole Role`, `ENetRole RemoteRole`; bitfields `uint8 bReplicates:1`, `uint8 bNetLoadOnClient:1`, `uint8 bOnlyRelevantToOwner:1`, `uint8 bNetUseOwnerRelevancy:1`, `uint8 bHidden:1`; floats `NetCullDistanceSquared`, `NetUpdateFrequency`, `MinNetUpdateFrequency`, `NetPriority`; `TEnumAsByte<ENetDormancy> NetDormancy`; `TObjectPtr<AActor> Owner`; `TObjectPtr<APawn> Instigator`. | 5.4:Runtime/Engine/Classes/GameFramework/Actor.h:235,266,357,361,465,608,724,729,763,771,779,699,867 | certain |
| ULevel | `TArray<TObjectPtr<AActor>> Actors` (also `ActorsForGC`). | 5.4:Runtime/Engine/Classes/Engine/Level.h:411,414 | certain |
| UWorld | `TObjectPtr<ULevel> PersistentLevel`; `TObjectPtr<UNetDriver> NetDriver`; `TObjectPtr<UDemoNetDriver> DemoNetDriver`; `TObjectPtr<AGameModeBase> AuthorityGameMode`; `TObjectPtr<AGameStateBase> GameState`; `TArray<FLevelCollection> LevelCollections`. | 5.4:Runtime/Engine/Classes/Engine/World.h:886,890,1040,1259,1263,1279 | certain |
| UGameInstance | `TArray<TObjectPtr<ULocalPlayer>> LocalPlayers`. | 5.4:Runtime/Engine/Classes/Engine/GameInstance.h:181 | certain |
| UEngine | `TObjectPtr<UGameViewportClient> GameViewport`; `TArray<FNamedNetDriver> ActiveNetDrivers`; `TArray<FNetDriverDefinition> NetDriverDefinitions`; `TArray<FIrisNetDriverConfig> IrisNetDriverConfigs`; `TSubclassOf<UGameViewportClient> GameViewportClientClass`; `float FixedFrameRate`. | 5.4:Runtime/Engine/Classes/Engine/Engine.h:404,3097,1429,783,1484 | certain |
| UGameEngine | `TObjectPtr<UGameInstance> GameInstance`; `TSharedPtr<class SViewport> GameViewportWidget`. | 5.4:Runtime/Engine/Classes/Engine/GameEngine.h:38,47 | certain |
| ULocalPlayer | `TObjectPtr<UGameViewportClient> ViewportClient`; `TSubclassOf<APlayerController> PendingLevelPlayerControllerClass`. | 5.4:Runtime/Engine/Classes/Engine/LocalPlayer.h:185,202 | certain |
| FActorSpawnParameters | members in order: `Name`(FName), `Template`(AActor*), `Owner`(AActor*), `Instigator`(APawn*), `OverrideLevel`(ULevel*), `OverridePackage`(UPackage*, WITH_EDITOR), `OverrideActorGuid`(FGuid, WITH_EDITOR), `OverrideParentComponent`(UChildActorComponent*), `SpawnCollisionHandlingOverride`, `TransformScaleMethod`, `bRemoteOwned`(uint8:1, private), `bNoFail`, `bDeferConstruction`, `bAllowDuringConstructionScript`, `bForceGloballyUniqueName`(!WITH_EDITOR) / `bTemporaryEditorActor`,`bHideFromSceneOutliner`,`bCreateActorPackage`(WITH_EDITOR), `NameMode`(ESpawnActorNameMode), `ObjectFlags`(EObjectFlags), `CustomPreSpawnInitalization`(TFunction<void(AActor*)>). | 5.4:Runtime/Engine/Classes/Engine/World.h:425-517 | certain |
| UWorld::SpawnActor | (1) `AActor* SpawnActor(UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters())`. (2) `AActor* SpawnActor(UClass* Class, FTransform const* Transform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters())`. (3) `AActor* SpawnActorAbsolute(UClass* Class, FTransform const& AbsoluteTransform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters())`. | 5.4:Runtime/Engine/Classes/Engine/World.h:3354,3364,3375 | certain |
| UWorld::Listen | Exists: `bool Listen( FURL& InURL );` virtual. | 5.4:Runtime/Engine/Classes/Engine/World.h:3307 | certain |

### 14. Networking

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| UNetDriver | `TObjectPtr<UNetConnection> ServerConnection`; `TArray<TObjectPtr<UNetConnection>> ClientConnections`; `FConnectionMap MappedClientConnections`; `TObjectPtr<UWorld> World`; `FName NetDriverName`. No `WorldContext` member (uses `World`). | 5.4:Runtime/Engine/Classes/Engine/NetDriver.h:917,921,927,951,979 | certain |
| UIpNetDriver | `ListenSocket` concept present in implementation; `InitListen` is pure virtual on `UNetDriver` (override location not found as a public header in 5.4 tree). | 5.4:Runtime/Engine/Classes/Engine/NetDriver.h:1460 | derived |
| UNetConnection | `EConnectionState State`; `TArray<TObjectPtr<UChannel>> Channels` (also `OpenChannels`, `ActorChannels` map); `SendRawBunch`: `ENGINE_API int32 SendRawBunch(FOutBunch& Bunch, bool InAllowMerge, const FNetTraceCollector* BunchCollector)`. | 5.4:Runtime/Engine/Classes/Engine/NetConnection.h:407,606,1207 | certain |
| UChannel | `class UChannel : public UObject`. | 5.4:Runtime/Engine/Classes/Engine/Channel.h:56 | certain |
| UActorChannel | `class UActorChannel : public UChannel`; `ENGINE_API int64 ReplicateActor();`. | 5.4:Runtime/Engine/Classes/Engine/ActorChannel.h:77,190 | certain |
| UControlChannel | `class UControlChannel`. | 5.4:Runtime/Engine/Classes/Engine/ControlChannel.h:43 | certain |
| NMT_* enum | Generated by `DEFINE_CONTROL_CHANNEL_MESSAGE(Name, Index, ...)` in DataChannel.h:94-95 as `enum { NMT_##Name = Index };`. Ordered list: 0 Hello, 1 Welcome, 2 Upgrade, 3 Challenge, 4 Netspeed, 5 Login, 6 Failure, 9 Join, 10 JoinSplit, 12 Skip, 13 Abort, 15 PCSwap, 16 ActorChannelFailure, 17 DebugText, 18 NetGUIDAssign, 19 SecurityViolation, 20 GameSpecific, 21 EncryptionAck, 22 DestructionInfo, 23 CloseReason, 24 NetPing. | 5.4:Runtime/Engine/Public/Net/DataChannel.h:153-173 | certain |
| FNetViewer | `TObjectPtr<UNetConnection> Connection`; `TObjectPtr<AActor> InViewer`; `TObjectPtr<AActor> ViewTarget`. | 5.4:Runtime/Engine/Classes/GameFramework/WorldSettings.h:233-246 | certain |
| FReplicationFlags | `struct FReplicationFlags` (4 bytes). | 5.4:Runtime/Engine/Classes/Engine/EngineTypes.h:3311 | certain |
| FActorPriority | ctor: `FActorPriority(UNetConnection*, UActorChannel*, FNetworkObjectInfo*, const TArray<FNetViewer>&, bool)`; also destruction variant. | 5.4:Runtime/Engine/Classes/Engine/NetDriver.h:681-682 | certain |
| FNetworkObjectList/FNetworkObjectInfo | `FNetworkObjectInfo` { `AActor* Actor`, `TWeakObjectPtr<AActor> WeakActor`, `double NextUpdateTime`, `double LastNetReplicateTime`, `float OptimalNetUpdateDelta`, `double LastNetUpdateTimestamp`, `TSet<TWeakObjectPtr<UNetConnection>> DormantConnections`, `TSet<...> RecentlyDormantConnections`, bitfields, `uint32 ForceRelevantFrame` }. `class FNetworkObjectList` (uses TSet<TSharedPtr<FNetworkObjectInfo>>). | 5.4:Runtime/Engine/Classes/Engine/NetworkObjectList.h:34,142 | certain |
| FRepLayout | `class FRepLayout : public FGCObject, public TSharedFromThis<FRepLayout>`. | 5.4:Runtime/Engine/Public/Net/RepLayout.h:1150 | certain |
| Relevancy | `AActor::IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const` (virtual). Owner-based relevancy via `bNetUseOwnerRelevancy`/`bOnlyRelevantToOwner`. | 5.4:Runtime/Engine/Classes/GameFramework/Actor.h:2907 | certain |
| Dormancy | `ENetDormancy`: `DORM_Never`, `DORM_Awake`, `DORM_DormantAll`, `DORM_DormantPartial`, `DORM_Initial`, `DORM_MAX`. `AActor::SetNetDormancy(ENetDormancy NewDormancy)`. | 5.4:Runtime/Engine/Classes/Engine/EngineTypes.h:3072-3086; Actor.h:2989 | certain |
| Listen/accept path | `UWorld::Listen` exists (World.h:3307). `UNetDriver::InitListen` pure virtual (NetDriver.h:1460). `NotifyAcceptingConnection`/`NotifyAcceptedConnection` declared pure virtual on `FNetworkNotify` (NetworkDelegates.h:63,70); overridden by `UWorld` (World.h:3564-3565) and `UPendingNetGame` (PendingNetGame.h:107-108). | 5.4:NetworkDelegates.h:63-70; World.h:3307,3564-3565; NetDriver.h:1460 | certain |
| Iris presence | Present under `Runtime/Experimental/Iris` (not `Plugins/Iris`) in 5.4. Entry points: `UReplicationSystem` (ReplicationSystem.h:51), `UObjectReplicationBridge` (ObjectReplicationBridge.h:41), `UNetObjectFilter` (NetObjectFilter.h:212), `UNetBlobHandler` (NetBlobHandler.h:43). CVars: `net.Iris.UseIrisReplication` (IrisConfig.cpp:13), `net.Iris.EnableRPCs` (NetBlobManager.cpp:36), `net.Iris.UseNativeFastArray` (ReplicationStateDescriptorBuilder.cpp:60), `Net.Iris.CullNonRelevant` (ReplicationFiltering.cpp:30), plus many `net.Iris.*` CVars. | 5.4:Runtime/Experimental/Iris/Core/Public/Iris/ReplicationSystem/ReplicationSystem.h:51 | certain |

### 15. GameMode lifecycle signatures

| Item | Signature | Virtual? | File:Line | Confidence |
|------|-----------|----------|-----------|------------|
| AGameModeBase::InitGame | `virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)` | virtual | GameModeBase.h:62 | certain |
| AGameModeBase::StartPlay | `virtual void StartPlay()` | virtual | GameModeBase.h:159 | certain |
| AGameModeBase::PreLogin | `virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` | virtual | GameModeBase.h:293 | certain |
| AGameModeBase::Login | `virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` | virtual | GameModeBase.h:323 | certain |
| AGameModeBase::PostLogin | `virtual void PostLogin(APlayerController* NewPlayer)` | virtual | GameModeBase.h:326 | certain |
| AGameModeBase::HandleStartingNewPlayer | `void HandleStartingNewPlayer(APlayerController* NewPlayer)` | non-virtual | GameModeBase.h:366 | certain |
| AGameModeBase::RestartPlayer | `virtual void RestartPlayer(AController* NewPlayer)` | virtual | GameModeBase.h:440 | certain |
| AGameModeBase::SpawnDefaultPawnFor | `APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot)` | non-virtual | GameModeBase.h:457 | certain |
| AGameMode::StartMatch | `virtual void StartMatch()` | virtual | GameMode.h:51 | certain |
| AGameMode::EndMatch | `virtual void EndMatch()` | virtual | GameMode.h:55 | certain |
| AGameMode::ReadyToStartMatch | `bool ReadyToStartMatch()` | non-virtual | GameMode.h:88 | certain |
| AGameMode::Tick | `virtual void Tick(float DeltaSeconds) override` | virtual | GameMode.h:216 | certain |
| Match state owner | `AGameMode` owns `FName MatchState` (+ `SetMatchState`). | GameMode.h:69,72 | certain |

### 16. Console

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| IConsoleVariable | `class IConsoleVariable : public IConsoleObject`. | 5.4:Runtime/Core/Public/HAL/IConsoleManager.h:484 | certain |
| FConsoleVariableBase | Not found as a class in 5.4 (base is `IConsoleObject`). | 5.4:Runtime/Core/Public/HAL/IConsoleManager.h | unknown |
| IConsoleManager | `virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0`; `static IConsoleManager& Get()`. | 5.4:Runtime/Core/Public/HAL/IConsoleManager.h:984,1084 | certain |
| GEngine->Exec | Calls `UEngine::Exec`. | Engine.h:2232 | derived |
| UObject::ProcessConsoleExec | `virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor)`. | 5.4:Runtime/CoreUObject/Public/UObject/Object.h:1460 | certain |
| UEngine::Exec | `ENGINE_API virtual bool Exec( UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog ) override`. | 5.4:Runtime/Engine/Classes/Engine/Engine.h:2232 | certain |
| UEngine::Tick | `ENGINE_API virtual void Tick( float DeltaSeconds, bool bIdleMode ) PURE_VIRTUAL(UEngine::Tick,)`. | 5.4:Runtime/Engine/Classes/Engine/Engine.h:2343 | certain |
| UWorld::Tick | `ENGINE_API UWorld* Tick();` (also `void Tick(ELevelTick, float DeltaSeconds)`). | 5.4:Runtime/Engine/Classes/Engine/World.h:288,3039 | certain |
| UEngine::GetMaxTickRate | `ENGINE_API virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const`. | 5.4:Runtime/Engine/Classes/Engine/Engine.h:2392 | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| UAbilitySystemComponent | `ActivatableAbilities` is `FGameplayAbilitySpecContainer` (exposed via `.Items` = `TArray<FGameplayAbilitySpec>`); active GameplayEffects via `FActiveGameplayEffectsContainer ActiveGameplayEffects`. | 5.4:.../Public/AbilitySystemComponent.h:1128-1136,802 | certain |
| GiveAbility | `FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec& AbilitySpec)`. | 5.4:.../AbilitySystemComponent.h:977 | certain |
| GiveAbilityAndActivateOnce | `FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(FGameplayAbilitySpec& AbilitySpec, const FGameplayEventData* GameplayEventData = nullptr)`. | 5.4:.../AbilitySystemComponent.h:986 | certain |
| TryActivateAbility | `bool TryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, bool bAllowRemoteActivation = true)`. | 5.4:.../AbilitySystemComponent.h:1068 | certain |
| InternalTryActivateAbility | `bool InternalTryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, FPredictionKey InPredictionKey = FPredictionKey(), UGameplayAbility** OutInstancedAbility = nullptr, FOnGameplayAbilityEnded::FDelegate* OnGameplayAbilityEndedDelegate = nullptr, const FGameplayEventData* TriggerEventData = nullptr)`. | 5.4:.../AbilitySystemComponent.h:1220 | certain |
| FGameplayAbilitySpec | members in order: `Handle`(FGameplayAbilitySpecHandle), `Ability`(TObjectPtr<UGameplayAbility>), `Level`(int32), `InputID`(int32), `ActivationInfo`(FGameplayAbilityActivationInfo), `DynamicAbilityTags`(FGameplayTagContainer), `NonReplicatedInstances`, `ReplicatedInstances`. | 5.4:.../Public/GameplayAbilitySpec.h:192-247 | certain |
| FGameplayAbilitySpecHandle | Handle type for ability specs (wraps an index). | 5.4:.../Public/GameplayAbilitySpecHandle.h | certain |
| FGameplayAbilitySpecContainer | `TArray<FGameplayAbilitySpec> Items`; `TObjectPtr<UAbilitySystemComponent> Owner`; extends FFastArraySerializer. | 5.4:.../Public/GameplayAbilitySpec.h:285-300 | certain |
| FActiveGameplayEffectsContainer | Forward-declared in GameplayEffect.h:56; holds active GameplayEffect specs/handles. | 5.4:.../Public/GameplayEffect.h:56 | derived |
| UGameplayAbility | `mutable FGameplayAbilitySpecHandle CurrentSpecHandle`; virtual ActivateAbility/CommitAbility/EndAbility/etc. | 5.4:.../Public/Abilities/GameplayAbility.h:869 | certain |
| FGameplayTag | `FName TagName`. | 5.4:Runtime/GameplayTags/Classes/GameplayTagContainer.h:227 | certain |
| FGameplayTagContainer | `TArray<FGameplayTag> GameplayTags` (+ `ParentTags`). | 5.4:Runtime/GameplayTags/Classes/GameplayTagContainer.h:689 | certain |
| FGameplayEffectSpec | basics: outgoing spec built via `UGameplayAbility::MakeOutgoingGameplayEffectSpec(...)`. | 5.4:.../Public/Abilities/GameplayAbility.h:225 | certain |

### 18. Misc

| Item | Fact | Cite | Confidence |
|------|------|------|------------|
| UCharacterMovementComponent | `FVector Velocity`; `float GroundFriction`; `float MaxWalkSpeed`; `FVector Acceleration` (also `MaxAcceleration`). | 5.4:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:3036,254,264,629 | certain |
| ServerMove_Implementation | `virtual void ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode)`. | 5.4:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:2524 | certain |
| FSavedMove | `FSavedMove_Character` members: `CharacterOwner`, `TimeStamp`, `DeltaTime`, `StartLocation`/`SavedLocation`, `StartVelocity`/`SavedVelocity`, `StartRotation`/`SavedRotation`, `Acceleration`, plus packed movement modes, base component refs, etc. | 5.4:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:2858-2932 | certain |
| UGameplayStatics | key statics: `GetPlayerCharacter`, `GetAllActorsOfClass`, `GetAllActorsOfClassWithTag`, `GetGameState`, `GetWorldDeltaSeconds`, `BeginDeferredActorSpawnFromClass`, `FinishSpawningActor`. | 5.4:Runtime/Engine/Classes/Kismet/GameplayStatics.h:98,210,369,66,70,1236 | certain |
| UKismetSystemLibrary | `GetBuildVersion`, `PrintString`, `ExecuteConsoleCommand`, `QuitGame`. | 5.4:Runtime/Engine/Classes/Kismet/KismetSystemLibrary.h:160,498,536,581 | certain |
| UDataTable | `TObjectPtr<UScriptStruct> RowStruct`. | 5.4:Runtime/Engine/Classes/Engine/DataTable.h:85 | certain |
| UCurveTable | row map `TMap<FName, FRichCurve*>` (RichCurves mode). | 5.4:Runtime/Engine/Classes/Engine/CurveTable.h:50-60 | certain |
| UPlayerInput | mouse sensitivity via `SetMouseSensitivity`/`GetMouseSensitivityX/Y`. | 5.4:Runtime/Engine/Classes/GameFramework/PlayerInput.h:408,459,470 | certain |
| ULevelStreaming | `UWorld::UpdateLevelStreaming()`; `TArray<TObjectPtr<ULevelStreaming>> StreamingLevels`. | 5.4:Runtime/Engine/Classes/Engine/World.h:2906,783 | certain |
| FTimerManager | `FTimerHandle` handle type; `SetTimer`/`ClearTimer`/`GetTimerRemaining` etc. Members: `ActiveTimerHeap`, `PausedTimerSet`, `PendingTimerSet`, `ObjectToTimers`, `CurrentlyExecutingTimer`. | 5.4:Runtime/Engine/Public/TimerManager.h:169,489-501 | certain |
| FTSTicker | `class FTSTicker`; `AddTicker(FTickerDelegate, float)`; `FElement{FTickerDelegate, delay, fire time}`. | 5.4:Runtime/Core/Public/Containers/Ticker.h:26,45,113 | certain |
| FSocket/ISocketSubsystem/FInternetAddr | headers: `Runtime/Sockets/Public/SocketSubsystem.h` (+ `ISocketSubsystem`, `FInternetAddr` in Sockets module). | 5.4:Runtime/Sockets/Public/SocketSubsystem.h | certain |
| FEngineVersion/FEngineVersionBase | `FEngineVersionBase` { `uint16 Major`, `uint16 Minor`, `uint16 Patch`, `uint32 Changelist` }; `FEngineVersion : public FEngineVersionBase` adds `FString Branch`; getters `GetMajor()/GetMinor()/GetPatch()/GetChangelist()`; `static const FEngineVersion& Current()`. | 5.4:Runtime/Core/Public/Misc/EngineVersionBase.h:28-57; EngineVersion.h:11-40 | certain |
| FApp::GetBuildVersion | `static CORE_API const TCHAR* GetBuildVersion();`. | 5.4:Runtime/Core/Public/Misc/App.h:70 | certain |
| GEngineVersion | Global symbol not located in 5.4 headers/sources checked (version exposed via `FEngineVersion::Current()`). | EngineVersion.cpp/h | unknown |
| FNetworkVersion | `struct FNetworkVersion`. | 5.4:Runtime/Core/Public/Misc/NetworkVersion.h:51 | certain |
| ENGINE_VERSION_* macros | `ENGINE_VERSION_MAJOR`/`ENGINE_VERSION_MINOR` referenced (BuildSettings.cpp); exact macro location not isolated in Build.h. | 5.4:Runtime/BuildSettings/Private/BuildSettings.cpp:14-19 | estimate |

### 19. Anchors (literal strings + file:line + shipping presence)

| Anchor | Literal string / text | File:Line | Shipping presence | Confidence |
|--------|----------------------|-----------|-------------------|------------|
| ProcessEvent | `void UObject::ProcessEvent( UFunction* Function, void* Parms )`; UE_LOG `TEXT("Cannot call UnrealScript (%s - %s) while stopped at a breakpoint.")` | ScriptCore.cpp:1971,1995 | UE_LOG Warning/Verbose stripped/reduced in Shipping | certain |
| StaticFindObject/StaticFindObjectFast | not located (string literals not researched) | UObjectGlobals.cpp (expected) | UE_LOG stripped in Shipping | unknown |
| StaticLoadObject | not located | UObjectGlobals.cpp (expected) | UE_LOG stripped in Shipping | unknown |
| UWorld::SpawnActor | SpawnActor body in World.cpp; UE_LOG `TEXT("Failed to spawn GameMode actor.")` | World.cpp:5112 (GameMode spawn warning) | UE_LOG Error kept in Shipping | certain |
| FMemory::Malloc | `static CORE_API void* Malloc(SIZE_T Count, uint32 Alignment = DEFAULT_ALIGNMENT);` | UnrealMemory.h:212 | n/a (header) | certain |
| UNetDriver::InitListen | pure virtual, no body string | NetDriver.h:1460 | n/a | certain |
| UNetDriver::TickFlush | `STAT_NetTickFlush` cycle stat `TEXT("NetDriver TickFlush")`; `ServerReplicateActors(DeltaSeconds)` called | NetDriver.cpp:152,953,984 | stat present in Shipping | certain |
| ServerReplicateActors | `ServerReplicateActors(DeltaSeconds)` | NetDriver.cpp:984 | present | certain |
| UNetConnection::SendRawBunch | `ENGINE_API int32 SendRawBunch(FOutBunch& Bunch, bool InAllowMerge, const FNetTraceCollector* BunchCollector)` | NetConnection.h:1207 | n/a (header) | certain |
| UActorChannel::ReplicateActor | `ENGINE_API int64 ReplicateActor();` | ActorChannel.h:190 | n/a (header) | certain |
| UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection | overrides declared `virtual EAcceptConnection::Type NotifyAcceptingConnection()...` / `virtual void NotifyAcceptedConnection(UNetConnection*)` | World.h:3564-3565 | n/a | certain |
| AGameModeBase::PreLogin/Login/PostLogin | signatures | GameModeBase.h:293,323,326 | n/a | certain |
| AGameModeBase::SpawnDefaultPawnFor/ReadyToStartMatch | SpawnDefaultPawnFor (GameModeBase.h:457); ReadyToStartMatch (GameMode.h:88) | | n/a | certain |
| UAbilitySystemComponent::GiveAbility/InternalTryActivateAbility | signatures | AbilitySystemComponent.h:977,1220 | n/a | certain |
| UEngine::GetMaxTickRate | `virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const` | Engine.h:2392 | n/a | certain |
| FindConsoleVariable | `virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0` | IConsoleManager.h:984 | n/a | certain |
| FEngineVersion getters | `GetMajor()/GetMinor()/GetPatch()/GetChangelist()`; `static const FEngineVersion& Current()` | EngineVersionBase.h:42-39; EngineVersion.h:40 | n/a | certain |
| UE_LOG shipping stripping | Verbose/Warning/Log typically compiled out or reduced in `UE_BUILD_SHIPPING`; Fatal/Error retained | LogMacros.h | stripped in Shipping | estimate |

### 20. Structurals (derived, 1-2 lines each)

| Structural | Description | Confidence |
|------------|-------------|------------|
| ProcessEvent | UObject virtual dispatch for script/native function calls; entry `UObject::ProcessEvent(UFunction*, void*)`. | derived |
| StaticFindObject | Global object lookup by name/path; returns UObject*. | derived |
| SpawnActor | UWorld::SpawnActor spawns/initializes an actor, optionally registers for replication. | derived |
| TickFlush | UNetDriver::TickFlush drives per-frame replication (ServerReplicateActors + channel flush). | derived |
| SendRawBunch | UNetConnection::SendRawBunch writes a single FOutBunch to the wire. | derived |

## 5.5 (deltas vs 5.4)
### 12. Containers/math
Confirmed stable vs 5.4: TArray members `AllocatorInstance`, `ArrayNum`, `ArrayMax` (Array.h:3262-3264). No structural member change verified for TArray/TSparseArray/TSetElement/FGuid/FVector/FRotator/FQuat/FTransform/FLinearColor/FColor/FMalloc/FMemory.

### 13. Engine framework
- `UWorld::Listen( FURL& InURL )` still present (World.h:3308). `SpawnActor` signatures stable (World.h:3355,3365).
- `UWorld` members stable: PersistentLevel (877), NetDriver (881), AuthorityGameMode (1250), LevelCollections (1270). Line numbers shifted vs 5.4.

### 14. Networking
- `UNetDriver` members stable: ServerConnection (945), ClientConnections (949), NetDriverName (1007), `InitListen` pure virtual (1476).

### 15. GameMode lifecycle
Lifecycle signatures assumed stable; not re-verified line-by-line.

### 16. Console
- `UEngine::GetMaxTickRate` signature assumed stable.

### 17-20. (5.5)
Deltas vs 5.4 pending source diff.

### KEY 5.5 DELTA (confirmed)
- `AActor::NetUpdateFrequency` and `AActor::MinNetUpdateFrequency` are now `UE_DEPRECATED(5.5, ...)` with new accessors `SetNetUpdateFrequency()`/`GetNetUpdateFrequency()` and `SetMinNetUpdateFrequency()`/`GetMinNetUpdateFrequency()` (5.5:Runtime/Engine/Classes/GameFramework/Actor.h:831-842,4488-4506). Direct member access remains but is deprecated.
- `AActor::RemoteRole` moved from line 608 (5.4) to 668 (5.5); `NetDormancy` 729→789.

### UNKNOWN items
- FConsoleVariableBase class (5.4): not found.
- GEngineVersion global definition (5.4): not found.
- UIpNetDriver::InitListen override location (5.4): not found as public header.
- Exact `ENGINE_VERSION_*` macro definitions (5.4): not isolated.
- 5.5 deltas (sections 12-17, 19-20): pending full source diff (only AActor deprecation confirmed above).
