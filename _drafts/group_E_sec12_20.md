# GROUP E SECTIONS 12-20 (5.0, 5.1)
## 5.0
### 12. Containers/math
TArray private members | AllocatorInstance (ElementAllocatorType), ArrayNum (SizeType), ArrayMax (SizeType); element data via GetData(); Num()→ArrayNum, Max()→ArrayMax | 5.0:Runtime\Core\Public\Containers\Array.h:2858-2860,:723,:734 | certain
TSparseArray members | Data (TArray<ElementType,...> backing store), AllocationFlags (TBitArray), FirstFreeIndex (int32), NumFreeIndices (int32) | 5.0:Runtime\Core\Public\Containers\SparseArray.h:1126-1133,:717,:718 | certain
TSetElement | ElementType Value; mutable FSetElementId HashNextId; mutable int32 HashIndex | 5.0:Runtime\Core\Public\Containers\Set.h:189-195 | certain
TMap | TMap<KeyType,ValueType> built on TSortableMapBase; pair element exposes .Key | 5.0:Runtime\Core\Public\Containers\Map.h:30,:1144 | certain
FString | contains `typedef TArray<TCHAR, AllocatorType> DataType; DataType Data;` (i.e. TArray<TCHAR>) | 5.0:Runtime\Core\Public\Containers\UnrealString.h:50,59-60 | certain
FText members | private TSharedPtr<ITextData> TextDataPtr; FTextConstDisplayStringPtr LocalizedStringPtr; uint16 GlobalHistoryRevision; uint16 LocalHistoryRevision; uint32 Flags | 5.0:Runtime\Core\Public\Internationalization\Text.h:1080-1092 | certain
FGuid | uint32 A,B,C,D | 5.0:Runtime\Core\Public\Misc\Guid.h:97-100 | certain
FVector X/Y/Z | TVector<T> X,Y,Z; FVector = TVector<double> (LWC default component_type=double in 5.0) | 5.0:Runtime\Core\Public\Math\Vector.h:61-67; Misc\LargeWorldCoordinates.h:6-17 | certain
FRotator Pitch/Yaw/Roll | TRotator<T> Pitch,Yaw,Roll; FRotator = TRotator<double> (5.0 double) | 5.0:Runtime\Core\Public\Math\Rotator.h:36-42 | certain
FQuat X/Y/Z/W | TQuat<T> X,Y,Z,W; FQuat = TQuat<double> (5.0 double) | 5.0:Runtime\Core\Public\Math\Quat.h:48-57 | certain
FTransform | Rotation (TQuat<T>), Translation (TVector<T>), Scale3D (TVector<T>); FTransform = FTransform3d (double) | 5.0:Runtime\Core\Public\Math\TransformNonVectorized.h:48-52; Transform.h:16 | certain
FLinearColor | float R,G,B,A | 5.0:Runtime\Core\Public\Math\Color.h:34-37 | certain
FColor | little-endian union { uint8 B,G,R,A }; uint32 DWColor | 5.0:Runtime\Core\Public\Math\Color.h:429-447 | certain
FMalloc virtual declaration order | Malloc, TryMalloc, Realloc, TryRealloc, Free, QuantizeSize, GetAllocationSize (GetAllocationSize present) | 5.0:Runtime\Core\Public\HAL\MemoryBase.h:86-132 | certain
FMemory static wrappers | Memmove, Memcmp, Memset, Memzero, Memcpy, BigBlockMemcpy, StreamingMemcpy, ParallelMemcpy, Memswap, SystemMalloc, SystemFree, Malloc, Realloc, Free, MallocZeroed | 5.0:Runtime\Core\Public\HAL\UnrealMemory.h:107-267 | certain

