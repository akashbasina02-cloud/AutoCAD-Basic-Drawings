# AutoCAD Basic Drawings

<p align="center"><a href="#drawing-library"><img src="readme-overview.svg" width="100%" alt="AUTOCAD BASIC DRAWINGS: 02 Native DWGs; 02 True previews; 04 Integrity checks"/></a></p>

[![Try: Quick start](https://img.shields.io/badge/Try-Quick%20start-16A085?style=for-the-badge)](#drawing-library) [![Inspect: Integrity manifest](https://img.shields.io/badge/Inspect-Integrity%20manifest-7C3AED?style=for-the-badge)](SHA256SUMS) [![SHA256: 4 verified files](https://img.shields.io/badge/SHA256-4%20verified%20files-1594BD?style=for-the-badge)](SHA256SUMS)


**Engineering graphics · 2D CAD · Orthographic projection**

[![CAD](https://img.shields.io/badge/AutoCAD-DWG-DB2777?style=for-the-badge)](#drawing-library) [![Practice](https://img.shields.io/badge/Engineering-Projection-0891B2?style=for-the-badge)](#drawing-workflow)

A small engineering-graphics portfolio containing native DWG drawings from college coursework. The published drawings focus on converting given isometric views into orthographic views.

## Drawing library

| Exercise | Source |
|---|---|
| 12a — Orthographic projection | [Open DWG](12a%20%20To%20draw%20the%20orthographic%20projection%20of%20the%20given%20isometric%20view%20of%20%20the%20object..dwg) |
| 12b — Orthographic projection | [Open DWG](12b%20To%20draw%20the%20orthographic%20projection%20of%20the%20given%20isometric%20view%20of%20the%20object.dwg) |

## Embedded drawing previews

| Exercise 12a | Exercise 12b |
|---|---|
| ![12a DWG preview](orthographic-12a-preview.png) | ![12b DWG preview](orthographic-12b-preview.png) |

The 256 × 102 PNG previews preserve the pixels from the native DWG embedded previews, not generated or redrawn. A repeat check of the two current GitHub DWG binaries confirmed the `AC1032` AutoCAD 2018-format signature and pixel-for-pixel agreement with their published preview PNGs; the stored PNG byte streams are not identical. Open the native DWG to inspect precise geometry and dimensions.

## Drawing workflow
1. Download the DWG, open it in AutoCAD or a compatible DWG viewer.
2. Use Zoom Extents to fit the visible objects; inspect the model space and layouts without modifying the original file.
3. Inspect the view outlines, hidden edges (where present), and projection alignment. For front/top/side views, cross-check shared widths, heights and depths.
4. Use the viewer's layer and object-properties controls to inspect linework and any existing annotations. Confirm the drawing units before measuring; a thumbnail is not a dimensioned drawing.
5. If you need to experiment with editing, save a copy under a new filename first.

## Source integrity and inspection limits

| Source | Bytes | Header | Preview |
|---|---:|---|---|
| Exercise 12a | 61,466 | `AC1032` | 256 × 102, matching embedded pixels |
| Exercise 12b | 43,091 | `AC1032` | 256 × 102, matching embedded pixels |

The [SHA256SUMS](SHA256SUMS) file records hashes for the original DWGs and published PNG previews. Verify downloaded bytes from the repository root on Linux or WSL using:

```bash
sha256sum -c SHA256SUMS
```

On Windows PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'filename.dwg'` and compare against the manifest. These checks establish file identity and thumbnail provenance only; they do not verify complete CAD geometry, tolerances, projection conventions, or manufacturing readiness.

Original coursework setup: decimal units, millimeters, precision 0.00, limits (0,0)–(100,100), grid spacing 10, arrow size 3 and text height 4. These are drafting settings, not verified physical dimensions of the objects.

**Scope:** two submitted drawings; the embedded previews are verified; full geometry requires DWG-compatible software. No manufacturing validation is claimed.

[MIT License](LICENSE) · [Project portfolio](https://github.com/akashbasina02-cloud)
