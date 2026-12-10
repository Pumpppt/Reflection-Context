# GROUP D SECTIONS 12-20 (4.26)
## 4.26

Config: Win64 Shipping (UE_BUILD_SHIPPING). Pointers 8 bytes.
Cite format: 4.26:<relative path>:line. Confidence: certain|derived|estimate.

### 12. Containers/math

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| TArray members | ArrayNum (Num), ArrayMax (Max), AllocatorInstance; Data accessed via GetData() | 4.26:Source/Runtime/Core/Public/Containers/Array.h:287,308-310,606,695,706 | certain |
| TArray.Num() | returns ArrayNum | Array.h:695 | certain |
| TArray.Max() | returns ArrayMax | Array.h:706 | certain |
| TArray.GetData() | ElementType* / const ElementType* | Array.h:606,616 | certain |
| TSparseArray members | Data (TArray), FirstFreeIndex, NumFreeIndices, AllocationFlags (TBitArray) | 4.26:Source/Runtime/Core/Public/Containers/SparseArray.h:71,115-120,346-349 | certain |
| TSetElement | Value (element) + HashNextId (FSetElementId); no separate "Key" member (key is element via KeyFuncs) | 4.26:Source/Runtime/Core/Public/Containers/Set.h:170,189,224-247 | certain |
| TMap | Built on TSet of TPair<Key,Value> via TDefaultMapKeyFuncs; ElementType = TPair<KeyType,ValueType> | 4.26:Source/Runtime/Core/Public/Containers/Map.h:74,108-131,144 | certain |
| FString | wraps TArray<TCHAR> Data | 4.26:Source/Runtime/Core/Public/Containers/UnrealString.h:42,48-49 | certain |
| FText members | internal payload (display/source/namespace/key/flags) not exposed as plain public fields; accessors GetSourceString/GetDisplayString/GetNamespace/GetKey via FTextInspector/FTextStringHelper | 4.26:Source/Runtime/Core/Public/Internationalization/Text.h:366,739,1106-1110 | certain |
| FGuid members | uint32 A,B,C,D | 4.26:Source/Runtime/Core/Public/Misc/Guid.h:83,89-92 | certain |
| FVector members | float X,Y,Z | 4.26:Source/Runtime/Core/Public/Math/Vector.h:30,35-41 | certain |
| FRotator members | float Pitch,Yaw,Roll | 4.26:Source/Runtime/Core/Public/Math/Rotator.h:18,22-28 | certain |
| FQuat members | float X,Y,Z,W | 4.26:Source/Runtime/Core/Public/Math/Quat.h:28,33-42 | certain |
| FTransform members | Rotation FQuat, Translation FVector, Scale3D FVector (protected; VectorRegister in vectorized build) | 4.26:Source/Runtime/Core/Public/Math/TransformNonVectorized.h:28,34-38; TransformVectorized.h:36,42-46 | certain |
| FLinearColor members | float R,G,B,A | 4.26:Source/Runtime/Core/Public/Math/Color.h:32,34-37 | certain |
| FColor members | uint8 B,G,R,A (little-endian union) | 4.26:Source/Runtime/Core/Public/Math/Color.h:409,413-416 | certain |
| FMalloc virtual declaration order | Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize, Trim, ... | 4.26:Source/Runtime/Core/Public/HAL/MemoryBase.h:78-132 | certain |
| FMemory static wrappers | Memcpy, Memmove, Memset, Memzero, Memcmp, BigBlockMemcpy, ... (wrap FPlatformMemory) | 4.26:Source/Runtime/Core/Public/HAL/UnrealMemory.h:87-147 | certain |

