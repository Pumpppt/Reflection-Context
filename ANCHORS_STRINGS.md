# ANCHORS_STRINGS.md — string anchors per target & version (4.1)

Shipping rule: `UE_LOG` with verbosity > Warning is compiled out unless `FORCE_USE_LOGGING_IN_SHIPPING`; `ensure()` compiles out in shipping (AssertionMacros.h, `#if !UE_BUILD_SHIPPING`); `check()` stays (crash). Literal strings below are header-declared locations; `.cpp` bodies are NOT in the source tree → cpp-literal anchors mostly UNKNOWN. Marked unique where the literal appears to single out one function.

Confirmed anchors (headers only):

| Target | Version | String | File:line | In shipping? | Unique? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UObject::ProcessEvent` | 4.16 | (no literal; dispatch via `Func`) | ScriptCore.cpp:1137 | n/a | — |
| `UObject::ProcessEvent` | 4.26 | (no literal) | ScriptCore.cpp:1822 | n/a | — |
| `UObject::ProcessEvent` | 5.0 | (no literal) | ScriptCore.cpp:1837 | n/a | — |
| `StaticFindObject` / `StaticFindObjectFast` / `StaticLoadObject` | 4.16 | (declared; cpp literals unknown) | UObjectGlobals.h:188-221 | yes | — |
| `UWorld::GetMaxTickRate` | 4.16 | (no literal) | Engine.h:1796 | yes | — |
| `ensure()` compile-out | all | (AssertionMacros.h `#if !UE_BUILD_SHIPPING`) | AssertionMacros.h:190 | out | — |

All other §4.3 string anchors (UE_LOG messages inside `SpawnActor`, `InitListen`, `TickFlush`, `ServerReplicateActors`, `SendRawBunch`, `ReplicateActor`, `NotifyAcceptingConnection`, `PreLogin`/`Login`/`PostLogin`/`SpawnDefaultPawnFor`/`ReadyToStartMatch`, `GiveAbility`/`InternalTryActivateAbility`, `FEngineVersion` getters, console-variable names/descriptions, stat names) are UNKNOWN: the `.cpp` implementations are not in the on-disk header-only tree, and no literal strings were located in the headers read. See `UNKNOWN.md` for a runtime check (scan `.rdata`/strings for the function's neighboring literals at runtime).

### Recommended runtime string-anchor discovery (consumer)
Because header-only strings are insufficient, the consumer should at runtime:
1. Resolve `GUObjectArray` (global, see LAYOUTS) and walk it to find the `UClass` for `UObject`/`UFunction`/`UWorld`.
2. Read each `UFunction`'s `Func` native pointer and `FriendlyName`/`GetName` to locate `ProcessEvent`, `StaticFindObject`, `SpawnActor`, etc. by name.
3. Scan the code section around each resolved function for unique literal strings (UE_LOG format strings, ensure/check messages) and record them as the build-specific anchors. Strings are stable across patches for a given branch; re-derive per Fortnite build.