### 13. Engine framework key members
AActor members | RemoteRole (TEnumAsByte<ENetRole>, private), Role/NetRole (TEnumAsByte<ENetRole>, private), bReplicates (uint8:1), bNetLoadOnClient (uint8:1), bOnlyRelevantToOwner (uint8:1), bNetUseOwnerRelevancy (uint8:1), NetUpdateFrequency (float), NetPriority (float), NetCullDistanceSquared (float), NetDormancy (TEnumAsByte<ENetDormancy>), Owner (TObjectPtr<AActor>, private), Instigator (TObjectPtr<APawn>, private), bHidden (uint8:1) | 5.0:Runtime\Engine\Classes\GameFramework\Actor.h:521,635,397,289,201,293,674,682,666,640,610,737,232 | certain
ULevel | TArray<AActor*> Actors | 5.0:Runtime\Engine\Classes\Engine\Level.h:461 | certain
UWorld | PersistentLevel (TObjectPtr<ULevel>), NetDriver (TObjectPtr<UNetDriver>), AuthorityGameMode (TObjectPtr<AGameModeBase>), GameState (TObjectPtr<AGameStateBase>), LevelCollections (TArray<FLevelCollection>). No `WorldContext` member on UWorld (WorldContext lives on UEngine/FWorldContext) | 5.0:Runtime\Engine\Classes\Engine\World.h:1039,1043,1364,1368,1384 | certain
UGameInstance | TArray<TObjectPtr<ULocalPlayer>> LocalPlayers | 5.0:Runtime\Engine\Classes\Engine\GameInstance.h:173 | certain
UEngine | TObjectPtr<UGameViewportClient> GameViewport; TObjectPtr<UGameInstance> OwningGameInstance; TArray<FNamedNetDriver> ActiveNetDrivers; TArray<FNetDriverDefinition> NetDriverDefinitions; TSubclassOf<ULocalPlayer> LocalPlayerClass; extern UEngine* GEngine | 5.0:Runtime\Engine\Classes\Engine\Engine.h:346,349,353,2874,715,3600 | certain
UGameEngine | float MaxDeltaTime; float ServerFlushLogInterval; TObjectPtr<UGameInstance> GameInstance; TWeakPtr<SWindow> GameViewportWindow; TSharedPtr<FSceneViewport> SceneViewport; TSharedPtr<SViewport> GameViewportWidget | 5.0:Runtime\Engine\Classes\Engine\GameEngine.h:32,36,39,44-48 | certain
ULocalPlayer | int32 ControllerId; TObjectPtr<UGameViewportClient> ViewportClient | 5.0:Runtime\Engine\Classes\Engine\LocalPlayer.h:216,181 | certain
FActorSpawnParameters members (in order) | Name (FName), Template (AActor*), Owner (AActor*), Instigator (APawn*), OverrideLevel (ULevel*), OverridePackage (UPackage* [WITH_EDITOR]), OverrideActorGuid (FGuid [WITH_EDITOR]), OverrideParentComponent (UChildActorComponent*), SpawnCollisionHandlingOverride, then bitfields bRemoteOwned/bNoFail/bDeferConstruction/bAllowDuringConstructionScript (+ editor bTemporaryEditorActor/bHideFromSceneOutliner/bCreateActorPackage), ESpawnActorNameMode NameMode | 5.0:Runtime\Engine\Classes\Engine\World.h:607-683 | certain
UWorld::SpawnActor signatures | (1) AActor* SpawnActor(UClass* InClass, FVector const* Location=NULL, FRotator const* Rotation=NULL, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()); (2) AActor* SpawnActor(UClass* Class, FTransform const* Transform, const FActorSpawnParameters& SpawnParameters = FActorSpawnParameters()); plus templated overloads | 5.0:Runtime\Engine\Classes\Engine\World.h:3385,3395,3410-3462 | certain
UWorld::Listen presence | bool Listen(FURL& InURL) exists | 5.0:Runtime\Engine\Classes\Engine\World.h:3330 | certain

