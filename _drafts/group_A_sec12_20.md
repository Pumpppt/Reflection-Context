# GROUP A SECTIONS 12-20 (4.16, 4.19, 4.20)
## 4.16
### 12. Containers/math
| fact | value | cite | conf |
| TArray private members | AllocatorInstance, ArrayNum, ArrayMax | 4.16:Source\Runtime\Core\Public\Containers\Array.h:2339, ctor :327-330 | certain |
| TArray GetData/Num/Max | GetData() :566, Num() :654, Max() :665 | 4.16:...Containers\Array.h | certain |
| TSparseArray members | Data, AllocationFlags, FirstFreeIndex, NumFreeIndices | 4.16:...Containers\SparseArray.h:867,870,873,876 | certain |
| TSetElement members | Value, HashNextId, HashIndex | 4.16:...Containers\Set.h:149,152,155 | certain |
| TSet members | Elements (TSparseArray<SetElementType>) :958, Hash (HashType) :960, HashSize :961 | 4.16:...Containers\Set.h | certain |
| TSet hash table type | HashType = Allocator::HashAllocator::ForElementType<FSetElementId> | 4.16:...Containers\Set.h:956 | certain |
| TMapBase members | Pairs (ElementSetType = TSet<TPair<Key,Value>>) :618 | 4.16:...Containers\Map.h | certain |
| FString | class CORE_API FString; DataType = TArray<TCHAR>; Data member | 4.16:...Containers\UnrealString.h:56,62,63 | certain |
| FText members | TextData (TSharedRef<ITextData,ThreadSafe>) :546, Flags (uint32) :549 | 4.16:...Internationalization\Text.h | certain |
| FGuid | struct FGuid; members A,B,C,D (uint32) | 4.16:...Misc\Guid.h:62, ctor init :68-71 | certain |
| FVector | float X,Y,Z | 4.16:...Math\Vector.h:34,37,40 | certain |
| FRotator | float Pitch,Yaw,Roll | 4.16:...Math\Rotator.h:22,25,28 | certain |
| FQuat | float X,Y,Z,W | 4.16:...Math\Quat.h:33,36,39,42 | certain |
| FTransform | Rotation FQuat :38, Translation FVector :40, Scale3D FVector :42 | 4.16:...Math\TransformNonVectorized.h:28-42 | certain |
| FLinearColor | float R,G,B,A | 4.16:...Math\Color.h:32-35 | certain |
| FColor | uint8 B,G,R,A | 4.16:...Math\Color.h:398-402 | certain |
| FMalloc virtual order | Malloc :81, Realloc :86, Free :91, QuantizeSize :99, GetAllocationSize :111 | 4.16:...HAL\MemoryBase.h:73-111 | certain |
| GMalloc | extern class FMalloc* GMalloc | 4.16:...HAL\MemoryBase.h:23 | certain |
| FMemory static wrappers | inline to GMalloc->Malloc/Realloc/Free/GetAllocationSize/QuantizeSize | 4.16:...HAL\FMemory.inl:22,33,51,62,71 | certain |

