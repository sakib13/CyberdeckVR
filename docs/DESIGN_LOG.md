# Design log

What I chose, what worked, what didn't, and why. One entry per decision or test, newest at the bottom. Nothing here gets deleted or rewritten. Dead ends stay in.

Every "why" is tagged with how I know it:
- **measured**: logged tries, numbers, frame time
- **felt**: my verdict in the headset
- **guess**: a hypothesis, not tested yet

## Entry format

```
## <date> · <sprint> · <short title>
Issue:          what I saw that was wrong (when the entry starts from a problem)
Question:       what I'm trying to find out
Options:        A, B, C
Chosen:         B. Why: ... [measured / felt / guess]
Values tried:   name = 2.0, 1.5, 1.2 (won)
What worked:    ... Why: ... [tag]
What didn't:    ... Why: ... [tag]  Failed on: precision / feel / performance
Open:           what it raises for the next step
Evidence:       clip, log file, commit
```

---

## 17 Dec 2026 · Sprint 0 · Small parts are blurry in the headset

```
Issue:          First standalone build on the Quest 3S. It runs and the screw and the hex
                driver are grabbable. But the whole view is blurry. The hex driver reads
                fine. The screw and the insert I can barely see. If this stays, millimetre
                work is not doable. [felt]
Question:       Why are the small parts unreadable, and how much of it can be fixed in
                software?
Options:        Possible causes:
                A. The runtime renders each eye below the panel's resolution by default,
                   so the image gets stretched. [guess]
                B. The parts sit at the limit of the display. The 3S shows roughly 20
                   pixels per degree. At 30 cm the 3 mm screw shaft is about 11 px wide
                   and one 0.5 mm thread pitch is about 2 px. Detail that small shimmers
                   on any setting. [guess, estimate from the display spec]
                C. Low contrast. Steel and brass get their look from reflections, and here
                   they reflect a plain grey sky above a grey table. The driver reads
                   because it is big and yellow on black, not metal. [guess]
                Ruled out: MSAA is 4x, URP render scale is 1.0, no post-processing.
Chosen:         Fix A and C first, then look again. Why: both are software, and the GPU
                sits at 39% so there is headroom [measured]. B is hardware and needs a
                design answer, not a setting.
                1. Eye resolution as a tunable setting, starting at 1.3x the runtime
                   default.
                2. Contrast: a lighter table and a proper reflection setup so the metal
                   reads.
                Judged in a standalone build, not over Air Link. Air Link compresses the
                video and adds its own blur.
Values tried:   eye resolution scale = 1.0 (runtime default, blurry)
What worked:    The build runs at 72 of 72 fps with no stale frames, GPU at 39%
                [measured]. The hex driver is readable [felt].
What didn't:    Screw and insert unreadable at real size. Failed on: precision
Open:           If they are still unreadable after 1 and 2, the limit is the hardware,
                and that is the research question showing up on day one. Design answers
                (a magnifier on the bench, slightly oversized parts) get decided only
                after testing. I only have a Quest 3S, so there is no sharper headset to
                compare against.
Evidence:       Frame stats from the headset log during the first standalone run.
```

## 17 Dec 2026 · Sprint 0 · Blur after the first fixes, and shadow flicker on the table

```
Issue:          Second standalone build, with render scale 1.3 and the bench contrast
                changes. Slightly better but far from acceptable. The scene looks polished
                in the editor and that does not carry over to the headset. New issue: the
                shadows on the table flicker constantly, which is distracting. [felt]
Question:       What is left to gain in software on the blur, and what causes the flicker?
Options:        Blur:
                A. More render scale. Little left to gain. At 1.3 the eye buffer is about
                   at the 3S panel's own resolution, so going higher smooths edges but adds
                   no detail. [guess]
                B. Meta's eye buffer sharpening (OVRManager > Sharpen Type = Quality). The
                   compositor sharpens the image on its way to the panel. Made for fine
                   detail. Costs almost nothing. [guess]
                C. The display limit. The editor runs on a monitor with two to three times
                   the pixels per degree of the 3S and no lens in between. The headset
                   cannot show what the monitor shows. [guess, estimate]
                Flicker:
                D. The shadow map is far too coarse for the parts. Shadow distance 50 m,
                   one cascade, 1024 px, hard shadows. That is about 10 cm of table per
                   shadow texel, so a 3 mm screw's shadow is a fraction of one texel and
                   crawls every time my head moves. [guess, from the settings]
Chosen:         Proposed, waiting on my yes:
                1. Shadows: distance 1.5 m, map 2048 px, soft shadows on. About 1.5 mm
                   per texel.
                2. Eye buffer sharpening: Quality.
                Then judge again in a standalone build. If the screw and insert are still
                unreadable, C is the wall and the answer is a design decision, not a
                setting.
Values tried:   render scale = 1.0 (blurry), 1.3 (slightly better, current)
                M_Workbench = linear grey 0.60, smoothness 0.15 (from URP default grey
                0.5, smoothness 0.5)
                bench reflection probe = realtime, renders once on start, 128 px
What worked:    Render scale 1.3 and the bench changes helped a little [felt].
What didn't:    Screw and insert still not readable. Shadows flicker. Failed on: precision
Open:           Design answers if the display is the wall: a magnifier on the bench,
                bringing parts closer, slightly oversized parts. My call, after testing.
Evidence:       Mobile_RPAsset shadow settings, second standalone build.
```

