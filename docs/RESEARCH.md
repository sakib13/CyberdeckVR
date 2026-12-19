# Research notes

The research question: **which settings make driving a small screw with a hex driver feel good on a standalone Quest with controller haptics, and does resting the forearm on a real desk help?**

The contribution is not a new technique. It is a tuned recipe for one real task on one consumer device, with the numbers published, including what failed. Plus the real-desk bracing comparison.

## Prior work to cite and position against

These references were written down from memory. Check each one against the actual paper before it goes into anything published.

| Topic | Reference | Why it matters here |
|---|---|---|
| Hand-motion scaling near a target | Frees, Kessler and Kay (2007). PRISM interaction for enhancing control in immersive virtual environments. ACM Transactions on Computer-Human Interaction 14(1). | The "hand slows near the socket" setting is PRISM. Cite it, do not present it as new. |
| Pseudo-haptics | Lécuyer et al. (2000). Pseudo-haptic feedback: can isometric input devices simulate force feedback? IEEE Virtual Reality 2000. | Visual resistance and lag as a stand-in for touch. |
| Pseudo-haptics survey | Lécuyer (2009). Simulating haptic feedback using vision: a survey of research and applications of pseudo-haptic feedback. Presence 18(1). | The overview to position the visual cues against. |
| Passive haptics (real objects) | Insko (2001). Passive haptics significantly enhances virtual environments. PhD thesis, UNC Chapel Hill. | The real-desk bracing idea builds on this. |
| Tactile augmentation | Hoffman (1998). Physically touching virtual objects using tactile augmentation enhances the realism of virtual environments. IEEE VRAIS 1998. | Same line: touching something real while in VR. |
| Prior art in games | Wrench (Missing Digit), Steam Early Access since Dec 2018. Fasteners modelled to thread pitch and torque, tuned by feel, nothing published. | Proves it can be done and that people pay for it. Also the warning: 8 years in Early Access. |

Before writing anything up, search for newer work (2020 onward) on fine manipulation, screw or bolt fastening in VR, and controller haptics for assembly training, and add what you find here.

## What to measure

Every feel value is a named, tunable parameter, so every try can be logged with the exact settings it used.

**One CSV row per try,** written by Unity. In the editor (testing over Air Link) it goes to `data/tries/` in the project. On the headset it goes to `Application.persistentDataPath` and is pulled off with `adb pull`. One file per day, `sprint1_tries_<date>.csv`. A try starts at the first grab after a reset and ends when the screw seats. A reset before that saves it as abandoned. Columns, final for Sprint 1:

| Column | What |
|---|---|
| `try_id`, `timestamp` | numbered within the day |
| `condition` | `floating` or `braced` (Sprint 2) |
| `settings_id` | which named settings asset was active |
| `hand` | `left` or `right` |
| `result` | `seated` or `abandoned` |
| `engage_distance_mm`, `engage_depth_mm`, `engage_angle_deg` | the lock-in zone in use |
| `cam_out_deg`, `strain_start_deg` | the tilt at which the locked tip cams out, and where the warning rumble starts |
| `turns_per_second` | turning speed at a full trigger pull |
| `contact_amplitude`, `tick_amplitude`, `bottom_out_amplitude` | the haptics in use |
| `time_to_engage_s` | from picking up the driver to the tip first locking onto the screw |
| `time_to_seat_s` | from that first lock-in to bottom-out |
| `total_time_s` | the whole try |
| `grabs`, `engages`, `slips`, `lift_offs` | how often each happened in the try |
| `annoyed_at_s` | every press of the "this is annoying" button (A or X on the free controller), seconds into the try |
| `note` | my one-line note, typed after the set of tries |

Not logged automatically: `false_engage` (the tip caught when I did not mean it to). The code cannot know what I meant, so I press the annoyed button and say it in the note. PRISM and audio come in later, with their own columns.

The "annoyed" button turns the plan's "log the exact moment of annoyance, every time" into data without breaking the flow of 50 tries.

## The formal test (only after Sprint 1 passes)

Plan section 5: four participants, no instructions, hands watched, hesitations recorded as data. It reuses the method of the ThermalMaskingVR study I worked on:
- each participant tries every condition (for example floating vs braced, or the winning settings vs a plain baseline)
- the order is randomised per participant, because with so few people not every order can be covered
- during the session: note what they say out loud, visible reactions and body movement
- right after: a short semi-structured interview about how it felt
- analysis: reflexive thematic analysis of the interviews, plus the logged numbers described plainly (with four people there are no statistics to run, only descriptions)

## Where it could be published

From plan section 11: start with a workshop attached to a larger conference (cheaper, easier to get in), aiming at IEEE VR or ISMAR for VR work, or UIST for interaction techniques. Submitting costs nothing. The paper is written from the sprint series, not from a finished game.
