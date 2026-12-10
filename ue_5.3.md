# ue_5.3.md — Unreal Engine 5.3 (delta vs 5.2, group F)

Build: Major=5 Minor=3 Patch=2, CompatibleChangelist=27405482, BranchName="UE5". Tree: `UnrealEngine-5.3\UnrealEngine-5.3\Engine\`.

## Config (shipping assumption)
Win64, `UE_BUILD_SHIPPING=1`, `WITH_EDITORONLY_DATA=0`, `WITH_EDITOR=0`, `WITH_ENGINE=1`.

## Changes vs 5.2
- Core UObject layout IDENTICAL to 5.2: `UObjectBase` members (`ObjectFlags`/`InternalIndex`/`ClassPrivate`/`NamePrivate`/`OuterPrivate` at UObjectBase.h:246-258), virtuals `~UObjectBase`(82)/`RegisterDependencies`(94)/`DeferredRegister`(104)/`GetFNameForStatID`(161), `Object.h` `GetWorld` `#if WITH_ENGINE` (699), `RegisterReplicationFragments` `#if UE_WITH_IRIS` (980-986), `FProperty` members unchanged (UnrealType.h:158-186), `FSoftObjectPath` still `FTopLevelAssetPath AssetPath`+`SubPathString` (SoftObjectPath.h:354-357; `AssetPathName` deprecated since 5.1). No member-layout delta located in sections 1-10 vs 5.2.
- Iris (experimental): `Runtime\Experimental\Iris\` (Core + Stub).
  - `UReplicationSystem : public UObject` (ReplicationSystem.h:49).
  - `UObjectReplicationBridge : public UReplicationBridge` (ObjectReplicationBridge.h:40).
  - `UNetObjectFilter` (Filtering/NetObjectFilter.h; `ENetFilterStatus` Allow/Disallow; filter handles) — forward-declared ReplicationSystem.h:19.
  - `UNetBlobHandler : public UObject, public INetBlobReceiver` (NetBlobHandler.h:42-43).
  - Main on-switch CVar: `net.Iris.UseIrisReplication` ("Enables Iris replication system. 0 will fallback to legacy replicationsystem.") via `FAutoConsoleVariableRef CVarUseIrisReplicationRef` (IrisConfig.cpp:10-17).
  - Other CVars: `net.Iris.EnableDeltaCompression`, `net.Iris.EnableRPCs`, `net.Iris.PushModelMode`, `net.Iris.UseNativeFastArray`, `net.Iris.UseChangeMaskForTArray`, `net.Iris.ForcePruneBeforeUpdate`, `net.Iris.EnableForceNetUpdate`.
  - `UNetDriver::ServerReplicateActors(float)` still exists (NetDriver.h:1445; NetDriver.cpp:5219). When `IsUsingIrisReplication()` the legacy path is bypassed (NetDriver.cpp:939-955, 1454, 6389 "As we no longer call ServerReplicateActors"). Iris does NOT remove/replace the entry point; it is an alternative enabled by the CVar.

## Unknown for 5.3
Sections 12-20 not extracted (UNKNOWN). Iris detailed node layouts / replication graph entry points beyond the above not extracted. See `UNKNOWN.md`.

## Deltas vs next (5.4)
See `ue_5.4.md`. 5.4: `UObjectBase.ClassPrivate`/`OuterPrivate` become `TNonAccessTrackedObjectPtr<>`, optional `ObjectListInternalIndex` (`UE_STORE_OBJECT_LIST_INTERNAL_INDEX`), `UE_FNAME_OUTLINE_NUMBER` present, `FOptionalProperty`/`FVerseValueProperty`/`UVerseVMClass` cast flags (VerseVM), StructUtils added.
