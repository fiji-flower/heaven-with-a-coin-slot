# Heaven with a Coin Slot — Update

The updated claw machine lab. Same cabinet, same plushies, now with three independent fingers, an Engineering Mode, expressive jaw motion, procedural sound, an achievement archive and one-catch assist modules.

`index.html` is one self-contained page with no build step and no dependency. Steer the trolley, drop the cable, and watch the claw swing before it grips.

Live here: https://fiji-flower.github.io/heaven-with-a-coin-slot/

## Jump to the other labs

- Ultimate Claw Unlock: https://fiji-flower.github.io/ultimate-claw-unlock/
- Claw Physics Laboratory 001 (prototype): https://fiji-flower.github.io/claw-physics-laboratory/

These two links also sit at the top of the page, next to the title.

## Ghost Claw //06 — 01 // Achievement archive

The cabinet now remembers what you catch. Milestones save on your own browser and stay after a restock or a new visit.

Only standard Arcade or Expert pile attempts count. Isolated experiments and custom tuning are free practice and do not fill the archive.

| Milestone | Requirement |
| --- | --- |
| ✧ First contact | Recover your first prize. |
| ◇ Three little miracles | Recover three different species. |
| ✿ A heaven of your own | Recover all five species. |
| ⌬ Ghost in the machine | Win an unassisted Expert catch. |
| ↗ In the groove | Win three unassisted catches in a row. |
| ☽ Persistence of connection | Win unassisted after three eligible misses in a row. |
| ∿ Pendulum whisperer | Win unassisted after a drop at a swing angle of 15° or more. |
| △ Trinity contact | Win unassisted after a three-jaw grip. |
| ⚡ Resonance activated | Recover a prize with a module armed. |

### 02 // Resonance modules

Small one-catch assists. You get 2 credits for each eligible recovered prize, and the save starts with 3. You can arm one module per drop. Select it again to cancel before you drop.

| Module | Cost | Effect |
| --- | --- | --- |
| ∿ Tide Anchor | 2 credits | Extra cable damping while armed and through the catch. |
| ◎ Halo Lock | 2 credits | 38% more grip capacity for the next drop. |
| ↗ Soft Ascension | 1 credit | Slower ascent and chute travel, so the load changes less. |

### 03 // Sound defaults

Sound is on by default and starts with your first click or key press. The mixer keeps the same levels as 005.

| Audio channel | Default |
| --- | --- |
| Master volume | 99% |
| Mechanical sounds | 81% |
| Fabric and impacts | 88% |
| Reward chimes | 77% |

There is also an Erase arcade record button, if you want a clean archive.

## Ghost Claw //05 — 01 // The mechanical orchestra

Rather than using prerecorded sound effects, I've implemented procedural audio synthesis. The machine generates sounds in response to its physical behavior.

| Physical event | Acoustic expression |
| --- | --- |
| Trolley acceleration | Rising electric motor harmonics |
| Braking | Descending mechanical whine |
| Cable oscillation | Metallic friction and creaking |
| Claw descent | Soft, low-frequency winch |
| Claw retrieval | Higher-pitched winch |
| Individual finger movement | Distinct servo voices |
| Contact resistance | Mechanical clicks |
| Increasing pressure | Strained harmonic frequencies |
| Plushie slipping | Fabric friction |
| Plushie collision | Soft, force-dependent thumps |
| Grip acquisition | Subtle confirmation tone |
| Failed retrieval | Three descending notes |
| Successful retrieval | Layered chromatic victory melody |

The important distinction is that the physics drives the sound. A struggling claw should sound different from a claw that is operating effortlessly.

### 02 // Three fingers, three voices

Each finger now occupies its own frequency range and stereo position.

| Finger | Base frequency | Stereo position | Character |
| --- | --- | --- | --- |
| 💜 F01 — Lavender | 215 Hz | Left | Deep, mechanical |
| 🩵 F02 — Cyan | 287 Hz | Center | Clear, electric |
| 🩷 F03 — Rose | 365 Hz | Right | Bright, delicate |

As pressure increases, additional harmonics emerge. When a finger struggles, its sound becomes more pronounced, accompanied by a subtle pulsation in its stress coloration.

I want experienced players to eventually recognize an unstable grip just by listening.

### 03 // Acoustic Engineering Interface

I've added a dedicated sound laboratory to the engineering panel.

You can independently adjust:

| Audio channel | Default |
| --- | --- |
| Master volume | 99% |
| Mechanical sounds | 81% |
| Fabric and impacts | 88% |
| Reward chimes | 77% |

