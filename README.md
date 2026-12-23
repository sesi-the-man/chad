<p align="center">
  <img src="images/chad_logo.svg" alt="Chad" width="440">
</p>

<p align="center"><b>A laser-cut stainless steel SeedQR backup, punched by hand.</b></p>

<p align="center">
  <img src="images/chad_photo_filled_mesh.jpg" alt="A Chad mesh with a SeedQR punched out, held up to the light" width="440">
</p>

## What it is

Chad is a 304 stainless steel SeedQR backup. A stencil manufacturer laser-cuts the QR mesh; you punch out your SeedQR at home with a punch, a hammer and a printed jig. When it's done and placed against a dark background, the mesh scans like any SeedQR.

Chad is built around [SeedSigner](https://seedsigner.com): its zone-by-zone SeedQR transcription screen matches the mesh's 1–5 / A–E zones, and the instructions here use it throughout. Other signers and hardware wallets that support the SeedQR standard can scan a finished mesh too.

The parts:

| Part | What it is | Where it comes from |
|---|---|---|
| **QR mesh** | 58 × 58 mm, 0.5 mm 304 stainless steel. A full 25 × 25 SeedQR grid with the finder, timing and alignment patterns already cut through. Every data square is pre-cut and held in place by bridges until you punch it out. Columns 1–5 and rows A–E mark the 5 × 5 zones used by SeedSigner. | Laser-cut by JLCPCB ([`production/`](production/)) |
| **Support grids (3)** | 14 × 14 mm 0.5 mm stainless plates, stacked three high to support the mesh under the zone you're punching. | Cut on the same sheet as the meshes |
| **Jig** | Holds the mesh in place while you punch, and catches the punched-out squares. | 3D-printed ([`jig/`](jig/)) |
| **Support modules (2)** | Small printed blocks that sit in the jig under the mesh. One holds the 3 support grids and moves from zone to zone; the other stays empty. | 3D-printed ([`jig/`](jig/)) |
| **Punch** | Wilde Tool **PR 832** 1/4" prick punch. | Bought ([Wilde Tool](https://www.wildetool.com)) |

You'll also need a hammer, needle-nose pliers and a SeedSigner.

## Why it's made at a laser cutting service

The mesh has thousands of cuts 0.12 mm wide, separated by bridges about 0.3 mm wide, all in 0.5 mm stainless steel. That's industrial fiber-laser work. Stencil makers like JLCPCB cut these patterns every day; JLCPCB lists a minimum opening size of 0.08 mm and a cutting tolerance of ±0.003 mm.

Most hobby lasers can't do this. Diode and CO₂ lasers generally can't cut stainless steel at all, and small desktop fiber lasers are built for engraving metal, not cutting it this finely. If your laser can't hold those widths, the bridges will be too weak (squares fall out on their own) or too strong (squares won't punch out cleanly). Ordering from a stencil service is cheap and gets it right.

## How to build one

1. **Order meshes.** Upload the panel in [`production/`](production/) to JLCPCB as a laser-cut SMT stencil, 0.5 mm thick. One sheet gives you 12 meshes and 20 support grids, cut out and ready to use. [docs/ordering-jlcpcb.md](docs/ordering-jlcpcb.md) walks through every setting.
2. **Mark your zones (optional, helps a lot).** Use a fine-point Sharpie to draw lines along the zone boundaries (1–5, A–E) on the mesh. It makes it much easier to keep your place while punching. Rubbing alcohol should remove the marker afterwards (not yet tested).
3. **Print the jig and 2 support modules** from [`jig/`](jig/) in solid black filament.
4. **Punch out your SeedQR** with the Wilde PR 832 punch and a hammer, zone by zone, following SeedSigner's transcription screen. Full steps: [docs/punching.md](docs/punching.md).
5. **Store it** in a safe, a fire safe or a protective enclosure. If it's ever damaged, the [recovery guide](docs/recovery.md) shows how to copy the pattern to paper and get your seed back.

A first build costs roughly $100 for 12 meshes, including the punch and filament. See [docs/build-cost.md](docs/build-cost.md). Questions? See the [FAQ](docs/faq.md).