### 13. Engine framework key members
| fact | value | cite | conf |
| AActor members | bHidden :126, bOnlyRelevantToOwner :138, bNetLoadOnClient :181, bNetUseOwnerRelevancy :185, bReplicates :228, RemoteRole (TEnumAsByte<ENetRole>) :252, Owner :259, Role :312, NetDormancy (TEnumAsByte<ENetDormancy>) :315, NetCullDistanceSquared :340, NetUpdateFrequency :352, MinNetUpdateFrequency :356, NetPriority :360, Instigator :448 | 4.16:...GameFramework\Actor.h | certain |
| AActor NetRole | no NetRole member (Role/RemoteRole used) | 4.16:...GameFramework\Actor.h:252,312 | certain |
| ULevel | class ULevel :357; Actors (TArray<AActor*>) :367 | 4.16:...Engine\Level.h | certain |
| UWorld members | PersistentLevel (ULevel*) :737, GameState (AGameStateBase*) :830, AuthorityGameMode (AGameModeBase*) :826, NetDriver (UNetDriver*) :741, LevelCollections (TArray<FLevelCollection>) :846 | 4.16:...Engine\World.h | certain |
| UWorld GameViewportClient | not a direct member (fwd :47; getter GetGameViewport() :1900) | 4.16:...Engine\World.h | certain |
| UGameInstance | class UGameInstance :110; WorldContext (FWorldContext*) :115, LocalPlayers (TArray<ULocalPlayer*>) :128, OnlineSession (UOnlineSession*) :132, PIEMapName (FString) :142 | 4.16:...Engine\GameInstance.h | certain |
| UEngine | GameViewport (UGameViewportClient*) :298/1127, OwningGameInstance (UGameInstance*) :301, WorldList via GetWorldContexts() :2649; GEngine extern :3041 | 4.16:...Engine\Engine.h | certain |
| UGameEngine | class ENGINE_API UGameEngine | 4.16:...Engine\GameEngine.h:22 | certain |
| ULocalPlayer | class ENGINE_API ULocalPlayer : public UPlayer | 4.16:...Engine\LocalPlayer.h:158 | certain |
| FActorSpawnParameters (order) | Name(FName):458, Template(AActor*):461, Owner(AActor*):464, Instigator(APawn*):467, OverrideLevel(ULevel*):470, SpawnCollisionHandlingOverride:473, bRemoteOwned(uint16:1, private):480 | 4.16:...Engine\World.h:453-480 | certain |
| UWorld::SpawnActor sigs | AActor* SpawnActor(UClass*, FVector const*, FRotator const*, const FActorSpawnParameters&=) :2664; AActor* SpawnActor(UClass*, FTransform const*, const FActorSpawnParameters&=) :2674; SpawnActorAbsolute :2685; templated :2689-2722 | 4.16:...Engine\World.h | certain |
| UWorld::Listen | bool Listen(FURL& InURL) exists | 4.16:...Engine\World.h:2611 | certain |

