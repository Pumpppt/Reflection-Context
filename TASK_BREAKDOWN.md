# TASK_BREAKDOWN.md — the big job, split into small tasks

Split of the UE context-pack mission into executable units. Each unit lists: what to read, what to write, and when it is done.

## Phase 0 — Setup (done)

- [x] T0.1 Source layout survey -> `SOURCE_LAYOUT.md`
- [x] T0.2 Missing versions -> `MISSING_SOURCES.md`
- [x] T0.3 Decisions log -> `DECISIONS.md`

## Phase 1 — Extraction (per version group, oldest first)

Each group g has the same 8 units. Bases:
`ROOT = C:\Users\6ril95\source\repos\Nihon\Unreal Engine\UnrealEngine-<v>\UnrealEngine-<v>\Engine`

| Group | Versions |
| :--- | :--- |
| A | 4.16 (full), 4.19 (diff), 4.20 (diff) |
| B | 4.21 (diff), 4.22 (diff) |
| C | 4.23 (diff), 4.24 (diff) |
| D | 4.26 (diff, merged 4.25 delta) |
| E | 5.0 (diff), 5.1 (diff) |
| F | 5.2 (diff), 5.3 (diff) |
| G | 5.4 (diff), 5.5 (diff) |

Per version unit (repeat x14):

- [ ] E.x.1 UObject system: `UObjectBase`, `UObjectBaseUtility`, `UObject`, `UField`/`FField`, `UStruct`, `UClass`, `UFunction`, `UScriptStruct`, `UEnum`, `UPackage` — members, sizes, order, citations
- [ ] E.x.2 Virtual table of `UObject` in declaration order (+ preprocessor conditions); likewise note virtuals of `UClass`/`UFunction` if changed
- [ ] E.x.3 Properties: `UProperty` family (≤4.24) / `FProperty` family (≥4.25), all subclasses with extra members, `CastFlags` values
- [ ] E.x.4 Object array: `FUObjectArray`, chunked vs flat, `NumElementsPerChunk`, `FUObjectItem`, `GUObjectArray` declaration site
- [ ] E.x.5 Names: `FName` layout, `FNameEntry` (≤4.22), `FNamePool`/`FNamePoolChunk`/`FNameBlock` (≥4.23), decode algorithm, case-preserving mode
- [ ] E.x.6 Script/exec: `FFrame`, `FNativeFuncPtr`, `GNatives`, exec thunk pattern (`P_GET_*`/`P_FINISH`), `ProcessEvent` implementation and signature, `UFunction::Invoke`/`ExecFunction`, `Func` member
- [ ] E.x.7 Pointers/flags/enums: `TWeakObjectPtr`, `FWeakObjectPtr`, `FSoftObjectPath`, `TLazyObjectPtr`, `TSubclassOf`, `TScriptInterface`, `FObjectPtr` (5.x); `EClassCastFlags`, `EObjectFlags`, `EInternalObjectFlags`, `EPropertyFlags`, `EFunctionFlags`, `EClassFlags` value tables
- [ ] E.x.8 Core containers/math: `TArray`, `TSparseArray`, `TSet`/`TMap` (`TSetElement`), `FString`, `FText`, `FName` helpers, `FGuid`, `FVector`/`FRotator`/`FQuat`/`FTransform` (double vs float, 5.0 switch), `FMemory`/`FMalloc` virtual order
- [ ] E.x.9 Engine: `AActor`/`APawn`/`ACharacter`/`AController`/`APlayerController`/`APlayerState`/`AGameMode*`/`AGameState*`/`UWorld`/`ULevel`/`UGameInstance`/`UEngine`/`UGameEngine`/`ULocalPlayer` — key members, `AActor`/`UWorld`/`UEngine` virtual order, `FActorSpawnParameters`, `SpawnActor` signature
- [ ] E.x.10 Networking: `UNetDriver`, `UIpNetDriver`, `UNetConnection`, `UChannel`, `UActorChannel`, `UControlChannel`, `FNetworkObjectList`, `FNetworkObjectInfo`, `FObjectReplicator`, `FRepLayout`, `FNetViewer`, `FReplicationFlags`; listen/accept/handshake/tick flow; `NMT_*` message order; relevancy/dormancy
- [ ] E.x.11 Replication Graph (≥4.20) and Iris (≥5.3): entry points, nodes, CVars
- [ ] E.x.12 GameMode lifecycle signatures: `InitGame`, `PreLogin`, `Login`, `PostLogin`, `HandleStartingNewPlayer`, `RestartPlayer`, `SpawnDefaultPawnFor`, `StartPlay`, `ReadyToStartMatch`, `StartMatch`, `EndMatch`, `Tick`
- [ ] E.x.13 Console + tick: `IConsoleVariable`, `FConsoleManager`/`FConsoleVariableBase` layout, `GEngine->Exec`, `UEngine::Exec`, `GetMaxTickRate`, `UEngine::Tick`
- [ ] E.x.14 GameplayAbilitySystem: `UAbilitySystemComponent`, `FGameplayAbilitySpec` (+Handle/Container), `GiveAbility`, `GiveAbilityAndActivateOnce`, `TryActivateAbility`, `InternalTryActivateAbility`, `UGameplayAbility`, `FGameplayTag(Container)`, `FGameplayEffectSpec`
- [ ] E.x.15 Misc: `UPrimitiveComponent`, `UCharacterMovementComponent` (`ServerMove` family, `FSavedMove`), `UGameplayStatics`, `UKismetSystemLibrary`, `UDataTable`, `UCurveTable`, `UPlayerInput`, `ULevelStreaming`, `FTimerManager`, `FTSTicker`, `FSocket`/`ISocketSubsystem`/`FInternetAddr`, `FPlatformMisc`
- [ ] E.x.16 Version info: `FEngineVersion`, `FEngineVersionBase`, `FApp::GetBuildVersion`, `GEngineVersion`, `FNetworkVersion`, `ENGINE_VERSION` macros, build string format
- [ ] E.x.17 Per-version change log vs previous version (added/removed/reordered/renamed)
- [ ] E.x.18 Anchors for the 30 target functions: strings (+ shipping presence) and structural/reflection anchors

