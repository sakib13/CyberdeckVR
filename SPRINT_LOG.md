# Sprint log

## Now

Updated at the end of every working session, then pushed.

- **Last session:** Sat 19 Dec 2026.
- **Done:** Sprint 1 is closed with a yes, 6 days early. 50 tries on the Quest 3S standalone, all seated, median 6.9 s a screw. The no textures rule is dropped and the approach to high graphics is chosen. Sprint 1 entry below, details in [docs/DESIGN_LOG.md](docs/DESIGN_LOG.md).
- **Next:** Sprint 2. First pushing down on the driver and a raised stand for the neck. Then the high graphics test piece, a case corner with a panel, a switch and two screws. Then floating against braced, 50 tries each.
- **Blocking:** nothing.
- **Tools:** Blender 5.2.0 LTS (`D:\Blender\blender.exe`), Unity 6000.3.18f1, Meta XR SDK 210.0.0, Unity OpenXR 1.15.1. Test headset: Quest 3S.

## Finished sprints


One entry per sprint, newest at the bottom. Each entry covers:
- the date
- what was built
- the values tried (tolerances, snap radius, haptic strength and timing) and which won
- where the 50 tries got annoying
- the verdict (yes or no)
- the clip filename or public post link

---

## Sprint 0: setup and the first four parts

- **Date:** closed Thu 17 Dec 2026, due Fri 18 Dec 2026.
- **Built:**
  - Four parts by scripted Blender, each with turntable renders: M3 x 8 socket head screw and M3 brass heat-set insert, both with real thread, a 2.5 mm hex driver, and a test block with insert holes at 0, 15, 30 and 45 degrees. Specs in [docs/MODEL_SPECS.md](docs/MODEL_SPECS.md).
  - Unity 6000.3.18f1 with Meta XR SDK 210.0.0 and OpenXR, set up from code. Standalone Android build for the Quest 3S.
  - Grab on the screw and the driver through Meta's Building Blocks and Interaction SDK.
  - A shared workshop: a closed dark room, a workbench with a matte mat and one light bar over it.
- **Values tried and the winners:**
  - render scale = 1.0, 1.3 (won). 1.5 ruled out by GPU load.
  - shadows: sun with 50 m shadow distance (flicker), 1.5 m (pixelated), then a 60 degree bench spot light with its own 2048 px map and high soft shadows (won, crisp).
  - eye buffer sharpening = none, Quality (kept).
  - reflection probe = 128 px, 256 px (won).
  - steel smoothness = 0.68, 0.55 (won). brass smoothness = 0.65, 0.55 (won).
  - bench distance = 0, 15 cm closer (won for now).
- **Performance:** 72 of 72 fps, no stale frames, GPU at 83% in the final build.
- **Where the 50 tries got annoying:** no 50-try test in this sprint. It starts with Sprint 1.
- **What hurt:** 3 mm parts on the 3S. The display shows about 20 pixels per degree, so one turn of thread is about 2 pixels at 30 cm. The driver reads well. The screw and insert read, but they are soft. The dark workshop and the lighting fixes made them readable, not sharp.
- **Verdict:** yes. The toolchain builds and runs on the Quest 3S standalone, and the parts are readable at real size.
- **Clip:** `devlog/sprint0_build_test.mp4`
- **Design log:** [docs/DESIGN_LOG.md](docs/DESIGN_LOG.md), all entries dated 17 Dec 2026.

## Sprint 1: driving a screw with the hex driver

- **Date:** closed Sat 19 Dec 2026, due Fri 25 Dec 2026.
- **Built:**
  - One tap on grip snaps the driver into a fixed grip with the handle on the trigger. The thumbstick rolls it from tip down to straight ahead.
  - The tip locks into the socket from any angle. Holding the trigger turns the screw, and it seats in the insert after 15 turns.
  - Locked in, the driver pivots on the socket and follows the hand. It cams out if it tilts too far, with a rumble that warns first.
  - Haptics: a contact pulse, a tick every quarter turn, a heavy bump when the screw seats.
  - Five screws at 0, 15, 30, 45 degrees and flat. Every try is logged to a CSV, with a button for the moment it gets annoying.
- **Values tried and the winners:**
  - turning = a ratchet with one squeeze per step (over 50 presses a screw, boring and choppy), hold to turn (won).
  - turning speed at a full pull = 2 turns a second (too slow), 4 (won).
  - start grip = wherever the driver was grabbed, one fixed pose (won).
  - handle end = about 50 mm in front of the controller centre (visible gap), 30 mm (still a gap), then measured from the trigger itself, 19 mm in front when hanging down and 8 mm when straight ahead (won).
  - leaving the socket = 8 mm of sideways drift (slipped on every screw), a pivot with cam-out at 18 degrees (too early), cam-out at 25 degrees (won).
  - warning rumble = from 12 degrees, from 18 degrees (won).
  - lock-in zone = a 3 mm ball at the socket mouth (never locked in), a cylinder 3 mm to the side and 6 mm deep, within 15 degrees (won).
  - haptics = contact 20 ms at 0.5, tick 8 ms at 0.3, seated 60 ms at 1.0. Starting values, never changed.
- **The 50 tries:** Quest 3S standalone, seated, floating arm, same settings throughout. All 50 seated.
  - Median 6.9 s a screw: 1.8 s to find the socket, 4.3 s to drive it.
  - 40 of 50 went in without the tip coming out early. The other 10 had 18 early exits, 11 of them on the 45 degree screw. Most were the hand drifting back out, not tilting too far.
  - Data: `data/tries/sprint1_tries_2026-12-19.csv`, tries 11 to 60.
- **Where the 50 tries got annoying:** never, and the button was not pressed once. The neck was the problem, from looking down at small parts the whole time. Driving screws and nothing else also gets monotonous.
- **What is missing:** nothing responds to pushing down on the driver, and that is the natural thing to do with a real one.
- **Verdict:** yes. Driving a screw feels good.
- **Clip:** `devlog/sprint1_driving_a_screw.mp4`
- **Design log:** [docs/DESIGN_LOG.md](docs/DESIGN_LOG.md), the Sprint 1 entries from 17 to 19 Dec 2026.