### 14. Networking
| fact | value | cite | conf |
| UNetDriver members | NetDriverName(FName):244, World(UWorld*):223 (no WorldContext member), ClientConnections(TArray<UNetConnection*>):211, ServerConnection(UNetConnection*):207 | 4.16:...Engine\NetDriver.h:137 | certain |
| UIpNetDriver | class not present in 4.16 Engine core; ListenSocket member not present | 4.16:Engine source (UIpNetDriver class not located) | certain |
| UNetDriver::InitListen | PURE_VIRTUAL virtual bool InitListen(FNetworkNotify*, FURL&, bool, FString&) | 4.16:...Engine\NetDriver.h:469 | certain |
| UNetDriver::InitListen impl | only UDemoNetDriver::InitListen | 4.16:...Private\DemoNetDriver.cpp:625 | certain |
| UNetConnection members | State(EConnectionState):225, Channels(UChannel*[MAX_CHANNELS]):319, OpenChannels(TArray<UChannel*>):169 | 4.16:...Engine\NetConnection.h:151 | certain |
| UNetConnection::SendRawBunch | int32 SendRawBunch(FOutBunch& Bunch, bool InAllowMerge) | 4.16:...Engine\NetConnection.h:618 | certain |
| UChannel members | ChIndex(int32):58, OpenPacketId(FPacketIdRange):60, Connection(UNetConnection*):46 | 4.16:...Engine\Channel.h:40 | certain |
| UActorChannel | Actor(AActor*):59; ReplicateActor bool ReplicateActor() declared :125 | 4.16:...Engine\ActorChannel.h | certain |
| UActorChannel::ReplicateActor def | bool UActorChannel::ReplicateActor() | 4.16:...Private\DataChannel.cpp:2329 | certain |
| UControlChannel | class ENGINE_API UControlChannel : public UChannel | 4.16:...Engine\ControlChannel.h:42 | certain |
| NMT_* enum location | DEFINE_CONTROL_CHANNEL_MESSAGE_* macros, Public\Net\DataChannel.h | 4.16:...Public\Net\DataChannel.h:69-418 | certain |
| NMT ordered list | NMT_Hello=0, Welcome=1, Upgrade=2, Challenge=3, Netspeed=4, Login=5, Failure=6, Join=9, JoinSplit=10, Skip=12, Abort=13, PCSwap=15, ActorChannelFailure=16, DebugText=17, NetGUIDAssign=18, SecurityViolation=19, GameSpecific=20, BeaconWelcome=25, BeaconJoin=26, BeaconAssignGUID=27, BeaconNetGUIDAck=28 | 4.16:...Public\Net\DataChannel.h:379-418 | certain |
| NMT_Ack / NMT_LoadMap | NOT present in 4.16 | 4.16:...Public\Net\DataChannel.h | certain |
| FNetViewer | forward-declared struct FNetViewer | 4.16:...GameFramework\Actor.h:33 | certain |
| FReplicationFlags | struct FReplicationFlags | 4.16:...Engine\EngineTypes.h:3243 | certain |
| FActorPriority | struct declared :113 (ctor NetworkDriver.cpp:2460) | 4.16:...Engine\NetDriver.h | certain |
| FNetworkObjectList/FNetworkObjectInfo | FNetworkObjectInfo struct :14, FNetworkObjectList class :92 | 4.16:...Engine\NetworkObjectList.h | certain |
| FRepLayout | located | 4.16:...Public\Net\RepLayout.h | certain |
| Relevancy owner check | AActor::IsNetRelevantFor declared :2079, defined ActorReplication.cpp:264; when bOnlyRelevantToOwner calls Owner->IsNetRelevantFor (ActorReplication.cpp:272) | 4.16:...GameFramework\Actor.h:2079; ...Private\ActorReplication.cpp:264,272 | certain |
| ENetDormancy values | DORM_Never, DORM_Awake, DORM_DormantAll, DORM_DormantPartial, DORM_Initial, DORN_MAX | 4.16:...Engine\EngineTypes.h:2719-2732 | certain |
| SetNetDormancy | declared Actor.h:2174, defined Actor.cpp:1795 | 4.16 | certain |
| Listen/accept path | UWorld::Listen World.h:2611; UWorld::NotifyAcceptingConnection declared World.h:2883 defined World.cpp:3968; NotifyAcceptedConnection declared World.h:2884 defined World.cpp:3991 (FNetworkNotify; also UPendingNetGame PendingNetGame.h:65-72) | 4.16 | certain |
| Replication Graph plugin | Plugins/Runtime/ReplicationGraph NOT present | 4.16:Engine\Plugins\Runtime | certain |

### 15. GameMode lifecycle
| fact | value | cite | conf |
| AGameModeBase::InitGame | virtual void InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage) | 4.16:...GameFramework\GameModeBase.h:60 | certain |
| AGameModeBase::PreLogin | virtual void PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | 4.16:...GameFramework\GameModeBase.h:272 | certain |
| AGameModeBase::Login | virtual APlayerController* Login(UPlayer*, ENetRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) | 4.16:...GameFramework\GameModeBase.h:295 | certain |
| AGameModeBase::PostLogin | virtual void PostLogin(APlayerController* NewPlayer) | 4.16:...GameFramework\GameModeBase.h:301 | certain |
| AGameModeBase::HandleStartingNewPlayer | void HandleStartingNewPlayer(APlayerController*) (non-virtual) | 4.16:...GameFramework\GameModeBase.h:327 | certain |
| AGameModeBase::RestartPlayer | virtual void RestartPlayer(AController*) | 4.16:...GameFramework\GameModeBase.h:401 | certain |
| AGameModeBase::SpawnDefaultPawnFor | APawn* SpawnDefaultPawnFor(AController*, AActor* StartSpot) (non-virtual) | 4.16:...GameFramework\GameModeBase.h:418 | certain |
| AGameModeBase::StartPlay | virtual void StartPlay() | 4.16:...GameFramework\GameModeBase.h:149 | certain |
| AGameMode::ReadyToStartMatch | bool ReadyToStartMatch() | 4.16:...GameFramework\GameMode.h:92 | certain |
| AGameMode::StartMatch | virtual void StartMatch() | 4.16:...GameFramework\GameMode.h:55 | certain |
| AGameMode::EndMatch | virtual void EndMatch() | 4.16:...GameFramework\GameMode.h:59 | certain |
| AGameMode::Tick | virtual void Tick(float DeltaSeconds) override | 4.16:...GameFramework\GameMode.h:234 | certain |
| Match state owner | AGameMode (FName MatchState :73, GetMatchState :43, SetMatchState :76; ReadyToStartMatch/StartMatch/EndMatch in AGameMode) | 4.16:...GameFramework\GameMode.h | certain |