## 17 Dec 2026 · Sprint 0 · Shadows pixelated, scene too bright, skybox distracting

```
Issue:          Third standalone build, with the shadow fix and eye buffer sharpening.
                The flicker is gone. But now every object has a pixelated shadow under
                it, and the lighting is far too high. The default skybox, the strong sun
                and the near white surroundings are too much light for VR and keep pulling
                my attention away from the parts. [felt]
Question:       What environment lets me focus on millimetre parts and nothing else?
Options:        A. Keep the open scene and tone down the sun and the skybox.
                B. A closed, dark room with a lit workbench. Dim surroundings and a bright
                   work area, the way a real electronics bench works. A restrained
                   cyberpunk look with a muted palette and one accent colour, kept out of
                   the eye line so it never competes with the parts.
Chosen:         B, proposed, waiting on my yes. Why: the eye goes to the brightest thing
                in view, so the parts should be the brightest thing in view [guess].
                - Room shell, bench and bench light built as models. Dark walls and floor,
                  a few thin dim light strips in one accent colour behind and above the
                  bench.
                - Bench top: dark matte mat, so bright steel and brass stand out against it.
                - No sun, no skybox. One light over the bench is the only realtime light
                  and the only one casting shadows. The room's own lighting is baked, which
                  is also cheaper on the Quest.
                - Pixelated shadows: a spot light only covers its own cone, so its shadow
                  map spends every pixel on the bench instead of a 1.5 m circle around
                  my head [guess].
                - Metal reflects the dark room and the light strips through a baked
                  reflection probe.
Values tried:   shadow distance = 50 m (flicker), 1.5 m (no flicker, pixelated)
                shadow map = 1024, 2048 px. soft shadows = off, on
                eye buffer sharpening = None, Quality
What worked:    Shadow flicker gone at 1.5 m and 2048 px [felt].
What didn't:    Pixelated shadows under every part. Scene far too bright. Failed on: feel
Open:           Whether sharpening made the screw and insert readable is not judged yet.
                The room is shared by every sprint scene, so it gets built once.
Evidence:       Third standalone build.
```

## 17 Dec 2026 · Sprint 0 · First look at the dark workshop

```
Issue:          Fourth standalone build, now in the closed dark workshop with one bench
                light. Shadows no longer flicker but are still a little pixelated. The
                screw and the insert still need better graphics. I can read them, but
                only because I know what they are. The hex driver looks fine, likely
                because it is bigger and brighter. Metal does not go dark against the mat.
                The darker tone is the right direction for this project. No glare from
                the light bar. Bench height is right, but the bench is too far: I had to
                move my chair forward to line up with the parts. [felt]
Question:       What else can raise the image quality of 3 mm metal parts on the 3S, and
                where should the bench sit?
Options:        A. Shadows: narrow the bench light cone from 80 to 60 degrees so the same
                   2048 px map covers less bench, and raise the soft shadow quality.
                   [guess]
                B. Reflections: the probe renders the room at 128 px. Small metal parts
                   show that as soft, smeared reflections. 256 px gives crisper metal.
                   Renders once at start, so no cost per frame. [guess]
                C. Shimmer: the thread is smaller than a pixel, so its highlights sparkle
                   as my head moves. MSAA smooths edges, not highlights. Lowering the
                   steel's smoothness calms it down. [guess]
                D. More render scale (1.3 to 1.5) smooths shimmer further, only if the
                   GPU has room. Measure first. [guess]
                E. Bigger change for later: past arm's length, show the thread as a
                   texture instead of geometry, which the GPU filters instead of
                   aliasing. Breaks the flat material rule, so only if A to D fall short.
                Bench distance: move the whole workshop 15 cm towards me. Starting value.
Chosen:         Proposed, waiting on my yes: A, B, C, D after a GPU measurement, and the
                bench 15 cm closer. E stays on the shelf.
Values tried:   bench light = spot, 80 degree cone, 2048 px soft shadows, intensity 1.2
                reflection probe = 128 px
                bench front edge = 300 mm in front of the start position (too far)
What worked:    No shadow flicker. The dark tone, the mat contrast, no glare [felt].
What didn't:    Shadows still a little pixelated. Screw and insert still soft.
                Failed on: precision
Open:           The 3S shows about 20 pixels per degree. A 3 mm screw will never look as
                crisp as a 22 mm handle, so the goal is readable, not sharp.
                Not judged yet: whether the teal strips pull the eye.
Evidence:       Fourth standalone build.
```

## 17 Dec 2026 · Sprint 0 · Workshop graphics pass, result

