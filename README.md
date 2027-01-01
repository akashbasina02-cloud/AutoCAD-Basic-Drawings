# AutoCAD foundations & engineering curves
**AutoCAD Basic Drawings · engineering graphics · branch `cycloids`**

[![Catalogue](https://img.shields.io/badge/Portfolio-Complete%20drawing%20catalogue-7C3AED?style=for-the-badge)](https://github.com/akashbasina02-cloud/AutoCAD-Basic-Drawings/tree/main#drawing-library) [![Drawings](https://img.shields.io/badge/DWG-6%20native%20files-16A085?style=for-the-badge)](#drawing-library) [![Integrity](https://img.shields.io/badge/Inspect-SHA256%20manifest-1594BD?style=for-the-badge)](SHA256SUMS)

Introduction, cycloid, epicycloid, hypocycloid, and involutes.

This branch contains **6 native DWG files**. The original exercise filenames and source drawings are preserved.

## Drawing library

| Exercise | Native DWG | Embedded preview |
|---|---|---|
| **1** — Introduction to AutoCAD | [Open original](1%20Introduction%20to%20AutoCAD.dwg) | [![Exercise 1 original preview](exercise-1-preview.png)](1%20Introduction%20to%20AutoCAD.dwg) |
| **2a** — Cycloid — generating circle Ø40 mm | [Open original](2a%20To%20draw%20a%20cycloid%20of%20given%20diameter%20of%20the%20generating%20circle%20is%2040mm.dwg) | [![Exercise 2a original preview](exercise-2a-preview.png)](2a%20To%20draw%20a%20cycloid%20of%20given%20diameter%20of%20the%20generating%20circle%20is%2040mm.dwg) |
| **2b** — Epicycloid — generating/directing radii 25/75 mm | [Open original](2b%20To%20draw%20an%20Epicycloid%2C%20given%20the%20generating%20and%20directing%20circles%20of%20radii%20%E2%80%9Cr%E2%80%9D%20is%2025mm%20and%20%E2%80%9CR%E2%80%9D%20is%2075mm..dwg) | [![Exercise 2b original preview](exercise-2b-preview.png)](2b%20To%20draw%20an%20Epicycloid%2C%20given%20the%20generating%20and%20directing%20circles%20of%20radii%20%E2%80%9Cr%E2%80%9D%20is%2025mm%20and%20%E2%80%9CR%E2%80%9D%20is%2075mm..dwg) |
| **2c** — Hypocycloid — generating/directing radii 20/65 mm | [Open original](2c%20To%20draw%20a%20Hypocycloid%2C%20given%20the%20generating%20and%20directing%20circles%20of%20radii%20%E2%80%9Cr%E2%80%9D%20is%2020mm%20and%20%E2%80%9CR%E2%80%9D%20is%2065mm.dwg) | [![Exercise 2c original preview](exercise-2c-preview.png)](2c%20To%20draw%20a%20Hypocycloid%2C%20given%20the%20generating%20and%20directing%20circles%20of%20radii%20%E2%80%9Cr%E2%80%9D%20is%2020mm%20and%20%E2%80%9CR%E2%80%9D%20is%2065mm.dwg) |
| **2d** — Involute of a circle — Ø40 mm | [Open original](2d%20To%20draw%20an%20Involute%20of%20given%20diameter%20of%20the%20generating%20circle%20is%2040mm..dwg) | [![Exercise 2d original preview](exercise-2d-preview.png)](2d%20To%20draw%20an%20Involute%20of%20given%20diameter%20of%20the%20generating%20circle%20is%2040mm..dwg) |
| **2e** — Involute of a pentagonal plate — side 30 mm | [Open original](2e%20To%20draw%20an%20Involute%20of%20pentagonal%20plate%20of%2030mm%20side..dwg) | [![Exercise 2e original preview](exercise-2e-preview.png)](2e%20To%20draw%20an%20Involute%20of%20pentagonal%20plate%20of%2030mm%20side..dwg) |

The published previews are the original 256 × 102 embedded PNG byte streams extracted directly from the matching DWG files. No curves, shapes or dimensions have been generated or redrawn.

## What to inspect

Understand rolling-circle constructions and involute geometry; compare the construction guides to the final curve. The filenames provide the exercise inputs, not independently measured drawing results.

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