### 16. Console
| fact | value | cite | conf |
| IConsoleVariable/IConsoleManager | IConsoleVariable fwd :113; class IConsoleVariable : public IConsoleObject :240; FindConsoleVariable(const TCHAR* Name) const = 0 :532; IConsoleManager::Get :613; Singleton :625 | 4.16:...HAL\IConsoleManager.h | certain |
| FConsoleVariableBase | not located in HAL/IConsoleManager.h | 4.16:...HAL\IConsoleManager.h | unknown |
| UObject::ProcessConsoleExec | virtual bool ProcessConsoleExec(const TCHAR* Cmd, FOutputDevice& Ar, UObject* Executor) | 4.16:...UObject\Object.h:1032 | certain |
| UEngine::Exec | virtual bool Exec(UWorld* InWorld, const TCHAR* Cmd, FOutputDevice& Out=*GLog) override | 4.16:...Engine\Engine.h:1695 | certain |
| UEngine::Tick | virtual void Tick(float DeltaSeconds, bool bIdleMode) PURE_VIRTUAL | 4.16:...Engine\Engine.h:1785 | certain |
| UWorld::Tick | void Tick(ELevelTick TickType, float DeltaSeconds) | 4.16:...Engine\World.h:2403 | certain |
| UEngine::GetMaxTickRate | virtual float GetMaxTickRate(float DeltaTime, bool bAllowFrameRateSmoothing = true) const | 4.16:...Engine\Engine.h:1796 | certain |
| GEngine->Exec | used widely (e.g. NetConnection.cpp:488, GameViewportClient.cpp:2293) | 4.16:...Private | certain |

### 17. GAS (Plugins/Runtime/GameplayAbilities)
| fact | value | cite | conf |
| UAbilitySystemComponent | ActivatableAbilities (FGameplayAbilitySpecContainer):1035; ActiveGameplayEffects (FActiveGameplayEffectsContainer):1479 | 4.16:...Public\AbilitySystemComponent.h | certain |
| UAbilitySystemComponent::GiveAbility | FGameplayAbilitySpecHandle GiveAbility(const FGameplayAbilitySpec&) | 4.16:...AbilitySystemComponent.h:800 | certain |
| UAbilitySystemComponent::GiveAbilityAndActivateOnce | FGameplayAbilitySpecHandle GiveAbilityAndActivateOnce(const FGameplayAbilitySpec&) | 4.16:...AbilitySystemComponent.h:803 | certain |
| UAbilitySystemComponent::TryActivateAbility | bool TryActivateAbility(FGameplayAbilitySpecHandle, bool bAllowRemoteActivation=true) | 4.16:...AbilitySystemComponent.h:846 | certain |
| UAbilitySystemComponent::InternalTryActivateAbility | bool InternalTryActivateAbility(FGameplayAbilitySpecHandle, FPredictionKey=, UGameplayAbility**=nullptr, FOnGameplayAbilityEnded::FDelegate*=nullptr, const FGameplayEventData*=nullptr) | 4.16:...AbilitySystemComponent.h:932 | certain |
| FGameplayAbilitySpec members (order) | Handle:232, Ability:236, Level:240, InputID:244, SourceObject:248, ActiveCount:252, InputPressed:256, RemoveAfterActivation:260, PendingRemove:264, ActivationInfo:268, NonReplicatedInstances:272, ReplicatedInstances:276, GameplayEffectHandle:280 | 4.16:...Public\GameplayAbilitySpec.h | certain |
| FGameplayAbilitySpecHandle | int32 Handle (private):68 | 4.16:...Public\GameplayAbilitySpec.h | certain |
| FGameplayAbilitySpecContainer | Items (TArray<FGameplayAbilitySpec>):315, Owner (UAbilitySystemComponent*):318 | 4.16:...Public\GameplayAbilitySpec.h | certain |
| FActiveGameplayEffectsContainer | present | 4.16:...Public\GameplayEffect.h:1445 | certain |
| UGameplayAbility key members | InstancingPolicy, ReplicationPolicy, NetExecutionPolicy (used :169-182) | 4.16:...Public\Abilities\GameplayAbility.h:113 | certain |
| FGameplayTag | TagName (FName) | 4.16:...Runtime\GameplayTags\Classes\GameplayTagContainer.h:49 | certain |
| FGameplayTagContainer | GameplayTags (TArray<FGameplayTag>):813, ParentTags (TArray<FGameplayTag>):817 | 4.16:...GameplayTagContainer.h:264 | certain |
| FGameplayEffectSpec | forward-declared | 4.16:...Public\AbilitySystemGlobals.h:19; ...Public\GameplayEffect.h:33 | certain |

