# GROUP F SECTIONS 12-20 (5.2, 5.3)

Config: Win64 Shipping (UE_BUILD_SHIPPING). Pointers 8 bytes. FVector/FRotator/FQuat are float (TVector<float>/TRotator<float>/TQuat<float>), NOT double. Every fact: `fact | value | cite | confidence` (certain|derived|estimate). UNKNOWN = not found, paths checked, no guess.

## 5.2

### 12. Containers/math

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| TArray data element pointer accessor | GetData() returns AllocatorInstance.GetAllocation(); no raw `Data` member | Runtime/Core/Public/Containers/Array.h:684-697 | certain |
| TArray Num member | ArrayNum (SizeType), Num() -> ArrayNum | Array.h:390-392, 784-787 | certain |
| TArray Max member | ArrayMax (SizeType), Max() -> ArrayMax | Array.h:390-392, 795-798 | certain |
| TArray allocator member | AllocatorInstance | Array.h:390-392, 686 | certain |
| TSparseArray Data member | Data (TArray<ElementType>) | Containers/SparseArray.h:389-392 | certain |
| TSparseArray FirstFreeIndex | int32 FirstFreeIndex | SparseArray.h:119-120, 390 | certain |
| TSparseArray NumFreeIndices | int32 NumFreeIndices | SparseArray.h:121, 391 | certain |
| TSparseArray AllocationFlags | TBitArray AllocationFlags | SparseArray.h:392 | certain |
| TSetElement Key | Value (element) | Containers/Set.h:182 | certain |
| TSetElement HashNextId | mutable FSetElementId HashNextId | Set.h:185 | certain |
| TSetElement HashIndex | mutable int32 HashIndex | Set.h:188 | certain |
| FString char storage | Data (DataType = TArray<TCHAR>) | Containers/UnrealString.h:61, 335-344 | certain |
| FText member | TSharedRef<ITextData, ESPMode::ThreadSafe> TextData | Internationalization/Text.h:789 | certain |
| FGuid members | uint32 A, B, C, D | Misc/Guid.h:389-398 | certain |
| FVector X/Y/Z | TVector<float>::X,Y,Z (float) | Math/Vector.h:62-68 | certain |
| FRotator Pitch/Yaw/Roll | TRotator<float>::Pitch,Yaw,Roll (float) | Math/Rotator.h:45-51 | certain |
| FQuat X/Y/Z/W | TQuat<float>::X,Y,Z,W (float) | Math/Quat.h:48-57 | certain |
| FTransform members | Rotation (FQuat), Translation (FVector), Scale3D (FVector); 5.2 stores as TPersistentVectorRegisterType<T> | Math/TransformVectorized.h:77-81 | certain |
| FLinearColor members | float R,G,B,A | Math/Color.h:53-56 | certain |
| FColor members | uint8 B,G,R,A | Math/Color.h:488 | certain |
| FMalloc virtual declaration order | Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize | HAL/MemoryBase.h:90-133 | certain |
| FMalloc GetAllocationSize present? | Yes: virtual bool GetAllocationSize(void* Original, SIZE_T& SizeOut) | MemoryBase.h:133-136 | certain |
| FMemory static wrappers | Memmove, Memcmp, Memset, Memzero, MemIsZero (wrap FPlatformMemory) | HAL/UnrealMemory.h:92-156 | certain |

