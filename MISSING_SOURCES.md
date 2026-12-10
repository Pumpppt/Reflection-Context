# MISSING_SOURCES.md — what is not on disk and what was done about it

| Missing version | Needed for | Closest on-disk version used | What is estimated / unknown |
| :--- | :--- | :--- | :--- |
| 4.17 | Chapter 1 season 1 (4.16–4.19 range) | 4.16 (lower bound) and 4.19 (upper bound) | Exact 4.17/4.18 member layouts. Anything that changed between 4.16 and 4.19 is called out in `DIFFS.md`; positions inside the range are bounded by those two endpoints. |
| 4.18 | Chapter 1 season 1 (4.16–4.19 range) | 4.16 and 4.19 | Same as above. |
| 4.25 | FField migration boundary (UProperty → FProperty happened in 4.25) | 4.24 (last UProperty-line) and 4.26 (first on-disk FField line; no 4.25 snapshot) | The exact change set between 4.24 and 4.26 is a **merge** of the real 4.25 delta and the 4.26 delta. Diffs are labelled `4.24→4.26 (contains 4.25)`. Exact 4.25 intermediate states are unknown. |
| 4.27 | (not in the chapter table; listed as "if present") | n/a — not present | Nothing written; treat 4.27 as ≈ 4.26 plus unrelated changes. |
| Chapter 3 season 4 ("5.x") | Chapter 3 season 4 | 5.1/5.2/5.3 (interpolated) | Exact engine unknown by design. See `VERSION_MAP.md` for the resolution reasoning. |
| 5.1.0 (exact) | Chapter 4 season 1 | on-disk 5.1.1 | Treated as 5.1. |
| Fortnite fork sources | Fortnite-internal changes | n/a | Everything the Fortnite fork changes (class layout, stripped logging, custom net driver, EAC, etc.) is marked `unknown, verify at runtime`. See `UNKNOWN.md`. |
| Pre-compiled binaries / PDBs | Symbol-level confirmation | n/a | No binaries are present; all offsets are source-derived formulas, not measured addresses. |

## Notes

- All other versions in section 1 of the brief (4.16, 4.19 … 5.5) are present and were analysed from source.
- "Nearest version" values are only used for estimates and are always labelled `estimate` with the reasoning. No fact marked `certain` depends on a missing version.
- The on-disk 4.26 tree (CompatibleChangelist 14830424, 4.26.2-class) is used for both 4.26 and the 4.26.1 mapping.