```
Question:       Did the four fixes from the first workshop look raise the quality enough,
                and is there GPU room for render scale 1.5?
Chosen:         Kept all four. Render scale stays at 1.3.
Values tried:   reflection probe = 128 px, 256 px (won)
                steel smoothness = 0.68, 0.55 (won). brass smoothness = 0.65, 0.55 (won)
                bench light cone = 80 degrees, 60 degrees (won), inner 40, soft shadows High
                workshop offset = 0, -0.15 m towards me (won for now)
                render scale = 1.0, 1.3 (kept). 1.5 not tried, see below
What worked:    Looks better overall. Reflections fine, steel and brass fine, shadows
                crisp, bench distance right [felt].
                72 of 72 fps, no stale frames, app GPU time 10.6 ms of a 13.9 ms frame,
                GPU at 83% [measured, headset log over about a minute of normal use].
What didn't:    Render scale 1.5 is out. It draws about a third more pixels, which would
                push the GPU past 100% and drop frames [measured, 83% at 1.3].
Open:           83% leaves little room for Sprint 1. If screw driving needs GPU time, the
                first things to trade are soft shadow quality and the shadow map size.
Evidence:       Fifth standalone build, frame stats from the headset log.
```

The entries below record decisions made earlier on 17 Dec 2026, before the headset tests above.

## 17 Dec 2026 · Sprint 0 · Engine, XR stack and runtime

```
Question:       Which engine version, XR SDK and runtime carry the whole project?
Options:        Unity 6000.2.10f1 (what my shipped Quest projects used) or 6000.3.18f1.
                Meta XR SDK 85.0.0 (CursedAltarVR) or 210.0.0. OpenXR or the Oculus XR
                plugin. Unity's XR Interaction Toolkit or Meta's Interaction SDK.
Chosen:         Unity 6000.3.18f1, Meta XR SDK 210.0.0 on every Meta package (core,
                interaction, interaction.ovr, haptics, mrutilitykit), Unity OpenXR 1.15.1
                with Meta's feature group, Meta's Interaction SDK and Building Blocks.
                No XR Interaction Toolkit anywhere.
                Why: 210 is the newest Meta release and Meta's current docs and samples
                describe the 20x line. 85 is from before Meta's jump to 201, so the docs
                would not match it. Meta's docs say new projects should use OpenXR, and
                the Oculus XR plugin is on its way out. CursedAltarVR shipped on OpenXR
                1.15.1. [measured, package server and docs checked]
                Build settings from code: Android, Vulkan only, ARM64, IL2CPP, min API 32,
                target API 34, linear colour, single pass instanced, MSAA 4x, HDR off.
                Fallback order if 210 failed on the headset: 209.0.0, then 85.0.0.
What worked:    The first standalone build ran on the Quest 3S at 72 of 72 fps. No
                fallback needed. The SDK version is frozen from here. [measured]
Open:           The app does not ask for hand tracking permission yet. Controllers work,
                hands will not track in a standalone build until it is added.
Evidence:       Assets/Cyberdeck/Editor/QuestBuildSetup.cs, Meta's project setup report
                with no required items left.
```

## 17 Dec 2026 · Sprint 0 · How I test: Air Link for iteration, builds for judgement

```
Question:       How do I test changes in the headset without slowing down?
Chosen:         Day to day: Play mode in Unity over Air Link, no cable, no build. A
                standalone build only when the standalone result matters: proof it runs on
                the Quest, performance, and judging image quality. Air Link renders on the
                laptop and streams compressed video, so it hides the Quest's real frame
                time and adds its own blur. [guess, confirmed for blur in the tests above]
                Test headset: Quest 3S only. I test seated.
```

## 17 Dec 2026 · Sprint 0 · Real thread geometry on 3 mm parts

```
Question:       Should the M3 screw and the brass insert carry real modelled thread, or a
                plain shape with the thread painted on?
Options:        A. Real helical thread geometry. B. Plain cylinder with a thread texture.
Chosen:         A, with two levels of detail. Real thread within 0.8 m of my eyes, a plain
                shape beyond. Why: the plan asks for real thread and the parts have to
                visibly mate. A cut-through render with the screw 4.7 mm into the insert
                shows the threads seating with no overlap. [measured, section render]
Values tried:   screw = 2,528 triangles close, 228 far. insert = 2,290 close, 192 far.
                LOD switch distance = 0.8 m (starting value). Unity's default would show
                the plain version almost always because the parts are so small.
What didn't:    Both go past the plan's 600 triangle budget per part. A full deck of about
                a dozen screws at full detail is still under 31,000 triangles against the
                150,000 scene budget, so the exception stands.
Open:           In the headset the thread is about 2 pixels per turn at 30 cm, so it
                shimmers (see the blur entries above). A thread texture past arm's length
                is on the shelf if it is needed.
Evidence:       docs/MODEL_SPECS.md, renders/
```

## 17 Dec 2026 · Sprint 0 · Hex driver look