### 13. Engine framework key members

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| AActor Role | TEnumAsByte<ENetRole> Role | GameFramework/Actor.h:687 | certain |
| AActor RemoteRole | TEnumAsByte<ENetRole> RemoteRole | Actor.h:622 | certain |
| AActor bReplicates | uint8 bReplicates:1 | Actor.h:431 | certain |
| AActor bNetLoadOnClient | uint8 bNetLoadOnClient:1 | Actor.h:323 | certain |
| AActor bNetUseOwnerRelevancy | uint8 bNetUseOwnerRelevancy:1 | Actor.h:327 | certain |
| AActor bOnlyRelevantToOwner | uint8 bOnlyRelevantToOwner:1 | Actor.h:233 | certain |
| AActor NetUpdateFrequency | float NetUpdateFrequency | Actor.h:732 | certain |
| AActor NetPriority | float NetPriority | Actor.h:740 | certain |
| AActor NetCullDistanceSquared | float NetCullDistanceSquared | Actor.h:724 | certain |
| AActor NetDormancy | TEnumAsByte<ENetDormancy> NetDormancy | Actor.h:692 | certain |
| AActor Owner | TObjectPtr<AActor> Owner | Actor.h:662 | certain |
| AActor Instigator | TObjectPtr<class APawn> Instigator | Actor.h:806 | certain |
| AActor bHidden | uint8 bHidden:1 | Actor.h:264 | certain |
| ULevel Actors | TArray<AActor*> Actors | Engine/Level.h:451 | certain |
| UWorld PersistentLevel | TObjectPtr<ULevel> PersistentLevel | Engine/World.h:973 | certain |
| UWorld NetDriver | TObjectPtr<UNetDriver> NetDriver | World.h:977 | certain |
| UWorld AuthorityGameMode | TObjectPtr<AGameModeBase> AuthorityGameMode | World.h:1328 | certain |
| UWorld GameState | TObjectPtr<AGameStateBase> GameState | World.h:1332 | certain |
| UWorld LevelCollections | TArray<FLevelCollection> LevelCollections | World.h:1348 | certain |
| UWorld OwningGameInstance | TObjectPtr<UGameInstance> OwningGameInstance | World.h:1386 | certain |
| UGameInstance LocalPlayers | TArray<TObjectPtr<ULocalPlayer>> LocalPlayers | Engine/GameInstance.h:181 | certain |
| UGameInstance ReferencedObjects | TArray<TObjectPtr<UObject>> ReferencedObjects | GameInstance.h:189 | certain |
| UGameInstance SubsystemCollection | FObjectSubsystemCollection<UGameInstanceSubsystem> | GameInstance.h:659 | certain |
| UEngine GameViewport | TObjectPtr<UGameViewportClient> GameViewport | Engine/Engine.h:395 | certain |
| UEngine ActiveNetDrivers | TArray<FNamedNetDriver> ActiveNetDrivers | Engine.h:402 | certain |
| UGameEngine GameViewportWindow | TWeakPtr<SWindow> GameViewportWindow | Engine/GameEngine.h:43 | certain |
| UGameEngine GameViewportWidget | TSharedPtr<SViewport> GameViewportWidget | GameEngine.h:47 | certain |
| ULocalPlayer ViewStates | TArray<FSceneViewStateReference> ViewStates | Engine/LocalPlayer.h:216 | certain |
| ULocalPlayer SubsystemCollection | FObjectSubsystemCollection<ULocalPlayerSubsystem> | LocalPlayer.h:230 | certain |
| ULocalPlayer PendingLevelPlayerControllerClass | TSubclassOf<APlayerController> | LocalPlayer.h:202 | certain |
| FActorSpawnParameters members (order) | Name(FName), Template(AActor*), Owner(AActor*), Instigator(APawn*), OverrideLevel(ULevel*), [OverridePackage UPackage*, OverrideActorGuid FGuid (WITH_EDITOR)], OverrideParentComponent(UChildActorComponent*), SpawnCollisionHandlingOverride, TransformScaleMethod, bRemoteOwned:1, bNoFail:1, bDeferConstruction:1, bAllowDuringConstructionScript:1, [editor bits], NameMode, ObjectFlags | Engine/World.h:442-528 | certain |
| UWorld::SpawnActor sig 1 | AActor* SpawnActor(UClass*, FVector const*=NULL, FRotator const*=NULL, const FActorSpawnParameters& = FActorSpawnParameters()) | World.h:3423 | certain |
| UWorld::SpawnActor sig 2 | AActor* SpawnActor(UClass*, FTransform const*, const FActorSpawnParameters& = FActorSpawnParameters()) | World.h:3433 | certain |
| UWorld::SpawnActorAbsolute | AActor* SpawnActorAbsolute(UClass*, FTransform const&, const FActorSpawnParameters& = FActorSpawnParameters()) | World.h:3444 | certain |
| UWorld::SpawnActor templated | T* SpawnActor(const FActorSpawnParameters& = FActorSpawnParameters()) and location/rotation/transform variants | World.h:3448-3483 | certain |
| UWorld::SpawnActorDeferred | T* SpawnActorDeferred(UClass*, FTransform const&, ... CollisionHandlingOverride, TransformScaleMethod) | World.h:3509-3515 | certain |
| UWorld::Listen presence | Yes: bool Listen(FURL& InURL) | World.h:3368 | certain |

