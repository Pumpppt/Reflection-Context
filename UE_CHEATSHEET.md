# UE_CHEATSHEET.md — daily reference (Nihon AI)

Config: Win64 Shipping, x64, pointers 8 bytes. Everything here is source-cited; Fortnite-fork changes = verify at runtime.

## Find GObjects
`GUObjectArray` global: `extern COREUOBJECT_API FUObjectArray GUObjectArray;` declared `Runtime/CoreUObject/Public/UObject/UObjectArray.h` (4.16:879, 4.23:1136, 4.26:1181, 5.0:1227, 5.2:1239, 5.4:1388), defined in UObjectArray.cpp (not in tree).
- Index→object: `Item = GUObjectArray.IndexToObject(Index)` → `Item->Object` (UObjectBase*). `FUObjectItem`: `Object`(8) `Flags`(4) `ClusterRootIndex`(4) `SerialNumber`(4).
- Object→index: `obj->InternalIndex` (int32, right after `ObjectFlags`).
- ≤4.16 flat `FFixedUObjectArray`; ≥4.21 chunked `FChunkedFixedUObjectArray`, `NumElementsPerChunk`=65536.

## Decode a name
Shipping `FName` = `ComparisonIndex`(u32) + `Number`(u32) = 8 bytes. `DisplayIndex` only editor (`WITH_CASE_PRESERVING_NAME`, off in shipping).
- ≤4.22: global `TNameEntryArray` chunked pointer table. ≥4.23: `FNamePool` lazy singleton via `FName::GetNamePool()`; `FNamePoolShards`=16 shipping / 1024 editor; block=65536 entries; decode `Block=Id>>16`, `Offset=Id&0xFFFF`; probe via `FNameHash`.
- `FName::AppendString`/`ToString` declared `Runtime/Core/Public/UObject/NameTypes.h` (~581–596 in 4.16; 463/502/556 in 5.0).

## Walk a class
`UObject->GetClass()` → `UClass*`. `UClass->SuperStruct`/`GetSuperClass()` → parent. `UStruct->Children` (UField* chain, ≤4.24) or `ChildProperties` (FField*, 4.26+) → properties. `UClass->FuncMap` (TMap<FName,UFunction*>), `ClassDefaultObject`, `ClassFlags`(EClassFlags), `ClassCastFlags`(EClassCastFlags), `ClassReps`(TArray<FRepRecord>).
- `UProperty` base: `ArrayDim` `ElementSize` `PropertyFlags`(CPF_*) `RepIndex` `RepNotifyFunc` `Offset_Internal` `PropertyLinkNext`/`NextRef`/`DestructorLinkNext`/`PostConstructLinkNext`. `Offset_Internal` = property offset in the object.
- `UFunction`: `FunctionFlags`(FUNC_*) `NumParms` `ParmsSize` `ReturnValueOffset` `RPCId` `RPCResponseId` `FirstPropertyToInit` `Func`(native ptr). `Invoke(UObject*,FFrame&,RESULT_DECL)`.

## Read a property
`Prop->Offset_Internal` gives byte offset into the object instance. Cast `uint8* obj + Offset_Internal` to the property's C++ type (`UBoolProperty`: check `ByteMask`/`FieldMask`; `UObjectProperty`: read `UObject*` at offset; arrays/maps/sets: `Inner`/`KeyProp`/`ValueProp`/`ElementProp`). `PropertyFlags & CPF_Net` = replicated; `CPF_RepNotify` = repnotify (`RepNotifyFunc`).

## Call ProcessEvent
`UObject::ProcessEvent(UFunction* Function, void* Parms)` — virtual. Slot formula:
```
slot = 8 + (index of ProcessEvent among UObject's shipping virtual declarations)
```
(8 = 3 UObjectBase + 5 UObjectBaseUtility). Estimated slot: 4.16≈72, 4.23≈72, 4.26≈79, 5.0≈86 — verify at runtime by vtable scan.
- Allocate `Parms` of size `Function->ParmsSize`, fill in params, call `ProcessEvent(Function, &Parms)`, read return at `Function->ReturnValueOffset`, out-parms via `FOutParmRec` chain.