There are also live synthesis activity meters for the motor, cable, each individual finger, fabric and chimes.

My favorite addition is the audition feature. You can isolate individual sounds and listen to them without repeatedly attempting a catch. There is also a full signature-catch preview that sequences the mechanical sounds into the victory melody.

### 04 // The signature catch

I want winning a Ghost Claw plushie to feel like a miniature celebration.

The final recovery sequence now combines the mechanical release, plushie impact, an ascending five-note melody, layered harmonics and an iridescent recovery notification.

The musical direction is somewhere between a vintage Japanese arcade machine, a delicate electronic music box and a little alien computer celebrating with you.

Not obnoxious casino noises. Something unmistakably AngelMech.

## Ghost Claw //04B — 01 // Exaggerated articulation

The jaws now read as mechanisms under load, not as smooth motors. The movement is slowed and staged so you can see each stage.

| Behavior | 004B improvement |
| --- | --- |
| Finger closure | Staggered movement with a 160 ms delay between fingers. |
| Resistance | More pronounced hesitation upon contact. |
| Mechanical recoil | Fingers visibly yield outward under excessive pressure. |
| Contact memory | Fingers briefly retain resistance instead of immediately snapping inward. |
| Release | Fingers open sequentially in reverse order. |
| Pressure | Metal coloration visibly changes under stress. |

## Ghost Claw //04 — The Anatomy of a Mechanical Grip

NACREVOID INTERACTIVE / ANGELMECH / R&D DISC 04

Our little arcade machine is becoming a legitimate physics laboratory. 🌈

I've built this directly on Laboratory 003, preserving the original plushie models, cabinet, Chromatic Resonance lighting, pendulum dynamics and difficulty presets. Your previous version remains untouched.

### 01 // Mechanical evolution

The three fingers are no longer synchronized copies of one another. Each has its own articulation state, contact detection and response to resistance.

| Mechanic | New behavior |
| --- | --- |
| Independent servos | Each finger closes independently. |
| Joint articulation | Three fixed-length mechanical links per finger. |
| Contact resistance | Obstructed fingers slow down or yield. |
| Asymmetric gripping | Fingers can close at different angles. |
| Load redistribution | Support changes as the plushie moves. |
| Rotational torque | Off-center grips can rotate captured plushies. |
| Progressive slipping | Overloaded plushies gradually shift downward. |
| Contact failure | Losing sufficient support can cause a prize to fall. |
| Pendulum dynamics | Retained from Laboratory 003. |

There is still no randomized payout system. Your success depends on the physical conditions of the catch.

### 02 // Two ways to experience the machine

You can switch between both modes during gameplay without restarting or changing the underlying physics.

**✧ Arcade Mode**

The default experience, focused on playing rather than analyzing.

- Original arcade controls and difficulty presets.
- Unobstructed view of the plushies.
- Automatic finger articulation.
- No unnecessary engineering overlays.

**⌬ Engineering Mode**

This is where things get interesting. You can inspect the machine while it's operating, including individual joint angles, closure percentages, estimated contact pressure, load distribution and grip reserve.

| Visualization | Meaning |
| --- | --- |
| 🩵 Cyan | Detected contact |
| 💚 Mint | Secure support |
| 💛 Yellow | Obstruction or uneven load |
| 🩷 Pink | Slipping contact |
| ❤️ Red | Critical grip condition |
| 💜 Lavender | Unobstructed finger |

You can also pause the simulation and advance it in 1/30-second increments, allowing you to investigate exactly why a particular grab succeeded or failed.

I've included a servo compliance slider to experiment with how readily the fingers yield to resistance.

## Laboratory 003 — what changed

The 003 update added the cable physics. Steer the trolley, drop the cable, and watch the claw swing before it grips.

| Feature | Status |
| --- | --- |
| Original plushie models | Preserved |
| Chromatic Resonance lighting | Preserved |
| Cabinet aesthetic | Preserved |
| Gravity and collisions | Preserved |
| Two-axis pendulum physics | ✦ New |
| Claw tilting with cable swing | ✦ New |
| Motor acceleration and braking | ✦ New |
| Momentum-dependent gripping | ✦ New |
| Variable cable length | ✦ New |
| Live swing-angle meter | ✦ New |
| Three difficulty presets | ✦ New |

Difficulty presets in the page: Practice, Arcade, Expert, plus Custom. All of this stays in the 004 build.