### 14. Networking

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| UNetDriver NetDriverName | FName NetDriverName | Engine/NetDriver.h:862 | certain |
| UNetDriver WorldContext? | No `WorldContext` member; uses TObjectPtr<UWorld> World | NetDriver.h:834 | certain |
| UNetDriver ClientConnections | TArray<TObjectPtr<UNetConnection>> ClientConnections | NetDriver.h:804 | certain |
| UNetDriver ServerConnection | TObjectPtr<UNetConnection> ServerConnection | NetDriver.h:800 | certain |
| UIpNetDriver ListenSocket? | No direct `ListenSocket` member; access via GetSocket() (FSocket*) | Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Classes/IpNetDriver.h:63-98 | certain |
| UIpNetDriver InitListen | virtual bool InitListen(FNetworkNotify*, FURL&, bool, FString&) override | IpNetDriver.h:92 | certain |
| UNetConnection State | EConnectionState State | Engine/NetConnection.h:409 | certain |
| UNetConnection Channels | TArray<UChannel*> Channels | NetConnection.h:600 | certain |
| UNetConnection SendRawBunch | int32 SendRawBunch(FOutBunch&, bool InAllowMerge, const FNetTraceCollector* = nullptr) | NetConnection.h:1185-1186 | certain |
| UNetConnection SendRawBunch location (def) | NetConnection.cpp:3921 | Runtime/Engine/Private/NetConnection.cpp:3921 | certain |
| UChannel class | class ENGINE_API UChannel : public UObject | Engine/Channel.h:56 | certain |
| UActorChannel class | class ENGINE_API UActorChannel : public UChannel | Engine/ActorChannel.h:68 | certain |
| UActorChannel::ReplicateActor sig | int64 ReplicateActor() | ActorChannel.h:181 | certain |
| UControlChannel class | class ENGINE_API UControlChannel | Engine/ControlChannel.h:43 | certain |
| NMT_* enum location + ordered list | DEFINE_CONTROL_CHANNEL_MESSAGE macro, enum { NMT_##Name = Index } | Engine/Public/Net/DataChannel.h:94-174 | certain |
| NMT_* ordered list | 0 Hello,1 Welcome,2 Upgrade,3 Challenge,4 Netspeed,5 Login,6 Failure,9 Join,10 JoinSplit,12 Skip,13 Abort,15 PCSwap,16 ActorChannelFailure,17 DebugText,18 NetGUIDAssign,19 SecurityViolation,20 GameSpecific,21 EncryptionAck,22 DestructionInfo,23 CloseReason,24 NetPing,25 BeaconWelcome,26 BeaconJoin | DataChannel.h:153-194 | certain |
| FNetViewer location | forward declared struct FNetViewer | GameFramework/Actor.h:44 | certain |
| FActorPriority members | int32 Priority; FNetworkObjectInfo* ActorInfo; UActorChannel* Channel; FActorDestructionInfo* DestructionInfo | NetDriver.h:594-605 | certain |
| FNetworkObjectList file | forward declared; class in Net module (NetDormantHolder.h:11 fwd) | Engine/NetDriver.h:330 | derived |
| FNetworkObjectInfo file | struct FNetworkObjectInfo | Engine/NetworkObjectList.h:35 | certain |
| FRepLayout file | class FRepLayout | Engine/Public/Net/RepLayout.h:1157 | certain |
| AActor::IsNetRelevantFor owner? | virtual bool IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const (uses Owner via bNetUseOwnerRelevancy) | GameFramework/Actor.h:2741 | certain |
| ENetDormancy enum values | DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX | Engine/EngineTypes.h:2858-2872 | certain |
| SetNetDormancy location | void SetNetDormancy(ENetDormancy NewDormancy); def Actor.cpp:2498 | GameFramework/Actor.h:2823; Private/Actor.cpp:2498 | certain |
| UWorld::Listen? | Yes, bool Listen(FURL& InURL) | World.h:3368 | certain |
| UIpNetDriver::InitListen location | IpNetDriver.h:92 (decl); impl IpNetDriver.cpp | OnlineSubsystemUtils/Classes/IpNetDriver.h:92 | certain |
| NotifyAcceptingConnection home | EAcceptConnection::Type UWorld::NotifyAcceptingConnection() | Engine/World.cpp:5662 | certain |
| NotifyAcceptedConnection home | void UWorld::NotifyAcceptedConnection(UNetConnection*) | World.cpp:5685 | certain |
| Iris presence 5.2 | Present under Runtime/Experimental/Iris (Core module); NO Plugins/Iris directory | Source/Runtime/Experimental/Iris/... | certain |
| Iris UReplicationSystem | class UReplicationSystem : public UObject | Runtime/Experimental/Iris/Core/Public/Iris/ReplicationSystem/ReplicationSystem.h:22 | certain |
| Iris UObjectReplicationBridge | class UObjectReplicationBridge : public UReplicationBridge | .../Iris/ReplicationSystem/ObjectReplicationBridge.h:39 | certain |
| Iris UNetObjectFilter | class UNetObjectFilter : public UObject | .../Iris/ReplicationSystem/Filtering/NetObjectFilter.h:168 | certain |
| Iris UNetBlobHandler | class UNetBlobHandler : public UObject | .../Iris/ReplicationSystem/NetBlob/NetBlobHandler.h:43 | certain |
| Iris CVars | net.ReportGameTickFlushTime (NetDriver.cpp:828-829) | NetDriver.h/.cpp | derived |

### 15. GameMode lifecycle signatures (5.2)

| Fact | Signature | virtual? | Cite | Confidence |
|---|---|---|---|---|
| AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage) | virtual | GameModeBase.h:61 | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | virtual | GameModeBase.h:289 | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer*, ENetRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | virtual | GameModeBase.h:309 | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer) | virtual | GameModeBase.h:312 | certain |
| AGameModeBase::HandleStartingNewPlayer | void HandleStartingNewPlayer(APlayerController* NewPlayer) | non-virtual | GameModeBase.h:352 | certain |
| AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController* NewPlayer) | virtual | GameModeBase.h:426 | certain |
| AGameModeBase::SpawnDefaultPawnFor | APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot) | non-virtual | GameModeBase.h:443 | certain |
| AGameModeBase::StartPlay | virtual void StartPlay() | virtual | GameModeBase.h:155 | certain |
| AGameModeBase::ReadyToStartMatch | bool ReadyToStartMatch() | non-virtual | GameMode.h:88 | certain |
| AGameMode::StartMatch | virtual void StartMatch() | virtual | GameMode.h:51 | certain |
| AGameMode::EndMatch | virtual void EndMatch() | virtual | GameMode.h:55 | certain |
| AGameMode::Tick | virtual void Tick(float DeltaSeconds) override | virtual | GameMode.h:216 | certain |
| Match state owner | MatchState lives on AGameStateBase; AGameModeBase::SetMatchState(FName) transitions it | GameModeBase.h:72; World.h:1332 | derived |

