# Ordering meshes from JLCPCB

Chad meshes are made as laser-cut **SMT stencils** at [JLCPCB](https://jlcpcb.com). A stencil is a flat sheet of stainless steel with a pattern cut through it, which is exactly what the mesh is.

One order of the file in [`production/jlcpcb-380x280/`](../production/jlcpcb-380x280/) gets you **12 QR meshes and 20 support grids**, cut out as loose parts.

## Before you start

Zip the two files in `production/jlcpcb-380x280/` together (`qr_mesh_v3-F_Paste.gtp` and `qr_mesh_v3-Edge_Cuts.gko`).

## Order settings

Go to JLCPCB's quote page (https://jlcpcb.com/quote), choose **SMT Stencil**, and go through the form top to bottom:

| # | Setting | Choose |
|---|---|---|
| 1 | Add gerber file | Upload your zip. No picture preview appears; that's normal. |
| 2 | Framework | No |
| 3 | Step Stencil | No |
| 4 | Nano-Coating | No |
| 5 | Stencil Side | Top only |
| 6 | Dimensions | **Standard Size → 380*280** (not Custom Size; a smaller custom size costs more) |
| 7 | Stencil Qty | 1 |
| 8 | Thickness | **Select by Customer → 0.5** |
| 9 | Stencil Process Type | Solder paste stencil |
| 10 | Multiple PCBs on one stencil | No |
| 11 | Polishing Process | Sanding |
| 12 | Fiducials | No Fiducial |
| 13 | Confirm Production file | **Yes** (defaults to No) |
| 14 | Engrave Text | No |
| 15 | Stencil Aperture Openings | **1:1 as per Paste Layer** (defaults to JLCPCB's standard) |
| 16 | Package Box | Either. A blank box is more discreet. |
| 17 | Stencil Remark | See below |

### Stencil Remark

The remark box is limited to 200 characters. Paste this:

```
Cut-through only, 1:1 apertures, do not modify. Gaps between slits are intended 0.3mm bridges, do not join. Parts untabbed, loose OK. No fiducials. Acid pickle only, no water polish.
```

### After you order

- With **Confirm Production file: Yes**, JLCPCB sends you their production file to approve before cutting. Check that it shows 12 meshes and 20 small grids and that nothing was "fixed".
- **Finish:** the best finish we've had is a light matte grey from acid pickling only. If yours matters to you, ask for it in the remark (above) and again in a short email to JLCPCB support with your order number.

## What it costs

From JLCPCB's quote page in December 2026, shipped to the US:

| Item | Price |
|---|---|
| 380 × 280 stencil | $7.22 |
| 0.5 mm thickness | $9.93 |
| Shipping (UPS, DDP) | about $30 |

Then expect **one or more supplemental charges** after JLCPCB reviews the file. They email you, and you pay before production starts. On our own test order of this exact panel, the supplement was **$22.80**. US import duties on stencils were also high in late 2026.

Prices and fees change. Treat these as a rough guide and check the quote page.

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