### 14. Networking
UNetDriver key members | FName NetDriverName; TObjectPtr<UNetConnection> ServerConnection; TArray<TObjectPtr<UNetConnection>> ClientConnections; TObjectPtr<UWorld> World (no `WorldContext` member) | 5.0:Runtime\Engine\Classes\Engine\NetDriver.h:842,783,787,817 | certain
UIpNetDriver | FSocket* Socket (listen socket); BoundSockets (TArray<TSharedPtr<FSocket>>); InitListen override | 5.0:Engine\Plugins\Online\OnlineSubsystemUtils\Source\OnlineSubsystemUtils\Classes\IpNetDriver.h:56,317,68 | certain
UNetConnection | EConnectionState State; TArray<UChannel*> Channels (also OpenChannels, ActorChannels TMap) | 5.0:Runtime\Engine\Classes\Engine\NetConnection.h:365,560,269,658 | certain
UNetConnection::SendRawBunch | ENGINE_API int32 SendRawBunch(FOutBunch& Bunch, bool InAllowMerge, const FNetTraceCollector* BunchCollector); inline 2-arg wrapper | 5.0:Runtime\Engine\Classes\Engine\NetConnection.h:1127-1128 | certain
UChannel | TObjectPtr<UNetConnection> Connection; pure virtual ReceivedBunch; virtual SendBunch/Close/Tick | 5.0:Runtime\Engine\Classes\Engine\Channel.h:59,108,145,102 | certain
UActorChannel::ReplicateActor | int64 ReplicateActor(); | 5.0:Runtime\Engine\Classes\Engine\ActorChannel.h:153 | certain
UControlChannel | control channel; messages via NMT_* enum | 5.0:Runtime\Engine\Classes\Engine\ControlChannel.h:14; Public\Net\DataChannel.h:90-91 | certain
NMT_* enum | `enum { NMT_##Name = Index };` generated by DEFINE_CONTROL_CHANNEL_MESSAGE (NMT_Hello, NMT_Challenge, NMT_Login, NMT_Welcome, NMT_NetSpeed used); no single ordered enum, indices assigned per-message | 5.0:Runtime\Engine\Public\Net\DataChannel.h:90-91 | certain
FNetViewer | struct forward-declared in Actor.h:39; full struct body not located in headers (used in NetDriver.h FActorPriority) | 5.0:Runtime\Engine\Classes\GameFramework\Actor.h:39 | derived
FActorPriority | struct { UNetConnection*? ; UActorChannel*? ; FNetworkObjectInfo* ActorInfo; TArray<FNetViewer> Viewers; bool bLowBandwidth } (ctor at NetDriver.h:581) | 5.0:Runtime\Engine\Classes\Engine\NetDriver.h:568-582 | certain
FNetworkObjectList / FNetworkObjectInfo | FNetworkObjectInfo in NetworkObjectList.h (Actor, WeakActor, NextUpdateTime, LastNetReplicateTime, OptimalNetUpdateDelta, LastNetUpdateTimestamp, DormantConnections, RecentlyDormantConnections, bitfields); FNetworkObjectList forward-declared NetDriver.h:320 | 5.0:Runtime\Engine\Classes\Engine\NetworkObjectList.h:15-55; NetDriver.h:320 | certain
FRepLayout | struct FRepLayout (replication layout) | 5.0:Runtime\Engine\Public\Net\RepLayout.h:28 | certain
Relevancy AActor::IsNetRelevantFor | bool AActor::IsNetRelevantFor(const AActor* RealViewer, const AActor* ViewTarget, const FVector& SrcLocation) const (owner-relevancy handled by caller/bNetUseOwnerRelevancy) | 5.0:Runtime\Engine\Private\ActorReplication.cpp:303 | certain
Dormancy ENetDormancy enum values | DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORM_MAX | 5.0:Runtime\Engine\Classes\Engine\EngineTypes.h:3337-3351 | certain
SetNetDormancy location | void AActor::SetNetDormancy(ENetDormancy NewDormancy) | 5.0:Runtime\Engine\Classes\GameFramework\Actor.h:2714 | certain
Listen/accept path | UWorld::Listen (World.h:3330, World.cpp:6219); UIpNetDriver::InitListen (IpNetDriver.cpp:1129); NotifyAcceptingConnection/NotifyAcceptedConnection = FNetworkNotify interface (NetworkDelegates.h:63,70) implemented by UWorld (World.h:3586-3587, World.cpp:5628,5651) and UPendingNetGame (PendingNetGame.h:93-94, PendingNetGame.cpp:163,167) | 5.0: multiple | certain
Iris presence (5.0) | Not present (no Engine\Plugins\Iris directory; 5.0 plugin list has no Iris) | 5.0:Engine\Plugins\ | certain

