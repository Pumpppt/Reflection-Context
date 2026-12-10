# GAME_FLOW.md — GameMode lifecycle per version

Source: header declarations (certain where cited). `PURE_VIRTUAL`/`BlueprintNativeEvent` noted. Call order is the canonical UE dedicated-server flow.

## Call order (dedicated server, all versions)
`AGameModeBase::InitGame(MapName, Options, ErrorMessage)`
  → `AGameModeBase::PreLogin(Options, Address, UniqueId, ErrorMessage)` (reject with ErrorMessage)
  → `AGameModeBase::Login(NewPlayer, RemoteRole, Portal, Options, UniqueId, ErrorMessage)` → returns `APlayerController*`
  → `AGameModeBase::PostLogin(NewPlayer)`
  → `AGameModeBase::HandleStartingNewPlayer(NewPlayer)` [BlueprintNativeEvent]
  → `AGameModeBase::RestartPlayer(NewPlayer)`
  → `AGameModeBase::SpawnDefaultPawnFor(NewPlayer, StartSpot)` [BlueprintNativeEvent]
  → `AGameModeBase::StartPlay()`
  → `AGameMode::ReadyToStartMatch()` [BlueprintNativeEvent, match-state owner]
  → `AGameMode::StartMatch()`
  → per-frame `AGameMode::Tick(DeltaSeconds)`
  → `AGameMode::EndMatch()`

`ReadyToStartMatch`/`StartMatch`/`EndMatch`/`Tick` live on `AGameMode` (match-state machinery), not on `AGameModeBase`. `AGameModeBase` owns login/pawn spawning.

## Per-version signatures (confirmed; 4.23 shown, others line-shift only)

`AGameModeBase::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)` — GameModeBase.h:61 (4.23)
`AGameModeBase::PreLogin(const FString& Options, const FString& Address, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` — :285
`AGameModeBase::Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)` — :305
`AGameModeBase::PostLogin(APlayerController* NewPlayer)` — :308
`AGameModeBase::HandleStartingNewPlayer(APlayerController* NewPlayer)` — :340 [BlueprintNativeEvent]
`AGameModeBase::RestartPlayer(AController* NewPlayer)` — :414
`AGameModeBase::SpawnDefaultPawnFor(AController* NewPlayer, AActor* StartSpot)` — :431 [BlueprintNativeEvent]
`AGameModeBase::StartPlay()` — :155
`AGameMode::ReadyToStartMatch()` — GameMode.h:92 [BlueprintNativeEvent]
`AGameMode::StartMatch()` — :55
`AGameMode::EndMatch()` — :59
`AGameMode::Tick(float DeltaSeconds)` — :243

## Version deltas
- 4.16: baseline; same signatures.
- 4.19: `PreSaveRoot` changed (irrelevant to GameMode). GameMode signatures unchanged.
- 4.20: GameMode signatures unchanged; Replication Graph unrelated to GameMode flow.
- 4.21: same; `PostTransacted` added to UObject (editor, irrelevant).
- 4.22: same GameMode signatures.
- 4.23: as above (full confirmation).
- 4.24: adds `AGameModeBase::InitGameState()` (GameModeBase.h:68), `RestartPlayerAtPlayerStart()` (:418), `RestartPlayerAtTransform()` (:422).
- 4.26: same as 4.24; `AGameModeBase::PreInitializeComponents()` (:471) present.
- 5.0: same generation; `PostReinitProperties`/`ResolveSubobject` on UObject (irrelevant to GameMode).
- 5.1: GameMode signatures unchanged vs 5.0.
- 5.2–5.5: GameMode lifecycle unchanged vs 5.1 (no delta located); 5.5 deprecates `AActor::NetUpdateFrequency`/`MinNetUpdateFrequency` (irrelevant to GameMode flow).

## Version-specific flow notes
- Seamless travel: `UWorld::SetGameMode` / `HandleSeamlessTravelPlayer` referenced in World.h (not extracted). Flow differs (no `PreLogin` re-run for already-connected players on the same server in some cases) → UNKNOWN detail.
- `ReadyToStartMatch` gating: `AGameMode::CheckReadyToStartMatch` (not extracted) decides when `StartMatch` may run → UNKNOWN.
