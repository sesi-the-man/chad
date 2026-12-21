# Alternate design: 1 mm mesh (not the main design)

> **This page is about an alternate, experimental version of Chad. The main design is the 0.5 mm mesh described in the [README](../README.md).** Everything else in this repository (production files, ordering guide, punching guide) is for the 0.5 mm mesh unless it says otherwise.

## Why 1 mm?

A 1 mm thick mesh feels more solid in the hand and bows less while you punch it. The catch is that very few shops can laser-cut the fine slits and bridges of the Chad pattern in steel that thick, and those that can are far more expensive.

## Who made it

[Mekoprint](https://www.mekoprint.com) (micromechanics division, Støvring, Denmark) cut a 1 mm 304 stainless prototype in November 2026:
- the 0.15 mm-bridge version (`CHAD-M10-B15`)
- no visible burrs, flat, with a supplied measuring report and material certificate
- the back side was a little rougher than the front; they offered to improve it, and to make the surface more uniform

## Price

Mekoprint's quote (December 2026):

| Quantity | Price per mesh |
|---|---|
| 500 | $46 |
| 2,000 | $44 |

These are **volume prices** (500 or more pieces). Even at that volume it's roughly **10–15 times the cost** of a 0.5 mm mesh from JLCPCB (about $3–4 each). The price for a small batch isn't known, but is likely much higher. For that reason the 0.5 mm mesh is the main design.

## Design files

The 1 mm files are in their own folder, [`alternate-1mm/`](../alternate-1mm/): three test meshes with 0.15, 0.20 and 0.25 mm bridges, plus a 1 mm support plate. The bridges are narrower than on the 0.5 mm mesh because the steel is twice as thick.

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
