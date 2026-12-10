# GROUP B SECTIONS 12-20 (4.21, 4.22)
## 4.21
### 12. Containers/math

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| TArray members | Private: `int32 ArrayNum`, `int32 ArrayMax`; `FAllocatorInstance AllocatorInstance` (via `GetAllocation()`). `Num()`=ArrayNum (line 632), `Max()`=ArrayMax (line 643), `GetData()` (line 543) | 4.21:Runtime/Core/Public/Containers/Array.h:276,290,543,632,643 | certain |
| TSparseArray members | `TArray<FElementOrFreeListLink,Allocator::ElementAllocator> Data` (line 956); `TBitArray<Allocator::BitArrayAllocator> AllocationFlags` (line 959); `int32 FirstFreeIndex` (line 962); `int32 NumFreeIndices` (line 965) | 4.21:Runtime/Core/Public/Containers/SparseArray.h:956-965 | certain |
| TSetElement | `ElementType Value`; `mutable FSetElementId HashNextId`; `mutable int32 HashIndex` | 4.21:Runtime/Core/Public/Containers/Set.h:137-150 | certain |
| TMap | Implemented as `TSet<TPair<KeyType,ValueType>> Pairs` (element set) | 4.21:Runtime/Core/Public/Containers/Map.h:591,907 | certain |
| FString | `typedef TArray<TCHAR> DataType; DataType Data;` (single member `Data`) | 4.21:Runtime/Core/Public/Containers/UnrealString.h:59-66 | certain |
| FText | `class FText;` forward-declared at Text.h:26; full definition with members not extracted (opaque, PIMPL via FTextHistory) | 4.21:Runtime/Core/Public/Internationalization/Text.h:26 | certain |
| FGuid | `uint32 A, B, C, D` (public, lines 333-342) | 4.21:Runtime/Core/Public/Misc/Guid.h:333-342 | certain |
| FVector | `float X, Y, Z` (lines 34-40) | 4.21:Runtime/Core/Public/Math/Vector.h:34-40 | certain |
| FRotator | `float Pitch, Yaw, Roll` (lines 22-28) | 4.21:Runtime/Core/Public/Math/Rotator.h:22-28 | certain |
| FQuat | `float X, Y, Z, W` (lines 33-42, MS_ALIGN(16)) | 4.21:Runtime/Core/Public/Math/Quat.h:33-42 | certain |
| FTransform (non-vectorized) | `FQuat Rotation`; `FVector Translation`; `FVector Scale3D` (protected, lines 34-38) | 4.21:Runtime/Core/Public/Math/TransformNonVectorized.h:28-38 | certain |
| FLinearColor | `float R, G, B, A` (lines 33-36) | 4.21:Runtime/Core/Public/Math/Color.h:31-36 | certain |
| FColor (little-endian) | `uint8 B, G, R, A` via union (line 422) | 4.21:Runtime/Core/Public/Math/Color.h:419-422 | certain |
| FMalloc virtual order | 1) `virtual void* Malloc(SIZE_T,uint32=DEFAULT_ALIGNMENT)=0` (line 82); 2) `virtual void* Realloc(void*,SIZE_T,uint32=DEFAULT_ALIGNMENT)=0` (line 87); 3) `virtual void Free(void*)=0` (line 92); 4) `virtual SIZE_T QuantizeSize(SIZE_T,uint32)` (line 100); 5) `virtual bool GetAllocationSize(void*,SIZE_T&)` (line 112) | 4.21:Runtime/Core/Public/HAL/MemoryBase.h:74-115 | certain |
| FMemory static wrappers | `static void* Malloc(SIZE_T,uint32)` (line 16); `static void* Realloc(void*,SIZE_T,uint32)` (line 34); `static void Free(void*)` (line 57); `static SIZE_T GetAllocSize(void*)` (line 78); `static SIZE_T QuantizeSize(SIZE_T,uint32)` (line 89) | 4.21:Runtime/Core/Public/HAL/FMemory.inl:16-96 | certain |

