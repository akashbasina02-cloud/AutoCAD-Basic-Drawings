# Straight-line projections
**AutoCAD Basic Drawings · engineering graphics · branch `lines-projections`**

[![Catalogue](https://img.shields.io/badge/Portfolio-Complete%20drawing%20catalogue-7C3AED?style=for-the-badge)](https://github.com/akashbasina02-cloud/AutoCAD-Basic-Drawings/tree/main#drawing-library) [![Drawings](https://img.shields.io/badge/DWG-2%20native%20files-16A085?style=for-the-badge)](#drawing-library) [![Integrity](https://img.shields.io/badge/Inspect-SHA256%20manifest-1594BD?style=for-the-badge)](SHA256SUMS)

Orthographic projections of straight lines in different positions.

This branch contains **2 native DWG files**. The original exercise filenames and source drawings are preserved.

## Drawing library

| Exercise | Native DWG | Embedded preview |
|---|---|---|
| **4a** — Straight-line projections in multiple positions | [Open original](4a%20To%20draw%20the%20projections%20of%20the%20straight%20line%20in%20the%20below%20mentioned%20positions..dwg) | [![Exercise 4a original preview](exercise-4a-preview.png)](4a%20To%20draw%20the%20projections%20of%20the%20straight%20line%20in%20the%20below%20mentioned%20positions..dwg) |
| **4b** — Straight-line projections — exercise 4b | [Open original](4b%20To%20draw%20the%20projections%20of%20the%20following..dwg) | [![Exercise 4b original preview](exercise-4b-preview.png)](4b%20To%20draw%20the%20projections%20of%20the%20following..dwg) |

The published previews are the original 256 × 102 embedded PNG byte streams extracted directly from the matching DWG files. No curves, shapes or dimensions have been generated or redrawn.

## What to inspect

Compare the reference line, projector alignment, and apparent lengths of each view. The short original exercise 4b filename does not specify the detailed positions.

1. Download and open a native drawing in AutoCAD or a compatible DWG viewer.
2. Use Zoom Extents and inspect model-space linework, views and annotations.
3. Confirm units before measuring; examine object properties and layers without editing the original.
4. Save a separate copy first if experimenting with commands.

## Reproducible integrity check

All source DWG blobs in this branch were fetched from GitHub; their byte sizes and Git object hashes matched the branch tree, their `AC1032` headers were confirmed, and the embedded PNGs decoded successfully. The checked-in [SHA256SUMS](SHA256SUMS) file records source and preview SHA-256 hashes.

```bash
sha256sum -c SHA256SUMS
```

Use `Get-FileHash -Algorithm SHA256 -LiteralPath "file.dwg"` on Windows PowerShell instead. These are source-identity and thumbnail checks, not full CAD geometry, tolerance, projection-standard or manufacturing validation.

[Complete eight-branch catalogue](https://github.com/akashbasina02-cloud/AutoCAD-Basic-Drawings/tree/main#drawing-library) · [MIT License](LICENSE) · [Project portfolio](https://github.com/akashbasina02-cloud)
