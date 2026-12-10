# 00_INDEX.md — UE context pack contents & reading order

Pack root: `ue_context/` (next to the engine trees). Every fact carries `file:line` citations relative to `<v>\<v>\Engine\` and a confidence (`certain`/`derived`/`estimate`). Shipping (Win64) layout assumed unless noted; Fortnite-fork dependencies marked `unknown, verify at runtime`.

## Files by purpose

| File | Purpose |
| :--- | :--- |
| `SOURCE_LAYOUT.md` | how the sources are laid out on disk; which versions found |
| `MISSING_SOURCES.md` | versions/files not on disk; what was estimated |
| `VERSION_MAP.md` | chapter/season → engine map + resolved Ch.3 S4 & straddling ranges |
| `DECISIONS.md` | every decision & assumption made |
| `TASK_BREAKDOWN.md` | work decomposition (execution plan) |
| `ue_<version>.md` | per-version facts (14 files: 4.16 … 5.5); oldest in full, later as deltas |
| `DIFFS.md` | table of changes between consecutive versions (see note) |
| `VTABLES.md` | ordered virtual lists for UObject (+slot formula, preprocessor conditions) |
| `LAYOUTS_*.json` | machine-readable resolved layouts (split by group: A=4.16, B=4.21, C=4.23/4.24, D=4.26, E=5.0/5.1, F=5.2/5.3, G=5.4/5.5) + `LAYOUTS_INDEX.md` |
| `ENUMS_*.json` | enum value tables (same grouping) + `ENUMS_INDEX.md` |
| `SIGNATURES_API.md` | exact signatures of §4.3 targets per version + calling-convention notes |
| `ANCHORS_STRINGS.md` | string anchors per target & version (UE_LOG/ensure/CVar literals, shipping presence) |
| `ANCHORS_STRUCTURAL.md` | structural & reflection anchors per target & version |
| `NET_FLOW.md` | listen/accept/handshake/join/replicate/tick order per generation |
| `GAME_FLOW.md` | GameMode lifecycle per version |
| `PITFALLS.md` | traps: inlined functions, version quirks, conditional members, fork changes |
| `UNKNOWN.md` | source-unanswerable facts + suggested runtime checks |
| `VERIFICATION.md` | cross-checks run (≥15/group) & results |
| `UE_CONTEXT_COMPACT.md` | ≤1500-line self-contained summary for the Nihon AI |
| `UE_CHEATSHEET.md` | ≤2-page daily reference |

## Version grouping used in this pack

A: 4.16 (full) + 4.19, 4.20 (deltas) | B: 4.21 (full) + 4.22 (delta) | C: 4.23 (full) + 4.24 (delta) | D: 4.26 (full) | E: 5.0 (full) + 5.1 (delta) | F: 5.2 (full) + 5.3 (delta) | G: 5.4 (full) + 5.5 (delta)

4.17/4.18/4.25/4.27 absent on disk → bounded by neighbors (see MISSING_SOURCES.md). 4.26.1 covered by the 4.26 tree. 5.1.0/5.1.1 covered by the on-disk 5.1 tree.

## Reading order for the Nihon AI

1. `00_INDEX.md` (this file) → `VERSION_MAP.md` → `SOURCE_LAYOUT.md` → `DECISIONS.md`
2. `UE_CHEATSHEET.md` (daily facts) then `UE_CONTEXT_COMPACT.md` (full summary ≤1500 lines)
3. Deep dives: `ue_<version>.md` for the target version, then `LAYOUTS_*.json`/`ENUMS_*.json`/`VTABLES.md` for offsets/slots/enums
4. Hook/net work: `SIGNATURES_API.md` → `ANCHORS_STRINGS.md`/`ANCHORS_STRUCTURAL.md` → `NET_FLOW.md` → `GAME_FLOW.md`
5. Safety: `PITFALLS.md` → `UNKNOWN.md` → `VERIFICATION.md`

## Generation boundaries a reflection reader must detect

| Boundary | Detection |
| :--- | :--- |
| `UProperty`(UObject) → `FProperty`(FField) | present in 4.26, absent in 4.24 → boundary is 4.25 (not on disk) |
| flat → chunked `FUObjectArray` (NumElementsPerChunk=65536) | chunked from 4.21; flat only 4.16 |
| `GNames` table → `FNamePool` | pool from 4.23; table only 4.16–4.22 |
| `FName` 8 bytes shipping (all versions); +DisplayIndex only editor | `WITH_CASE_PRESERVING_NAME` off in shipping |
| `FVector`/math float → double (Large World Coordinates) | 5.0+ double; 4.x float |
| `FSoftObjectPath` `FName AssetPathName` → `FTopLevelAssetPath AssetPath` | ≤5.0 vs ≥5.1 (`AssetPathName` deprecated 5.1) |
| `UObjectBase` raw pointers → `TNonAccessTrackedObjectPtr` | ≤5.2 vs 5.4+ |
| Iris replication | CVar `net.Iris.UseIrisReplication`; present 5.3+ |

## Confidence key

- `certain`: read directly in the on-disk source (file:line cited).
- `derived`: computed from source; show computation; verify at runtime.
- `estimate`: inferred (say why); verify at runtime.
- `unknown`: not located; see `UNKNOWN.md` for a runtime check.
