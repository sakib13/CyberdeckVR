# CYBERDECK VR

Build a cyberdeck by hand in VR. Mainboard, standoffs, M3 screws, brass threaded inserts, a hex driver, cable runs, a power switch. Every part at real millimetre dimensions. Every screw driven by hand, quarter turn by quarter turn, until it seats. Then you flip the switch and the deck boots, or it doesn't.

That's the surface. Underneath it is an interaction problem VR still hasn't cracked.

<p>
<img src="renders/hex_driver_2_5/hex_driver_2_5_in_socket_section.png" width="49%" alt="2.5 mm hex driver seated in the socket of an M3 screw, cut in half">
<img src="renders/insert_m3/insert_m3_fit_section.png" width="49%" alt="M3 screw threaded into a brass heat-set insert, cut in half">
</p>

## The problem

Millimetre-precision assembly in VR doesn't work yet. Tracking accuracy isn't the reason. These two are:

1. **No bracing.** Real precision work happens with the forearm planted on a bench and the hand pressed against the workpiece. In VR your arm hangs in the air and drifts several millimetres. The hex socket on an M3 screw is 2.5 mm across. The drift is bigger than the target.
2. **No touch.** Fine motor control runs on a feedback loop through the fingertips. You feel the thread catch, you feel it bind, you feel it seat. A controller gives you none of that.

Commercial VR walked away from this. Slow, precise assembly doesn't sell in a 30-second trailer. That's exactly why the problem is still open, and why I'm going after it.

## What already exists, and where it stops

| Work | What it proved | Where it stops |
|---|---|---|
| **PRISM** (Frees, Kessler and Kay, 2007) | Slowing the virtual hand near a target makes precise placement possible | Lab tasks. Cubes and targets, scored on speed and error |
| **Pseudo-haptics** (Lécuyer et al., 2000 onward) | Visual cues can fake the feeling of force and resistance | Never tuned for a real assembly task on a consumer headset |
| **Passive haptics** (Hoffman 1998, Insko 2001) | Touching a real physical object while in VR changes everything | Built around lab setups and custom props |
| **Wrench** (Missing Digit, Steam Early Access since 2018) | Hand-modelled fasteners work in a game, and players pay for them | Tuned by feel on PC VR over 8 years. No numbers published |

Research proved you can hit a target. I haven't found a single published number on what makes driving a real screw feel right on the 50th try, on a standalone headset, with nothing but controller vibration. That's the gap.

## What I'm doing differently

- **One real task on real consumer hardware.** M3 socket head screw, brass insert, 2.5 mm hex driver, Quest 3S standalone. No lab rig, no haptic glove. The hardware players and studios actually own.
- **A haptic language for the thread.** A contact pulse when the tip finds the socket. A tick on every quarter turn. A heavier hit when the screw seats. Every strength and timing is exposed and tuned in the headset.
- **My real desk as the workbench.** The virtual bench is anchored to my physical desk through passthrough, so the forearm rests on something solid, the way real precision work is done. Floating arm against braced arm, 50 tries each, measured.
- **Every number published, failures included.** Lock-in zone, cam-out angle, turning speed, haptic timing. What worked, what broke, and the exact moment it got annoying.

## Results so far

**Sprint 1: driving an M3 screw feels good.** 50 tries on the Quest 3S standalone. 50 seated. Median 6.9 seconds a screw, 1.8 to find the socket, 4.3 to drive it. 18 early exits, 11 of them on the 45 degree screw. The floating hand drifts off the socket. Sprint 2 braces it.

| Sprint | Question | Result |
|---|---|---|
| 0 | Pipeline: the first four parts generated, a Quest build running | Yes. 72 fps on the Quest 3S |
| 1 | Does driving an M3 screw with a hex driver feel right? | Yes. 50 of 50 seated |
| 2 | Does bracing the forearm on a real desk beat a floating arm? | In progress |
| 3 | Seating a mainboard on standoffs, sliding a module into its bay | |
| 4 | Toggles, dials and the power-on moment | |
| 5 | Plugging and routing cables without the physics falling apart | |

**Finish line:** a complete deck that someone who has never seen it assembles cold, with no help, and it boots.

## What's in this repo

The engineering record. Every decision, every value tried, every try logged.

- [SPRINT_LOG.md](SPRINT_LOG.md): each sprint, the values tried, which won, the verdict
- [docs/DESIGN_LOG.md](docs/DESIGN_LOG.md): every design decision, the question, what was measured, what was chosen and why
- [docs/MODEL_SPECS.md](docs/MODEL_SPECS.md): the parts, to the millimetre
- [docs/RESEARCH.md](docs/RESEARCH.md): sources and the measurement plan
- [data/tries/](data/tries/): raw per-try CSVs from the headset
- [devlog/](devlog/): the sprint clips, recorded on the Quest 3S
- [renders/](renders/): turntables and section cuts of every part

The game is headed for the store. Source code, 3D models and Blender scripts are private. Source available on request.

## Stack

- Unity 6, URP, Meta XR SDK. Quest 3 and 3S, standalone.
- Controllers, because the haptics carry the mechanic.
- **Every 3D model is generated by Python in Blender.** One script per part, real millimetre dimensions, helical thread on the screw and the insert. Zero downloaded assets. Change a number, regenerate the part.
- Hard-surface look. Bevels, cut panel lines, emissive screens and status LEDs. Surface detail is baked from my own detailed models. No downloaded textures.

Devlog every Friday on LinkedIn and [glitchvein.com](https://glitchvein.com).

## Who's building it

Sakib Ahsan Dipto, XR developer in Stockholm. I build VR that crosses into the physical world. [CursedAltarVR](https://github.com/sakib13/CursedAltarVR) is a horror game wired to sensors under a real table, and its ending breaks out of the headset into your room. [SafetyOverride](https://github.com/sakib13/SafetyOverride) puts two headsets at one physical table with live Arduino hardware. Cyberdeck VR takes that line down to the millimetre.

## Rights

Copyright (c) 2026 Sakib Ahsan Dipto. All rights reserved. No part of this repository, including text, data, video and images, may be copied, reused or redistributed without written permission.