```
Question:       What should the driver look like?
Options:        First build: black tip, charcoal handle with six flute channels. Then a
                two-tone handle after a reference driver I picked.
Chosen:         Black rubber grip over a yellow core, a flared yellow collar, chrome tip
                and shaft, and a raised "CYBERDECK VR" wordmark on the grip as a
                placeholder until the logo exists. The tip stays a solid 2.5 mm hex key,
                because the screw has a hex socket. Only the handle style was borrowed,
                not the reference's brand or design.
                Why the flutes: a smooth handle gives no visual sign that it is turning,
                and turning is the whole Sprint 1 motion.
Values tried:   flute depth = 0.7 mm and 1.5 mm (invisible), crisp 1.6 mm channels (won)
What worked:    In the headset the driver reads well, likely because it is large and
                yellow on black [felt].
Evidence:       Blender/scripts/hex_driver_2_5.py
```

## 17 Dec 2026 · Sprint 0 · Grabbing with Meta's Building Blocks

```
Question:       How do the screw and the driver become grabbable?
Chosen:         I place Meta's Building Blocks myself: Camera Rig (with Meta's interaction
                rig, which brings controller tracking) and Grab Interaction.
What didn't:    The Grab Interaction block, added onto the parts, left their Rigidbody and
                Grabbable unwired, so grabbing would have failed in the headset. [measured,
                scene file]
What worked:    Re-adding grab with the Interaction SDK's own Add Grab Interaction wizard
                wired both. Parts are kinematic with gravity off, so they stay where I let
                go. Both are grabbable in the headset [felt].
Open:           Screw driving needs its own logic. Physics alone stops a screw at the hole
                mouth. That is Sprint 1.
```

## 17 Dec 2026 · Sprint 0 · One scene per sprint

```
Question:       One scene for everything, or one per sprint?
Chosen:         One scene per sprint, so every experiment can be reopened and rerun
                exactly. Shared across them: the player rig, the parts as prefabs, the
                workshop prefab. Each sprint keeps its own tuned values in its own
                settings file, so tuning in a later sprint cannot change what an earlier
                one measured.
```

## 17 Dec 2026 · Sprint 1 · Turning: wrist roll replaced by thumbstick and trigger

```
Issue:          The first draft turned the screw by rolling the wrist while holding the
                trigger, like a ratchet. Playing with the controller showed the problem:
                it weighs about 103 g, and rolling a 103 g weight in one hand through
                about 10 turns, 50 tries in a row, is not convenient. [felt]
Question:       How does the driver get into a working grip and turn the screw without
                rolling the whole controller?
Options:        A. Wrist roll with a trigger ratchet and a turn ratio (the first draft).
                B. My design:
                   1. One tap on grip attaches the driver to the controller, another tap
                      releases it. No holding the grip down. Parts float in the air for
                      now, that is fine.
                   2. The driver comes up in whatever pose I grabbed it in. Rolling the
                      thumbstick clockwise turns it into the working grip, smoothly, at
                      the speed I roll the stick, and it stops when it is there: handle
                      starting at the trigger, tip pointing straight out along the
                      controller, like a mechanic holding a driver ready to work.
                   3. I bring the tip to the screw and place it in the socket by eye. A
                      soft vibration says the tip is in.
                   4. Turning is pressing the trigger, again and again. Each press turns
                      the screw and gives a slight vibration. When the vibrations stop,
                      the screw is fully driven.
                   5. Tap grip to release the driver.
Chosen:         B, under discussion. Why: it takes the weight and the wrist out of the
                turning, and keeps the precision where it belongs, in placing a 2.5 mm
                tip into the socket by hand. [guess]
Open:           How far one press turns the screw. Whether the end is only "vibrations
                stop" or also a heavier bottom-out bump, which the sprint asks for.
                Whether rolling the stick the other way undoes the grip.
```

## 17 Dec 2026 · Sprint 1 · Turning design settled

```
Question:       The three open points from the entry above.
Chosen:         Design B, with these answers:
                1. Turning is a squeeze. The trigger is analog. How far I pull it is how
                   far the screw turns, in step with my finger, up to one step per full
                   pull. Releasing the trigger does not undo the turn, like a ratchet.
                   A slight vibration at each quarter turn. Why: my finger is the
                   turning, so it reads as driving and not as pressing a button. [guess]
                   A click mode (one full press snaps one step) is built behind a switch
                   so both can be felt and compared.
                2. The end is one heavier bump on the last turn, then further pulls do
                   nothing. Why: silence alone is easy to mistake for a missed press,
                   and the sprint asks for a heavier bottom-out. [guess]
                3. Rolling the thumbstick counterclockwise turns the driver back out of
                   the working grip, smoothly and at my speed, until it is back in the
                   pose I grabbed it in. Why: realism.
                A hidden switch skips the thumbstick grip step, in case it gets tedious
                over 50 tries. On by default.
Values tried:   none yet. Starting values: engage within 3 mm and 15 degrees, a quarter
                turn per full pull, contact pulse 20 ms medium, quarter-turn tick 8 ms
                light, bottom-out 60 ms full strength. All tunable in the headset.
Open:           Build starts next session.
```

