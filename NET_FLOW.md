# NET_FLOW.md — listen / accept / handshake / join / replicate / tick order

Config: Win64 Shipping. Sources: headers only (.cpp not in tree) → flow order is `derived` from header call sites and known UE net architecture; per-version cpp verification pending. Marked `certain` only where a header declaration/site was read.

## Common data (confirmed from headers)
- `UWorld.NetDriver` (`UNetDriver*`, World.h:689, 4.23). `UNetDriver.ServerConnection` (UNetConnection*), `ClientConnections` (TArray<UNetConnection*>, NetDriver.h:773/777, 4.26), `MappedClientConnections` (FConnectionMap, :783).
- `UNetConnection.Driver` (UNetDriver*), `OpenChannels` (TArray<UChannel*>, NetConnection.h:253/265, 4.23). `UChannel.Connection` (UNetConnection*, Channel.h:59).
- `UActorChannel::ReplicateActor` (header present, signature not located). `UNetConnection::SendRawBunch` (not located). `ENetDormancy`: DORM_Never/Awake/DormantAll/DormantPartial/Initial/DORM_MAX (EngineTypes.h:2833, 4.23). `AActor::SetNetDormancy(ENetDormancy)` (Actor.h:2186). `AActor::IsRelevancyOwnerFor` (Actor.h:2115, owner-based relevancy). `AActor` replicated members: `Role`/`RemoteRole`, `Owner`, `Instigator`, `bReplicates`, `NetUpdateFrequency`, `NetPriority`, `NetCullDistanceSquared`, `NetDormancy` (Actor.h, 4.23).
- `UWorld::Listen(FURL& InURL)` (World.h:2895, 4.23). `UWorld::NotifyAcceptingChannel(UChannel*)` / `NotifyAcceptedConnection(UNetConnection*)` (World.h:3149-3150, 4.23).

## Generation 1 — Classic replication (4.16 – 5.2)

1. **Listen (server starts):** `UWorld::Listen(FURL)` → engine creates `UNetDriver` (via `UGameEngine`/`UNetDriver::InitListen`) → `UIpNetDriver::InitListen` binds a listen socket. (`UNetDriver::InitListen`/`UIpNetDriver::InitListen` signatures UNKNOWN.)
2. **Client connects:** client `UNetConnection` created; server `UNetDriver` accepts → new `UNetConnection` added to `ClientConnections`.
3. **Control channel handshake:** `UControlChannel` opened on the connection; `NMT_*` messages exchanged in order (`NMT_*` enum location UNKNOWN; classic order approx: `Hello` → `LoadMap` → … → client ready; verify per build by scanning `NMT_` enum + channel code). `UWorld::NotifyAcceptedConnection(Connection)` called on accept.
4. **Join / actor replication:** server `UNetDriver::ServerReplicateActors(float DeltaTime)` runs each tick (not located). For each relevant actor: `UActorChannel::ReplicateActor` → builds `FRepLayout`/property rep list → sends property batches via `UNetConnection::SendRawBunch` on the actor channel. Relevancy via `AActor::IsRelevancyOwnerFor`/`IsNetRelevantFor`; dormancy via `ENetDormancy`/`SetNetDormancy`.
5. **Tick:** `UNetDriver::TickFlush` / `PostTickFlush` → `ServerReplicateActors` → channel flush → `SendRawBunch` sends outgoing bunches. Client mirrors: `UNetConnection::ReceiveRawBunch` → channel demux → `UActorChannel` applies reps.
6. **Client disconnect:** channel closed (`UChannel::Closed`), `UNetConnection` removed from `ClientConnections`, `PendingKill` on owned actors.

## Generation 2 — Replication Graph (4.20 – 5.x; used by Fortnite Ch.2 S3+)

Same as classic, but `UNetDriver::ServerReplicateActors` delegates to the Replication Graph (`UReplicationGraph` and its nodes: `UReplicationGraphNode_ActorList`, `UReplicationGraphNode_AlwaysRelevant`, `UReplicationGraphNode_Connection`, `UReplicationGraphNode_Dormancy`, `UReplicationGraphNode_Grid`, `UReplicationGraphNode_PerConnection`, …). Entry points not extracted (plugin `Plugins/Runtime/ReplicationGraph`, present 4.20+; node class names UNKNOWN). The graph replaces the per-actor `IsNetRelevantFor` loop with precomputed relevance lists; `ServerReplicateActors` entry point still exists and is still called unless Iris is on.

## Generation 3 — Iris (5.3 – 5.5; experimental)

`UNetDriver::ServerReplicateActors` still exists (NetDriver.h:1445) but when `net.Iris.UseIrisReplication` CVar is on (`FAutoConsoleVariableRef CVarUseIrisReplicationRef`, IrisConfig.cpp:10-17), the legacy per-actor loop is bypassed (NetDriver.cpp:939-955, 1454, 6389). Flow:
1. Listen/accept/control-channel handshake unchanged (classic `UNetDriver`/`UNetConnection`/`UControlChannel`, `NMT_*`).
2. Per-frame: Iris `UReplicationSystem` (`Runtime/Experimental/Iris/Core/Public/Iris/ReplicationSystem/ReplicationSystem.h:49`) drives replication via `UObjectReplicationBridge` (ObjectReplicationBridge.h:40), `UNetObjectFilter` (Filtering/NetObjectFilter.h), `UNetBlobHandler` (NetBlobHandler.h:42). Uses fragment registration (`RegisterReplicationFragments` virtual on `UObject`, `#if UE_WITH_IRIS`, Object.h:973-974 in 5.2), delta compression, net blob serialization. Other CVars: `net.Iris.EnableDeltaCompression`, `net.Iris.EnableRPCs`, `net.Iris.PushModelMode`, `net.Iris.UseNativeFastArray`, `net.Iris.UseChangeMaskForTArray`, `net.Iris.ForcePruneBeforeUpdate`, `net.Iris.EnableForceNetUpdate`.
3. `SendRawBunch` still used to ship Iris blobs over channels.

## Version-specific notes
- 4.16–4.19: no Replication Graph; classic only.
- 4.20–4.24: Replication Graph plugin present; Fortnite Ch.2 S3+ uses it.
- 4.26 / 4.26.1: classic + graph (graph optional).
- 5.0–5.2: classic + graph; Iris absent.
- 5.3–5.5: Iris available (experimental, off by default in shipping unless Fortnite enables `net.Iris.UseIrisReplication`); `ServerReplicateActors` kept but bypassed when Iris on.
