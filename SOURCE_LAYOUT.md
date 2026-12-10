# SOURCE_LAYOUT.md — how the Unreal Engine sources are laid out on disk

Scanned: 2026-12-08. Root: `C:\Users\6ril95\source\repos\Nihon\Unreal Engine\`.

## Folder layout

Versions are **separate extracted trees**, one per release branch. Each version folder contains a nested inner folder of the same name, then `Engine/`:

```
<root>\UnrealEngine-<version>\UnrealEngine-<version>\Engine\
    Build\Build.version          <- changelist / branch metadata
    Source\Runtime\...           <- Runtime modules (Core, CoreUObject, Engine, ...)
    Plugins\...                  <- plugins (GameplayAbilities is under Engine\Plugins\Runtime)
    Samples\, Templates\
```

So the source root for version V is:

```
<root>\UnrealEngine-<v>\UnrealEngine-<v>\Engine\
```

All paths in this pack are relative to that `Engine\` root unless stated otherwise.
Example: `Runtime\CoreUObject\Public\UObject\UObjectGlobals.h`.

## Present versions

| Version | Build.version Major.Minor.Patch | BranchName | CompatibleChangelist | Notes |
| :--- | :--- | :--- | :--- | :--- |
| 4.16 | 4.16.3 | (empty, IsPromotedBuild=1) | 3452394 | oldest, baseline |
| 4.19 | 4.19.2 | (empty, IsPromotedBuild=1) | 3944462 | |
| 4.20 | 4.20.3 | ++UE4+Release-4.20 | 4212847 | |
| 4.21 | 4.21.2 | ++UE4+Release-4.21 | 4541578 | |
| 4.22 | 4.22.3 | ++UE4+Release-4.22 | 5660361 | |
| 4.23 | 4.23.1 | ++UE4+Release-4.23 | 8386587 | |
| 4.24 | 4.24.3 | ++UE4+Release-4.24 | 10570792 | last pre-4.25 line |
| 4.26 | 4.26.2 | ++UE4+Release-4.26 | 14830424 | FField migration already done |
| 5.0  | 5.0.3  | ++UE5+Release-5.0 | 19505902 | large world coords (FVector double) |
| 5.1  | 5.1.1  | ++UE5+Release-5.1 | 23058290 | |
| 5.2  | 5.2.1  | UE5 | 25360045 | |
| 5.3  | 5.3.2  | UE5 | 27405482 | Iris replication track |
| 5.4  | 5.4.4  | UE5 | 33043543 | VerseVM appears in CoreUObject |
| 5.5  | 5.5.4  | UE5 | 37670630 | StructUtils public dir appears |

File counts (recursive, all files incl. content/plugins): 4.16: 54060, 4.19: 58090, 4.20: 59713, 4.21: 62235, 4.22: 69568, 4.23: 77057, 4.24: 92945, 4.26: 96347, 5.0: 103431, 5.1: 104553, 5.2: 103652, 5.3: 111580, 5.4: 132953, 5.5: 122200.

## Absent versions

- **4.17, 4.18** — not on disk. See `MISSING_SOURCES.md`.
- **4.25, 4.27** — not on disk. See `MISSING_SOURCES.md`.
- **4.26.1** — same branch as 4.26; the on-disk tree is the 4.26 branch at changelist 14830424 (4.26.2-class). Chapter 2 seasons 6–8 (mapped to 4.26.1) are covered by the 4.26 analysis.
- **5.1.0 and 5.1.1** — single on-disk `UnrealEngine-5.1` tree at 5.1.1 (CompatibleChangelist 23058290); Chapter 4 season 1 (5.1.0) is covered by it.
- **Chapter 3 season 4 ("5.x, no exact branch")** — no source; resolved by interpolation between 5.1/5.2/5.3 in `VERSION_MAP.md`.

## How to read paths in this pack

Example citation: `Engine\Source\Runtime\CoreUObject\Public\UObject\UObjectBase.h:48-90`. The leading `Engine\` is the same for every citation; strip it if your tool root is already `Engine/`.