## Find objects / load
`StaticFindObject`/`StaticLoadObject` declared `Runtime/CoreUObject/Public/UObject/UObjectGlobals.h` (4.16:188-221). Exact signatures not re-read per version → verify at runtime via `UClass::FuncMap`. `NewObject` internals: `StaticAllocateObject` → ctor → `AddObject` (name hash + object array).

## Net driver (dedicated server)
`UWorld->NetDriver` (UNetDriver*, World.h:689, 4.23). `UNetDriver.ServerConnection` + `ClientConnections`(TArray<UNetConnection*>). `UNetConnection.OpenChannels`(TArray<UChannel*>). `UActorChannel::ReplicateActor` → `SendRawBunch` on the channel.
- Listen: `UWorld::Listen(FURL&)` (World.h:2895, 4.23) → `UNetDriver::InitListen` → `UIpNetDriver::InitListen`.
- Handshake: `UControlChannel`, `NMT_*` messages (enum location UNKNOWN — capture at runtime).
- Replicate: `UNetDriver::ServerReplicateActors` → per-actor `ReplicateActor` → `SendRawBunch`. Relevancy `AActor::IsRelevancyOwnerFor`; dormancy `ENetDormancy`/`SetNetDormancy` (Actor.h:2186).
- Iris (5.3+, experimental): CVar `net.Iris.UseIrisReplication`; `ServerReplicateActors` bypassed but kept when on.

## GameMode lifecycle
`AGameModeBase::InitGame(MapName,Options,ErrorMessage)` → `PreLogin(Options,Address,UniqueId,ErrorMessage)` → `Login(NewPlayer,RemoteRole,Portal,Options,UniqueId,ErrorMessage)` → `PostLogin(NewPlayer)` → `HandleStartingNewPlayer(NewPlayer)` → `RestartPlayer(NewPlayer)` → `SpawnDefaultPawnFor(NewPlayer,StartSpot)` → `StartPlay()` → `AGameMode::ReadyToStartMatch()` → `StartMatch()` → per-frame `Tick(DeltaSeconds)` → `EndMatch()`.
`ReadyToStartMatch`/`StartMatch`/`EndMatch`/`Tick` on `AGameMode` (match-state owner). 4.24+: `InitGameState()`/`RestartPlayerAtPlayerStart()`/`RestartPlayerAtTransform()`.

## Version breaks to detect
| What | Change |
| :--- | :--- |
| `UProperty`→`FProperty` | present in 4.26, absent in 4.24 (boundary 4.25, not on disk) |
| flat→chunked GObjects | flat only 4.16; chunked 65536 from 4.21 |
| `GNames`→`FNamePool` | pool from 4.23; table ≤4.22 |
| `FName` 8B shipping | `+DisplayIndex` only editor; `CompositeComparisonValue` ≤4.22 |
| `FVector` float→double | 5.0+ (Large World Coordinates) |
| `FSoftObjectPath` | `FName AssetPathName` (≤5.0) → `FTopLevelAssetPath AssetPath` (≥5.1) |
| `ClassPrivate` raw→tracked | raw ≤5.2; `TNonAccessTrackedObjectPtr` 5.4+ |
| Iris | CVar `net.Iris.UseIrisReplication`; present 5.3+ |

## Calling convention (x64)
`this` in RCX, args RDX/R8/R9, floats XMM0–3, return RAX. Virtual calls via vtable. `ProcessEvent`/`Invoke` are real virtuals (hookable). `ensure()` out in shipping; `check()` crashes. `FMemory::*` are inline wrappers to `GMalloc` — hook `FMalloc::Malloc` virtual or `GMalloc` instead.

## Unknown / verify at runtime
.cpp bodies not in header-only tree: `ProcessEvent` impl, `StaticFindObject`/`StaticLoadObject`, `SpawnActor` impl, net driver/channel virtuals, `NMT_*`, `FRepLayout`, GameMode cpp bodies, GAS functions, `FEngineVersion`/`GEngineVersion`, cpp literal anchors. `AActor`/`UNetDriver`/`UNetConnection`/`UWorld`/`UEngine`/`UAbilitySystemComponent` vtables NOT extracted. Routine: find `GUObjectArray` → walk `FuncMap` → read `Func` for each target; confirm `UStruct.ChildProperties`, `FName` size, `FVector` float/double, `net.Iris.UseIrisReplication`; any mismatch = Fortnite fork change.