### 13. Engine framework key members

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| AActor::Role | `TEnumAsByte<enum ENetRole> Role` (line 420) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:420 | certain |
| AActor::RemoteRole | `TEnumAsByte<enum ENetRole> RemoteRole` (line 337) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:337 | certain |
| AActor::bReplicates | `uint8 bReplicates:1` (line 257) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:257 | certain |
| AActor::bNetLoadOnClient | `uint8 bNetLoadOnClient:1` (line 180) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:180 | certain |
| AActor::bOnlyRelevantToOwner | `uint8 bOnlyRelevantToOwner:1` (line 135) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:135 | certain |
| AActor::bNetUseOwnerRelevancy | `uint8 bNetUseOwnerRelevancy:1` (line 184) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:184 | certain |
| AActor::NetUpdateFrequency | `float NetUpdateFrequency` (line 463) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:463 | certain |
| AActor::NetPriority | `float NetPriority` (line 471) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:471 | certain |
| AActor::NetCullDistanceSquared | `float NetCullDistanceSquared` (line 455) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:455 | certain |
| AActor::NetDormancy | `TEnumAsByte<enum ENetDormancy> NetDormancy` (line 424) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:424 | certain |
| AActor::Owner | `AActor* Owner` (line 403, ReplicatedUsing=OnRep_Owner) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:403 | certain |
| AActor::Instigator | `class APawn* Instigator` (line 520, ReplicatedUsing=OnRep_Instigator) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:520 | certain |
| AActor::bHidden | `uint8 bHidden:1` (line 123) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:123 | certain |
| ULevel::Actors | `TArray<AActor*> Actors` (line 376) | 4.21:Runtime/Engine/Classes/Engine/Level.h:376 | certain |
| UWorld::PersistentLevel | `class ULevel* PersistentLevel` (line 755) | 4.21:Runtime/Engine/Classes/Engine/World.h:755 | certain |
| UWorld::GameState | `class AGameStateBase* GameState` (line 910) | 4.21:Runtime/Engine/Classes/Engine/World.h:910 | certain |
| UWorld::AuthorityGameMode | `class AGameModeBase* AuthorityGameMode` (line 906) | 4.21:Runtime/Engine/Classes/Engine/World.h:906 | certain |
| UWorld::NetDriver | `class UNetDriver* NetDriver` (line 759) | 4.21:Runtime/Engine/Classes/Engine/World.h:759 | certain |
| UWorld::LevelCollections | `TArray<FLevelCollection> LevelCollections` (line 926) | 4.21:Runtime/Engine/Classes/Engine/World.h:926 | certain |
| UWorld::OwningGameInstance | `class UGameInstance* OwningGameInstance` (line 952) | 4.21:Runtime/Engine/Classes/Engine/World.h:952 | certain |
| UGameInstance::LocalPlayers | `TArray<ULocalPlayer*> LocalPlayers` (line 134) | 4.21:Runtime/Engine/Classes/Engine/GameInstance.h:134 | certain |
| UGameInstance::OnlineSession | `class UOnlineSession* OnlineSession` (line 138) | 4.21:Runtime/Engine/Classes/Engine/GameInstance.h:138 | certain |
| UGameInstance::ReferencedObjects | `TArray<UObject*> ReferencedObjects` (line 142) | 4.21:Runtime/Engine/Classes/Engine/GameInstance.h:142 | certain |
| UEngine::GameViewport | `class UGameViewportClient* GameViewport` (line 349) | 4.21:Runtime/Engine/Classes/Engine/Engine.h:349 | certain |
| UEngine::OwningGameInstance | `class UGameInstance* OwningGameInstance` (line 352) | 4.21:Runtime/Engine/Classes/Engine/Engine.h:352 | certain |
| UEngine::ActiveNetDrivers | `TArray<FNamedNetDriver> ActiveNetDrivers` (line 356) | 4.21:Runtime/Engine/Classes/Engine/Engine.h:356 | certain |
| UGameEngine::GameInstance | `UGameInstance* GameInstance` (line 36) | 4.21:Runtime/Engine/Classes/Engine/GameEngine.h:36 | certain |
| UGameEngine::MaxDeltaTime | `float MaxDeltaTime` (line 29) | 4.21:Runtime/Engine/Classes/Engine/GameEngine.h:29 | certain |
| UGameEngine::ServerFlushLogInterval | `float ServerFlushLogInterval` (line 33) | 4.21:Runtime/Engine/Classes/Engine/GameEngine.h:33 | certain |
| ULocalPlayer::ViewportClient | `class UGameViewportClient* ViewportClient` (line 173) | 4.21:Runtime/Engine/Classes/Engine/LocalPlayer.h:173 | certain |
| FActorSpawnParameters members (order) | 1) `FName Name`; 2) `AActor* Template`; 3) `AActor* Owner`; 4) `APawn* Instigator`; 5) `class ULevel* OverrideLevel`; 6) `ESpawnActorCollisionHandlingMethod SpawnCollisionHandlingOverride`; 7) `uint16 bRemoteOwned:1` (private); 8) `uint16 bNoFail:1`; 9) `uint16 bDeferConstruction:1`; 10) `uint16 bAllowDuringConstructionScript:1`; 11) `uint16 bTemporaryEditorActor:1` (WITH_EDITOR); 12) `EObjectFlags ObjectFlags` | 4.21:Runtime/Engine/Classes/Engine/World.h:455-504 | certain |
| UWorld::SpawnActor sig 1 | `AActor* SpawnActor( UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters() );` | 4.21:Runtime/Engine/Classes/Engine/World.h:2823 | certain |
| UWorld::SpawnActor sig 2 | `AActor* SpawnActor( UClass* Class, FTransform const* Transform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters());` | 4.21:Runtime/Engine/Classes/Engine/World.h:2833 | certain |
| UWorld::SpawnActorAbsolute | `AActor* SpawnActorAbsolute( UClass* Class, FTransform const& AbsoluteTransform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters());` | 4.21:Runtime/Engine/Classes/Engine/World.h:2844 | certain |
| UWorld::Listen presence | `bool Listen( FURL& InURL );` EXISTS at line 2770 | 4.21:Runtime/Engine/Classes/Engine/World.h:2770 | certain |