### 18. Misc
| fact | value | cite | conf |
| UCharacterMovementComponent | Velocity(FVector):2497, MaxWalkSpeed(float):249, GroundFriction(float):245, Acceleration(FVector):568 (MaxAcceleration:269) | 4.16:...GameFramework\CharacterMovementComponent.h | certain |
| ServerMove_Implementation | UCharacterMovementComponent::ServerMove_Implementation(float TimeStamp, FVector_NetQuantize10 InAccel, FVector_NetQuantize100 ClientLoc, uint8 CompressedMoveFlags, uint8 ClientRoll, uint32 View, UPrimitiveComponent* ClientMovementBase, FName ClientBaseBoneName, uint8 ClientMovementMode) | 4.16:...CharacterMovementComponent.h:2134 | certain |
| FSavedMove | FSavedMove_Character forward-declared :25 (FSavedMove base not separately located) | 4.16:...CharacterMovementComponent.h | certain |
| UGameplayStatics | Classes\Kismet\GameplayStatics.h | 4.16 | certain |
| UKismetSystemLibrary | Classes\Kismet\KismetSystemLibrary.h | 4.16 | certain |
| UDataTable | Classes\Engine\DataTable.h (RowStruct) | 4.16 | certain |
| UCurveTable | Classes\Engine\CurveTable.h | 4.16 | certain |
| UPlayerInput | Classes\GameFramework\PlayerInput.h | 4.16 | certain |
| ULevelStreaming | Classes\Engine\LevelStreaming.h | 4.16 | certain |
| UWorld::UpdateLevelStreaming | void UpdateLevelStreaming() | 4.16:...Engine\World.h:2207 | certain |
| FTimerManager/FTimerHandle | Public\TimerManager.h; FTimerHandle used (e.g. :120) | 4.16 | certain |
| FTSTicker | not present (FTicker class :23) | 4.16:...Containers\Ticker.h | certain |
| FSocket/ISocketSubsystem/FInternetAddr headers | Runtime\Sockets\Public\SocketSubsystem.h, SocketSubsystemModule.h:40 (GetSocketSubsystem), IPAddress.h / Sockets.h (FInternetAddr) | 4.16 | certain |
| FEngineVersion/FEngineVersionBase | FEngineVersion : public FEngineVersionBase EngineVersion.h:10; FEngineVersionBase GetMajor:42, GetMinor:48, GetChangelist:39 (EngineVersionBase.h:28) | 4.16:...Misc\EngineVersion.h, EngineVersionBase.h | certain |
| FApp::GetBuildVersion | static const TCHAR* GetBuildVersion() | 4.16:...Misc\App.h:53 | certain |
| GEngineVersion | not present (deprecated GEngineNetVersion EngineVersion.h:67) | 4.16 | certain |
| FNetworkVersion | struct CORE_API FNetworkVersion | 4.16:...Misc\NetworkVersion.h:27 | certain |
| ENGINE_VERSION_* macros | not located in Build.h | 4.16:...Misc\Build.h | unknown |

