# First four models (Sprint 0)

These are plan section 12, action 1. Real millimetre dimensions throughout.

**Export (plan section 6):**
- FBX, Y-up, metre scale, transforms applied.
- The origin sits at the functional point, not the geometric centre.
- Named empty objects mark every mating point.
- Textures are allowed since 19 Dec 2026, only ones baked from my own detailed models, never downloaded. The first four parts and the workshop still use flat materials without UVs. Material names are set in Blender and the materials are reassigned in Unity.
- Every edge gets a chamfer or bevel.

| # | Part | Key dimensions (standard values, check them against ISO 4762 / supplier sheets) | Origin | Mating empties |
|---|---|---|---|---|
| 1 | **M3 socket head cap screw**, M3 x 8 | Thread major diameter 3.0 mm, pitch 0.5 mm, length 8 mm under the head. Head diameter 5.5 mm, head height 3.0 mm. Hex socket 2.5 mm across flats, about 1.3 mm deep. | Thread tip | `tip`, `socket` (hex socket centre, axis along the screw) |
| 2 | **Threaded insert**, brass, M3 | Internal thread M3 x 0.5, outer diameter about 4.6 mm, length about 5.7 mm, knurled outside, chamfered mouth | Mouth centre | `mouth` (axis into the insert) |
| 3 | **Hex driver**, 2.5 mm | Tip 2.5 mm across flats. Shaft about 60 mm long. Handle about 22 mm diameter and 95 mm long. **Handle, shaft and tip are separate sub-meshes.** | Tip end | `tip`, `grip` (where the hand holds it) |
| 4 | **Test block** | About 80 x 40 x 20 mm, with four insert holes at 0, 15, 30 and 45 degrees from vertical. Hole diameter matches the insert. | Bottom centre | `hole_0`, `hole_15`, `hole_30`, `hole_45` (each on the hole axis) |

## Known conflict to settle early

The plan wants **real helical thread geometry** on the screw and insert, and also a **triangle budget under 600** for each. An M3 x 8 thread has 16 turns. A real helix with enough segments to look round goes well past 600 triangles.

Build the real thread first, then measure the triangle count. Then compare three options and pick one:
- the real thread with a budget exception (it is one or two parts, so the scene budget can absorb it)
- a lower-segment thread
- a real thread on a close-up mesh plus a simple mesh at distance (LOD)

**Measured on the built screw (12 Dec 2026, `Blender/scripts/screw_m3x8.py`).** Real helical thread, ISO 60 degree profile, 4 rows per pitch, 16 turns:

| Thread segments per turn | Thread triangles |
|---|---|
| 8 | 1,048 |
| 12 | 1,572 |
| 16 | 2,096 |
| 24 | 3,144 |

Even 8 segments per turn is over 600 for the thread alone, so a lower-segment thread cannot hit the budget. The FBX carries both levels under one root, named for Unity's automatic LOD group:
- `Screw_M3x8_LOD0`: real thread at 16 segments per turn, 24-segment head, 2,528 triangles. Used at hand distance.
- `Screw_M3x8_LOD1`: plain shaft, 12-segment head, 228 triangles. Used further away.

A full deck holds roughly a dozen screws, so even all of them at LOD0 is under 31,000 triangles against the 150,000 scene budget.

**Screw values I set (not in the standard):** tip flat radius 1.05 mm with a 45 degree chamfer up to the thread, head top edge rounded at 0.25 mm, head bottom edge chamfered at 0.2 mm, socket mouth chamfer 0.15 mm, a 0.4 mm drill-point cone at the socket floor, stainless steel finish (material `M_StainlessSteel`). The `socket` empty sits at the centre of the socket mouth on the head's top face.

**Insert, built 17 Dec 2026 (`Blender/scripts/insert_m3.py`).** Same split as the screw:
- `Insert_M3_LOD0`: real internal thread at 16 segments per turn, two knurl bands with opposite diagonals, 2,290 triangles. Closed mesh.
- `Insert_M3_LOD1`: plain sleeve with a smooth bore, 192 triangles.

