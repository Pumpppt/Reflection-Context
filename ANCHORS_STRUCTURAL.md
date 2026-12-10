# ANCHORS_STRUCTURAL.md — structural & reflection anchors per target & version (4.2)

For encrypted-string builds where literal anchors fail. Each anchor is `derived` (reasoning given) unless marked `certain` from a header. Verify at runtime.

## A. GUObjectArray / name table (certain)
- `GUObjectArray` is a global `extern COREUOBJECT_API FUObjectArray GUObjectArray;` declared at `Runtime/CoreUObject/Public/UObject/UObjectArray.h` (4.16:879, 4.23:1136, 4.26:1181, 5.0:1227, 5.2:1239, 5.4:1388), defined in UObjectArray.cpp (not in tree). It is referenced by `UObjectBaseUtility` helpers (`IsPendingKill`, `AddToRoot`, `GetInternalFlags`, … all delegate via `GUObjectArray.IndexToObject(InternalIndex)`), so any object's `InternalIndex` → `IndexToObject` → `FUObjectItem*` → `Object` gives the object pointer. Anchor: find the global data symbol named `GUObjectArray`.
- Name table: `FName::GetNames()` / `FNamePool` (`GetNamePool()` lazy singleton). 4.16-4.22: `TNameEntryArray` global chunked pointer table. 4.23+: `FNamePool` (no global; `FNamePoolShards`, `FNameBlockOffsets=65536`). Decode name from index: `FNameHash` → shard/slot probe; `ComparisonIndex` is the entry id.

## B. UObject::ProcessEvent (derived)
Shape: virtual, single `UFunction*` + `void* Parms`. In shipping it walks: if `Function` is native → call `Function->Func` via `GNatives`/exec thunk with `GFrame`/`FFrame` param block; else push locals, execute bytecode (`EX_*` opcodes), handle out-parms via `FOutParmRec` chain, return value at `ReturnValueOffset`. Calls: `UFunction::Invoke` (for native dispatch), `exec*` thunks (`execVirtualFunction`, `execLet`, … ~50 `DECLARE_FUNCTION` entries in Object.h). What calls it: `UObject::Exec`/blueprint-generated `execXXX`, net repnotify, `UAbilitySystemComponent` ability activation. Reflection chain: `UClass::FuncMap` (TMap<FName,UFunction*>) → `UFunction` → `Func` (native pointer). Slot: `8 + position among shipping virtuals` (VTABLES.md).

## C. StaticFindObject / StaticLoadObject (derived)
`StaticFindObject`: iterate `GUObjectArray` (0..NumElements), match `Class`/`Name`/`Outer`; uses name hash for `FName` lookup. `StaticLoadObject`: if already loaded return it; else create via `StaticConstructObject_Internal`, then `LinkerLoad`/serialize. Calls `StaticFindObject` first. Anchor: find `UObject::StaticFindObject` UFunction via `FuncMap`, read its `Func`.

## D. UWorld::SpawnActor (derived)
Shape: `SpawnActor(UClass*, FVector*, FRotator*, FActorSpawnParameters&)` + transform overload + `SpawnActorDeferred`. Calls `UWorld::SpawnActorDeferred` → `FinishSpawnActor`. Relevant members read: `FActorSpawnParameters.Name/Owner/Instigator/OverrideLevel/bRemoteOwned`. Anchor: `UClass::FuncMap` → `SpawnActor` UFunction → `Func`.

## E. Net driver flow (derived; cpp not in tree)
- Listen path: `UWorld::Listen(FURL&)` (World.h:2895, 4.23) → `UEngine`/`UGameEngine` → `UNetDriver::InitListen` → `UIpNetDriver::InitListen` (creates listen socket). Signatures NOT located → UNKNOWN.
- Accept: `UWorld::NotifyAcceptingConnection`/`NotifyAcceptedConnection` (World.h:3149-3150, 4.23) → `UControlChannel` handshake with `NMT_*` messages in order (NMT_enum location UNKNOWN; classic order: Hello → LoadMap → … → Beacon/ClientReady; verify per version).
- Tick: `UNetDriver::TickFlush` / `PostTickFlush` → `ServerReplicateActors` → per-actor `UActorChannel::ReplicateActor` → `FRepLayout`/property replication → `UNetConnection::SendRawBunch`. `ServerReplicateActors` bypassed when Iris on (5.3+, CVar `net.Iris.UseIrisReplication`) but entry point kept.
- Relevancy: `AActor::IsRelevancyOwnerFor` / `IsNetRelevantFor` (owner-based, Actor.h:2115, 4.23). Dormancy: `ENetDormancy` + `AActor::SetNetDormancy` (Actor.h:2186).
- Anchor chain: `UWorld.NetDriver` (World.h:689, 4.23) → `UNetDriver.ServerConnection`/`ClientConnections` → `UNetConnection.OpenChannels` → `UActorChannel`.

## F. GameMode lifecycle anchors (certain from headers)
`AGameModeBase::InitGame/PreLogin/Login/PostLogin/HandleStartingNewPlayer/RestartPlayer/SpawnDefaultPawnFor/StartPlay` (GameModeBase.h), `AGameMode::ReadyToStartMatch/StartMatch/EndMatch/Tick` (GameMode.h). 4.24 adds `InitGameState`/`RestartPlayerAtPlayerStart`/`RestartPlayerAtTransform`. Call chain: `PreLogin` → `Login` → `PostLogin` → `HandleStartingNewPlayer` → `RestartPlayer` → `SpawnDefaultPawnFor` → `StartPlay` → `ReadyToStartMatch` → `StartMatch`. Reflection chain: `UClass::FuncMap` → each `UFunction` → `Func`.

## G. Console / tick anchors (derived)
`IConsoleManager::FindConsoleVariable(Name)` (IConsoleManager.h:648, 4.23) → `IConsoleVariable*`. Registration via `IConsoleManager::RegisterConsoleVariable`/`FindConsoleVariable`. `GEngine->Exec` / `UEngine::Exec` / `UObject::ProcessConsoleExec` (Object.h inline). `UEngine::GetMaxTickRate` (Engine.h:1796/2100) controls server tick rate; `UEngine::Tick` PURE_VIRTUAL (Engine.h:2063) calls world tick + `TickFlush`.

## H. UAbilitySystemComponent anchors (unknown)
`GiveAbility`/`GiveAbilityAndActivateOnce`/`TryActivateAbility`/`InternalTryActivateAbility` — plugin `Plugins/Runtime/GameplayAbilities` not located (absent ≤4.24, present but not extracted 4.26+) → UNKNOWN. Runtime check: `UClass::FuncMap` → `GiveAbility` UFunction → `Func`; `ActivatableAbilities` container (type varies per version, see per-version file).

## I. Version-detection anchors (for build fingerprinting)
Read `Build\Build.version` (Major.Minor.Patch + BranchName + CompatibleChangelist). In-memory: `FEngineVersion::Current()` (not located → UNKNOWN). Structural: `FName` pool vs table (4.23 boundary); `FSoftObjectPath.AssetPath` vs `AssetPathName` (5.1 boundary); `FVector` double (5.0 boundary); `ClassPrivate` `TNonAccessTrackedObjectPtr` (5.4 boundary); `UObject::RegisterReplicationFragments` virtual (`#if UE_WITH_IRIS`, 5.3+); `ChildProperties` on `UStruct` (4.26 boundary, migration at 4.25).
