# Digitalli box holder: self-centering UV printer jig (5x)

3D-printable open-bottom jig that centers five 90.5-91.5 x 21-23 mm boxes (standing on edge) on a UV printer bed,
using printed leaf springs with grooved bumps. It mounts with 4 x M4 on a 100 x 200 mm grid.

![preview](images/preview_5x_v14.png)
![pocket](images/pocket_detail_v14.png)

- Print: `print/selfcenter_holder_5x_v14.3mf` (PETG, no supports)
- Edit: `model/selfcenter_holder_5x_v14.sc` (SolidCraft, fully parametric)

## Parts and names

| Name | What it is | Parameters |
|---|---|---|
| **Frame** | The whole printed holder: a 15 mm tall, open-bottom rectangle that sits flat on the printer bed. | `H`, `TX`, `TY` |
| **Pocket** | One of the 5 through-openings a box stands in (94 x 24.5 mm). It has no floor, so the box stands on the bed. | `n`, `bx`, `by`, `clr`, `cx`, `cy` |
| **Divider** | The wall between two neighbouring pockets. It holds two springs back to back, one for each pocket. | `div`, `pitch` |
| **Backbone** | The solid core in the middle of a divider (and of the outer long walls) that the springs are anchored to. | `back`, `outer` |
| **Outer wall** | The solid outside wall of the frame: `outer` on the long sides, `outerE` on the short ends. | `outer`, `outerE` |
| **Long spring** | A thin flexible wall (0.8 mm) along the long side of a pocket, with a slot behind it so it can bend. Each long side has two, split by the **web**. | `leaf`, `Ls` |
| **End spring** | The same kind of flexible wall on the short end of a pocket, one per end. | `leafE` |
| **Spring slot** | The 2 mm (long side) or 1.5 mm (end) gap behind a spring that lets it flex. It also sets how far the spring can travel. | `slot`, `slotE` |
| **Web** | The 3 mm solid bridge in the middle of each long side, between the two long springs. It anchors both springs. | `web` |
| **Bumper** | The raised pad (8 mm wide, 2 mm high) on a spring that actually touches the box. Opposite bumpers push the box to the centre. Long-side bumpers are 24 mm from the pocket corners; end bumpers are centred. | `bump`, `bw`, `cdist`, `bsp` |
| **Grooves / ribs** | Two vertical grooves (1 x 0.6 mm) in each bumper's contact face, leaving 3 ribs that grip the box. | `gw`, `gd`, `gsp` |
| **Lead-in chamfer** | The 1.5 mm bevel on top of each bumper, so a box slides in from above without catching. | (fixed 1.5 mm) |
| **Screw tab** | The 4 rounded 5 mm-thick lugs on the short ends, each with an M4 clearance hole, on a 100 x 200 mm grid. | `sT`, `sd`, `sp`, `sR` |
| **Corner fillets** | The 4 mm rounded outer corners of the frame. | (fixed 4 mm) |

Off by default in the model (suppressed, can be switched back on): **magnet tabs** (19.5 mm magnet pockets with a 1 mm floor), **through-frame screw holes** (100 x 100 mm square) and the **test-thinning cuts** from the 2-pocket spring test.

![bumper detail](images/bump_detail_v5.png)

See [AGENTS.md](AGENTS.md) for the design details, parameters and change workflow.