## 18 Dec 2026 · Sprint 1 · Scene setup by hand, not from a menu

```
Issue:          The custom Cyberdeck menu in Unity kept growing. Every setup step got
                its own menu item, the latest one for building the Sprint 1 scene.
Chosen:         All four menu items removed. Simple scene work (making a scene, placing
                prefabs, positions, lighting) is done by hand in the editor, the normal
                way. Editor scripts stay only for real plumbing such as model import,
                materials and build settings, and they run without a menu.
                Why: I want to know my own project, and a menu that grows every day
                hides how a scene is put together.
What worked:    The Sprint 1 scene itself was already made before the change. It stays:
                the workshop, the test block on the mat, an insert in the upright hole,
                the screw started 0.5 mm into it, and the driver standing next to the
                block.
Open:           Builds go through File > Build Profiles from now on.
```

## 18 Dec 2026 · Sprint 1 · First driving test over Air Link

```
Question:       Does the first build of the driving motion work as designed?
What worked:    Tap grip to hold and tap again to let go works. The thumbstick roll
                works mechanically. [felt]
Issue 1:        The working grip is in the wrong place. After a full roll the handle
                ends up inside the trigger. I meant the back of the handle to start at
                the trigger with the driver pointing forward from there, not the handle
                running back through the controller.
Proposed:       Put the back end of the handle at the trigger point, slightly in front
                of the controller, so the whole driver sits ahead of it. The trigger
                point stays a tunable value in the settings asset.
Issue 2:        Engaging does not work at all. Nothing happens when I put the tip into
                the socket, so turning and slipping could not be tested either.
Proposed:       The lock-in zone was a 3 mm ball around the socket mouth. Putting the
                tip into the screw pushes it past that ball. Change it to a short
                cylinder on the screw axis: up to 3 mm sideways and 3 mm above the
                mouth, and up to 6 mm down into the head. Log every near miss (how far
                sideways, how deep, how tilted) so the zone is tuned on numbers. [guess]
Issue 3:        Sharpening set to Quality made no visible difference in the headset.
Proposed:       Keep it on, it costs almost nothing. I tested over Air Link, where the
                image goes through the PC and is compressed before it reaches the
                headset, so the sharpening may not show there at all. [guess] Judge it in
                the next standalone build.
Issue 4:        A design change, from the headset. The driver should not have to be in
                the working grip to drive a screw. The holes on the test block point in
                different directions, and a real driver is used at whatever angle the
                hand holds it.
Chosen:         The thumbstick roll stays, but it only sets the angle of the driver in
                the hand, anywhere from the pose I picked it up in to the straight ahead
                grip. I decide how far to roll it. The tip locks into the socket from
                any roll, as long as the driver lines up with the screw axis. Why: it
                matches how a real driver is handled and it works for all four holes.
Open:           Reset (B or Y) not checked yet.
```

## 18 Dec 2026 · Sprint 1 · Second driving test over Air Link

```
Question:       Do the fixes from the first test work in the headset?
What worked:    Engaging works now. The tip locks into the screw when it is close. Reset
                with B or Y works. [felt] The log shows at least 13 lock-ins.
Issue 1:        Picking up the driver keeps it at whatever angle it was floating in. If
                it floats at a bad angle, I have to roll it back to something usable. I
                will not leave that job to the player. Reference: screenshot 1 from the
                headset, the driver pointing forward with the back of the handle
                against the trigger.
Proposed:       Every grab snaps the driver into one fixed starting pose in the hand,
                the one in screenshot 1. From there the thumbstick turns it if needed.
                The starting pose is a tunable value in the settings asset.
Issue 2:        After a full thumbstick roll there is a visible gap between the back of
                the handle and the trigger (screenshot 2). It looks wrong. The handle
                should sit firmly against the trigger, like it is held in a real hand.
Proposed:       The trigger point was 50 mm in front of the controller centre. Bring it
                back to about 15 mm, so the handle end touches the trigger. [guess] Tune
                it live in the settings asset.
Issue 3:        Driving one screw takes well over 50 trigger presses. It is boring and
                tedious. The screw needs 15 turns and each full pull only turned a
                quarter turn, so 60 pulls.
Issue 4:        Quick presses turn the screw less than slow presses, so I count more
                presses when I go fast. Quick presses also look like a slideshow, each
                small turn a still frame. It is not fluid.
Cause:          The screw turned exactly as far as the trigger moved in each frame. A
                quick press goes from open to closed in one or two frames, so the turn
                jumps in big steps. A quick press also often does not open the trigger
                fully before the next one, so part of the press is lost.
Proposed:       The trigger sets a target, and the screw and driver turn towards it at
                a steady speed, so the motion is always smooth. Each press counts the
                same whether it is quick or slow. Fewer presses per screw. The exact
                turning model is my decision, see the next entry.
Note:           Every slip in the log came from the hand drifting about 9 mm sideways,
                over the 8 mm limit. The angle limit never caused one.
```

## 18 Dec 2026 · Sprint 1 · Fixed start grip and hold to turn

