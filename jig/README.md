# Punching jig and support modules

3D-printed parts that hold the 0.5 mm mesh while you punch it. See [docs/punching.md](../docs/punching.md) for how they're used.

| File | What it is |
|---|---|
| `chad-jig.stl` | The jig, ready to slice and print (78.5 × 78.5 × 20 mm) |
| `chad-support-module.stl` | Support module, ready to slice and print (18.4 × 18.4 × 13.6 mm). **Print 2.** |
| `chad-jig-and-support-module.step` | Both parts as editable CAD (STEP AP242), for Fusion, FreeCAD, Onshape, SolidWorks and others |
| `chad-jig-and-support-module.sc` | Original SolidCraft design file |

## Printing

- Print in **solid black** filament. The black underside of the jig doubles as a dark backdrop for scanning the finished mesh.
- Print **1 jig and 2 support modules**. One support module holds the 3 steel support grids; the other stays empty.

| Part | Layer height | Infill |
|---|---|---|
| Jig | 0.2 mm | 50% |
| Support modules (×2) | 0.1 mm | 100% |

## Fitting the support grids (optional glue)

Optional: when you stack the 3 steel support grids into one support module, put a tiny dab of **Loctite Control Gel** super glue in the corners of the recess, and repeat between grids as needed. It holds the grids snugly in place so they don't shift while you punch.

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
