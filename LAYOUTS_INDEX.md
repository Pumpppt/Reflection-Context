# LAYOUTS_INDEX.md — machine-readable layouts index

The machine-readable layouts are split into small per-group JSON files (to keep each file readable):

| File | Engine versions covered | Notes |
| :--- | :--- | :--- |
| `LAYOUTS_A.json` | 4.16 | Full baseline. 4.19/4.20 share this layout with only member-order/atomic deltas (see `ue_4.19.md`, `ue_4.20.md`). |
| `LAYOUTS_B.json` | 4.21 | 4.22 shares this layout with deltas (FStructBaseChain, TNameEntryArray 2M->4M, RF_StrongRefOnFrame/HadReferenceKilled removed). |
| `LAYOUTS_C.json` | 4.23 | 4.24 shares this layout (hash-compare identical on Stack.h/SoftObjectPath.h; other headers line-shift only; see `ue_4.24.md`). |
| `LAYOUTS_D.json` | 4.26 | FField/FProperty migration DONE here (present in 4.26, absent in 4.24). 4.25 absent on disk — migration boundary in (4.24, 4.26]. |
| `LAYOUTS_E.json` | 5.0 | 5.1 shares this layout (UE_FNAME_OUTLINE_NUMBER macro added, no layout change). LWC: FVector/FRotator/FQuat/FTransform = double. |
| `LAYOUTS_F.json` | 5.2 | 5.3 shares this layout (Iris added; no object-layout change). FSoftObjectPath = FTopLevelAssetPath AssetPath + SubPathString. |
| `LAYOUTS_G.json` | 5.4 | 5.5 shares this layout (StructUtils added; VerseVM both; no object-layout change). 5.4 runtime C++ FVector float (estimate; LWC double shader-only). |

## How to read a record

```
{ "struct": "UStruct", "members": [ { "name": "...", "type": "...", "size": N, "align": N, "offset_formula": "...", "condition": "...", "source": "5.x:path:line", "confidence": "certain|derived|estimate" } ], "size_formula": "...", "notes": "..." }
```

- `offset_formula` is the ordered-member offset on 64-bit shipping Win64 (pointers=8 bytes), NOT a bare address.
- `condition` names the preprocessor flag that gates the member (e.g. `#if STATS`, `#if WITH_CASE_PRESERVING_NAME`, `#if WITH_EDITORONLY_DATA`). Off = shipping default unless noted.
- `size`/`align` are in bytes.
- Citations are relative to `<v>\\<v>\\Engine\` (e.g. `5.0:Runtime/CoreUObject/Public/UObject/UObjectBase.h:215`).

## Coverage status

Complete (certain/derived): UObjectBase, UObjectBaseUtility, UStruct, UFunction, UClass, UPackage, FField, FProperty (all subclasses incl. cast flags), UObjectArray/FUObjectItem/NumElementsPerChunk/GUObjectArray, FName/FNameEntry/FNamePool/decode, FWeakObjectPtr/TWeakObjectPtr/FLazyObjectPtr/TLazyObjectPtr/FSoftObjectPath/TSoftObjectPtr/TSubclassOf/TScriptInterface/FObjectPtr, FFrame/FNativeFuncPtr/GNatives/exec macros, Math (TArray/TSparseArray/TSetElement/FString/FText/FGuid/FVector/FRotator/FQuat/FTransform/FLinearColor/FColor/FMalloc/FMemory).

Partial / UNKNOWN: Engine-framework key members (AActor/UWorld/UEngine net-role members, FActorSpawnParameters), full Networking structs (UNetDriver/UNetConnection/UChannel/UActorChannel/FNetViewer/FRepLayout), FText/FString/FGuid detailed members (some groups), GAS structs (FGameplayAbilitySpec etc.). See per-version `ue_<version>.md` and `UNKNOWN.md` for what is missing and the runtime check to resolve it.

## Generation boundaries (practical for a reflection reader)

- `UProperty`(UObject-derived) → `FProperty`(FField-derived): present in 4.26, absent in 4.24 → boundary is 4.25 (not on disk).
- Flat `FFixedUObjectArray` → chunked `FChunkedFixedUObjectArray` (NumElementsPerChunk=65536): chunked present in 4.21+; flat only in 4.16.
- Old `GNames` table → `FNamePool`: pool present in 4.23+; table only in 4.16-4.22.
- `FName` 8 bytes (ComparisonIndex+Number) shipping in all versions; DisplayIndex 12th byte only under WITH_CASE_PRESERVING_NAME (editor).
- `FVector`/math double (Large World Coordinates): 5.0+; float in 4.x.
- `FSoftObjectPath`: `FName AssetPathName` (≤5.0) → `FTopLevelAssetPath AssetPath` (≥5.1; AssetPathName accessor deprecated 5.1).
- `UObjectBase.ClassPrivate/OuterPrivate` raw pointers (≤5.2) → `TNonAccessTrackedObjectPtr<>` (5.4+).
- Iris (`net.Iris.UseIrisReplication`) present 5.3+; absent ≤5.2.