### 13. Engine framework key members

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| AActor class | class AActor | 4.26:Source/Runtime/Engine/Classes/GameFramework/Actor.h:23 | certain |
| AActor::Role | TEnumAsByte<ENetRole> Role (local role) | Actor.h:541 | certain |
| AActor::RemoteRole | TEnumAsByte<ENetRole> RemoteRole | Actor.h:455 | certain |
| AActor::bReplicates | uint8 bReplicates:1 | Actor.h:331 | certain |
| AActor::bNetLoadOnClient | uint8 bNetLoadOnClient:1 | Actor.h:223 | certain |
| AActor::bOnlyRelevantToOwner | uint8 bOnlyRelevantToOwner:1 | Actor.h:172 | certain |
| AActor::bNetUseOwnerRelevancy | uint8 bNetUseOwnerRelevancy:1 | Actor.h:227 | certain |
| AActor::NetUpdateFrequency | float | Actor.h:580 | certain |
| AActor::NetPriority | float | Actor.h:588 | certain |
| AActor::NetCullDistanceSquared | float | Actor.h:572 | certain |
| AActor::NetDormancy | TEnumAsByte<ENetDormancy> | Actor.h:546 | certain |
| AActor::Owner | AActor* Owner | Actor.h:523 | certain |
| AActor::Instigator | APawn* Instigator | Actor.h:643 | certain |
| AActor::bHidden | uint8 bHidden:1 | Actor.h:197 | certain |
| ULevel::Actors | TArray<AActor*> Actors | 4.26:Source/Runtime/Engine/Classes/Engine/Level.h:412,422 | certain |
| UWorld::PersistentLevel | ULevel* PersistentLevel | 4.26:Source/Runtime/Engine/Classes/Engine/World.h:884,909 | certain |
| UWorld::NetDriver | UNetDriver* NetDriver | World.h:910 | certain |
| UWorld::AuthorityGameMode | AGameModeBase* AuthorityGameMode | World.h:1197 | certain |
| UWorld::GameState | AGameStateBase* GameState | World.h:1201 | certain |
| UWorld::LevelCollections | TArray<FLevelCollection> LevelCollections | World.h:1217 | certain |
| UGameInstance::LocalPlayers | TArray<ULocalPlayer*> LocalPlayers | 4.26:Source/Runtime/Engine/Classes/Engine/GameInstance.h:28,172 | certain |
| UEngine::GameViewport | UGameViewportClient* GameViewport | 4.26:Source/Runtime/Engine/Classes/Engine/Engine.h:344,1224 | certain |
| UEngine::OwningGameInstance | UGameInstance* OwningGameInstance | Engine.h:347 | certain |
| UEngine | GEngine extern | Engine.h:3453 | certain |
| UGameEngine | : public UEngine; members MaxDeltaTime, ServerFlushLogInterval, GameInstance, GameViewportWindow, SceneViewport, GameViewportWidget | 4.26:Source/Runtime/Engine/Classes/Engine/GameEngine.h:25,31-48 | certain |
| ULocalPlayer | : public UPlayer; CachedUniqueNetId, ViewportClient, Origin, Size, LastViewLocation, AspectRatioAxisConstraint, PendingLevelPlayerControllerClass, ControllerId, SlateOperations | 4.26:Source/Runtime/Engine/Classes/Engine/LocalPlayer.h:167,177-212,258 | certain |
| FActorSpawnParameters members (order) | Name, Template, Owner, Instigator, OverrideLevel, [WITH_EDITOR OverridePackage, OverrideParentComponent, OverrideActorGuid], SpawnCollisionHandlingOverride, [private bRemoteOwned], bNoFail, bDeferConstruction, bAllowDuringConstructionScript, [WITH_EDITOR bTemporaryEditorActor, bHideFromSceneOutliner, bCreateActorPackage], NameMode (ESpawnActorNameMode) | 4.26:Source/Runtime/Engine/Classes/Engine/World.h:510,515-591 | certain |
| FActorSpawnParameters::ESpawnActorNameMode | Required_Fatal, Required_ErrorAndReturnNull, Required_ReturnNull, Requested | World.h:575-588 | certain |
| UWorld::SpawnActor (1) | AActor* SpawnActor(UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()) | World.h:3061; def Level.cpp:291 | certain |
| UWorld::SpawnActor (2) | AActor* SpawnActor(UClass* Class, FTransform const* Transform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()) | World.h:3071; def Level.cpp:308 | certain |
| UWorld::SpawnActorAbsolute | AActor* SpawnActorAbsolute(UClass* Class, FTransform const& AbsoluteTransform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()) | World.h:3082; def Level.cpp:270 | certain |
| UWorld::SpawnActor (templated) | T* SpawnActor(const FActorSpawnParameters&=...), (FVector,FRotator,...), (UClass,...), (UClass,FVector,FRotator,...), (UClass,FTransform,...); SpawnActorAbsolute/FDeferred variants | World.h:3086-3164 | certain |
| UWorld::Listen | bool UWorld::Listen(FURL& InURL); exists | 4.26:Source/Runtime/Engine/Private/World.cpp:5590 | certain |