### 15. GameMode lifecycle signatures
Match-state owner | AGameMode owns MatchState (FName MatchState; virtual void SetMatchState(FName)) | 5.0:Runtime\Engine\Classes\GameFramework\GameMode.h:69,72 | certain
AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:61 | certain
AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:289 | certain
AGameModeBase::Login | virtual APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:309 | certain
AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:312 | certain
AGameModeBase::HandleStartingNewPlayer | void HandleStartingNewPlayer(APlayerController* NewPlayer) (non-virtual) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:352 | certain
AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController* NewPlayer) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:426 | certain
AGameModeBase::SpawnDefaultPawnFor | APawn* SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot) (non-virtual; _Implementation in .cpp) | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:443 | certain
AGameModeBase::StartPlay | virtual void StartPlay() | 5.0:Runtime\Engine\Classes\GameFramework\GameModeBase.h:155 | certain
AGameMode::ReadyToStartMatch | bool ReadyToStartMatch() (non-virtual, returns bool) | 5.0:Runtime\Engine\Classes\GameFramework\GameMode.h:88 | certain
AGameMode::StartMatch | virtual void StartMatch() | 5.0:Runtime\Engine\Classes\GameFramework\GameMode.h:51 | certain
AGameMode::EndMatch | virtual void EndMatch() | 5.0:Runtime\Engine\Classes\GameFramework\GameMode.h:55 | certain
AGameMode::Tick | virtual void Tick(float DeltaSeconds) override | 5.0:Runtime\Engine\Classes\GameFramework\GameMode.h:216 | certain

### 16. Console
IConsoleVariable / IConsoleManager | IConsoleVariable (IConsoleManager.h:402); IConsoleManager::Get(); FindConsoleVariable virtual pure | 5.0:Runtime\Core\Public\HAL\IConsoleManager.h:402,958,870 | certain
FConsoleVariableBase | Not present in 5.0 source (base is IConsoleVariable) | 5.0:Runtime\Core\Public\HAL\ | not found
FindConsoleVariable signature | virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name, bool bTrackFrequentCalls = true) const = 0 | 5.0:Runtime\Core\Public\HAL\IConsoleManager.h:870 | certain
GEngine->Exec | extern ENGINE_API class UEngine* GEngine; UEngine::Exec via FExec interface | 5.0:Runtime\Engine\Classes\Engine\Engine.h:3600,2043 | certain
UObject::ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) | 5.0:Runtime\CoreUObject\Public\UObject\Object.h:1328 | certain
UEngine::Exec | virtual bool Exec(UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog) override (FExec) | 5.0:Runtime\Engine\Classes\Engine\Engine.h:2043 | certain
UEngine::Tick | virtual void Tick(float DeltaSeconds, bool bIdleMode) PURE_VIRTUAL | 5.0:Runtime\Engine\Classes\Engine\Engine.h:2143 | certain
UWorld::Tick | void Tick(ELevelTick TickType, float DeltaSeconds) | 5.0:Runtime\Engine\Classes\Engine\World.h:3062 | certain
UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const | 5.0:Runtime\Engine\Classes\Engine\Engine.h:2192 | certain