Output per version: one `ue_<version>.md`; data also appended into `LAYOUTS.json`, `ENUMS.json`, `VTABLES.md` rows.

## Phase 2 — Cross-version synthesis

- [ ] S.1 `DIFFS.md` — one table of every change between consecutive versions, sorted by system
- [ ] S.2 `VTABLES.md` — ordered vtable lists for `UObject`, `AActor`, `UNetDriver`, `UNetConnection`, `UWorld`, `UEngine`, `UAbilitySystemComponent` × all versions + slot formulas + preprocessor conditions
- [ ] S.3 `SIGNATURES_API.md` — exact signatures of all §4.3 targets per version, calling-convention notes
- [ ] S.4 `NET_FLOW.md` — listen/accept/handshake/join/replicate/tick order for classic / replication-graph / Iris
- [ ] S.5 `GAME_FLOW.md` — game mode lifecycle per version
- [ ] S.6 `ANCHORS_STRINGS.md` / `ANCHORS_STRUCTURAL.md` — per target per version

## Phase 3 — Pack assembly

- [ ] A.1 `VERSION_MAP.md` — chapter/season → engine + resolved Ch.3 S4 + straddling ranges (Ch.1 S1/S2/S7/S10)
- [ ] A.2 `PITFALLS.md`, `UNKNOWN.md` (each unknown + runtime check)
- [ ] A.3 `00_INDEX.md` — contents + reading order
- [ ] A.4 `UE_CONTEXT_COMPACT.md` — ≤1500 lines, self-contained
- [ ] A.5 `UE_CHEATSHEET.md` — ≤ 2 pages

## Phase 4 — Verification

- [ ] V.1 ≥15 re-read checks per group, logged in `VERIFICATION.md` with file:line evidence
- [ ] V.2 `UE_CONTEXT_COMPACT.md` read-through as the consumer; fill gaps
- [ ] V.3 Final consistency pass: every fact in COMPACT traceable to a detailed file

## Definition of done

All items checked, `VERIFICATION.md` clean, compact ≤1500 lines, cheat sheet ≤2 pages, every claim cited or marked estimate/unknown.