The outside is hidden once the insert sits in the block, so at hand distance only the mouth and the first turns of thread show.

**Insert values I set (not in the spec):**
- internal thread minor diameter 2.459 mm (ISO D1), root diameter 3.04 mm, just over nominal so the screw crest clears it
- knurl 4.6 mm at the peaks and 4.2 mm in the valleys, 16 teeth, 30 degrees from the axis
- lower band 1.0 to 2.8 mm from the bottom, upper band 3.6 to 5.4 mm, a 4.0 mm groove between them
- plain 4.0 mm lead-in for the bottom 0.8 mm. 4.0 mm is also the hole size in the test block.
- 45 degree countersink at the mouth out to 3.6 mm, 45 degree chamfer where the bore exits the bottom out to 3.3 mm
- outer top edge chamfered to 4.1 mm, outer bottom edge to 3.6 mm
- brass finish, material `M_Brass`
- the `mouth` empty sits at the centre of the mouth with the same orientation as the screw's `tip` empty. Putting `tip` on `mouth` lines the screw up with the insert, and the screw goes in along -Y in Unity.
- checked by a section render with the screw 4.7 mm in: the screw crests sit in the insert roots, with no overlap.

**Hex driver, built 17 Dec 2026 (`Blender/scripts/hex_driver_2_5.py`).** Four separate meshes under the root `HexDriver_2_5`, so each can be coloured or swapped alone:
- `HexDriver_Tip`: 36 triangles
- `HexDriver_Shaft`: 192 triangles
- `HexDriver_Handle`: 1,632 triangles
- `HexDriver_Wordmark`: 1,714 triangles

That's 3,574 in total. No LOD, because the driver is always in the hand. The wordmark is its own mesh so the logo can replace it later.

**Driver values I set (not in the spec).** The handle style follows a two-tone driver handle he picked as a reference: black grip over a yellow core.
- hex tip 2.5 mm across flats and 10 mm long, with a 0.15 mm end chamfer. Chrome, the same `M_ToolSteel` as the shaft (his call).
- round shaft 3.5 mm across with a 1.6 mm taper down to the hex. 60 mm of steel shows from the tip to the handle.
- handle 95 mm long, 22 mm across at the grip, with a 24 mm flared collar at the front. It has two materials: `M_HandleGrip` (black rubber) and `M_HandleCore` (yellow, his call). The collar, the end cap and the six flute channels are yellow. The lands between the channels are black.
- six flute channels 1.6 mm deep with a crisp rim. They are there so the handle visibly turns when driving.
- wordmark "CYBERDECK VR" on one black land, raised 0.35 mm, 3.6 mm cap height, 35 mm long. It reads from the collar backwards. Material `M_Wordmark` (yellow). The font is Blender's built-in Inter (SIL Open Font License), baked into the mesh. A placeholder until the logo exists (his call). One letter has a 0.3 mm crack where two strokes meet (8 open edges). It isn't visible, so it's left as is.
- the `tip` empty sits at the end of the tip with the same orientation as the screw's `socket` empty, hex corners lined up. Putting `tip` on `socket` seats the driver in the screw.
- the `grip` empty sits on the handle axis 105 mm from the tip, where the palm sits.
- checked by a section render with the tip 1 mm into the screw socket: it fits with the corners aligned.

**Test block, built 17 Dec 2026 (`Blender/scripts/test_block.py`).** One mesh, `TestBlock_Body`, 1,726 triangles, closed, under the root `TestBlock`. It's built from a box with boolean cuts and a 0.4 mm bevel on every outside edge.