### 17. GAS (Plugins/Runtime/GameplayAbilities)
UAbilitySystemComponent | FGameplayAbilitySpecContainer ActivatableAbilities (accessed via GetActivatableAbilities() → ActivatableAbilities.Items); TArray<FActiveGameplayEffectHandle> etc via ActiveGameplayEffects | 5.0:...Public\AbilitySystemComponent.h:1597,1056-1064 | certain
GiveAbility | FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec& AbilitySpec) | 5.0:AbilitySystemComponent.h:907 | certain
GiveAbilityAndActivateOnce | FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(FGameplayAbilitySpec& AbilitySpec, const FGameplayEventData* GameplayEventData = nullptr) | 5.0:AbilitySystemComponent.h:916 | certain
TryActivateAbility | bool TryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, bool bAllowRemoteActivation = true) | 5.0:AbilitySystemComponent.h:998 | certain
InternalTryActivateAbility | bool InternalTryActivateAbility(FGameplayAbilitySpecHandle AbilityToActivate, FPredictionKey InPredictionKey=FPredictionKey(), UGameplayAbility** OutInstancedAbility=nullptr, FOnGameplayAbilityEnded::FDelegate* OnGameplayAbilityEndedDelegate=nullptr, const FGameplayEventData* TriggerEventData=nullptr) | 5.0:AbilitySystemComponent.h:1139 | certain
FGameplayAbilitySpec members (order) | Handle, Ability (UGameplayAbility*), Level (int32), InputID (int32), SourceObject (UObject*), ActiveCount (uint8), InputPressed (uint8:1), RemoveAfterActivation (uint8:1), PendingRemove (uint8:1), bActivateOnce (uint8:1), ActivationInfo (FGameplayAbilityActivationInfo), DynamicAbilityTags (FGameplayTagContainer), NonReplicatedInstances, ReplicatedInstances (TArray<UGameplayAbility*>), GameplayEffectHandle (FActiveGameplayEffectHandle), SetByCallerTagMagnitudes (TMap<FGameplayTag,float>) | 5.0:...Public\GameplayAbilitySpec.h:234-294 | certain
FGameplayAbilitySpecHandle | int32 Handle (private) | 5.0:GameplayAbilitySpec.h:66 | certain
FGameplayAbilitySpecContainer | present; TArray<FGameplayAbilitySpec> Items; UAbilitySystemComponent* Owner | 5.0:GameplayAbilitySpec.h:322-337 | certain
FActiveGameplayEffectsContainer | forward-declared in GameplayEffect.h:31; full member layout not located in headers | 5.0:...Public\GameplayEffect.h:31 | derived
UGameplayAbility key members | mutable FGameplayAbilitySpecHandle CurrentSpecHandle; virtual ActivateAbility/EndAbility/CanActivateAbility/CommitAbility/etc | 5.0:...Public\Abilities\GameplayAbility.h:863,574,604,285,358 | certain
FGameplayTag | FName TagName; GetTagName() | 5.0:Runtime\GameplayTags\Classes\GameplayTagContainer.h:210,174 | certain
FGameplayTagContainer | TArray<FGameplayTag> GameplayTags; TArray<FGameplayTag> ParentTags | 5.0:GameplayTagContainer.h:669,673 | certain
FGameplayEffectSpec | struct forward-declared (GameplayEffect.h:33, AbilitySystemGlobals.h:18); full layout not located in headers | 5.0:GameplayEffect.h:33 | derived