### 16. Console

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| IConsoleManager | interface, static IConsoleManager& Get() | HAL/IConsoleManager.h:1004 | certain |
| IConsoleVariable | : public IConsoleObject | IConsoleManager.h:421 | certain |
| FConsoleVariableBase | base of console objects | IConsoleManager.h | certain |
| FindConsoleVariable signature | virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0 | IConsoleManager.h:904 | certain |
| GEngine->Exec | extern ENGINE_API class UEngine* GEngine; UEngine::Exec | Engine.h:3769, 2170 | certain |
| UObject::ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) | CoreUObject/Public/UObject/Object.h:1431 | certain |
| UEngine::Exec | virtual bool Exec(UWorld*, const TCHAR* Cmd, FOutputDevice& Out=*GLog) override | Engine.h:2170 | certain |
| UEngine::Tick | virtual void Tick(float DeltaSeconds, bool bIdleMode) PURE_VIRTUAL | Engine.h:2276 | certain |
| UWorld::Tick | void Tick(ELevelTick TickType, float DeltaSeconds) | Engine/World.h:3100 | certain |
| UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const; def UnrealEngine.cpp:10696 | Engine.h:2325; Private/UnrealEngine.cpp:10696 | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| UAbilitySystemComponent ActivatableAbilities | FGameplayAbilitySpecContainer ActivatableAbilities (Items via GetActivatableAbilities()) | .../Public/AbilitySystemComponent.h:1629, 1085-1093 | certain |
| UAbilitySystemComponent GameplayEffects | FActiveGameplayEffectsContainer ActiveGameplayEffects | AbilitySystemComponent.h:1805 | certain |
| UAbilitySystemComponent::GiveAbility | FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec&) | AbilitySystemComponent.h:934 | certain |
| UAbilitySystemComponent::GiveAbilityAndActivateOnce | FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(FGameplayAbilitySpec&, const FGameplayEventData* = nullptr) | AbilitySystemComponent.h:943 | certain |
| UAbilitySystemComponent::TryActivateAbility | bool TryActivateAbility(FGameplayAbilitySpecHandle, bool bAllowRemoteActivation = true) | AbilitySystemComponent.h:1025 | certain |
| UAbilitySystemComponent::InternalTryActivateAbility | bool InternalTryActivateAbility(FGameplayAbilitySpecHandle, FPredictionKey = ..., UGameplayAbility** = nullptr, FOnGameplayAbilityEnded::FDelegate* = nullptr, const FGameplayEventData* = nullptr) | AbilitySystemComponent.h:1168 | certain |
| FGameplayAbilitySpec members (order) | Handle, Ability(TObjectPtr<UGameplayAbility>), Level(int32), InputID(int32), SourceObject, ActiveCount, InputPressed, RemoveAfterActivation, PendingRemove, bActivateOnce, ActivationInfo, DynamicAbilityTags, NonReplicatedInstances, ReplicatedInstances | GameplayAbilitySpec.h:181-233 | certain |
| FGameplayAbilitySpecHandle | int32 Handle (INDEX_NONE invalid) | GameplayAbilitySpecHandle.h:14-31 | certain |
| FGameplayAbilitySpecContainer | TArray<FGameplayAbilitySpec> Items; TObjectPtr<UAbilitySystemComponent> Owner | GameplayAbilitySpec.h:268-283 | certain |
| FActiveGameplayEffectsContainer | held by ASC as ActiveGameplayEffects | AbilitySystemComponent.h:1805 | certain |
| UGameplayAbility key members | mutable FGameplayAbilitySpecHandle CurrentSpecHandle; tag/cooldown/cost UPROPERTYs | GameplayAbility.h:859, 485+ | certain |
| FGameplayTag member | FName TagName | Core GameplayTags (FGameplayTag) | derived |
| FGameplayTagContainer member | TArray<FGameplayTag> GameplayTags | Core GameplayTags | derived |
| FGameplayEffectSpec basics | FGameplayEffectSpecHandle; spec built via MakeOutgoingGameplayEffectSpec | GameplayAbility.h:223 | derived |

