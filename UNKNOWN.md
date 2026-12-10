# UNKNOWN.md — source-unanswerable facts + suggested runtime checks

Every item below is NOT answerable from the on-disk headers (engine ships headers only; `.cpp`/binaries/Fortnite fork absent). Each has a suggested runtime check the consumer can run through reflection.

## Source-unanswerable (header-only tree)
1. `.cpp`-level signatures/bodies: `UObject::ProcessEvent` impl, `StaticFindObject`/`StaticLoadObject`, `UWorld::SpawnActor` impl, `UNetDriver::InitListen/TickFlush/PostTickFlush/ServerReplicateActors`, `UNetConnection::SendRawBunch`, `UActorChannel::ReplicateActor`, `UWorld::Listen` impl, `UWorld::NotifyAcceptingConnection/NotifyAcceptedConnection` impl, `AGameMode*` cpp bodies, `UAbilitySystemComponent::GiveAbility/InternalTryActivateAbility`, `UEngine::Exec/Tick/GetMaxTickRate` impl, `FMemory::Malloc` impl, `FEngineVersion` getters, `GEngineVersion`, `FNetworkVersion`, `ENGINE_VERSION_*` macros.
   - Runtime check: resolve `UClass::FuncMap` (TMap<FName,UFunction*>) → find `UFunction` by `FriendlyName`/GetName → read its `Func` native pointer; disassemble to confirm signature; compare `ParmsSize`/`NumParms`/`ReturnValueOffset` against the expected param block.
2. `NMT_*` message enum values/order (control-channel handshake). Not located in headers.
   - Runtime check: find the `UNetControlChannel`/`UControlChannel` class, scan its vtable/code for the message-handling switch; capture the `NMT_` values at runtime from a real handshake.
3. `FRepLayout`, `FNetworkObjectList`, `FNetworkObjectInfo`, `FNetViewer`, `FActorPriority` full structs. Not located.
   - Runtime check: locate `FRepLayout` via `UClass` replication records (`ClassReps`/`NetFields`); walk the replicator's property list.
4. `GEngineVersion` global value / build string (changelist + branch) in a shipped binary.
   - Runtime check: `Build\Build.version` gives Major.Minor.Patch+BranchName+CompatibleChangelist at build time; in-memory use `FEngineVersion::Current()` (not located → find `FEngineVersion` class via reflection, call its getters, compare against `Build.version`).
5. `UAbilitySystemComponent` members (`ActivatableAbilities` type per version, `GameplayEffects`, `GiveAbility`/`InternalTryActivateAbility` signatures). Plugin not located ≤4.24; present but not extracted 4.26+.
   - Runtime check: find `UAbilitySystemComponent` `UClass`, enumerate its `UFunction`s via `FuncMap`; read `ActivatableAbilities` property offset from `UStruct` property chain (`PropertyLink`/`ChildProperties`).
6. Fortnite-fork changes: custom class layout, stripped logging, custom net driver, EAC, renamed/removed virtuals/CVars.
   - Runtime check: compare `GUObjectArray` object sizes / `UStruct.PropertiesSize` / vtable slot counts against this pack; any mismatch = fork change. Re-derive per build.

## Per-version unknowns (summary)
- 4.16: sections 9 (exec macros/.cpp), 12 (TSet/TMap/FText/FGuid details), 14 (NMT_*/FRepLayout/SendRawBunch/ReplicateActor cpp anchors), 17 (GAS absent), 18 (FSavedMove/ServerMove cpp, FEngineVersion macros), 19 (most cpp literal strings), 20 (SpawnActor/TickFlush structurals).
- 4.19/4.20: same as 4.16 plus re-verify `PreSaveRoot`/StatID macro (4.19) and `ENABLE_STATNAMEDEVENTS_UOBJECT`/ReplicationGraph presence (4.20).
- 4.21/4.22: 12-20 not re-verified (assume unchanged vs 4.21 unless listed); `FConsoleVariableBase` absent; `GEngineVersion` absent.
- 4.23/4.24: 6 (FFieldPathProperty), 9 (FNativeFuncPtr/GNatives/exec macros/ExecFunction), 10 (pointers full), 12 (all containers/math), 14 (most networking virtuals/NMT/FRepLayout), 17 (GAS absent), 18 (all misc), 19 (most anchors/impl), 20 (most structurals). 4.24: delta-UNKNOWN except Stack.h/SoftObjectPath.h identical.
- 4.26: 12-20 largely not verified (marked UNKNOWN with paths checked); GAS present but not extracted.
- 5.0: enum *values* not re-read (locations only); `.cpp` anchors absent; GAS present but not extracted.
- 5.1: all sections except listed deltas UNKNOWN.
- 5.2/5.3: 12-20 UNKNOWN/partial; `GNatives` unknown; Iris node details beyond entry points not extracted.
- 5.4/5.5: 12-20 all UNKNOWN; `GEngineVersion` no extern symbol; 5.5 deltas pending full diff.

## Suggested runtime verification routine (consumer)
For each build:
1. Find `GUObjectArray` global; confirm `FUObjectItem.Object`/`Flags`/`ClusterRootIndex`/`SerialNumber` layout by reading a known object (e.g. a `UClass` CDO).
2. Resolve `UObject::StaticClass` → `UClass`; walk `FuncMap`; confirm `ProcessEvent`/`StaticFindObject`/`SpawnActor` exist and read their `Func`.
3. Confirm `UStruct` has `ChildProperties` (4.26+) vs not (≤4.24) → picks property-walk code path.
4. Confirm `FName` size (8 shipping vs 12 editor) and whether `FNamePool` vs `GNames` present (4.23 boundary).
5. Confirm `FVector` is float (4.x) or double (5.0+) via `UStruct.PropertiesSize` of a known struct containing a vector.
6. Confirm `net.Iris.UseIrisReplication` CVar presence → Iris on/off → picks net-flow code path.
7. Any mismatch vs this pack → fork change; document and re-derive.