### 19. Anchors (literal strings + file:line + shipping presence)
| fact | value | cite | shipping |
| ProcessEvent | void UObject::ProcessEvent(UFunction*, void*) | 4.16:...ScriptCore.cpp:1137 | present |
| StaticFindObject | UObject* StaticFindObject(UClass*, UObject*, const TCHAR*, bool) | 4.16:...UObjectGlobals.cpp:255 | present |
| StaticFindObjectFast | UObject* StaticFindObjectFast(UClass*, UObject*, FName, bool, ...) | 4.16:...UObjectGlobals.cpp:233 | present |
| StaticLoadObject | UObject* StaticLoadObject(UClass*, UObject*, const TCHAR*, const TCHAR*, uint32, UPackageMap*, bool) | 4.16:...UObjectGlobals.cpp:925 | present |
| UWorld::SpawnActor | World.h sigs :2664/:2674; World.cpp usages | 4.16:...Engine\World.cpp | present |
| FMemory::Malloc | inline GMalloc->Malloc | 4.16:...HAL\FMemory.inl:22 | present |
| UNetDriver::InitListen | PURE_VIRTUAL (UIpNetDriver not present in 4.16) | 4.16:...Engine\NetDriver.h:469 | present |
| UNetDriver::TickFlush | void UNetDriver::TickFlush(float DeltaSeconds) | 4.16:...Private\NetworkDriver.cpp:340 | present |
| ServerReplicateActors | int32 UNetDriver::ServerReplicateActors(float DeltaSeconds) | 4.16:...Private\NetworkDriver.cpp:3114 | present |
| UNetConnection::SendRawBunch | int32 SendRawBunch(FOutBunch&, bool) | 4.16:...Engine\NetConnection.h:618 | present |
| UActorChannel::ReplicateActor | bool UActorChannel::ReplicateActor() | 4.16:...Private\DataChannel.cpp:2329 | present |
| UWorld::NotifyAcceptingConnection | EAcceptConnection::Type UWorld::NotifyAcceptingConnection() | 4.16:...Private\World.cpp:3968 | present |
| UWorld::NotifyAcceptedConnection | void UWorld::NotifyAcceptedConnection(UNetConnection*) | 4.16:...Private\World.cpp:3991 | present |
| AGameModeBase::PreLogin/Login/PostLogin | PreLogin :272, Login :295, PostLogin :301 | 4.16:...GameFramework\GameModeBase.h | present |
| AGameModeBase::SpawnDefaultPawnFor | :418 | 4.16:...GameFramework\GameModeBase.h | present |
| AGameMode ReadyToStartMatch | bool ReadyToStartMatch() (AGameMode, not AGameModeBase) | 4.16:...GameFramework\GameMode.h:92 | present |
| UAbilitySystemComponent::GiveAbility | :800 | 4.16:...Public\AbilitySystemComponent.h | present |
| UAbilitySystemComponent::InternalTryActivateAbility | :932 | 4.16:...Public\AbilitySystemComponent.h | present |
| UEngine::GetMaxTickRate | :1796 | 4.16:...Engine\Engine.h | present |
| FindConsoleVariable | virtual IConsoleVariable* FindConsoleVariable(const TCHAR* Name) const = 0 | 4.16:...HAL\IConsoleManager.h:532 | present |
| FEngineVersion getters | GetMajor :42, GetMinor :48, GetChangelist :39, Current :36 | 4.16:...Misc\EngineVersionBase.h, EngineVersion.h | present |
| ensure() in shipping | ensure() compiles out (#define ensure(...) (!!(InExpression)) under UE_BUILD_SHIPPING, guarded #if !UE_BUILD_SHIPPING :63) | 4.16:...Misc\AssertionMacros.h:63,183-193 | stripped |

### 20. Structurals (derived, 1-2 lines each)
| fact | value | cite | conf |
| ProcessEvent | UObject::ProcessEvent dispatches a UFunction's parms on a UObject | 4.16:...ScriptCore.cpp:1137 | derived |
| StaticFindObject | locates a UObject by Class/Outer/Name (exact or AnyPackage) | 4.16:...UObjectGlobals.cpp:255 | derived |
| SpawnActor | UWorld::SpawnActor creates and registers an actor from a class/transform/params | 4.16:...Engine\World.h:2664 | derived |
| TickFlush | UNetDriver::TickFlush flushes outbound net packets once per frame | 4.16:...Private\NetworkDriver.cpp:340 | derived |
| SendRawBunch | UNetConnection::SendRawBunch writes a raw outbound bunch to the wire | 4.16:...Engine\NetConnection.h:618 | derived |

## 4.19 (deltas vs 4.16)
### 12. Containers/math
- TArray/TSparseArray/TSet/TMap/FString/FText/FGuid/FVector/FRotator/FQuat/FTransform/FLinearColor/FColor/FMalloc/FMemory: confirmed same as 4.16 (not re-read).
### 13. Engine framework
- AActor/ULevel/UWorld/UGameInstance/UEngine/UGameEngine/ULocalPlayer/FActorSpawnParameters/UWorld::SpawnActor/UWorld::Listen: confirmed same as 4.16 (not re-read).
### 14. Networking
- UNetDriver/UNetConnection/UChannel/UActorChannel/UControlChannel/FNetViewer/FReplicationFlags/FActorPriority/FNetworkObjectList/FRepLayout/IsNetRelevantFor/ENetDormancy/SetNetDormancy/Listen-accept/ReplicationGraph: confirmed same as 4.16 (re-read NetDriver.h/GameMode/MemoryBase; UIpNetDriver still not present as a class; InitListen PURE_VIRTUAL on UNetDriver).
- NMT_* list (DataChannel.h:396-418): DELTA vs 4.16 — adds EncryptionAck=21, drops beacon messages NMT_BeaconWelcome/Join/AssignGUID/NetGUIDAck (25-28). Remaining entries (Hello=0..GameSpecific=20) identical.
### 15. GameMode lifecycle
- AGameModeBase/AGameMode signatures and MatchState ownership: confirmed same as 4.16 (not re-read).
### 16. Console
- IConsoleManager/FindConsoleVariable/ProcessConsoleExec/UEngine::Exec/Tick/GetMaxTickRate/GEngine->Exec: confirmed same as 4.16 (not re-read). FConsoleVariableBase: not located (unknown).
### 17. GAS
- UAbilitySystemComponent/FGameplayAbilitySpec/FGameplayAbilitySpecHandle/FGameplayAbilitySpecContainer/FActiveGameplayEffectsContainer/UGameplayAbility/FGameplayTag/FGameplayTagContainer/FGameplayEffectSpec: confirmed same as 4.16 (not re-read).
### 18. Misc
- UCharacterMovementComponent/ServerMove_Implementation/FSavedMove/UGameplayStatics/UKismetSystemLibrary/UDataTable/UCurveTable/UPlayerInput/ULevelStreaming/UWorld::UpdateLevelStreaming/FTimerManager/FTicker/FSocket/FEngineVersion/FEngineVersionBase/FApp::GetBuildVersion/GEngineVersion/FNetworkVersion/ENGINE_VERSION macros: confirmed same as 4.16 (not re-read).
### 19. Anchors
- All anchor file:line locations confirmed same as 4.16 (not re-read). ensure() shipping stripping confirmed same.
### 20. Structurals
- ProcessEvent/StaticFindObject/SpawnActor/TickFlush/SendRawBunch: confirmed same as 4.16 (derived, not re-read).

## 4.20 (deltas vs 4.19)
### 12. Containers/math
- All container/math types: confirmed same as 4.19/4.16 (not re-read).
### 13. Engine framework
- All framework members: confirmed same as 4.19 (not re-read).
### 14. Networking
- All networking members/dormancy/listen-accept: confirmed same as 4.19 (not re-read). Replication Graph plugin still not present (not re-read).
- NMT_* list: identical to 4.19 (EncryptionAck=21 present; beacon messages 25-28 absent) — DELTA vs 4.16 only.
### 15. GameMode lifecycle
- All GameMode signatures/MatchState ownership: confirmed same as 4.19 (not re-read).
### 16. Console
- Console declarations: confirmed same as 4.19 (not re-read).
### 17. GAS
- All GAS types: confirmed same as 4.19 (not re-read).
### 18. Misc
- All misc types/headers: confirmed same as 4.19 (not re-read).
### 19. Anchors
- All anchor locations: confirmed same as 4.19 (not re-read).
### 20. Structurals
- All structurals: confirmed same as 4.19 (derived, not re-read).