### 18. Misc

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| UCharacterMovementComponent Velocity | FVector Velocity | GameFramework/CharacterMovementComponent.h:2954 | certain |
| UCharacterMovementComponent MaxWalkSpeed | float MaxWalkSpeed | CharacterMovementComponent.h:236 | certain |
| UCharacterMovementComponent GroundFriction | float GroundFriction | CharacterMovementComponent.h:226 | certain |
| UCharacterMovementComponent Acceleration | FVector Acceleration | CharacterMovementComponent.h:601 | certain |
| ACharacter ServerMove_Implementation | void ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode) | GameFramework/Character.h:294 | certain |
| FSavedMove_Character | class ENGINE_API FSavedMove_Character | CharacterMovementComponent.h:2776 | certain |
| UGameplayStatics | static Blueprint-callable helpers | Engine/Kismet/GameplayStatics.h | derived |
| UKismetSystemLibrary | static Blueprint-callable system helpers | Engine/Kismet/KismetSystemLibrary.h | derived |
| UDataTable RowStruct | TObjectPtr<UScriptStruct> RowStruct | Engine/DataTable.h:83 | certain |
| UCurveTable | class UCurveTable | Engine/CurveTable.h:39 | certain |
| UPlayerInput | class UPlayerInput | GameFramework/PlayerInput.h | certain |
| ULevelStreaming | class ULevelStreaming | Engine/LevelStreaming.h | certain |
| UWorld::UpdateLevelStreaming | void UpdateLevelStreaming() | Engine/World.h:2981 | certain |
| FTimerManager / FTimerHandle | FTimerHandle struct; FTimerManager (World.TimerManager) | Engine/TimerHandle.h:11; World.h:1593 | certain |
| FTSTicker | Core ticker (FTSTicker) | Core/Public/Ticker.h (referenced) | derived |
| FSocket header | Runtime/Sockets/Public/SocketTypes.h, Sockets.h | Runtime/Sockets/Public/ | certain |
| ISocketSubsystem header | Runtime/Sockets/Public/SocketSubsystem.h | Runtime/Sockets/Public/SocketSubsystem.h | certain |
| FInternetAddr header | Runtime/Sockets/Public/IPAddress.h | Runtime/Sockets/Public/IPAddress.h | certain |
| FEngineVersionBase members | Major(uint16), Minor(uint16), Patch(uint16), Changelist(uint32) | Core/Public/Misc/EngineVersionBase.h:28-36 | certain |
| FEngineVersion | : public FEngineVersionBase | Core/Public/Misc/EngineVersion.h:11 | certain |
| FApp::GetBuildVersion | static const TCHAR* GetBuildVersion() | Core/Public/Misc/App.h:68 | certain |
| GEngineVersion location | not found as extern in tree; version via FApp::GetBuildVersion / FEngineVersion | App.h:68; EngineVersion.h | unknown |
| FNetworkVersion location | struct CORE_API FNetworkVersion | Core/Public/Misc/NetworkVersion.h:51 | certain |
| ENGINE_VERSION_* macros | ENGINE_VERSION_STRING from ENGINE_MAJOR/MINOR/PATCH_VERSION (+ BUILT_FROM_CHANGELIST + BRANCH_NAME) | Runtime/Launch/Resources/Version.h:79-96 | certain |

