# Heaven with a Coin Slot — Update

The updated claw machine lab. Same cabinet, same plushies, now with three independent fingers, an Engineering Mode, and more expressive jaw motion.

`index.html` is one self-contained page with no build step and no dependency. Steer the trolley, drop the cable, and watch the claw swing before it grips.

Live here: https://fiji-flower.github.io/heaven-with-a-coin-slot/

## Jump to the other labs

- Ultimate Claw Unlock: https://fiji-flower.github.io/ultimate-claw-unlock/
- Claw Physics Laboratory 001 (prototype): https://fiji-flower.github.io/claw-physics-laboratory/

These two links also sit at the top of the page, next to the title.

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
