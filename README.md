# Polygonal plate (lamina) projections
**AutoCAD Basic Drawings · engineering graphics · branch `polygonal-plates`**

[![Catalogue](https://img.shields.io/badge/Portfolio-Complete%20drawing%20catalogue-7C3AED?style=for-the-badge)](https://github.com/akashbasina02-cloud/AutoCAD-Basic-Drawings/tree/main#drawing-library) [![Drawings](https://img.shields.io/badge/DWG-3%20native%20files-16A085?style=for-the-badge)](#drawing-library) [![Integrity](https://img.shields.io/badge/Inspect-SHA256%20manifest-1594BD?style=for-the-badge)](SHA256SUMS)

Pentagonal and hexagonal plane surfaces.

This branch contains **3 native DWG files**. The original exercise filenames and source drawings are preserved.

An additional [7b backup](7b%20To%20draw%20the%20projections%20of%20a%20hexagon%20of%20side%2030mm%20having%20one%20of%20its%20sides%20in%20HP%20and%20top%20view%20inclined%20at%2065%C2%B0%20to%20the%20VP%20and%20the%20surfaces%20inclined%20at%2035%C2%B0%20to%20the%20HP..bak) is preserved as a `.bak` file (AutoCAD-format header confirmed); it is excluded from the native DWG count.

## Drawing library

| Exercise | Native DWG | Embedded preview |
|---|---|---|
| **6a** — Inclined pentagonal lamina — side 30 mm | [Open original](6a%20To%20draw%20a%20pentagonal%20plate%20of%20side%2030mm%20is%20placed%20with%20one%20side%20on%20the%20HP%20and%20the%20surface%20inclined%20at%20500%20to%20HP%20and%20perpendicular%20to%20VP.%20Draw%20the%20projection%20of%20lamina..dwg) | [![Exercise 6a original preview](exercise-6a-preview.png)](6a%20To%20draw%20a%20pentagonal%20plate%20of%20side%2030mm%20is%20placed%20with%20one%20side%20on%20the%20HP%20and%20the%20surface%20inclined%20at%20500%20to%20HP%20and%20perpendicular%20to%20VP.%20Draw%20the%20projection%20of%20lamina..dwg) |
| **6b** — Inclined hexagonal lamina — side 30 mm | [Open original](6b%20To%20construct%20a%20hexagonal%20plane%20of%20side%2030mm%20side%20has%20a%20corner%20at%2020mm%20from%20VP%20and%2050%20mm%20from%20HP.%20Its%20surface%20is%20inclined%20at%20450%20to%20VP%20and%20perpendicular%20to%20HP.%20Draw%20the%20projection%20of%20lamina..dwg) | [![Exercise 6b original preview](exercise-6b-preview.png)](6b%20To%20construct%20a%20hexagonal%20plane%20of%20side%2030mm%20side%20has%20a%20corner%20at%2020mm%20from%20VP%20and%2050%20mm%20from%20HP.%20Its%20surface%20is%20inclined%20at%20450%20to%20VP%20and%20perpendicular%20to%20HP.%20Draw%20the%20projection%20of%20lamina..dwg) |
| **7a** — Inclined pentagonal sheet — side 25 mm | [Open original](7a%20To%20draw%20the%20projections%20of%20a%20pentagonal%20sheet%20of%2025%20mm%20side%20resting%20on%20VP%20having%20its%20surface%20inclined%20at%20300%20to%20VP.%20it%E2%80%99s%20one%20side%20is%20parallel%20to%20VP%20and%20inclined%20at%20450%20to%20HP..dwg) | [![Exercise 7a original preview](exercise-7a-preview.png)](7a%20To%20draw%20the%20projections%20of%20a%20pentagonal%20sheet%20of%2025%20mm%20side%20resting%20on%20VP%20having%20its%20surface%20inclined%20at%20300%20to%20VP.%20it%E2%80%99s%20one%20side%20is%20parallel%20to%20VP%20and%20inclined%20at%20450%20to%20HP..dwg) |

The published previews are the original 256 × 102 embedded PNG byte streams extracted directly from the matching DWG files. No curves, shapes or dimensions have been generated or redrawn.

## What to inspect

Inspect the true shape and apparent shape of a plate as it changes orientation relative to the projection planes. The archived 7b backup is not counted as a regular DWG.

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
