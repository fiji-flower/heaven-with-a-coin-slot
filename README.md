# Heaven with a Coin Slot — Update

The updated claw machine lab. Same cabinet, same plushies, now with three independent fingers, an Engineering Mode, expressive jaw motion, procedural sound, 18 achievements, a field journal, and a cabinet that moves.

`index.html` is one self-contained page with no build step and no dependency. Steer the trolley, drop the cable, and watch the claw swing before it grips.

Live here: https://fiji-flower.github.io/heaven-with-a-coin-slot/

## Jump to the final lab

- Secret Plushie Lab: https://fiji-flower.github.io/secret-plushie-lab/

This link also sits at the top of the page, next to the title. It is the only link on the page.

## Ghost Claw //12J — Public Playtest

Seraph Chassis S-01, build 012J. A masthead and cabinet pass.

### 01 // A quieter masthead

The title and the Japanese line ふわふわキャッチャー now share one size. The page adds letter spacing until the row is full, so there is no empty gap in the middle. The small ✧ and ⟡ marks stay at the ends.

The build line and the "Cabinet / Free play" line are gone from the header. They now sit in a small release footer at the bottom of the page.

### 02 // The marquee works as a button

The marquee shows **PLAY**, then **CLICK HERE**, and swaps every few seconds. Press it and the page moves you to the cabinet with the keyboard on the machine. It does not drop the claw, so a stray click costs nothing.

### 03 // A see-through cabinet panel

The cabinet panel is now really see-through, with no separate artwork behind it. The glass marquee and the panel share one quiet surface.

### 04 // What stayed

The claw, the three fingers, the modules, the 18 achievements, the journal, the settings gear and the phone controls are the same. Sound defaults are still 99% / 81% / 88% / 77%, with atmosphere at 85%. Your save keeps the same key.

### 05 // One link

The top of the page has one jump button: Secret Plushie Lab. It points to https://fiji-flower.github.io/secret-plushie-lab/.

## Ghost Claw //12I — Public Playtest

Seraph Chassis S-01, build 012I. A title and marquee polish pass.

### 01 // The title fits the width

The name now sits beside a Japanese line, ふわふわキャッチャー, with a small star on each side. On a wide screen the page measures both lines and shrinks them to fit the header, then adds letter spacing to fill the rest. A narrow screen keeps the normal size.

### 02 // The marquee is a play button

The marquee now shows **PLAY**, then **CLICK HERE**. Click it and the page moves you to the cabinet and puts the keyboard on the machine, so Space works at once. It does not drop the claw, so you never lose a run by clicking it.

The old rotating slogans are gone from the marquee.

### 03 // What stayed

The claw, the three fingers, the modules, the 18 achievements, the journal, the settings gear, the phone controls and the sound are the same. Sound defaults are still 99% / 81% / 88% / 77%, with atmosphere at 85%. Your save keeps the same key.

### 04 // Jump to the other labs

A jump button sits at the top of the page, next to the title. The page now has one button only: Secret Plushie Lab.

## Ghost Claw //12A — Public Playtest

Seraph Chassis S-01, build 012. This is the build we show to new players.

### 01 // First visit

A small card asks you to find a little ghost. "How to play" opens a short window with four steps.

| Step | What it says |
| --- | --- |
| 01 · Aim | Move the claw with arrow keys, WASD or the arrow buttons. Tap the pile in Top view. |
| 02 · Drop | Press Space or Drop & Grab. |
| 03 · Discover | Achievements, modules and the field journal wait in the pockets. |
| 04 · If Space does nothing | Click the claw machine once, then press Space again. The page needs the machine to focus. |

Close the card and the page remembers it. A small "How to play" button stays above the crane controls.

### 02 // Settings in a gear

All the cabinet and sound settings now sit behind a small gear button. It is in the view bar, just after the mute audio button. Tap it to open the panel.

The panel holds the ambient score, the cabinet shell, the engraving, and a new Display quality choice:

| Choice | Effect |
| --- | --- |
| Original / full detail | Full resolution and frame rate. |
| Light / lower render resolution | Smaller picture and fewer frames. Physics and records do not change. |

The relic transmission atelier is gone. The four stat tiles are gone too: Resonance, Collection, Clean streak and Archive. The same numbers stay in the pockets, the modules and the achievements.

