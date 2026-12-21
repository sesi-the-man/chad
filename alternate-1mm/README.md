# Alternate design: 1 mm mesh files

> **Not the main design.** These files are for the experimental 1 mm version. For the main 0.5 mm mesh, see [`production/`](../production/) and the [README](../README.md).

All files are DXF, units mm, finished (as-cut) size. Layer `OUTLINE` is the outer edge, `CUT_THROUGH` is every internal opening, and `NOTES` is a label only (not cut).

| File | Part | Material | Slits | Bridges |
|---|---|---|---|---|
| `CHAD-M10-B15.dxf` | QR mesh (test) | 1.0 mm 304 stainless | 0.15 mm | 0.15 mm |
| `CHAD-M10-B20.dxf` | QR mesh (test) | 1.0 mm 304 stainless | 0.15 mm | 0.20 mm |
| `CHAD-M10-B25.dxf` | QR mesh (test) | 1.0 mm 304 stainless | 0.15 mm | 0.25 mm |
| `CHAD-P.dxf` | Support plate | 1.0 mm 304 stainless | – | – |

- The three mesh files are identical apart from bridge width and a small dot-matrix tag (15 / 20 / 25) in the bottom-left border.
- Mesh outline 57.8 × 57.8 mm, 2 bridges per square, about 1,000 openings per part.
- Because the steel is twice as thick, the bridges are narrower than on the 0.5 mm mesh (about 0.30 mm), so the squares still punch out.
- The prototype Mekoprint cut was the **0.15 mm bridge** version (`CHAD-M10-B15`).
- Cutting these needs a precision or micro laser (fine fiber, pulsed or ultrafast). Standard sheet-metal fiber lasers won't hold these features.

See [docs/alternate-1mm.md](../docs/alternate-1mm.md) for cost and background.

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