### 14. Networking

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| UNetDriver::NetDriverName | FName | 4.26:Source/Runtime/Engine/Classes/Engine/NetDriver.h:660,832 | certain |
| UNetDriver::ClientConnections | TArray<UNetConnection*> | NetDriver.h:777 | certain |
| UNetDriver::ServerConnection | UNetConnection* ServerConnection | NetDriver.h:773 | certain |
| UNetDriver::MappedClientConnections | FConnectionMap (TMap<TSharedRef<const FInternetAddr>,UNetConnection*>) | NetDriver.h:783 | certain |
| UNetDriver::WorldContext | not present as a member named WorldContext in UNetDriver | NetDriver.h (checked) | certain |
| UIpNetDriver | class UIpNetDriver : public UNetDriver (OnlineSubsystemUtils plugin, not Engine/Source/Runtime/Engine) | 4.26:Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Classes/IpNetDriver.h:35 | certain |
| UIpNetDriver::ListenSocket | not present; FSocket* Socket (deprecated 4.25) instead; getter/setter combo | IpNetDriver.h:55-56 | certain |
| UIpNetDriver::InitListen | virtual bool InitListen(FNetworkNotify* InNotify, FURL& LocalURL, bool bReuseAddressAndPort, FString& Error) override | IpNetDriver.h:68; def IpNetDriver.cpp | certain |
| UNetConnection::State | EConnectionState State | 4.26:Source/Runtime/Engine/Classes/Engine/NetConnection.h:268,376 | certain |
| UNetConnection::Channels | TArray<UChannel*> Channels (also OpenChannels TArray<UChannel*> at line 291) | NetConnection.h:291,558 | certain |
| UNetConnection::SendRawBunch | int32 SendRawBunch(FOutBunch& Bunch, bool InAllowMerge, const FNetTraceCollector* BunchCollector); inline 2-arg wrapper | NetConnection.h:1082-1083; def NetConnection.cpp:3054 | certain |
| UChannel | class UChannel : public UObject; Connection, ChIndex, ChName, InRec/OutRec, Close/ReceivedBunch(PURE_VIRTUAL) | 4.26:Source/Runtime/Engine/Classes/Engine/Channel.h:53,59,76,80,83-84,117 | certain |
| UChannel::EChannelType | CHTYPE_None=0, CHTYPE_Control=1, CHTYPE_Actor=2, CHTYPE_File=3, CHTYPE_Voice=4, CHTYPE_MAX=8 | Channel.h:21-32 | certain |
| UActorChannel::ReplicateActor | int64 ReplicateActor(); | 4.26:Source/Runtime/Engine/Classes/Engine/ActorChannel.h:78,153; def ActorChannel.cpp | certain |
| UControlChannel | class UControlChannel : public UChannel | 4.26:Source/Runtime/Engine/Classes/Engine/ControlChannel.h:42-44 | certain |
| NMT_* enum location | Generated per-message via DECLARE_CONTROL_CHANNEL_MESSAGE / IMPLEMENT_CONTROL_CHANNEL_MESSAGE macros: enum { NMT_##Name = Index }; values incl. NMT_Hello, NMT_Challenge, NMT_Login, NMT_Welcome, NMT_NetSpeed, NMT_ActorChannelFailure, NMT_GameSpecific, NMT_Failure, NMT_SecurityViolation, NMT_DestructionInfo, NMT_EncryptionAck | 4.26:Source/Runtime/Engine/Public/Net/DataChannel.h:29,91,146 | certain |
| FNetViewer | forward-declared struct FNetViewer (Actor.h:33); full definition not located in checked headers | Actor.h:33 | estimate |
| FReplicationFlags | bitfield union { bNetOwner,bNetInitial,bNetSimulated,bRepPhysics,bReplay,bIgnoreRPCs,bSkipRoleSwap,bRolesOnly }; uint32 Value | 4.26:Source/Runtime/Engine/Classes/Engine/EngineTypes.h:3513-3538 | certain |
| FActorPriority | int32 Priority; FNetworkObjectInfo* ActorInfo; UActorChannel* Channel; FActorDestructionInfo* DestructionInfo | 4.26:Source/Runtime/Engine/Classes/Engine/NetDriver.h:561-576 | certain |
| FNetworkObjectList / FNetworkObjectInfo | declared in NetDriver.h (class FNetworkObjectList:319; struct FNetworkObjectInfo:328); AActor::FindOrAddNetworkObjectInfo/FindNetworkObjectInfo | NetDriver.h:319,328; Actor.h:34,2824-2841; impl Actor.cpp:5097-5110 | certain |
| FRepLayout | 4.26:Source/Runtime/Engine/Public/Net/RepLayout.h | RepLayout.h | certain |
| AActor::IsNetRelevantFor | virtual bool IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const | 4.26:Source/Runtime/Engine/Classes/GameFramework/Actor.h:2293 | certain |
| ENetDormancy values | DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX | 4.26:Source/Runtime/Engine/Classes/Engine/EngineTypes.h:2948-2962 | certain |
| AActor::SetNetDormancy | void SetNetDormancy(ENetDormancy NewDormancy) | Actor.h:2386 | certain |
| UWorld::Listen presence | exists: bool UWorld::Listen(FURL& InURL); calls NetDriver->InitListen | World.cpp:5590,5625 | certain |
| UWorld::NotifyAcceptingConnection | virtual EAcceptConnection::Type NotifyAcceptingConnection() override | World.h:3261; def World.cpp:5014 | certain |
| UWorld::NotifyAcceptedConnection | virtual void NotifyAcceptedConnection(UNetConnection* Connection) override | World.h:3262; def World.cpp:5037 | certain |
| NotifyAcceptingConnection/AcceptedConnection home | FNetworkNotify interface (pure virtual): NetworkDelegates.h:62,69; implemented by UWorld and UPendingNetGame (PendingNetGame.h:94-95; PendingNetGame.cpp:163) | NetworkDelegates.h:62,69 | certain |
| Replication Graph plugin | present: Plugins/Runtime/ReplicationGraph (ReplicationGraph.uplugin, ReplicationGraph.h/.cpp, ReplicationGraphModule.h/.cpp, BasicReplicationGraph.h/.cpp, ReplicationGraphTypes.h/.cpp) | 4.26:Engine/Plugins/Runtime/ReplicationGraph/ | certain |
| Replication Graph entry points | UReplicationDriver (ReplicationDriver.h), FReplicationGraph / UReplicationGraph (ReplicationGraph.h), FBasicReplicationGraph (BasicReplicationGraph.h) | Plugins/Runtime/ReplicationGraph/Source/ReplicationGraph/Public/ | estimate |
| UNetDriver::TickFlush | virtual void TickFlush(float DeltaSeconds) | NetDriver.h:1336; def NetDriver.cpp:585 | certain |
| UNetDriver::ServerReplicateActors | int32 ServerReplicateActors(float DeltaSeconds) | NetDriver.cpp:4719 | certain |
| UNetDriver::InitListen (base) | virtual bool InitListen(FNetworkNotify* InNotify, FURL& ListenURL, bool bReuseAddressAndPort, FString& Error) PURE_VIRTUAL | NetDriver.h:1203 | certain |

### 15. GameMode lifecycle signatures

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| Match state owner | AGameMode (FName MatchState; SetMatchState/OnMatchStateSet/ReadyToStartMatch/ReadyToEndMatch) | 4.26:Source/Runtime/Engine/Classes/GameFramework/GameMode.h:16,43,51,55,69,72,75,88,95 | certain |
| AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage); | 4.26:Source/Runtime/Engine/Classes/GameFramework/GameModeBase.h:61 | certain |
| AGameModeBase::InitGameState | virtual void InitGameState(); | GameModeBase.h:68 | certain |
| AGameModeBase::StartPlay | virtual void StartPlay(); | GameModeBase.h:155 | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage); | GameModeBase.h:289 | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage); | GameModeBase.h:309 | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer); | GameModeBase.h:312 | certain |
| AGameModeBase::HandleStartingNewPlayer | void HandleStartingNewPlayer(APlayerController* NewPlayer) (non-virtual; calls _Implementation) | GameModeBase.h:344 | certain |
| AGameMode::HandleStartingNewPlayer_Implementation | virtual void HandleStartingNewPlayer_Implementation(APlayerController* NewPlayer) override | 4.26:Source/Runtime/Engine/Classes/GameFramework/GameMode.h:253 | certain |
| AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController* NewPlayer); | GameModeBase.h:418 | certain |
| AGameModeBase::SpawnDefaultPawnFor | APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot); | GameModeBase.h:435 | certain |
| AGameModeBase::ReadyToStartMatch | not declared in AGameModeBase (in AGameMode) | GameModeBase.h (absent) | certain |
| AGameMode::ReadyToStartMatch | bool ReadyToStartMatch(); (non-virtual) | GameMode.h:88 | certain |
| AGameMode::StartMatch | virtual void StartMatch(); | GameMode.h:51 | certain |
| AGameMode::EndMatch | virtual void EndMatch(); | GameMode.h:55 | certain |
| AGameModeBase::Tick | not overridden in AGameModeBase/AGameMode (inherited from AActor::Tick) | GameModeBase.h/GameMode.h (absent) | certain |
| AGameMode::InitGame | virtual void InitGame(...) override | GameMode.h:243 | certain |
| AGameMode::StartPlay | virtual void StartPlay() override | GameMode.h:244 | certain |
| AGameMode::PostLogin | virtual void PostLogin(APlayerController* NewPlayer) override | GameMode.h:248 | certain |