```
Question:       How should the driver sit in the hand when picked up, and how should
                the trigger turn the screw?
Chosen:         Every grab puts the driver in one fixed pose, relative to the
                controller held normally: the top end of the handle against the trigger
                with no gap, the handle pointing up and the tip pointing straight down.
                Why: the player should never have to fix a bad pickup angle. Screenshot
                1 looks like the driver points forward only because my hand had turned
                the controller.
Chosen:         The thumbstick roll stays as it was. Clockwise turns the driver from
                the hanging down start to the straight ahead grip, counterclockwise
                turns it back. The handle end stays against the trigger the whole way.
Chosen:         Hold to turn replaces the squeeze ratchet. While I hold the trigger the
                screw keeps turning, and a deeper pull turns it faster. A full pull is
                about 2 turns a second, so one screw takes about 8 seconds. A tick every
                quarter turn, a heavy bump when it seats. Why: no counting presses,
                quick or slow makes no difference, and the motion is continuous.
Values:         Starting values, tuned live in the settings asset: handle end 35 mm
                below and 30 mm in front of the controller centre when hanging down,
                15 mm below and 30 mm in front when straight ahead. [guess]
```

## 18 Dec 2026 · Sprint 1 · Third driving test over Air Link

```
Question:       Does the fixed start grip sit right, and does hold to turn work?
What worked:    Hold to turn works and the motion is smooth. [felt]
Issue 1:        Right after the grab there is still a visible gap between the handle
                and the trigger (screenshot 1 from the headset). The handle should look
                like it is held right in the middle of the trigger.
Cause:          The handle end was placed from guessed numbers around the controller
                centre. Meta's own controller model puts the middle of the trigger about
                14 mm to the side of that centre, 16 mm below it and 22 mm in front. So
                the handle hung off to one side and under the trigger.
Proposed:       Find the trigger on the controller model in the scene when the driver
                is picked up, and place the handle relative to it. Hanging down: the
                handle top end level with the middle of the trigger, touching its front.
                Straight ahead: the end of the handle against the front of the trigger.
                Works for either hand. The offsets from the trigger stay tunable.
Issue 2:        Driving one screw still takes too long. It should take half the time.
Proposed:       Double the speed: a full pull turns the screw 4 times a second instead
                of 2, so one screw takes about 4 seconds instead of 8.
```

## 18 Dec 2026 · Sprint 1 · Third test fixes, result

```
Question:       Do the trigger attachment and the faster turn work?
What worked:    Yes. The handle sits against the middle of the trigger, hanging down and
                straight ahead, and driving one screw at 4 turns a second feels right.
                [felt] Finding the trigger on Meta's controller model, instead of
                guessing from the controller centre, is what fixed the gap.
Values:         Handle end 19 mm in front of the trigger middle when hanging down, 8 mm
                when straight ahead. 4 turns a second at a full pull.
```

## 18 Dec 2026 · Sprint 1 · Try logging

```
Question:       How do the 50 tries get recorded without breaking the flow?
Chosen:         One CSV row per try, written by Unity. A try starts at the first grab
                after a reset and ends when the screw seats. A reset before that saves
                it as abandoned. Each row holds the settings in use, time to engage,
                time to seat, grabs, engages, slips and lift-offs. Why: every number
                in the sprint verdict comes from a row, not from memory.
Chosen:         The annoyed button is A or X on the controller that is not holding the
                driver, with a small pulse to confirm the press. Every press is kept
                with its time into the try.
Chosen:         In the editor the file goes to data/tries in the project, on the
                headset to the app's data folder. One file per day. The columns are
                listed in docs/RESEARCH.md.
Not logged:     A false engage (the tip catching when I did not mean it to). The code
                cannot know what I meant, so that goes through the annoyed button and
                the note.
```

## 18 Dec 2026 · Sprint 1 · Five screws instead of one

```
Request:        One screw is not enough to judge 50 tries. I want more screws in
                different positions, so I have to turn the driver into different
                angles in the hand. That is how I can judge the grip and the roll, and
                when it gets annoying.
Proposed:       Five screws. The upright hole as now, then the 15, 30 and 45 degree
                holes on the same block, and a second test block tipped on its back so
                its hole faces me and the screw lies flat. That last one is driven
                straight ahead, the other end of the thumbstick roll.
Proposed:       The driver locks into whichever screw it meets. One try is one screw.
                When a screw seats, the next try starts at once if I am still holding
                the driver. B resets all five. Each CSV row also records which screw it
                was and its angle from upright.
```

## 18 Dec 2026 · Sprint 1 · Floating screws

```
Issue:          The four new screws float in the air next to the test block, not in
                any hole.
Cause:          The first screw was already wrong. The scene setup this morning
                ignored that the test block is turned around, so the first insert and
                screw landed at the mirrored spot, the back corner of the top face
                where there is no hole. The four new screws copied the fit of that
                first one, so they took the same 60 mm error and ended up off the
                block. The hole markers in the block model are right: the block's
                colliders are built from them and sit on the holes.
Proposed:       Put every insert's mouth exactly on its hole marker and every screw
                0.5 mm into its insert. Nothing is copied from the old placement. All
                five screws, the first one included, go into real holes.
```

