# AGENTS.md: Self-centering UV printer holder

Instructions and context for AI agents (and humans) working on this repository.

## What this is
A 3D-printable, open-bottom jig that holds **5 boxes** (nominal 90 x 90 x 22 mm, measured 90.5-91.5 x 21-23 mm)
standing on their 90 x 22 mm edge on the bed of a **UV printer** (max print height 100 mm). The boxes sit
**directly on the printer bed**, so the jig has no floor. Printed leaf springs with grooved bumps center each box
in both directions, so every box ends up at the same spot for the UV print. The jig screws to the bed with **4 x M4**
on a **100 x 200 mm** grid.

## Files
| Path | What |
|---|---|
| `model/selfcenter_holder_5x_v14.sc` | Parametric SolidCraft design: **source of truth**. Edit this. |
| `model/selfcenter_holder_5x_v14.step` | STEP export for other CAD tools (not parametric) |
| `print/selfcenter_holder_5x_v14.3mf` / `.stl` | Print-ready mesh, lying flat at Z = 0 |
| `images/` | Preview, measured pocket close-up, grooved-bumper detail |
| `archive/` | 2-pocket spring-thickness test print (1.2 vs 0.8 mm, magnet variant) and the v1 build script |

Part names (frame, pocket, divider, backbone, long/end spring, spring slot, web, bumper, grooves, lead-in chamfer, screw tab) are defined in README.md; use those words.

## Current design (v14)
- Overall 112 x 212 x 15 mm (frame 105.6 x 166.1 mm plus 4 screw tabs). Frame height `H` = 15 mm.
- 5 pockets of 94 x 24.5 mm on a 32.5 mm pitch along Y.
- **Long sides:** two 45.5 mm spring slots per side split by a 3 mm web; 0.8 mm spring wall (`leaf`), 2 mm slot (`slot`).
  Two bumps per side, 8 mm wide, 2 mm proud, **24 mm from the pocket corners** (`cdist`), off-center on their springs (requested).
  Gap between opposing bumps is 20.5 mm, so boxes 21-23 mm are centered.
- **Short ends:** one spring per end, 0.8 mm wall (`leafE`), 1.5 mm slot (`slotE`), one centered bump.
  Gap between end bumps is 90.0 mm, so boxes 90.5-91.5 mm are centered.
- Every bump has 2 vertical grooves (1 x 0.6 mm, so 3 ribs) and a 1.5 mm lead-in chamfer on top.
- **Mounting:** 4 tabs on the short ends, 5 mm thick, 4.5 mm clearance holes for M4, at x = +/-50, y = +/-100 mm.

## Key parameters (SolidCraft user parameters)
`bx` 91, `by` 21.5 (nominal box sizes the pocket is built around), `clr` 1.5 (pocket clearance per side), `bump` 2,
`bw` 8, `n` 5 pockets, `H` 15, `leaf`/`leafE` 0.8, `slot` 2, `slotE` 1.5, `web` 3, `cdist` 24 (bump to corner),
`gw`/`gd`/`gsp` groove width/depth/spacing, `sd` 4.5 (screw hole), `sp` 100 (screw grid; holes at x = +/-sp/2, y = +/-sp), `sT` 5 (tab thickness).
Derived: `cx = bx + 2*clr`, `cy = by + 2*clr`, `bsp = cx - 2*cdist - bw`, `Ls = cx/2 - web/2`, `slc = (web+Ls)/2`.

Suppressed in the timeline but kept, so they can be switched back on: magnet corner tabs (19.5 mm pockets with a 1 mm floor),
through-frame screw holes on a 100 x 100 mm square, and the 0.8 mm test-thinning cuts.

## How to change it (agents)
1. Open `model/*.sc` in SolidCraft (the MCP server can only open files from its allowed folders; copy the file there first).
2. Change parameters with `parameters.change`; avoid editing geometry directly. Patterns and mirrors follow the parameters.
3. Before each change, work out the expected volume by hand and pass it to `batch` as `expect`. Every revision so far matched to within 0.001 %.
4. Export with `file.export {lay_on_print_faces:true, quality:"fine"}` to `.3mf` + `.stl`, also `.step`, and `save` the `.sc`. Bump the version number.
5. Re-render the previews into `images/`.

## Printing
PETG recommended (the springs flex on every load). No supports; print flat as exported. M4 x 10 screws for the 5 mm tabs.

## History
v1 single bump per wall -> v2-v4 double bumps, split full-length springs -> v5 grooved bumps -> 2-pocket test (1.2 vs 0.8 mm),
magnet tabs -> v6 range 90.5-91.5 mm -> v7-v9 M4 tabs (100 x 200 grid) -> v10 range 21-23 mm -> v11 all springs 0.8 mm ->
v14 long-side bumps moved to 24 mm from the corners, springs kept at full length.