### 03 // Phone controls

On a narrow screen, a row of arrow buttons and a DROP button sits under the cabinet. The desk controls stay on wide screens.

### 04 // Playtest station

A fold-out in the field notes panel. It has three tools:

- Export progress, to save a JSON file.
- Import progress, to load one again.
- Export playtest report, to save counts and your notes. The report does not hold your save file, and nothing uploads by itself.

### 05 // Sound

The page still starts sound at your first click or key press. Defaults: master 99%, mechanics 81%, fabrics 88%, chimes 77%. Atmosphere stays at 85%.

Your save keeps the same key, so an existing collection carries over.

### 06 // Jump to the other labs

The two jump buttons are back at the top of the page, next to the title.

## Ghost Claw //11P — Pocket Archive

Seraph Chassis S-01. The archive left the page and moved into the cabinet, where you can open it over the playfield.

### 01 // Achievements, in a pocket

H, or the Achievements button in the corner of the cabinet, opens the relic archive as a pocket over the machine. It holds the same 18 milestones and the live technique numbers in Engineering view. Escape closes it. A small dot marks the button while new achievements wait.

### 02 // The field journal

J, or the Field Journal button, opens a new journal with two pages. It works the same way: Escape closes it, and a dot marks a new discovery.

Discoveries are eight ways to play. You find one by doing it, not by reading it. A missed catch can find one too. The hint stays hidden until you find it, and Engineering view then shows the exact rule and the physics behind it.

| Discovery | What it asks of you |
| --- | --- |
| ∿ The Slingshot | Swing into a plushie instead of dropping straight down. |
| ⊙ Stillwater | Build a swing, let the claw settle, then drop. |
| ⤨ Counterwave | Steer at the right moment to take energy out of the swing. |
| ♡ The Shepherd | Nudge a plushie into a new spot even when you miss. |
| ⌬ Domino | Push one plushie so it moves a neighbor. |
| ↗ The Drift | Approach a plushie diagonally as the claw descends. |
| ✧ Feather Touch | Carry a plushie gently, even if it later slips. |
| △ The Recovery | Watch a strained grip settle back into safe support. |

Personal bests keep your own records in Arcade and Expert. Five records, and the best plushie for each.

| Record | Measure |
| --- | --- |
| ∿ Wildest Catch | Biggest swing when you dropped and won. |
| ♡ Gentlest Catch | Lowest average grip strain on a winning carry. |
| ☽ Longest Retrieval | Longest drop to prize journey that ended in a win. |
| ⚡ Closest Call | Highest grip strain you survived on a win. |
| ⊙ Steadiest Lift | Smallest average swing while lifting a prize. |

Records start with this build. Your collection, achievements and module history stay, as long as the browser keeps the same local save.

### 03 // Prize return

A win now shows the plushie on its own, with a small return animation. Drag it to turn it, or use the arrow keys. Press Continue when you are done and the cabinet comes back.

### 04 // Controls

| Key | Action |
| --- | --- |
| ← ↑ ↓ → | Move the trolley |
| Space | Drop and grab |
| Drag / scroll | Orbit and zoom the view |
| R | Restock |
| M | Modules |
| H | Achievements |
| J | Journal |

### 05 // What stayed

The living cabinet, the seven modules and their fusion recipes, the 18 milestones, the relic transmission atelier and the procedural sound engine are all still here. Sound still arms itself: it starts at your first click or key press. The volume defaults are the same as before.

This build adds an ambient score that plays under the machine. You can switch it off, and the Atmosphere slider sets its level at 85%. A Preview achievement button next to it shows the toast without earning the medal.

| Audio channel | Default |
| --- | --- |
| Master volume | 99% |
| Mechanical sounds | 81% |
| Fabric and impacts | 88% |
| Reward chimes | 77% |
| Atmosphere (ambient score) | 85% |

## Ghost Claw //10N.5 — Nacre Neural Current

Seraph Chassis S-01. The cabinet is now a living part of the machine, and the arcade layer around it grew up with it.

### 01 // The cabinet breathes

I called this xenospinal architecture: a glass spine that carries light and motion instead of a printed decal.