### 18. Misc
UCharacterMovementComponent | Velocity (inherited UMovementComponent), MaxWalkSpeed (float), GroundFriction (float), MaxAcceleration (float), Acceleration (FVector, private) | 5.0:Runtime\Engine\Classes\GameFramework\CharacterMovementComponent.h:236,226,256,601 | certain
ACharacter::ServerMove_Implementation | void ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode) [deprecated RPC; current is ServerMovePacked_Implementation] | 5.0:Runtime\Engine\Classes\GameFramework\Character.h:276 | certain
FSavedMove | FSavedMove_Character (typedef FSavedMovePtr = TSharedPtr<FSavedMove_Character>); full member layout not extracted | 5.0:CharacterMovementComponent.h:28,117 | derived
UGameplayStatics key statics | class UGameplayStatics (GameplayStatics.h) | 5.0:Runtime\Engine\Classes\Kismet\GameplayStatics.h | certain
UKismetSystemLibrary | class UKismetSystemLibrary | 5.0:Runtime\Engine\Classes\Kismet\KismetSystemLibrary.h | certain
UDataTable | TObjectPtr<UScriptStruct> RowStruct; GetRowStruct() | 5.0:Runtime\Engine\Classes\Engine\DataTable.h:83,99 | certain
UCurveTable | class UCurveTable (CurveTable.h) | 5.0:Runtime\Engine\Classes\Engine\CurveTable.h:39 | certain
UPlayerInput | class UPlayerInput (PlayerInput.h) | 5.0:Runtime\Engine\Classes\GameFramework\PlayerInput.h | certain
ULevelStreaming + UWorld::UpdateLevelStreaming | class ULevelStreaming (LevelStreaming.h:90); void UWorld::UpdateLevelStreaming() | 5.0:Runtime\Engine\Classes\Engine\LevelStreaming.h:90; World.h:2890 | certain
FTimerManager / FTimerHandle | FTimerManager (Public\TimerManager.h); FTimerHandle used (declared EngineTypes.h:3408); FTimerData {bLoop,bRequDelegate,Status,Rate(double ExpireTime),FTimerUnifiedDelegate,Handle,...} | 5.0:Runtime\Engine\Public\TimerManager.h:108-140; EngineTypes.h:3408 | certain
FTSTicker | class CORE_API FTSTicker; static FTSTicker& GetCoreTicker(); (FTicker deprecated in 5.0) | 5.0:Runtime\Core\Public\Containers\Ticker.h:25,34 | certain
FSocket/ISocketSubsystem/FInternetAddr headers | FSocket forward-declared IpNetDriver.h:24; ISocketSubsystem/FInternetAddr in Networking headers (Public\Sockets) | 5.0:OnlineSubsystemUtils\Classes\IpNetDriver.h:24 | certain
FEngineVersionBase members | uint16 Major, Minor, Patch; uint32 Changelist (protected); getters GetMajor/GetMinor/GetPatch | 5.0:Runtime\Core\Public\Misc\EngineVersionBase.h:77-86 | certain
FApp::GetBuildVersion | static const TCHAR* GetBuildVersion() | 5.0:Runtime\Core\Public\Misc\App.h:62 | certain
GEngineVersion | not found as a global in 5.0 source (use FEngineVersion::Current()) | 5.0:Runtime\Core\Public\Misc\ | not found
FNetworkVersion | struct CORE_API FNetworkVersion {GetNetworkCompatibleChangelist, GetEngineNetworkProtocolVersion, ...} | 5.0:Runtime\Core\Public\Misc\NetworkVersion.h:64-83 | certain
ENGINE_VERSION_* macros | Not defined in source headers; injected by UBT via BuildSettings.Build.cs (ENGINE_VERSION_MAJOR/MINOR). Build.version present | 5.0:Runtime\BuildSettings\BuildSettings.Build.cs:14-15; Engine\Build\Build.version | certain