### 16. Console

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| IConsoleManager | struct CORE_API IConsoleManager (singleton Get()) | 4.26:Source/Runtime/Core/Public/HAL/IConsoleManager.h:622,896-904 | certain |
| IConsoleObject | class IConsoleObject | IConsoleManager.h:283 | certain |
| IConsoleVariable | class IConsoleVariable : public IConsoleObject (Set/GetBool/GetInt/GetFloat/GetString/SetOnChangedCallback) | IConsoleManager.h:396,404-418 | certain |
| IConsoleCommand | struct IConsoleCommand : public IConsoleObject (Execute) | IConsoleManager.h:483,492 | certain |
| FindConsoleVariable | virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0 | IConsoleManager.h:815 | certain |
| TRACK_CONSOLE_FIND_COUNT | 0 in shipping/test (#if !(UE_BUILD_SHIPPING || UE_BUILD_TEST)) | IConsoleManager.h:15 | certain |
| GEngine->Exec | UEngine::Exec (GEngine is extern ENGINE_API UEngine* GEngine at Engine.h:3453) | Engine.h:3453 | certain |
| UEngine::Exec | virtual bool Exec(UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog) override | Engine.h:1963 | certain |
| UObject::ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) | 4.26:Source/Runtime/CoreUObject/Public/UObject/Object.h:1245 | certain |
| UEngine::Tick | virtual void Tick(float DeltaSeconds, bool bIdleMode) PURE_VIRTUAL(UEngine::Tick,) | Engine.h:2055 | certain |
| UWorld::Tick | void Tick(ELevelTick TickType, float DeltaSeconds); | 4.26:Source/Runtime/Engine/Classes/Engine/World.h:2749 | certain |
| UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const; | Engine.h:2097 | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| Plugin presence | Plugins/Runtime/GameplayAbilities (GameplayAbilities.uplugin, module GameplayAbilities) | 4.26:Engine/Plugins/Runtime/GameplayAbilities/ | certain |
| UAbilitySystemComponent::ActivatableAbilities | FGameplayAbilitySpecContainer ActivatableAbilities; GetActivatableAbilities() returns ActivatableAbilities.Items | 4.26:Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h:935-942,1389 | certain |
| UAbilitySystemComponent::GameplayEffects | FActiveGameplayEffectsContainer ActiveGameplayEffects | AbilitySystemComponent.h:662-670,1550 | certain |
| UAbilitySystemComponent::GiveAbility | FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec& AbilitySpec) | AbilitySystemComponent.h:832 | certain |
| UAbilitySystemComponent::GiveAbilityAndActivateOnce | FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(FGameplayAbilitySpec& AbilitySpec) | AbilitySystemComponent.h:835 | certain |
| UAbilitySystemComponent::TryActivateAbility | bool TryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, bool bAllowRemoteActivation = true); also TryActivateAbilityByClass | AbilitySystemComponent.h:871,878 | certain |
| UAbilitySystemComponent::InternalTryActivateAbility | bool InternalTryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, FPredictionKey InPredictionKey=FPredictionKey(), UGameplayAbility** OutInstancedAbility=nullptr, FOnGameplayAbilityEnded::FDelegate* OnGameplayAbilityEndedDelegate=nullptr, const FGameplayEventData* TriggerEventData=nullptr) | AbilitySystemComponent.h:967 | certain |
| FGameplayAbilitySpec members (order) | Handle, Ability, Level, InputID, SourceObject, ActiveCount, InputPressed, RemoveAfterActivation, PendingRemove, bActivateOnce, ActivationInfo, DynamicAbilityTags, NonReplicatedInstances, ReplicatedInstances, GameplayEffectHandle, SetByCallerTagMagnitudes | 4.26:.../Public/GameplayAbilitySpec.h:234-294 | certain |
| FGameplayAbilitySpecHandle | int32 Handle (private); IsValid() => Handle!=INDEX_NONE | GameplayAbilitySpec.h:25,65-66 | certain |
| FGameplayAbilitySpecContainer | present: TArray<FGameplayAbilitySpec> Items; UAbilitySystemComponent* Owner; NetDeltaSerialize | GameplayAbilitySpec.h:321-363 | certain |
| FActiveGameplayEffectsContainer | type used by ASC (ActiveGameplayEffects member); header not located as separate file in tree | AbilitySystemComponent.h:1550 | estimate |
| UGameplayAbility key members | bReplicateInputDirectly (bool), RemoteInstanceEnded (bool); virtuals ActivateAbility/EndAbility/CanActivateAbility/CommitAbility/CommitExecute/SetCurrentMontage/SetMovementSyncPoint/SendGameplayEvent | 4.26:.../Public/Abilities/GameplayAbility.h:481,485,556,583,360,311,348,403,406,519 | certain |
| FGameplayTag | FName TagName | 4.26:Source/Runtime/GameplayTags/Classes/GameplayTagContainer.h:51,253 | certain |
| FGameplayTagContainer | TArray<FGameplayTag> GameplayTags; TArray<FGameplayTag> ParentTags | GameplayTagContainer.h:274,837-842 | certain |
| FGameplayEffectSpec | referenced via FGameplayEffectSpecHandle/MakeOutgoingGameplayEffectSpec; basics not fully detailed | GameplayAbility.h:222,600 | estimate |