### 19. Anchors (literal strings + file:line + shipping presence)

| Anchor | Literal / text | file:line | Shipping present? |
|---|---|---|---|
| ProcessEvent | UObject::ProcessEvent (ScriptCore) | CoreUObject/Private/UObject/ScriptCore.cpp:1967 | yes (no shipping strip) |
| StaticFindObject | StaticFindObject(UClass*, UObject*, const TCHAR*, bool) | CoreUObject/Public/UObject/UObjectGlobals.h:359 | yes |
| StaticLoadObject | StaticLoadObject(...) | UObjectGlobals.h:529 | yes |
| UWorld::SpawnActor | SpawnActor(...) | Engine/World.h:3423; def World.cpp | yes |
| FMemory::Malloc | FMemory::Memmove/Memzero wrappers (FPlatformMemory) | HAL/UnrealMemory.h:108-133 | yes |
| UNetDriver::InitListen | InitListen (pure virtual) | Engine/NetDriver.h:1313; IpNetDriver.h:92 | yes |
| UNetDriver::TickFlush | TickFlush(float DeltaSeconds) | NetDriver.h:1449; def NetDriver.cpp:845 | yes |
| ServerReplicateActors | int32 ServerReplicateActors(float DeltaSeconds) | NetDriver.h:1370 | yes |
| UNetConnection::SendRawBunch | SendRawBunch(FOutBunch&, bool, const FNetTraceCollector*) | NetConnection.h:1185; def NetConnection.cpp:3921 | yes |
| UActorChannel::ReplicateActor | int64 ReplicateActor() | ActorChannel.h:181 | yes |
| UWorld::NotifyAcceptingConnection | NotifyAcceptingConnection: Client refused / accept | World.cpp:5662-5680 | yes |
| UWorld::NotifyAcceptedConnection | NotifyAcceptedConnection: Name: ... | World.cpp:5685-5689 | yes |
| AGameModeBase::PreLogin | PreLogin(...) | GameModeBase.h:289 | yes |
| AGameModeBase::Login | Login(...) | GameModeBase.h:309 | yes |
| AGameModeBase::PostLogin | PostLogin(...) | GameModeBase.h:312 | yes |
| AGameModeBase::SpawnDefaultPawnFor | SpawnDefaultPawnFor(...) | GameModeBase.h:443 | yes |
| AGameModeBase::ReadyToStartMatch | ReadyToStartMatch() | GameMode.h:88 | yes |
| UAbilitySystemComponent::GiveAbility | GiveAbility(const FGameplayAbilitySpec&) | AbilitySystemComponent.h:934 | yes |
| UAbilitySystemComponent::InternalTryActivateAbility | InternalTryActivateAbility(...) | AbilitySystemComponent.h:1168 | yes |
| UEngine::GetMaxTickRate | GetMaxTickRate(...) | Engine.h:2325 | yes |
| FindConsoleVariable | FindConsoleVariable(const TCHAR*, bool) | HAL/IConsoleManager.h:904 | yes |
| FEngineVersion getters | GetMajor/GetMinor/GetPatch/GetChangelist | EngineVersionBase.h:28-69 | yes |
| UE_LOG shipping stripping | UE_LOG compiled out in UE_BUILD_SHIPPING for Verbose/VeryVerbose; Display/Warning/Error kept | Logging/LogMacros.h (shipping gating) | partial (Verbose stripped) |

