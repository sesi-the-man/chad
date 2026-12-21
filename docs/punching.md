# Punching your SeedQR

You punch out the black squares of your SeedQR one 5 × 5 zone at a time, following SeedSigner's zone-by-zone transcription screen.

> **Practice with a demo seed first.** Never photograph a mesh that holds your real seed.

## What you need

![Everything you need](../images/punch_01_parts.png)

- **QR mesh** and **3 support grids**: from the JLCPCB sheet ([ordering guide](ordering-jlcpcb.md))
- **Jig** and **2 support modules**: 3D-printed from [`jig/`](../jig/)
- **Punch**: Wilde Tool PR 832, 1/4" prick punch
  - *Recommended, not required:* lightly file down the very tip of the punch first, so the sharp point doesn't roll over after repeated strikes.
- **Hammer**, **needle-nose pliers** and a **SeedSigner**
- Optional: an ultra-fine Sharpie and Loctite Control Gel

## Step 1: Get your SeedQR up on SeedSigner

Chad holds a **25 × 25** SeedQR:
- **12-word seed:** choose **Standard**
- **24-word seed:** choose **Compact**

On SeedSigner: **Home → Seeds →** your seed **→ Backup seed → Export as SeedQR**, choose the 25 × 25 option, accept the caution screen, and choose **Begin 25x25**. SeedSigner now shows the QR code one zone at a time.

## Step 2: Draw zone lines (optional)

![Drawing zone lines](../images/punch_00_zone_lines.png)

Connect the tick marks in the mesh's margins with an ultra-fine Sharpie to outline the 5 × 5 zones. It makes it much easier to keep your place. Rubbing alcohol should remove the marker afterwards (not yet tested).

## Step 3: Build the grid support module

![Building the grid support module](../images/punch_02_grid_module.png)

1. *Optional:* put a tiny dab of **Loctite Control Gel** in each corner of one support module's recess. It helps hold the grids snugly in place.
2. Lay the **3 support grids** into the recess one at a time, lining up the holes. If you're using the glue, repeat the tiny dabs in the corners between grids as needed.
3. **Check it's flush:** the top grid should sit level with the lip of the module.

That's now your **grid support module**. The other module stays empty.

## Step 4: Load the jig

![Loading the jig](../images/punch_03_load_jig.png)

1. Put the **grid support module** in socket **A2**.
2. Put the **empty module** in socket **E5**.
3. Drop the mesh in **right side up**: clipped corner top right, numbers 1–5 across the top, letters A–E down the left.

## Step 5: Punch a zone

![Punching a square](../images/punch_04_punch.png)

1. Look at the zone on SeedSigner. **Black squares get punched. White squares stay.**
2. Center the punch tip on a square and give it **one firm strike** with medium force. Too hard can damage the jig or the supports.
3. The chad drops through the support grids into the jig. Repeat for every black square in the zone.

## Step 6: Move to the next zone

After each zone:

1. **Lift** the mesh straight out of the jig.
2. **Check** the back for chads that didn't fully drop out. Twist them free with needle-nose pliers.
3. **Move** the grid support module to the next zone's socket. Make sure all 3 grids are still flat in the recess.
4. **Drop** the mesh back in.
5. **Punch** the next zone.

**Lift. Check. Move. Drop. Punch.**

Work across each row, then down, in the same order as SeedSigner: 22 zones in all. The three big corner zones are already cut.

![Zone order](../images/punch_05_zone_order.png)

### Zones where the empty module has to move

Near the bottom right, the grid support module would bump into the empty module in E5. In these zones, move the empty module while the mesh is lifted out:

![Moving the support modules](../images/punch_06_module_shuffle.png)

| Zone | Empty module | Grid support module |
|---|---|---|
| A2 → D3 | stays in E5 | moves zone to zone |
| **D4** | **take it out** | D4 |
| **D5** | stays out | D5 |
| **E2** | **put it back in E5** | E2 |
| E3 | stays in E5 | E3 |
| **E4** | **take it out again** | E4 |
| **E5** (last) | stays out | E5 |

## Step 7: Verify it

1. After the last zone, choose **Confirm SeedQR** on SeedSigner and scan the punched mesh against a dark background.
2. You should see **Success: your transcribed SeedQR successfully scanned and yielded the same seed.**
3. **Write down your seed's fingerprint** from SeedSigner's Seeds menu. Whenever you scan this backup in the future, check that the fingerprint matches. You can also write it on the back of the mesh with a Sharpie.

**Tip:** dump the chads out, flip the jig over, and lay the mesh on its solid black underside. It makes a good scanning backdrop.

## Mistakes

Aim for zero: take your time and match every square. If you punch one you shouldn't have, don't panic. A mesh will usually still scan with 3 or 4 mistakes; how many it tolerates depends on where they are. If you've made one or two, step away for a few minutes and finish with fresh eyes.

## Store it

A mesh can be bent or crushed by impact. Store Chad in a safe, a fire safe, or a protective enclosure like the [case](case.md) in this repository.

---

*Provided for informational purposes only, with no guarantees of any kind. See the [Disclaimer](../README.md#disclaimer).*