### 18. Misc

| Fact | Value | Cite | Confidence |
|------|-------|------|------------|
| UCharacterMovementComponent::Velocity | FVector Velocity | 4.26:Source/Runtime/Engine/Classes/GameFramework/CharacterMovementComponent.h:2885 | certain |
| UCharacterMovementComponent::MaxWalkSpeed | float MaxWalkSpeed | CharacterMovementComponent.h:254 | certain |
| UCharacterMovementComponent::GroundFriction | float GroundFriction | CharacterMovementComponent.h:244 | certain |
| UCharacterMovementComponent::Acceleration | FVector Acceleration | CharacterMovementComponent.h:618 | certain |
| ACharacter::ServerMove_Implementation | void ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode) [macro DEPRECATED_CHARACTER_MOVEMENT_RPC maps to ServerMovePacked_Implementation] | 4.26:Source/Runtime/Engine/Classes/GameFramework/Character.h:273-274 | certain |
| FSavedMove members | located in movement SavedMove (header not located as standalone in checked set); FSavedMove referenced via CharacterMovement | CharacterMovementComponent.h | estimate |
| UGameplayStatics key statics | SpawnObject/BeginSpawningActorFromClass/BeginDeferredActorSpawnFromClass/FinishSpawningActor/GetActorOfClass/GetAllActorsOfClass/GetAllActorsWithTag/GetGameInstance/GetPlayerController/GetPlayerPawn/GetPlayerCharacter/LoadStreamLevel/SpawnEmitterAtLocation/SpawnSound2D/SpawnSoundAtLocation/LoadGameFromSlot/SaveGame/ GetWorldDeltaSeconds/GetTimeSeconds/GetPlatformName | 4.26:Source/Runtime/Engine/Classes/Kismet/GameplayStatics.h:53-1065 (selected) | certain |
| UKismetSystemLibrary | class UKismetSystemLibrary (KismetSystemLibrary.h) | 4.26:Source/Runtime/Engine/Classes/Kismet/KismetSystemLibrary.h | certain |
| UDataTable::RowStruct | UScriptStruct* RowStruct; GetRowStruct(); FName RowStructName | 4.26:Source/Runtime/Engine/Classes/Engine/DataTable.h:66,81,97,147 | certain |
| UCurveTable | class UCurveTable | 4.26:Source/Runtime/Engine/Classes/Engine/CurveTable.h:39 | certain |
| UPlayerInput | class UPlayerInput (PlayerInput.h); FKeyBind struct (Key, Command) | 4.26:Source/Runtime/Engine/Classes/GameFramework/PlayerInput.h:31,35-40 | certain |
| ULevelStreaming | class ULevelStreaming (forward decl LevelStreaming.h:15; full class in file) | LevelStreaming.h:15 | certain |
| UWorld::UpdateLevelStreaming | not found as exact signature in checked files (LevelCollections/UpdateLevelStreaming-related); UWorld::UpdateLevelStreaming not located | World.h/World.cpp (not located) | unknown |
| FTimerManager | class ENGINE_API FTimerManager : public FNoncopyable; SetTimer/ClearTimer/PauseTimer/GetTimerRate/IsTimerActive | 4.26:Source/Runtime/Engine/Public/TimerManager.h:161,191-217,261,299,311 | certain |
| FTimerHandle | FTimerHandle used throughout TimerManager (e.g. FTimerData.Handle); struct definition not isolated | TimerManager.h:133 | estimate |
| FTSTicker | FTicker class (4.26; FTSTicker legacy name) with GetCoreTicker/Tick; FTickerDelegate | 4.26:Source/Runtime/Core/Public/Containers/Ticker.h:17,24,29 | certain |
| FSocket header | Runtime/Sockets/Public/SocketSubsystem.h (ISocketSubsystem); FSocket forward-declared there | SocketSubsystem.h | certain |
| ISocketSubsystem | class ISocketSubsystem in SocketSubsystem.h | SocketSubsystem.h | certain |
| FInternetAddr header | forward-declared class FInternetAddr in SocketSubsystem.h:11; map funcs in IPAddress.h:385,404; full struct definition not isolated | SocketSubsystem.h:11; IPAddress.h:385,404 | estimate |
| FEngineVersion / FEngineVersionBase | not located in Engine/Source headers (ENGINE_VERSION_* are UBT preprocessor defines via BuildSettings.Build.cs) | BuildSettings.Build.cs:14-15 | estimate |
| FApp::GetBuildVersion | static const TCHAR* GetBuildVersion(); | 4.26:Source/Runtime/Core/Public/Misc/App.h:23,62 | certain |
| GEngineVersion | not present in Engine/Source Runtime (only Programs/IOS UDKRemote); use FApp::GetBuildVersion | not in Engine/Source | unknown |
| FNetworkVersion | struct CORE_API FNetworkVersion | 4.26:Source/Runtime/Core/Public/Misc/NetworkVersion.h:57 | certain |
| ENGINE_VERSION_* macros | ENGINE_VERSION_MAJOR/MINOR/PATCH set as UBT private definitions, not source macros in Engine/Source | BuildSettings.Build.cs:14-15 | estimate |
| FApp header | Runtime/Core/Public/Misc/App.h | App.h:23 | certain |