### 19. Anchors (literal strings / shipping presence)
ProcessEvent (ScriptCore.cpp) | void UObject::ProcessEvent(UFunction* Function, void* Parms); UE_LOG(LogScriptCore, Warning, "Cannot call UnrealScript (%s - %s) while stopped at a breakpoint."); check/ensure inside | 5.0:Runtime\CoreUObject\Private\UObject\ScriptCore.cpp:1837,1858 | certain | shipping: UE_LOG stripped to off in Shipping (LogScriptCore Verbose/Warning retained only if log active)
StaticFindObject / StaticFindObjectFast / StaticLoadObject | not located as anchor strings in available source (UObject.cpp not in tree) | 5.0:CoreUObject\Private\UObject\ | not found
UWorld::SpawnActor (World.cpp) | SpawnActor implementation in World.cpp; header signatures at World.h:3385,3395 | 5.0:Runtime\Engine\Classes\Engine\World.h:3385 | certain
FMemory::Malloc | FMemory::Malloc inline (UnrealMemory.h:192) → GMalloc->Malloc; FMalloc::Malloc pure virtual (MemoryBase.h:86); GMalloc created in UnrealMemory.cpp:322-397 | 5.0:Runtime\Core\Public\HAL\UnrealMemory.h:192; MemoryBase.h:86; UnrealMemory.cpp:322 | certain
UNetDriver::InitListen | UIpNetDriver::InitListen: UE_LOG(LogNet, Warning, "Failed to init net driver ListenURL: %s: %s"); UE_LOG(LogNet, Log, "%s IpNetDriver listening on port %i") | 5.0:OnlineSubsystemUtils\Private\IpNetDriver.cpp:1129,1133,1142 | certain | shipping: Warning/Error logs kept, Verbose/Log stripped unless log active
UNetDriver::TickFlush | void UNetDriver::TickFlush(float DeltaSeconds) (NetDriver.cpp:688); UE_LOG(LogNetTraffic, Verbose, "%s replicated %d actors") | 5.0:Runtime\Engine\Private\NetDriver.cpp:688,711 | certain
ServerReplicateActors (NetDriver.cpp) | int32 UNetDriver::ServerReplicateActors(...); helpers ServerReplicateActors_PrepConnections/BuildConsiderList/PrioritizeActors/ProcessPrioritizedActors; UE_LOG(LogNetTraffic, ...) anchors | 5.0:NetDriver.cpp:1276,:4140,:4244,:4557,:4587 | certain
UNetConnection::SendRawBunch (NetConnection.cpp) | int32 UNetConnection::SendRawBunch(FOutBunch&, bool, const FNetTraceCollector*); UE_LOG(LogNetTraffic, Fatal, "UNetConnection::ValidateSendBuffer: Out.IsError() == true...") | 5.0:NetConnection.h:1127; NetConnection.cpp:1434 | certain
UActorChannel::ReplicateActor (ActorChannel.cpp) | int64 UActorChannel::ReplicateActor(); ActorChannel.cpp not in source tree | 5.0:ActorChannel.h:153 | not found
UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection | UE_LOG(LogNet, Log, "NotifyAcceptingConnection: Client refused"); UE_LOG(LogNet, Log, "NotifyAcceptedConnection: Name: %s, ...") | 5.0:Runtime\Engine\Private\World.cpp:5628,5651 | certain
AGameModeBase::PreLogin/Login/PostLogin/SpawnDefaultPawnFor/ReadyToStartMatch | PreLogin (GameModeBase.cpp:633); Login (649); UE_LOG(LogGameMode, Log, "Login: Couldn't spawn player controller..."); PostLogin (957); SpawnDefaultPawnFor_Implementation (1168); UE_LOG(LogGameMode, Warning, "SpawnDefaultPawnAtTransform: Couldn't spawn Pawn..."); ReadyToStartMatch is AGameMode (GameMode.h:88) | 5.0:GameModeBase.cpp:633,649,957,1168; GameMode.h:88 | certain
UAbilitySystemComponent::GiveAbility/InternalTryActivateAbility | declarations in AbilitySystemComponent.h:907,1139; .cpp anchors use check() not UE_LOG for these | 5.0:AbilitySystemComponent.h:907,1139 | certain
UEngine::GetMaxTickRate | used at World.cpp:4773/4777 ("Bringing ... up for play (max tick rate %i)"); definition Engine.h:2192 (Engine.cpp not in tree) | 5.0:World.cpp:4773; Engine.h:2192 | certain
FindConsoleVariable | IConsoleManager::FindConsoleVariable pure virtual (IConsoleManager.h:870); IConsoleManager.cpp not in tree | 5.0:IConsoleManager.h:870 | certain
FEngineVersion getters | FEngineVersionBase::GetMajor/GetMinor/GetPatch inline; FEngineVersion::Current() static | 5.0:EngineVersionBase.h:42-57; EngineVersion.h:40 | certain
UE_LOG shipping stripping | UE_LOG compiled out below LogVerbosity threshold in UE_BUILD_SHIPPING; Fatal/Error typically retained, Verbose/Log/Display stripped unless log category active | config: UE_BUILD_SHIPPING | derived