## 18 Dec 2026 · Workflow · When code, when by hand

```
Question:       Which Unity work is done with a script and which by hand in the editor?
Chosen:         Scripts for game code, the models, the model import pipeline, project
                and build settings, precise placement math, and the same edit on many
                objects. By hand in the editor for scene composition (scenes, prefabs,
                grouping, naming, typed positions), Building Blocks, adding and wiring
                components, feel values, anything judged by eye, and builds.
Rules:          No editor menu items. A one-off script needs my yes first, runs once
                inside the open editor and is deleted afterwards. Anything in between
                is asked first.
Why:            I want to know my own project. Scene work done the normal way keeps it
                readable, and scripts stay for work a hand would get wrong.
```

## 18 Dec 2026 · Sprint 1 · Logger check, and slipping

```
Question:       Does the try logger record what I do, and is the slip right?
What worked:    The logger works. Six check tries, one per screw plus one reset,
                all recorded correctly: the abandoned try, the annoyed presses with
                their times, slips, lift-offs and lock-ins. All five screws can be
                reached and driven, including the flat one. The check file is kept
                apart as sprint1_logger_check_2026-12-18.csv.
Issue:          Every seated try slipped at least once, 12 slips in 6 tries. Every
                slip was the tip drifting 8 to 9 mm sideways, just past the 8 mm
                limit, at a small angle. My arms were floating, but even with them on
                the table a subtle movement of the controller lets it slip. Raising
                the limit could break the realistic feel.
Cause:          While locked in, the driver was frozen to the screw and ignored the
                hand. The hand could drift up to 8 mm away with nothing visible, then
                the tip popped off. A bigger limit would only mean a bigger gap
                between the hand and a frozen driver.
Chosen:         The locked tip becomes a pivot, like a real hex key in a socket. The
                tip stays in the socket and the driver points from it towards my hand,
                so it wobbles with my hand and the handle stays on the trigger. It
                slips (cams out) only when the driver tilts too far off the screw
                axis. A growing rumble warns me as the tilt nears the limit, so I can
                feel the strain and correct. Pulling straight back still lifts it out.
                Why: it is how a real driver behaves, and the slip becomes something I
                can sense and control instead of a surprise.
Values:         Cam-out at 18 degrees of tilt, warning rumble from 12. Starting values.
                The cam-out has to stay above the 15 degree lock-in angle, or a tip
                that just locked in at a slant would slip at once. [guess]
```

## 18 Dec 2026 · Sprint 1 · Pivot test

```
Question:       Does the pivot with the warning rumble feel right?
What worked:    The wobble looks real and the design is better than the frozen driver.
                [felt]
Issue:          The driver cams out too early. Players should get more freedom to tilt
                it before it comes out of the socket.
Proposed:       Raise the cam-out from 18 degrees, with the warning rumble moved up with
                it. I tune it live in the settings asset during Play until it feels
                right, then that value is the starting value for the 50 tries.
Chosen:         Cam-out at 25 degrees, warning rumble from 18. Same 7 degree warning
                window, just later. About 7 cm of sideways hand movement before the tip
                comes out. Real ball-end hex keys work up to about 25 degrees off axis.
Result:         Feels right so far. [felt] These are the starting values for the 50 tries.
```

## 18 Dec 2026 · Sprint 1 · End of day

```
Done:           Fixed start grip with the handle on the trigger, the thumbstick roll,
                engaging from any angle, hold to turn at 4 turns a second, the pivot with
                cam-out at 25 degrees and a warning rumble, reset, try logging with the
                annoyed button, five screws at 0, 15, 30, 45 degrees and flat. All tested
                over Air Link and working.
Settings:       Every feel value now lives in Assets/Cyberdeck/Settings/Sprint1_Fastening.
                Change values there, not as defaults in the code. Unity keeps a loaded
                asset's values when the code changes, so new code defaults never reach it.
Data:           21 tuning tries while the grip, pivot and cam-out changed, kept in
                data/tries/sprint1_tuning_2026-12-18.csv. Not part of the 50.
Not done:       The 50 tries, the verdict and the clip.
Next:           APK build of Sprint1_Fastening, 50 tries on the 3S standalone, verdict,
                clip.
```

## 19 Dec 2026 · Sprint 1 · The 50 tries and the verdict