**Block values I set (not in the spec):**
- exactly 80 x 40 x 20 mm. The front (the chamfered side, towards the player) is -Y in Blender. Which way it faces in Unity gets checked when the test scene is set up.
- four 20 mm segments in a row along X: hole_0, hole_15, hole_30, hole_45 from left to right as seen from the front.
- each angled hole sits on its own chamfer cut into the front top edge, square to the hole, so the insert mouth ends flush. Each chamfer is 14 mm wide down its slope, with the hole in the middle. The holes lean back into the block, away from the player. The 0 degree hole sits on the top face, 7 mm from the front edge.
- holes 4.0 mm across and 10 mm deep along their axis, with a 0.5 mm mouth chamfer and a drill-point bottom. 10 mm leaves room for the screw tip below the 5.7 mm insert.
- mouth centres in mm (x, y up, depth from front): hole_0 (-30, 20.00, 7.00), hole_15 (-10, 18.19, 6.76), hole_30 (10, 16.50, 6.06), hole_45 (30, 15.05, 4.95).
- grey plastic, material `M_TestBlock`. Flat shaded, because the boolean cuts leave long thin triangles that streak under smooth shading.
- each `hole_N` empty sits at the centre of the mouth, local up pointing out of the hole, the same orientation as the insert's `mouth` empty. Putting `mouth` on `hole_N` seats the insert flush.
- checked by renders with inserts in all four holes and a cut-through of the 45 degree hole with the screw driven in.

**Workshop, built 17 Dec 2026 (`Blender/scripts/workbench.py`, `Blender/scripts/workshop_room.py`).** Not one of the first four parts. It's the closed dark room every sprint scene shares, so the parts are the brightest thing in view. All values are mine, starting values to judge in the headset.

**Workbench**, one mesh `Workbench_Body`, 192 triangles, flat shaded:
- origin is the player's standing spot on the floor. The bench stands in front of the player where the old test table was.
- 1400 mm wide, 650 mm deep, front edge 300 mm in front of the player. Mat top at 750 mm.
- steel frame, 40 mm top, 40 mm square legs, stretchers 120 to 150 mm off the floor. Material `M_BenchFrame` (dark steel).
- 3 mm mat inset 20 mm from the edges. Material `M_BenchMat` (dark blue grey, matte), so bright steel and brass stand out on it.
- two 30 mm uprights at the back corners carry a 1200 mm light bar 1430 to 1470 mm off the floor, above the back half of the bench. Its underside is an emissive diffuser, `M_LampDiffuser`. Seen from a standing eye height the diffuser faces away, so it doesn't glare.
- empties: `light_point` (under the diffuser, where the bench light goes), `light_target` (on the mat 550 mm in front of the player, where the light aims), `mat_center`.

**Room**, one mesh `Workshop_Room_Body`, 432 triangles, flat shaded:
- 4000 x 3600 mm, 2700 mm high. The back wall is 50 mm behind the bench, the far wall 2600 mm behind the player.
- inward facing shell (`M_RoomShell`, near black) with raised wall panels about 1 m wide in two rows, 8 mm proud with 15 mm gaps (`M_RoomPanel`). Floor `M_RoomFloor`.
- three thin accent strips in one colour (`M_LightStrip`, emissive teal): one across the back wall at 1950 mm, one along the top of each side wall at 2450 mm. All above the eye line when looking down at the mat.

**Lighting in Unity** (`Assets/Cyberdeck/Editor/WorkshopSetup.cs`): no sun, no skybox, dark flat ambient. One spot light from `light_point` to `light_target` is the only realtime light and the only shadow caster: 80 degree cone, soft shadows, its own 2048 px shadow map. A reflection probe over the bench renders once at start.

## Scale warning, for sprint 1

A 3 mm screw at arm's length in a headset is a few pixels wide. That is the whole point of the research, and it means engagement needs help:
- **tip-to-socket snapping**, with a tunable radius
- **hand-motion scaling near the socket**, a known technique (PRISM, Frees and Kessler) that must be cited

Expose both as parameters, with starting values that get tuned in the headset.