### 19. Anchors (literal strings / call sites, file:line, shipping presence)

| Anchor | Literal / signature | File:line | Shipping (UE_BUILD_SHIPPING) | Confidence |
|--------|---------------------|-----------|------------------------------|------------|
| ProcessEvent | void UObject::ProcessEvent(UFunction* Function, void* Parms) | 4.26:Source/Runtime/CoreUObject/Private/UObject/ScriptCore.cpp:1822 | present (core path, no strip guard) | certain |
| StaticFindObject | UObject* StaticFindObject(UClass*, UObject*, const TCHAR*, bool) | 4.26:Source/Runtime/CoreUObject/Private/UObject/UObjectGlobals.cpp:323 | present | certain |
| StaticFindObjectFast | UObject* StaticFindObjectFast(UClass*, UObject*, FName, bool, bool, ...) | UObjectGlobals.cpp:283 | present | certain |
| StaticLoadObject | UObject* StaticLoadObject(UClass*, UObject*, const TCHAR*, const TCHAR*, uint32, UPackageMap*, bool, const FLinkerInstancingContext*) | UObjectGlobals.cpp:912 | present | certain |
| UWorld::SpawnActor | AActor* UWorld::SpawnActor(UClass*, FVector const*, FRotator const*, const FActorSpawnParameters&) | def Level.cpp:291; decl World.h:3061 | present | certain |
| FMemory::Malloc | void* FMemory::Malloc(...) wrapper (-> FMalloc) | Source/Runtime/Core/Private/HAL/UnrealMemory.cpp | present | estimate |
| UNetDriver::InitListen | virtual bool InitListen(FNetworkNotify*, FURL&, bool, FString&) PURE_VIRTUAL | NetDriver.h:1203; UIpNetDriver def IpNetDriver.cpp | present | certain |
| UNetDriver::TickFlush | void UNetDriver::TickFlush(float DeltaSeconds) | NetDriver.cpp:585 | present | certain |
| ServerReplicateActors | int32 UNetDriver::ServerReplicateActors(float DeltaSeconds) | NetDriver.cpp:4719 | present | certain |
| UNetConnection::SendRawBunch | int32 UNetConnection::SendRawBunch(FOutBunch&, bool, const FNetTraceCollector*) | decl NetConnection.h:1082; def NetConnection.cpp:3054 | present | certain |
| UActorChannel::ReplicateActor | int64 UActorChannel::ReplicateActor() | decl ActorChannel.h:153; def ActorChannel.cpp | present | certain |
| UWorld::NotifyAcceptingConnection | EAcceptConnection::Type UWorld::NotifyAcceptingConnection() | World.cpp:5014 | present | certain |
| UWorld::NotifyAcceptedConnection | void UWorld::NotifyAcceptedConnection(UNetConnection*) | World.cpp:5037 | present | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString&, const FString&, const FUniqueNetIdRepl&, FString&) | GameModeBase.h:289 | present | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer*, ENetRole, const FString&, const FString&, const FUniqueNetIdRepl&, FString&) | GameModeBase.h:309 | present | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController*) | GameModeBase.h:312 | present | certain |
| AGameModeBase::SpawnDefaultPawnFor | APawn* SpawnDefaultPawnFor(AController*, AActor*) | GameModeBase.h:435 | present | certain |
| AGameMode::ReadyToStartMatch | bool ReadyToStartMatch() | GameMode.h:88 | present | certain |
| UAbilitySystemComponent::GiveAbility | FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec&) | AbilitySystemComponent.h:832 | present | certain |
| UAbilitySystemComponent::InternalTryActivateAbility | bool InternalTryActivateAbility(...) | AbilitySystemComponent.h:967 | present | certain |
| UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float, bool) const | Engine.h:2097 | present | certain |
| FindConsoleVariable | virtual IConsoleVariable* FindConsoleVariable(const TCHAR*, bool) const | IConsoleManager.h:815 | present (TRACK_CONSOLE_FIND_COUNT stripped in shipping, but Find itself present) | certain |
| FEngineVersion getters | FEngineVersion/FEngineVersionBase not located in Engine/Source headers | not located | unknown | unknown |
| UE_LOG shipping stripping | UE_LOG macros compile to no-op / verbosity-gated in shipping via LogMacros (check LogMacros.h for UE_BUILD_SHIPPING guards) | 4.26:Source/Runtime/Core/Public/Logging/LogMacros.h | shipping: verbosity stripped (cheat/verbose often compiled out) | estimate |

### 20. Structurals (1-2 lines each, derived unless cited)

- ProcessEvent: UObject::ProcessEvent (ScriptCore.cpp:1822) marshals UFunction parms through the script VM; native/blueprint dispatch entry point (derived).
- StaticFindObject: UObjectGlobals.cpp:323 named-object lookup by Class/Outer/Name; legacy path resolution handled internally (derived).
- SpawnActor: UWorld::SpawnActor (World.h:3061, def Level.cpp:291) validates collision, sets Owner/Instigator, registers for replication/network (derived).
- TickFlush: UNetDriver::TickFlush (NetDriver.cpp:585) drives ServerReplicateActors per connection per frame (derived).
- SendRawBunch: UNetConnection::SendRawBunch (NetConnection.h:1082, def NetConnection.cpp:3054) low-level bunch write to socket, allows merging (derived).

Report: file written = C:\Users\6ril95\source\repos\Nihon\Unreal Engine\ue_context\_drafts\group_D_sec12_20.md; sections completed = 12,13,14,15,16,17,18,19,20; sections UNKNOWN = 18 (UWorld::UpdateLevelStreaming, FEngineVersion/FEngineVersionBase, GEngineVersion, FSavedMove header), 19 (FEngineVersion getters shipping). All other sections fully cited.