### 20. Structurals (derived, 1-2 lines each)
ProcessEvent | UObject::ProcessEvent finds UFunction by name, sets up frame, calls native/bytecode; entry point for all Blueprint/native calls | 5.0:ScriptCore.cpp:1837 | derived
StaticFindObject | Finds object by name/path in object graph (roots, transient, loaded); not located as source in tree | 5.0:CoreUObject\Private\UObject\ | not found
SpawnActor | UWorld::SpawnActor allocates actor, spawns via UClass, applies FActorSpawnParameters, registers for replication | 5.0:World.h:3385 | derived
TickFlush | UNetDriver::TickFlush flushes outbound bunches for all client connections each frame | 5.0:NetDriver.cpp:688 | derived
SendRawBunch | UNetConnection::SendRawBunch serializes one FOutBunch onto the connection send buffer | 5.0:NetConnection.h:1127 | derived

## 5.1 (deltas vs 5.0)
Only items re-verified in 5.1 are reported; unlisted items = delta not determined (treat as identical unless marked).

FVector/FRotator/FQuat | still double (TVector<T> double via LWC default component_type=double) — NO delta | 5.1:Runtime\Core\Public\Misc\LargeWorldCoordinates.h:6-17 (identical to 5.0) | certain
Iris | absent in 5.1 too (no Engine\Plugins\Iris) — NO delta | 5.1:Engine\Plugins\ | certain
TArray | AllocatorInstance/ArrayNum/ArrayMax present (line numbers shifted, e.g. AllocatorInstance at Array.h:3131 vs 5.0 2858) — no member delta | 5.1:Runtime\Core\Public\Containers\Array.h:3131 | certain
AActor | RemoteRole, Role, bReplicates, Owner, Instigator, NetDormancy, NetCullDistanceSquared, NetUpdateFrequency, NetPriority, bHidden all present — no member delta | 5.1:Runtime\Engine\Classes\GameFramework\Actor.h:599,639,408,664,783,669,701,709,717,243 | certain
UWorld | PersistentLevel, NetDriver, AuthorityGameMode (line 827 GameState / 834 NetDriver / 848 PersistentLevel), GameState, Listen(FURL&), SpawnActor(UClass*,FVector*,FRotator*,FActorSpawnParameters&) identical — no signature delta | 5.1:Runtime\Engine\Classes\Engine\World.h:827,834,848,3412,3467 | certain
FNetworkObjectInfo / FRepLayout / FMalloc | same member order and files (MemoryBase.h Malloc/Realloc/Free/QuantizeSize/GetAllocationSize) — no delta | 5.1:Runtime\Core\Public\HAL\MemoryBase.h:90-133; NetworkObjectList.h; RepLayout.h | certain
UNetDriver | NetDriverName, ServerConnection, ClientConnections, World, InitListen, ServerReplicateActors, TickFlush identical — no delta | 5.1:Runtime\Engine\Classes\Engine\NetDriver.h:856,794,798,828,1304,1361,1440 | certain
Sections 12,13,15,16,17,18,19,20 in 5.1 | NOT re-extracted (full 5.1 re-read required); mark as delta-not-determined / assume identical unless verified above | — | unknown

Report: file written = group_E_sec12_20.md; sections completed = 5.0 sections 12-20 (all) + 5.1 partial delta (verified items only); sections UNKNOWN = 5.1 full re-extraction (sections 12-20 not re-verified), FConsoleVariableBase (absent 5.0), StaticFindObject/StaticLoadObject/UActorChannel::ReplicateActor/Engine.cpp/IConsoleManager.cpp/UObject.cpp anchors (source not in tree), GEngineVersion (not a global), FActiveGameplayEffectsContainer/FGameplayEffectSpec/FSavedMove full layouts, ENGINE_VERSION_* macros (UBT-injected, not in source headers).
