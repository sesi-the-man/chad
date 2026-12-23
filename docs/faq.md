# FAQ

**What is Chad?**
A SeedQR backup made of 304 stainless steel. A stencil manufacturer laser-cuts the mesh; you punch out your SeedQR at home. See the [README](../README.md).

**Can I buy one instead of building it?**
Yes. Ready-to-punch Chad kits are available from the creator at the [BTC Hardware Solutions store](https://btc-hardware-solutions.square.site/product/chad-stainless-steel-seedqr-backup/EUAE25JODVXRX6HJ37F5EJ46).

**Do I use it for a 12-word or a 24-word seed?**
Either. Chad holds a 25 × 25 SeedQR: choose **Standard** SeedQR for a 12-word seed, or **Compact** SeedQR for a 24-word seed. A 24-word Standard SeedQR (29 × 29) and a 12-word Compact SeedQR (21 × 21) won't fit.

**Does it only work with SeedSigner?**
Chad is designed around SeedSigner, and the instructions use it throughout. A finished mesh is a standard SeedQR, so other signers and hardware wallets that can scan SeedQR should read it too.

**Why stainless steel, and why 304?**
304 is a common, corrosion-resistant stainless steel that melts at about 1,400–1,450 °C, far above the temperature of a typical house fire. It's also what stencil manufacturers like JLCPCB already cut, which keeps it cheap.

**Is it fireproof? Waterproof?**
We don't know yet. Chad hasn't been fire tested; its expected resistance comes from the material and the design only. See [Fire testing](fire-test-procedure.md), and please share results if you test one.

**Can I make the mesh on my own laser?**
Probably not. The mesh has thousands of 0.12 mm cuts with 0.3 mm bridges in 0.5 mm stainless steel, which takes an industrial fiber laser. Ordering from a stencil service is cheap and reliable. See [ordering](ordering-jlcpcb.md).

**What if I punch the wrong square?**
A punched square can't be put back. A mesh will usually still scan with 3 or 4 mistakes, depending on where they are. If you've made more, start over with a new mesh; each sheet gives you 12.

**What are the support grids and modules for?**
The three stacked steel grids support the mesh right under the square you're punching, so the square breaks out cleanly instead of the mesh bending. The printed modules hold the grids in the jig and move from zone to zone.

**Can someone read my seed from a finished mesh?**
Yes. Anyone who scans it, or photographs it, has your seed. Treat it like a written seed phrase: never photograph it, and store it securely.

**Where should I store it?**
Somewhere that protects it from impact and crushing: a safe, a fire safe, or a protective enclosure like the [case](case.md) in this repository.

**How do I get my seed back if the mesh is damaged?**
Copy the pattern onto paper and scan the copy. See the [recovery guide](recovery.md).

**What about the 1 mm version?**
It's an experimental alternate, sturdier but much more expensive to make. See [Alternate design: 1 mm](alternate-1mm.md).

**Can I sell Chads?**
Yes, the license allows it. Please keep the CHAD lettering, link back to this repository, and consider donating a portion of your sales to the creator (see the [README](../README.md#supporting-the-project)).

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