```
Question:       Does driving a screw with the hex driver feel good?
Verdict:        Yes. [felt, said before seeing the numbers]
Setup:          Standalone build on the Quest 3S, seated, floating arm, right hand, same
                settings throughout. 80 tries in data/tries/sprint1_tries_2026-12-19.csv.
                1 to 10 are warm-up, 11 to 60 are the 50, 61 to 80 are extra.
Measured:       All 50 seated. Median 6.9 s a screw: 1.8 s to find the socket, 4.3 s to
                drive it. 40 of 50 went in without the tip coming out early. The other 10
                had 18 early exits, and at least 12 of those were the hand moving back out
                of the socket, not tilting past the cam-out. 11 of the 18 were on the 45
                degree screw. No annoyed presses. No slowdown from the first 25 to the
                last 25 (median 7.0 s and 6.8 s).
What worked:    The flat screw on the second block stood out. I could clearly see it going
                into the block, nice and smooth. [felt] It never came out early, but
                finding its socket took longest, median 4.5 s. [measured]
                The picture is sharp enough to see the screw and the socket. [felt]
Logger flaw:    Pulling out of a finished screw is counted against the next try. Early
                exits are worked out as lock-ins minus one, which is not affected.
```

## 19 Dec 2026 · Sprint 1 · Issues raised after the 50 tries

```
Issue 1:        Nothing responds to me pushing the driver down while I turn it. In real
                life I put force on the driver, I am not gentle with it.
Proposed:       Measure how far my hand pushes past the locked tip along the screw axis
                and use it as pressure. A firmer push gives a deeper, stronger tick and
                holds the tip in the socket. Too little push lets it lift out, as now.
                The controller cannot push back, so this is a feeling made from
                vibration and visuals. It also goes after the most common early exit,
                the hand drifting back. Build it before the floating against braced
                comparison, so both get the same driver. [guess]
Issue 2:        The graphics have improved, but a real cyberdeck should have very high
                quality objects. Needs a discussion.
Proposed:       Open. Limits so far: the 3S shows about 20 pixels per degree, and the GPU
                was at 83% in the last build measured. Candidates are surface detail
                textures, baked light, foveated rendering to free GPU time, and a bench
                magnifier that makes the small parts big. Try it on one part and compare
                before and after.
Issue 3:        Neck pain from looking down at small objects the whole time.
Proposed:       Bring the work up instead of the head down. A raised, tilted work stand on
                the bench, so the parts sit higher and face me. [guess]
Issue 4:        All I had to do was screw. It was never very boring, but more objects would
                make me want to see what happens next.
Proposed:       Nothing to fix in this sprint, which tests one motion on purpose. Give the
                screws a job when the board goes onto its standoffs in Sprint 3.
Chosen:         Sprint 2 starts with the push and the raised stand, before the floating
                against braced comparison, so both are tested with the same setup. The
                graphics trial on one screw and one block comes after that. More
                objects wait for Sprint 3.
```

## 19 Dec 2026 · Graphics · The no textures rule is dropped

```
Question:       Games like Batman: Arkham Shadow run on the Quest 3S. Why can't the
                cyberdeck reach that quality?
Finding:        It can. The headset is not what holds the objects back. Every material is
                a flat colour with no texture, nothing is baked, and the render scale is
                fixed at 1.3. The GPU was at 83% in the Sprint 0 build with a nearly empty
                bench. [measured] My guess is that most of it goes to the render scale and
                the soft shadows. [guess]
In favour:      One bench instead of streets, enemies and fights, so almost all of the
                budget can go into a few objects right in front of me.
Real limit:     Size. An M3 screw head is about 5.5 mm wide and covers few pixels at
                arm's length. The case, panels, keyboard and screens can look rich. A tiny
                screw only will up close or under a magnifier.
Chosen:         The no textures rule is dropped. Every texture is made in this project
                from my own detailed models. Nothing is downloaded. Why: flat colours are
                the main reason the parts look simple.
Plan:           A. A very detailed version of each part in Blender, with its scratches,
                   edges and knurling baked into textures for the light version.
                B. Baked light for the room and the bench.
                C. Foveated rendering and a render scale that adapts to the load.
                Prove it on one piece of a real cyberdeck, a case corner with a panel, a
                switch and two screws. Compare it with the current look in the headset and
                measure the GPU cost. It replaces the trial on one screw and one block,
                because a grey test block would never look impressive.
Order:          Unchanged. The push and the raised stand come first, then floating against
                braced, then this.
```

## 19 Dec 2026 · Sprint 2 · Order of work changed

```
Chosen:         1. Pushing down on the driver, and the raised stand. 2. The high graphics
                test piece. 3. Floating against braced, 50 tries each. Why: Sprint 1
                closed 6 days early, and the test piece sits in its own scene, so it does
                not disturb the arm test. If it threatens 1 Jan 2027, it is paused.
Open:           The technical details of the high graphics are not decided yet: texture
                sizes, triangle budget, how the detail is baked, which light is baked, and
                the foveation and render scale settings.
```

## 19 Dec 2026 · End of day

```
Done:           Standalone build of Sprint1_Fastening on the Quest 3S, the 50 tries, the
                verdict (yes), the devlog clip and the Sprint 1 entry. The no textures
                rule dropped and the approach to high graphics chosen.
Not done:       Nothing left from Sprint 1.
Next:           Sprint 2. First the push on the driver, starting with how it should
                behave in the hand, and the raised stand. Then the high graphics test
                piece, then floating against braced.
Before the graphics: measure the GPU again on the current build. The 83% is from
                Sprint 0.
```
