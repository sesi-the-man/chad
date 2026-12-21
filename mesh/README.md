# Mesh design file

`CHAD_mesh_v3_full_pattern.dxf` is one complete 0.5 mm QR mesh with **every cut**, generated directly from the JLCPCB production file in [`production/`](../production/), so the two match exactly.

| Layer | What it is |
|---|---|
| `OUTLINE` | The outer edge of the mesh: 58 × 58 mm with the clipped corner (cut size is about 57.8 mm after the laser kerf) |
| `CUT_THROUGH` | Every internal opening as a closed shape: the pre-cut squares and patterns, the lettering, and every 0.12 mm slit around the punch-out squares |
| `NOTES` | A label only; not cut |

- Units: mm, scale 1:1. Material: 0.5 mm 304 stainless steel.
- The small gaps between slits are deliberate **retaining bridges (about 0.3 mm)**. They hold each square in place until it's punched. Don't join them.
- Use this file to send the mesh to a laser shop other than JLCPCB, or as a starting point for changing the design. For JLCPCB, use the ready-made panel in [`production/`](../production/).

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