The Nacre Neural Current v4 has mirrored petals that fold and reopen every 9 seconds. They drift in opposite directions over a 72 second cycle. Petal roots follow the membrane around a packet of light that travels the spine every 48 seconds. Where two currents meet, they fade at the pane edges.

| Control | What it does |
| --- | --- |
| Engraving motion | Current hybrid, Archive 010 Motif Bloom, or Archive 009 Vertebral relic. |
| Engraving family | Vertebral relic, Seraph carapace, or Thorn constellation. |
| Motif morph | 32% default. At 0 the engraving freezes. |
| Prismatic optics | 65% default. At 0 the prismatic reflections stop. |
| Reactive chrome | 65% default. |

The interface ornaments stay still. Only the glass engraving moves. Every setting here is cosmetic, and Archive 009 and 010 keep both older engraving systems, so the look I built before is still in the machine.

### 02 // The equipment cache

The modules moved into a cache panel. Press M, or use the button, and pick a boost for the next drop. There is no cost until you drop.

| Module | Cost | Effect |
| --- | --- | --- |
| ∿ Tide Anchor | 2 | Extra cable damping while armed and through the catch. |
| ◎ Halo Lock | 2 | 38% more grip capacity for the next drop. |
| ↗ Soft Ascension | 1 | Slower ascent and chute travel, so the load changes less. |
| ☾ Velvet Descent | 2 | 44% slower descent, so the cable has more time to settle. Unlocks with Little Trio. |
| ✿ Triad Bloom | 2 | 550 ms more closure time for all three jaws. Unlocks with Trinity Contact. |
| ≋ Stillwater Hymn | 3 | Fusion of Tide Anchor and Soft Ascension. |
| ⌘ Seraph Circuit | 3 | Fusion of Halo Lock and Soft Ascension. |

The last two are fusion modules. You see the recipe only after you recover a prize with each part, so the cache has something to find. You still start with 3 credits, and each eligible prize pays 2.

### 03 // Eighteen milestones

The archive now holds 18 achievements. Some are about the machine, some are about technique, and some are about luck with a steady hand.

| Milestone | Requirement |
| --- | --- |
| ✧ First Contact | Win your first plushie. |
| ◇ Little Trio | Win three different plushie types. |
| ✿ Little Heaven | Win all five plushie types. |
| ⌬ Ghost Pilot | Win on Expert without a power-up. |
| ↗ In the Groove | Win three in a row without a power-up. |
| ☽ Comeback | Win without a power-up after three misses in a row. |
| ∿ Pendulum Whisperer | Win after a drop during a swing of 15° or more, without a power-up. |
| △ Trinity Contact | Win after a grip with all three fingers, without a power-up. |
| ⚡ Power On | Win using any power-up. |
| ⌘ Harmonic Fusion | Win using a combined power-up. |
| ✦ Anomaly | Win using a rare power-up. |
| ⊙ Stillpoint | Swing the claw, let it settle, then drop without a power-up. No win needed. |
| ⤨ Cross-Current | Win after a drop with a swing along both axes, without a power-up. |
| ∿ Storm Rider | Win after a drop during a swing of 30° or more, without a power-up. |
| △ Equal Devotion | Win after sharing the load evenly across all three fingers, without a power-up. |
| ♡ Grip Rescue | Win after a strained grip relaxes, without a power-up. |
| ✧ Soft Carry | Win after a steady carry with low grip strain, without a power-up. |
| ⌬ Two-Finger Hold | Win after holding a plushie with exactly two fingers for a moment, without a power-up. |

Engineering view now shows live technique numbers: swing peak, stillness time, balanced jaw time, load peak, drop angle and drop X / Z. You can see how close a drop came to a milestone instead of guessing.

### 04 // The interface atelier

The achievement toast has its own workbench. Pick a real event or a test event, then try a silhouette, a crest, a rarity treatment, a trace animation, a duration and an intensity. Turn on Apply to real unlocks and that design shows up when you earn the medal.

The atelier is preview only. It never gives achievements or credits.

### 05 // Sound

The sound engine is the same procedural one. The page now arms audio for you: sound starts at your first click or key press, and the button reads Start audio until then. The top strip shows Audio armed so you know the state.

| Audio channel | Default |
| --- | --- |
| Master volume | 99% |
| Mechanical sounds | 81% |
| Fabric and impacts | 88% |
| Reward chimes | 77% |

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
