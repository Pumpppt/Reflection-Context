# ENUMS_INDEX.md — machine-readable enum value tables index

| File | Engine versions | Contents |
| :--- | :--- | :--- |
| `ENUMS_A.json` | 4.16 | EClassFlags, EObjectFlags, EInternalObjectFlags, EFunctionFlags, EPropertyFlags(CPF macros), EClassCastFlags |
| `ENUMS_B.json` | 4.21 | same set; 4.22 deltas (drops RF_StrongRefOnFrame/HadReferenceKilled) |
| `ENUMS_C.json` | 4.23 | full tables; 4.24 unchanged |
| `ENUMS_D.json` | 4.26 | full tables (FFieldPathProperty added) |
| `ENUMS_E.json` | 5.0 | enum *locations* only (values not re-read → estimate; verify at runtime); 5.1 unchanged |
| `ENUMS_F.json` | 5.2 | full tables; 5.3 unchanged |
| `ENUMS_G.json` | 5.4 | full tables (FOptionalProperty, FVerseValueProperty, UVerseVMClass added); 5.5 unknown |

Format per enum: `{ "enum": "...", "type": "...", "source": "v:path:line", "confidence": "certain|derived|estimate", "values": { "NAME": "hex", ... } }`.

Values are name → hex as written in source. Cast flags are `CASTCLASS_*` (uint64), object flags `RF_*` (uint32), internal flags `EInternalObjectFlags` (int32 bit shifts), property flags `CPF_*` (uint64), function flags `FUNC_*` (uint32), class flags `CLASS_*` (uint32).

Generation boundaries:
- EPropertyFlags becomes a named enum in 4.21 (4.16 uses CPF_* macros only).
- EClassCastFlags is `typedef uint64` in 4.16, `enum : uint64` from 4.21+.
- EInternalObjectFlags drops `HadReferenceKilled` in 4.22; adds `ReachabilityFlag*`/`MaybeUnreachable`/`PendingConstruction` in 5.4.
- EPropertyFlags adds `NonNullable`/`RequiredParm`/`TObjectPtr`/`Experimental*` bits in 5.2/5.4; `FOptionalProperty`/`FVerseValueProperty`/`UVerseVMClass` cast flags in 5.4 (VerseVM).