**Rather not order and print the parts yourself?** Ready-to-punch Chad kits are available from the creator at the [BTC Hardware Solutions store](https://btc-hardware-solutions.square.site/product/chad-stainless-steel-seedqr-backup/EUAE25JODVXRX6HJ37F5EJ46).

<p align="center">
  <img src="images/chad_photo_mesh_on_box.jpg" alt="A finished mesh on a dark background" width="400">
</p>

*The QR codes in these photos are test seeds. Never photograph or share a mesh that holds a real seed.*

## The design

<p align="center">
  <img src="images/chad_mesh_v3.png" alt="Chad mesh v3 cut pattern" width="420">
</p>

| Folder | What's in it |
|---|---|
| [`mesh/`](mesh/) | Full cut pattern of one mesh (DXF), for other laser shops or for editing |
| [`production/`](production/) | Ready-to-order JLCPCB panel (Gerber): 12 meshes + 20 support grids |
| [`jig/`](jig/) | 3D-printable punching jig and support modules (STL, STEP, SolidCraft) |
| [`case/`](case/) | Optional protective case (DXF), early stage |
| [`alternate-1mm/`](alternate-1mm/) | **Alternate** 1 mm mesh files (not the main design) |
| [`docs/`](docs/) | [Ordering from JLCPCB](docs/ordering-jlcpcb.md), [Punching your SeedQR](docs/punching.md), [Recovery](docs/recovery.md), [Build cost](docs/build-cost.md), [FAQ](docs/faq.md), [Fire testing](docs/fire-test-procedure.md), [Case](docs/case.md), [Alternate 1 mm design](docs/alternate-1mm.md) |
| [`templates/`](templates/) | Printable recovery sheet (PDF) for copying a mesh to paper |
| [`images/`](images/) | Logo, photos and drawings |

## Alternate design: 1 mm mesh

A thicker 1 mm version has been prototyped by a Danish precision laser shop. It's sturdier, but it's far more expensive: the volume quote was $44–46 per mesh at 500–2,000 pieces, roughly 10–15 times the 0.5 mm mesh. The price for a small batch isn't known, but is likely much higher. It's documented separately so the two are never confused: [docs/alternate-1mm.md](docs/alternate-1mm.md). **Unless a page says otherwise, everything in this repository is for the 0.5 mm mesh.**

## Protective case (optional, early stage)

There's a simple four-piece stainless case design in [`case/`](case/). It's included for anyone who wants to try it, but it's very much optional: no case has been riveted together and tested yet. See [docs/case.md](docs/case.md).

## Fire testing

Chad hasn't been fire tested yet. Its expected heat resistance comes from the material (304 stainless steel melts at about 1,400–1,450 °C) and the design, not from real-world tests.

Testing assumes the mesh is stored inside something that protects it from impact (a safe, a fire safe, or an enclosure like the case in this repo), so the tests are about heat alone. The goal isn't for the mesh to scan after a fire. It's for the pattern to stay readable, so the SeedQR can be copied to paper and recovered. You don't need a kiln to help test: a fireplace or fire pit and a good thermometer will do. See the [fire test guide](docs/fire-test-procedure.md), and please share your results with the [fire test report form](https://github.com/sesi-the-man/chad/issues/new?template=fire-test-report.yml).

## Supporting the project

If Chad is useful to you, tips are appreciated:

Lightning: **sesi_the_man@walletofsatoshi.com**

Buying a kit from the [BTC Hardware Solutions store](https://btc-hardware-solutions.square.site/product/chad-stainless-steel-seedqr-backup/EUAE25JODVXRX6HJ37F5EJ46) supports the project too.

**Building and selling Chad?** You're welcome to. If you do, please consider donating a portion of your sales back to the creator at the address above. It's voluntary, but it helps keep the design improving and the documentation up to date.

## License

- Hardware design files: [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt)
- Documentation and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

If you share or build on Chad, please keep the "CHAD" lettering and credit this repository. See [LICENSE.md](LICENSE.md); full license texts are in [`LICENSES/`](LICENSES/).

## Disclaimer

This repository and everything in it (designs, files, instructions, prices, test procedures and any other information) is provided **for informational purposes only**, **"as is"**, with **no guarantees or warranties of any kind**, express or implied. That includes any warranty of fitness for a particular purpose, durability, fire or water resistance, or protection of funds.

- Nothing here is a claim that Chad will protect a seed phrase, survive a fire, or prevent loss of funds.
- Prices, supplier behavior and settings described here may be out of date or wrong.
- Anyone who makes, sells, buys or uses Chad, or acts on any information here, does so entirely at their own risk.
- The authors and BTC Hardware Solutions accept no liability for any loss or damage of any kind, including loss of bitcoin or other funds, arising from use of this repository or anything made from it.
- Anyone who sells Chad is independent and solely responsible for what they make and sell.