### 20. Structurals (derived, 1-2 lines each)

| Fact | Value | Cite | Confidence |
|---|---|---|---|
| ProcessEvent | UObject::ProcessEvent(UFunction*, void*) dispatches UFunction on UObject; script VM entry | ScriptCore.cpp:1967 | derived |
| StaticFindObject | Finds UObject by Class/Outer/Name (exact or fuzzy); used for asset/object lookup | UObjectGlobals.h:359; cpp:439 | derived |
| SpawnActor | UWorld::SpawnActor spawns actor via FActorSpawnParameters, runs construction script, registers replication | World.h:3423 | derived |
| TickFlush | UNetDriver::TickFlush drives ServerReplicateActors + connection flush per frame | NetDriver.h:1449; cpp:845 | derived |
| SendRawBunch | UNetConnection::SendRawBunch writes a raw FOutBunch to the wire (mergeable) | NetConnection.h:1185; cpp:3921 | derived |

## 5.3 (deltas vs 5.2)

Spot-check of 5.2-equivalent headers shows key members unchanged: TArray (ArrayNum/ArrayMax/AllocatorInstance) Array.h:407-408, 805-816; UWorld (AuthorityGameMode/LevelCollections/OwningGameInstance/PersistentLevel) World.h:1338-1396; UNetDriver (ServerConnection/ClientConnections/NetDriverName) NetDriver.h:879-941. ENetDormancy, FActorSpawnParameters, FRepLayout, FNetworkObjectInfo locations unchanged.

Deltas:
- Iris: present under Runtime/Experimental/Iris in both 5.2 and 5.3; NO Plugins/Iris directory in either (Test-Path Plugins/Iris = False for 5.2 and 5.3). Iris entry points (UReplicationSystem, UObjectReplicationBridge, UNetObjectFilter, UNetBlobHandler) at same Runtime/Experimental/Iris/Core/Public/Iris/ReplicationSystem/... paths. No delta detected in entry-point set.
- All other sections 12-20: no structural member deltas observed in spot-checks; treat as same as 5.2 unless re-verified. Any 5.3-specific change not enumerated here = UNKNOWN (not diffed).

Sections completed: 12, 13, 14, 15, 16, 17, 18, 19, 20 for 5.2; 5.3 deltas (partial, spot-checked).
Sections UNKNOWN: none fully unknown; GEngineVersion (no extern symbol in tree), FTSTicker exact header (referenced not opened), FNetworkObjectList exact class file, FGameplayTag/FGameplayTagContainer exact Core headers, FTickFloat shipping granularity for individual anchors marked partial.