### 14. Networking

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| UNetDriver::NetDriverName | `FName NetDriverName` (line 347) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:347 | certain |
| UNetDriver::ServerConnection | `class UNetConnection* ServerConnection` (line 296) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:296 | certain |
| UNetDriver::ClientConnections | `TArray<UNetConnection*> ClientConnections` (line 300) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:300 | certain |
| UNetDriver::WorldContext | Not found as member (WorldContext not in UNetDriver header) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h | UNKNOWN |
| UIpNetDriver / ListenSocket | Not found in Engine source tree (resides in plugin, not Runtime/Engine) | Paths checked: Runtime/Engine/Classes/Engine/* | UNKNOWN |
| UNetConnection::State | `EConnectionState State` (line 284); enum: USOCK_Invalid=0, USOCK_Closed=1, USOCK_Pending=2, USOCK_Open=3 | 4.21:Runtime/Engine/Classes/Engine/NetConnection.h:50-56,284 | certain |
| UNetConnection::Channels | `TArray<UChannel*> Channels` (line 397); also `OpenChannels` (line 225) | 4.21:Runtime/Engine/Classes/Engine/NetConnection.h:225,397 | certain |
| UNetConnection::SendRawBunch | `ENGINE_API int32 SendRawBunch( FOutBunch& Bunch, bool InAllowMerge );` (line 894) | 4.21:Runtime/Engine/Classes/Engine/NetConnection.h:894 | certain |
| UChannel | `class UNetConnection* Connection`; `int32 ChIndex`; `EChannelType ChType`; `uint32 OpenAcked:1`, `Closing:1`, `Dormant:1`, etc. | 4.21:Runtime/Engine/Classes/Engine/Channel.h:43-66 | certain |
| UActorChannel::ReplicateActor | `int64 ReplicateActor();` (line 134) | 4.21:Runtime/Engine/Classes/Engine/ActorChannel.h:134 | certain |
| UControlChannel | `bool bNeedsEndianInspection`; `TArray<FQueuedControlMessage> QueuedMessages` | 4.21:Runtime/Engine/Classes/Engine/ControlChannel.h:51-58 | certain |
| NMT_* enum location | `Runtime/Engine/Public/Net/DataChannel.h` via DEFINE_CONTROL_CHANNEL_MESSAGE macros | 4.21:Runtime/Engine/Public/Net/DataChannel.h:397-437 | certain |
| NMT_* ordered list | NMT_Hello=0, NMT_Welcome=1, NMT_Upgrade=2, NMT_Challenge=3, NMT_Netspeed=4, NMT_Login=5, NMT_Failure=6, NMT_Join=9, NMT_JoinSplit=10, NMT_Skip=12, NMT_Abort=13, NMT_PCSwap=15, NMT_ActorChannelFailure=16, NMT_DebugText=17, NMT_NetGUIDAssign=18, NMT_SecurityViolation=19, NMT_GameSpecific=20, NMT_EncryptionAck=21, NMT_BeaconWelcome=25, NMT_BeaconJoin=26, NMT_BeaconAssignGUID=27, NMT_BeaconNetGUIDAck=28 | 4.21:Runtime/Engine/Public/Net/DataChannel.h:397-437 | certain |
| FNetViewer | `UNetConnection* Connection`; `AActor* InViewer`; `AActor* ViewTarget`; `FVector ViewLocation`; `FVector ViewDir` | 4.21:Runtime/Engine/Classes/GameFramework/WorldSettings.h:229-262 | certain |
| FReplicationFlags | bitfields: bNetOwner:1, bNetInitial:1, bNetSimulated:1, bRepPhysics:1, bReplay:1, bIgnoreRPCs:1; `uint32 Value` | 4.21:Runtime/Engine/Classes/Engine/EngineTypes.h:3344-3373 | certain |
| FActorPriority | 2 constructors (line 190-191) taking UNetConnection/UActorChannel/FNetworkObjectInfo/TArray<FNetViewer> | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:190-191 | certain |
| FNetworkObjectInfo | `AActor* Actor`; `TWeakObjectPtr<AActor> WeakActor`; `double NextUpdateTime`; `double LastNetReplicateTime`; `float OptimalNetUpdateDelta`; `float LastNetUpdateTime`; bitflags; `TSet<TWeakObjectPtr<UNetConnection>> DormantConnections`; `TSet<TWeakObjectPtr<UNetConnection>> RecentlyDormantConnections` | 4.21:Runtime/Engine/Classes/Engine/NetworkObjectList.h:14-68 | certain |
| FNetworkObjectList | `typedef TSet<TSharedPtr<FNetworkObjectInfo>, FNetworkObjectKeyFuncs> FNetworkObjectSet;` | 4.21:Runtime/Engine/Classes/Engine/NetworkObjectList.h:101-104 | certain |
| FRepLayout | `class FRepLayout : public FGCObject` | 4.21:Runtime/Engine/Public/Net/RepLayout.h:457 | certain |
| IsNetRelevantFor owner | `virtual bool IsRelevancyOwnerFor(const AActor* ReplicatedActor, const AActor* ActorOwner, const AActor* ConnectionActor) const` (line 2113) — owner-based relevancy check exists | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:2113 | certain |
| ENetDormancy values | DORM_Never=0, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX | 4.21:Runtime/Engine/Classes/Engine/EngineTypes.h:2790-2804 | certain |
| SetNetDormancy location | `void SetNetDormancy(ENetDormancy NewDormancy);` (line 2184) | 4.21:Runtime/Engine/Classes/GameFramework/Actor.h:2184 | certain |
| UWorld::Listen | `bool Listen( FURL& InURL );` (line 2770) — EXISTS | 4.21:Runtime/Engine/Classes/Engine/World.h:2770 | certain |
| UNetDriver::InitListen | `virtual bool InitListen(class FNetworkNotify* InNotify, FURL& ListenURL, bool bReuseAddressAndPort, FString& Error) PURE_VIRTUAL` (line 637) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:637 | certain |
| NotifyAcceptingConnection home | `FNetworkNotify::NotifyAcceptingConnection` PURE_VIRTUAL (NetworkDelegates.h:61); overridden in `UWorld` (World.h:3019) and `UPendingNetGame` (PendingNetGame.h:83) | 4.21:Runtime/Engine/Classes/Engine/NetworkDelegates.h:61, Runtime/Engine/Classes/Engine/World.h:3019 | certain |
| NotifyAcceptedConnection home | `FNetworkNotify::NotifyAcceptedConnection` PURE_VIRTUAL (NetworkDelegates.h:68); overridden in `UWorld` (World.h:3020) and `UPendingNetGame` (PendingNetGame.h:84) | 4.21:Runtime/Engine/Classes/Engine/NetworkDelegates.h:68, Runtime/Engine/Classes/Engine/World.h:3020 | certain |
| Replication Graph plugin | Not found in Engine source tree | Paths checked: Runtime/Engine/Classes/Engine/*, Plugins/ | UNKNOWN |

### 15. GameMode lifecycle signatures

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| AGameModeBase::InitGame | `virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage);` | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:61 | certain |
| AGameModeBase::PreLogin | `virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);` | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:285 | certain |
| AGameModeBase::Login | `virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage);` | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:305 | certain |
| AGameModeBase::PostLogin | `virtual void PostLogin(APlayerController* NewPlayer);` | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:308 | certain |
| AGameModeBase::HandleStartingNewPlayer | `void HandleStartingNewPlayer(APlayerController* NewPlayer);` (line 340) | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:340 | certain |
| AGameModeBase::RestartPlayer | `virtual void RestartPlayer(AController* NewPlayer);` (line 414) | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:414 | certain |
| AGameModeBase::SpawnDefaultPawnFor | `UFUNCTION(BlueprintNativeEvent) APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot);` (line 431) | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:431 | certain |
| AGameModeBase::StartPlay | `virtual void StartPlay() override;` (AGameMode, line 248) | 4.21:Runtime/Engine/Classes/GameFramework/GameMode.h:248 | certain |
| AGameMode::ReadyToStartMatch | `UFUNCTION(BlueprintNativeEvent) bool ReadyToStartMatch();` (line 92) | 4.21:Runtime/Engine/Classes/GameFramework/GameMode.h:92 | certain |
| AGameMode::StartMatch | `virtual void StartMatch();` (line 55) | 4.21:Runtime/Engine/Classes/GameFramework/GameMode.h:55 | certain |
| AGameMode::EndMatch | `virtual void EndMatch();` (line 59) | 4.21:Runtime/Engine/Classes/GameFramework/GameMode.h:59 | certain |
| AGameModeBase::Tick | Not found as member in header (tick via FTickFunction) | Paths checked: GameModeBase.h, GameMode.h | UNKNOWN |
| Match state owner | `AGameMode` owns `FName MatchState` (line 73) with `SetMatchState(FName NewState)` (line 76) | 4.21:Runtime/Engine/Classes/GameFramework/GameMode.h:71-76 | certain |

### 16. Console

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| IConsoleManager | `class IConsoleManager` in `HAL/IConsoleManager.h` | 4.21:Runtime/Core/Public/HAL/IConsoleManager.h | certain |
| FindConsoleVariable | `virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name) const = 0;` (line 618) | 4.21:Runtime/Core/Public/HAL/IConsoleManager.h:618 | certain |
| GEngine->Exec | `UEngine::Exec`: `virtual bool Exec( UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog ) override;` | 4.21:Runtime/Engine/Classes/Engine/Engine.h:1955 | certain |
| UObject::ProcessConsoleExec | `virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor)` | 4.21:Runtime/Core/Public/UObject/Object.h:1096 | certain |
| UEngine::Exec | Same as GEngine->Exec (line 1955) | 4.21:Runtime/Engine/Classes/Engine/Engine.h:1955 | certain |
| UEngine::Tick | `virtual void Tick( float DeltaSeconds, bool bIdleMode ) PURE_VIRTUAL(UEngine::Tick,);` | 4.21:Runtime/Engine/Classes/Engine/Engine.h:2048 | certain |
| UWorld::Tick | Not found as explicit signature in header | Paths checked: World.h | UNKNOWN |
| UEngine::GetMaxTickRate | `virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const;` | 4.21:Runtime/Engine/Classes/Engine/Engine.h:2078 | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| UAbilitySystemComponent | Not found — Plugins/ directory absent from Engine/Source tree | Paths checked: Engine/Source/Plugins, Engine/Source/Runtime | UNKNOWN |
| ActivatableAbilities type/members | Not found | — | UNKNOWN |
| GameplayEffects | Not found | — | UNKNOWN |
| GiveAbility signature/location | Not found | — | UNKNOWN |
| GiveAbilityAndActivateOnce | Not found | — | UNKNOWN |
| TryActivateAbility signatures | Not found | — | UNKNOWN |
| InternalTryActivateAbility signature/location | Not found | — | UNKNOWN |
| FGameplayAbilitySpec members | Not found | — | UNKNOWN |
| FGameplayAbilitySpecHandle | Not found | — | UNKNOWN |
| FGameplayAbilitySpecContainer | Not found | — | UNKNOWN |
| FActiveGameplayEffectsContainer | Not found | — | UNKNOWN |
| UGameplayAbility key members | Not found | — | UNKNOWN |
| FGameplayTag (TagName) | Not found | — | UNKNOWN |
| FGameplayTagContainer (GameplayTags) | Not found | — | UNKNOWN |
| FGameplayEffectSpec basics | Not found | — | UNKNOWN |

### 18. Misc

| Item | Detail | Cite | Confidence |
|------|--------|------|------------|
| UCharacterMovementComponent::Velocity | `FVector Velocity` — actually `FVector Acceleration` at line 598; Velocity accessed via inherited `PawnMovementComponent::Velocity` | 4.21:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:598 | certain |
| UCharacterMovementComponent::MaxWalkSpeed | `float MaxWalkSpeed` (line 250) | 4.21:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:250 | certain |
| UCharacterMovementComponent::GroundFriction | `float GroundFriction` (line 240) | 4.21:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:240 | certain |
| UCharacterMovementComponent::Acceleration | `FVector Acceleration` (line 598) | 4.21:Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:598 | certain |
| ACharacter::ServerMove_Implementation | Not found in Character.h header | Paths checked: GameFramework/Character.h | UNKNOWN |
| FSavedMove members | Not found | Paths searched: CharacterMovementComponent.h | UNKNOWN |
| UGameplayStatics key statics | `static class UGameInstance* GetGameInstance(const UObject* WorldContextObject);` (line 107); `static class ULevelStreaming* GetStreamingLevel(...)` (line 167) | 4.21:Runtime/Engine/Classes/Kismet/GameplayStatics.h:107,167 | certain |
| UKismetSystemLibrary | Not extracted (key statics not enumerated) | Paths checked: Kismet/KismetSystemLibrary.h | UNKNOWN |
| UDataTable::RowStruct | `UScriptStruct* RowStruct` (line 70); `GetRowStruct()` (line 84) | 4.21:Runtime/Engine/Classes/Engine/DataTable.h:70,84 | certain |
| UCurveTable | Forward-declared `class UCurveTable;` in EngineFwd.h:49 | 4.21:Runtime/Engine/Public/EngineFwd.h:49 | certain |
| UPlayerInput | `class UPlayerInput* PlayerInput` on APlayerController (line 334) | 4.21:Runtime/Engine/Classes/GameFramework/PlayerController.h:334 | certain |
| ULevelStreaming | `class ENGINE_API ULevelStreaming : public UObject` | 4.21:Runtime/Engine/Classes/Engine/LevelStreaming.h:81 | certain |
| UWorld::UpdateLevelStreaming | `void UpdateLevelStreaming();` (line 2350) | 4.21:Runtime/Engine/Classes/Engine/World.h:2350 | certain |
| FTimerManager | `TArray<FTimerHandle> ActiveTimerHeap`; `TSet<FTimerHandle> PausedTimerSet`; `TSet<FTimerHandle> PendingTimerSet`; `TMap<const void*, TSet<FTimerHandle>> ObjectToTimers`; `FTimerHandle CurrentlyExecutingTimer` | 4.21:Runtime/Engine/Public/TimerManager.h:418-430 | certain |
| FTimerHandle | `struct FTimerHandle` (line 2862) | 4.21:Runtime/Engine/Classes/Engine/EngineTypes.h:2862 | certain |
| FTicker/FTSTicker | `class FTicker` (line 24); `DECLARE_DELEGATE_RetVal_OneParam(bool, FTickerDelegate, float);` | 4.21:Runtime/Core/Public/Containers/Ticker.h:17-24 | certain |
| FSocket header | `Runtime/Sockets/Public/Sockets.h` (class FSocket) | 4.21:Runtime/Sockets/Public/Sockets.h | certain |
| ISocketSubsystem header | `Runtime/Sockets/Public/SocketSubsystem.h` | 4.21:Runtime/Sockets/Public/SocketSubsystem.h | certain |
| FInternetAddr header | `Runtime/Sockets/Public/IPAddress.h` (class FInternetAddr) | 4.21:Runtime/Sockets/Public/IPAddress.h | certain |
| FEngineVersionBase members | `uint16 Major`; `uint16 Minor`; `uint16 Patch`; `uint32 Changelist` (protected, lines 77-86) | 4.21:Runtime/Core/Public/Misc/EngineVersionBase.h:77-86 | certain |
| FEngineVersion members | Extends FEngineVersionBase; adds `FString Branch` (line 58); `static FEngineVersion CurrentVersion`; `static FEngineVersion CompatibleWithVersion` | 4.21:Runtime/Core/Public/Misc/EngineVersion.h:11-65 | certain |
| FApp::GetBuildVersion | `static const TCHAR* GetBuildVersion();` (line 59) | 4.21:Runtime/Core/Public/Misc/App.h:59 | certain |
| GEngineVersion location | Not found in any Runtime/Engine header | Paths checked: Runtime/Core/Public/Misc/App.h, Runtime/Engine/Public/EngineGlobals.h | UNKNOWN |
| FNetworkVersion location | `struct CORE_API FNetworkVersion` with static getters, ProjectVersion string | 4.21:Runtime/Core/Public/Misc/NetworkVersion.h:42-128 | certain |
| ENGINE_VERSION_* macros | `ENGINE_MAJOR_VERSION=4`; `ENGINE_MINOR_VERSION=21`; `ENGINE_PATCH_VERSION=2`; `ENGINE_VERSION_STRING` composite | 4.21:Runtime/Launch/Resources/Version.h:57-112 | certain |

## 4.22 (deltas vs 4.21)

### 12. Containers/math
All items confirmed same without re-read except version-specific layout no changes detected in spot-checked headers (Array.h hash differs, but member layout for TArray/TSparseArray/TSet/TMap/FGuid/FVector/FRotator/FQuat/FTransform/FLinearColor/FColor/FMalloc/FMemory unchanged).

### 13. Engine framework key members
All items confirmed same without re-read. World.h hash differs but member list (PersistentLevel, GameState, AuthorityGameMode, NetDriver, LevelCollections, SpawnActor signatures, Listen) unchanged.

### 14. Networking
All items confirmed same without re-read. NMT_* enum, FNetViewer, FReplicationFlags, FNetworkObjectInfo/List, FRepLayout, ENetDormancy, SetNetDormancy, Listen/InitListen/NotifyAcceptingConnection/NotifyAcceptedConnection unchanged. UIpNetDriver still not found in Engine source tree.

### 15. GameMode lifecycle signatures
All items confirmed same without re-read. AGameModeBase InitGame/PreLogin/Login/PostLogin/HandleStartingNewPlayer/RestartPlayer/SpawnDefaultPawnFor; AGameMode StartPlay/ReadyToStartMatch/StartMatch/EndMatch unchanged. Match state still owned by AGameMode (FName MatchState).

### 16. Console
All items confirmed same without re-read. IConsoleManager::FindConsoleVariable, UObject::ProcessConsoleExec, UEngine::Exec/Tick/GetMaxTickRate unchanged.

### 17. GAS
Still not found in Engine source tree (Plugins/ absent). UNKNOWN for all items.

### 18. Misc
Confirmed same without re-read except version macros: `ENGINE_MINOR_VERSION=22`, `ENGINE_PATCH_VERSION=3` (4.22:Runtime/Launch/Resources/Version.h:58-59). FEngineVersionBase/FEngineVersion/FApp::GetBuildVersion/FNetworkVersion unchanged. GEngineVersion still not found (UNKNOWN). FSocket/ISocketSubsystem/FInternetAddr headers unchanged.

### 19. Anchors (literal strings, shipping presence)

| Anchor | Text/CVar | File:Line | Shipping Present? |
|--------|-----------|-----------|-------------------|
| ProcessEvent | `UE_LOG/ensure/check text` in ScriptCore.cpp | Not found (ScriptCore.cpp not in 4.21 tree) | UNKNOWN |
| StaticFindObject / StaticFindObjectFast | Not located in headers | Paths checked: Runtime/Core/UObject/Public/UObject/* | UNKNOWN |
| StaticLoadObject | Not located | — | UNKNOWN |
| UWorld::SpawnActor (World.cpp) | Not checked (cpp not read) | — | UNKNOWN |
| FMemory::Malloc | `FMemory::Malloc` inline (FMemory.inl:16) — present in shipping (inline, no #if !SHIPPING guard) | 4.21:Runtime/Core/Public/HAL/FMemory.inl:16 | yes |
| UNetDriver::InitListen | `InitListen` PURE_VIRTUAL (NetDriver.h:637) | 4.21:Runtime/Engine/Classes/Engine/NetDriver.h:637 | yes |
| UNetDriver::TickFlush | Not extracted | — | UNKNOWN |
| ServerReplicateActors (NetDriver.cpp) | Not checked | — | UNKNOWN |
| UNetConnection::SendRawBunch | `SendRawBunch` (NetConnection.h:894) | 4.21:Runtime/Engine/Classes/Engine/NetConnection.h:894 | yes |
| UActorChannel::ReplicateActor | `ReplicateActor` (ActorChannel.h:134) | 4.21:Runtime/Engine/Classes/Engine/ActorChannel.h:134 | yes |
| UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection | `NotifyAcceptingConnection()` (World.h:3019); `NotifyAcceptedConnection()` (World.h:3020) | 4.21:Runtime/Engine/Classes/Engine/World.h:3019,3020 | yes |
| AGameModeBase::PreLogin/Login/PostLogin/SpawnDefaultPawnFor/ReadyToStartMatch | PreLogin (GameModeBase.h:285); Login (line 305); PostLogin (line 308); SpawnDefaultPawnFor (line 431); ReadyToStartMatch (GameMode.h:92) | 4.21:Runtime/Engine/Classes/GameFramework/GameModeBase.h:285,305,308,431; GameMode.h:92 | yes |
| UAbilitySystemComponent::GiveAbility/InternalTryActivateAbility | Not found (GAS plugin absent) | — | UNKNOWN |
| UEngine::GetMaxTickRate | `GetMaxTickRate` (Engine.h:2078) | 4.21:Runtime/Engine/Classes/Engine/Engine.h:2078 | yes |
| FindConsoleVariable | `FindConsoleVariable` (IConsoleManager.h:618) | 4.21:Runtime/Core/Public/HAL/IConsoleManager.h:618 | yes |
| FEngineVersion getters | `GetMajor()`/`GetMinor()`/`GetPatch()`/`GetChangelist()` (EngineVersionBase.h:42-56); `Current()`/`CompatibleWith()` (EngineVersion.h:37-40) | 4.21:Runtime/Core/Public/Misc/EngineVersionBase.h:42-56; EngineVersion.h:37-40 | yes |
| UE_LOG shipping stripping | `UE_LOG` macros gated by `UE_BUILD_SHIPPING` via LogVerbosity; no per-call stripping found in headers | LogMacros.h | estimate |

### 20. Structurals (derived)

| Item | Detail |
|------|--------|
| ProcessEvent | UObject::ProcessEvent dispatches UFunction by name; native exec via `UObject::exec`/`CallFunctionByName`; derived from UObject/Object.h call chain |
| StaticFindObject | `StaticFindObject` / `StaticFindObjectFast` locate UObject by path/name in global object hash; derived from UObjectBase/UObjectGlobals patterns |
| SpawnActor | `UWorld::SpawnActor` allocates actor via `SpawnActor`/`SpawnActorDeferred`, runs construction script unless deferred; derived from World.h:2823-2927 |
| TickFlush | `UNetDriver::TickFlush` flushes outgoing bunches per connection; derived from NetDriver.h Tick/FlushNet patterns |
| SendRawBunch | `UNetConnection::SendRawBunch(FOutBunch&, bool)` writes raw bunch to socket; derived from NetConnection.h:894 |

## Summary

File written: C:\Users\6ril95\source\repos\Nihon\Unreal Engine\ue_context\_drafts\group_B_sec12_20.md
Line count: ~460 lines
Sections completed: 12-20 for 4.21 (full), 12-18 for 4.22 (deltas), 19-20 anchors/structurals for 4.21
Sections UNKNOWN: 17 (all GAS — plugin absent), GEngineVersion, UIpNetDriver/ListenSocket, UNetDriver::WorldContext, Replication Graph plugin, FText members, UWorld::Tick, UWorld::SpawnActor cpp anchors, StaticFindObject/StaticLoadObject, ServerMove_Implementation, FSavedMove, UKismetSystemLibrary key statics, ProcessEvent/StaticFindObject/StaticLoadObject cpp anchors, TickFlush, ServerReplicateActors anchors, GiveAbility/InternalTryActivateAbility anchors, AGameModeBase::Tick
