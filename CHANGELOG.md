# Changelog

## 2.19.5 — 2026-12-26

### Changed

- The home page and `/projects` link the soil dashboards at soil.owenmedeiros.com instead of the retired grafana.owenmedeiros.com
- `/projects/soil-moisture` rewritten against the current soil-sensor repository: nine sensors (seven plants, two DHT22 climate nodes), eight dashboards, firmware 2.5.0 with a 12-hour offline queue, InfluxDB in Docker, Slack alerts and tested backups. Setup instructions that belong in the repository and uptime figures nobody measured are gone
- New preview screenshot of the live dashboard, plus one of the room climate panels; the old gauge screenshot is removed

## 2.19.4 — 2026-12-09

### Added

- Links to the MIT Quantum Nanostructures and Nanofabrication Group site (qnn-rle.mit.edu) wherever the group is named: the home page, `/about`, `/research` and `/projects/qnn-blog`

## 2.19.3 — 2026-11-28

### Fixed

- A stretching payload can no longer take a session back off a day it already recorded. The Shortcut sends a rolling window of recent Bend workouts and every day it touches is recounted from scratch, which is what makes re-sending safe — but a window has an edge, and the day at that edge is cut off partway through. `write_habit` merges per day by replacing the whole record, so the partial recount won. On 2026-09-20 a 25-event window whose oldest workout landed mid-morning on 8/25 rewrote that day from two sessions to one, three weeks after a full Health export had measured both, on a run that was green and looked like every other. `_richer` in `import_shortcut_stretching.py` now decides each day: a higher count wins, and on a tie the record carrying detail wins. A windowed payload may raise a day and never lower it
- The same replace had been stripping hand-transcribed days. `backfill_stretching.py` filled 9/2, 9/3, 9/6 and 9/9 from Bend's Recent History on 2026-09-10 — days Bend writes no HealthKit record for at all — and the very next Shortcut run, re-covering those dates with bare counted lines, took `routines` and `backfilled` straight back out of them. Detail now survives a payload that carries none, so the tooltip keeps the routine name and the day keeps its provenance. Those four days are restored here
- The importer logs `kept the recorded value on N day(s) this window covered only in part` when it holds a day back, so the window sliding off the back of a day reads as itself rather than as a session going missing

### Changed

- The window was widened from 25 events to 100 on 2026-09-25, and 8/25 repaired itself on the first run at the new width — the whole day was back inside the window, so the recount returned it to two sessions with nothing about the day having changed except how much of it was being looked at. That is the clearest confirmation of the diagnosis the data could offer, and it is why this no longer hand-repairs that day
- No day has gone down in the two months since, because at 100 events the window still holds every Bend workout in Health at once. That headroom is nearly spent: 81 sessions have arrived through this route since 2026-08-23, so at a session a day the window is full in about three weeks, and the oldest day starts being clipped again. The guard is preventive rather than curative today, which is the moment to land it
- `docs/bend-stretching-shortcut.md`, `docs/habits-pipeline.md`, `AGENTS.md`, and the `habits-data` skill record the window's edge as the thing that makes re-sending non-trivial, that the guard is deliberately one-way — a count that genuinely needs to come down comes down through `import_health.py`, which reads a whole export and so is authoritative about a session's *absence* in a way a window never is — and that raising the event count buys headroom without removing the need for the guard, since any count can be outgrown
- The guide describes the 100-event setting rather than the 25 it was written against, and notes that the gaps at 9/12, 9/14, 9/17 and 9/23 all survived the widening: the signature of a routine Bend never wrote to Health rather than of a window that was too short. Reaching further back cannot forward a record that does not exist

## 2.19.2 — 2026-11-20

### Changed

- Home and About pages link Adiabatic Machines (adiabaticmachines.com) and MIT Lincoln Laboratory (ll.mit.edu) where each is named
- Lincoln Laboratory role now reads "superconducting electronics for quantum and classical computing" instead of "quantum computing and advanced sensing applications"

## 2.19.1 — 2026-11-19

### Changed

- Recorded talks (thesis defense and ASC 2024) now sit on the Research page under the doctoral thesis; `/talks` redirects to `/research`

### Removed

- Talks page and its nav tab

## 2.19.0 — 2026-11-18

### Added

- Talks page (`/talks`, linked in the nav) listing recorded talks as linked thumbnails, no embeds: the PhD thesis defense (MIT, 13 May 2025, YouTube) and *A 16-bit Superconducting Nanowire Memory Array* (ASC 2024, 3 September 2024, IEEE CSC)

## 2.18.1 — 2026-11-17

### Changed

- Home and About pages now list the current position as Founding Research Engineer at Adiabatic Machines (2026–present), leading chip design and cryogenic measurement; MIT Lincoln Laboratory (2025–2026) moves to Background

## 2.18.0 — 2026-10-30

### Added

- Two fast I–V presets on the live simulator's 5 nm SNSPD wire (thin-film limit), each a fixed schedule of held currents whose length is known before it starts (about 1,100 ps of simulated time for the wire and 1,300 ps for the diode, at most 1,400 and 2,100), with a progress bar and a Stop button. *Wire I–V* sweeps ±1.2 I<sub>dep</sub>; on the CPU reference both signs switch at 0.97 I<sub>dep</sub> (GL 1.00) and retrap at 0.29 (SBT hotspot current 0.32), I<sub>r</sub>/I<sub>sw</sub> = 0.30. *Diode η(B)* finds the switching current both ways at 15 fields up to ±410 mT on the notched wire and plots I<sub>c±</sub> and η against field: I<sub>c+</sub>(B) = |I<sub>c−</sub>(−B)| exactly, η linear from zero, 13 % at most near 255 mT
- After each preset the page grades the curve against what measured SNSPD and diode I–V curves show (Charaev 2017, Frasca 2019, Li 2011, Hortensius 2012, Hou 2023, Castellani 2024): zero voltage below switching, a step-like switch, hysteresis with I<sub>r</sub>/I<sub>sw</sub> in the measured range, I<sub>sw</sub> and I<sub>r</sub> against the GL and SBT closed forms, ± symmetry, the resistive branch under the normal line; for the diode, η(0) = 0, the (I, B) → (−I, −B) symmetry, η odd and linear in B, the favoured direction rising then falling, η peaking at a finite field
- The thin wire now takes a perpendicular field, entering as the frozen applied vector potential (A = −B(y − y<sub>c</sub>) x̂); the GPU check runs the thin mode in a field with a notch

### Changed

- While a sweep or preset runs on the thin wire, the heat runs 12× faster instead of 3× (the oxide takes four substeps per step to stay stable). Steady states are unchanged; at 3× the presets' 60 τ holds left the retrapping current about 40 % under the hotspot current
- *Reference I–V* is now *Block I–V*

## 2.17.1 — 2026-10-29

### Changed

- The live simulator's notch is now a V instead of a square: 45° walls cut into one long edge, centred between the contacts and through every layer, a quarter of the width deep and twice that wide at the edge, with its point aimed across the strip. The node set matches tdgl3d's triangular vacuum hole exactly, the 3-D view draws the slanted walls, and the GPU check runs with the V. On the CPU reference (39 nm block, 0.2 H<sub>c2</sub>, heat on) it switches at 0.71 and 0.51 I<sub>dep</sub>, η ≈ 16 %

## 2.17.0 — 2026-10-28

### Fixed

- The live simulator's I–V curve is a real DC curve. The old ramp swept the bias in tens of picoseconds while the block takes about 500 ps to settle on its normal branch, so the curve was a thermal lag: it overshot on the way up and never showed a retrapping current. The sweep now steps the current and holds each point until two 20 τ windows agree on the voltage and the peak temperature, drawing only settled points. While sweeping, the heat equations run up to 16 times faster (diffusion, Joule heating and the escape to the silicon scaled together), which leaves every steady state unchanged. The shunt is bypassed during a sweep

### Added

- *Reference I–V* button: the 20 nm block at 4.2 K, no field, no shunt, swept to 1.2 I<sub>dep</sub> in steps of 0.02. On the CPU reference it switches at 0.83 ± 0.01 I<sub>dep</sub> onto the normal line and retraps at 0.25 ± 0.01
- Switching and retrapping currents for both signs, each ± half a step, with their errors against closed forms for the block at the bath temperature: GL depairing (Clem and Kogan Eq. 42) for switching, and the Skocpol–Beasley–Tinkham hotspot current for this wire (finite length, leads at the bath, the solver's own film → SiO₂ → Si conductance, normal where the current exceeds depairing at the local temperature) for retrapping. Reference lines for both on the I–V plot
- Bath temperature slider, 4.2 K to 9.6 K: a uniform offset of θ in the Ginzburg–Landau term (exact, since the heat equations are linear in θ); temperature readouts and traces follow it
- Notes on the sweep, the detection, the closed forms and the CPU reference numbers (4.2 K: switching −17 % against GL, of which 4.5 % with heating off; retrapping +11 % against SBT; 6.5 K: −7.5 % and +8 %; I<sub>r</sub>/I<sub>sw</sub> = 0.30 against 0.22–0.28 measured on 5 nm NbN wires by Charaev et al. 2017)

## 2.16.0 — 2026-10-28

### Added

- The live NbN simulator has a **Notch** switch in its right panel: a notch 30 nm along the block and a quarter of its width deep, cut into one long edge, centred between the contacts and through every layer. Its walls are vacuum to the condensate (tdgl3d's vacuum hole: links into it are cut, so no supercurrent crosses the rim). The 3-D view cuts it out of the film, photons cannot land in it, and the page's GPU check now runs with a notch too
- With a perpendicular field the notched block is a superconducting diode, and the I–V panel shows its efficiency η = (I<sub>sw+</sub> − |I<sub>sw−</sub>|) / (I<sub>sw+</sub> + |I<sub>sw−</sub>|) once a bipolar sweep has switched both ways. On the CPU reference (39 nm block, 0.2 H<sub>c2</sub>, heat on) it switches at 0.71 and 0.48 I<sub>dep</sub>, η ≈ 19 %; without the notch the two are equal. tdgl3d gives the same asymmetry within about 10 %. A notes paragraph explains the edge-barrier mechanism and cites Castellani, Medeiros et al., arXiv:2406.12175

## 2.15.0 — 2026-10-28

### Added

- A **Photon event** preset in the live 3-D simulator. It loads a 5 nm × 98 nm × 472 nm NbN SNSPD wire at 0.92 I_dep, read out by 50 Ω through 50 nH, and fires a 1550 nm photon at the centre each time the wire has recovered. The wire switches, its hotspot grows to about 150 nm, the current moves to the load, the wire retraps about 85 ps after the photon, and the current returns with L/R = 1 ns
- The wire is solved in the thin-film limit (no screening; its Pearl length is tens of µm against a 100 nm width), which lifts the screening equation's step limit, so dt goes from 0.017 τ to 0.1 τ. On the CPU reference this matches a 0.03 τ step to three digits. The GPU check also runs this mode through a switching photon
- Series inductance up to 100 nH, and a 5 nm SNSPD wire size in the block menu (field controls off there)
- A write-up of the CPU reference against the literature: detection threshold 0.90 I_dep at 1550 nm (Zotova & Vodolazov 2012: 0.90), hotspot growth, and retrap versus latching against Kerman 2009 and Annunziata 2010. The model latches only below L/R ≈ 10–25 ps, about ten times shorter than Kerman's NbN wires, and the page says so
- The Windows WebGL check also runs the photon-event preset

### Fixed

- A one-layer film is drawn with its cell's thickness, rather than as a zero-thickness sheet that showed the oxide through it

## 2.14.5 — 2026-10-28

### Changed

- The live simulator's field lines no longer sit on a visible grid: each line still carries the same flux (so lines crowd where the field is strong and thin out where the film screens it, the usual Faraday convention), but each seed now moves at random within its cell, with the same draw on every trace, so a uniform applied field reads as a field rather than a lattice
- Field lines fade out where the field is weak, from 30% of the applied field down to nothing below 4%

### Added

- A legend for the field lines on the 3-D view: the colour is |B| over the applied field (blue screened, ink at the applied field, red crowded at the film's edges), the spacing is equal flux per line, and bold lines run through vortex cores

## 2.14.4 — 2026-10-28

### Fixed

- The live simulator's 3-D view is sharp again on devices that lost the GPU before 2.14.3 (every Windows Chrome, from the Direct3D shader bug): the page remembered each lost context and capped its resolution at a third, permanently. That count now starts over under a new key, a minute without a lost context forgives one earlier loss, and a slow patch (another tab, the GPU check) lowers the resolution for 20 s instead of for the rest of the visit
- With headroom, the view now grows to every device pixel (up to 2x), not three quarters of them

## 2.14.3 — 2026-10-28

### Fixed

- The live simulator runs on Windows Chrome again: Direct3D 11 (through ANGLE) could not compile the 3-D view's shader (`error X3067: 'vec3_ctor_int_int': ambiguous function call`, from vector constructors mixing int and float literals), so the GPU context was lost on load. Every constructor now uses float literals
- On owenmedeiros.com the page reports what happened on each load (started, GPU check result, errors, lost GPU contexts, a heartbeat after 20 s) to `/api/sim-report` with `sendBeacon`, anonymously (browser and GPU strings plus the page's own state)

### Added

- `.github/workflows/webgl-windows.yml` and `scripts/webgl-check/check.mjs`: on each change to the live simulator, Chrome on a Windows runner loads both the branch's copy and the deployed page with four ANGLE backends (default, D3D11, D3D11 WARP, SwiftShader), fails on any error, lost context, stalled solver or failed GPU check, and on failure prints ANGLE's shader-compiler log
- The live simulator's field lines respect the film's Meissner screening: lines are now seeded evenly in flux on a plane through the film (each line carries the same flux) instead of evenly in area upstream, and inside the block the traced field is the solver's own B = curl A at every node instead of the coarse Biot–Savart estimate, which leaked the crowded edge field into the film. Lines now drape around the screened film and cross it only through vortex cores and the outer λ of its edges, where the solver lets flux in

## 2.14.2 — 2026-10-28

### Added

- Two 2026 entries on `/research`, and in `references.bib`: *Fast-Recovery Epitaxial NbN Superconducting Nanowire Single-Photon Detectors with Saturated Efficiency at 1550 nm in Liquid Helium* (Nano Letters 26(21), 6848–6856) and *Ab initio modeling of superconducting devices* (SPIE Advanced Photon Counting Techniques XX, PC1401908)

### Changed

- The Nature Electronics memory-array entry in `references.bib` now carries its final volume, issue and pages (9(1), 69–77) instead of the online-first `1--9`

## 2.14.1 — 2026-10-27

### Changed

- The live simulator's field lines are fully 3-D: the field (applied plus the film's own, by Biot–Savart from its supercurrent) is sampled on a grid around the stack and traced from seeds spread evenly across the applied field upstream of the block, so line density follows the flux, plus a line through each vortex core; drawn in depth order with background-coloured halos so crossings read in depth, wider and stronger when near, faint where the stack hides them, fading at their ends, coloured by |B| / B_a as before

## 2.14.0 — 2026-10-27

### Added

- The live simulator has a **shunt resistor** (default 20 Ω) and a series inductance (default 2 nH): the bias splits between the block and the shunt, so a hotspot pushes its current into the shunt and the block can cool, as in a shunted detector; readouts show both currents, and the notes give the selection rules from the detector literature (shunt small next to the hotspot, L/R longer than the thermal recovery)

### Changed

- Field lines now follow the gallery's S/I/S figure: lines in the mid-plane, coloured by |B| / B_a, with the film's own field from its supercurrent (Biot–Savart, scaled to the solver's curl A inside the film), so they bend around screening and crowd through vortices
- The 3-D view is sharp again: it grows to 0.75 of the device resolution (was 0.6) as soon as the GPU has headroom, and the ray march is back to its finer step
## 2.13.5 — 2026-10-27

### Added

- The live simulator has a **Field lines** toggle (off by default): lines of B = curl A traced through the block from the solver's own vector potential and continued along the applied field outside it, with a bolder line through every vortex core

### Changed

- The live simulator starts at a quarter of its resolution and one solver step per frame, and only scales up while timed frames stay quick, so GPUs that time out (seen on Intel Arc under Direct3D 11) get a chance to run; if the GPU still drops the page, the 3-D view names the GPU

### Fixed

- A page whose WebGL context the browser has already taken away now says so, instead of reporting a missing EXT_color_buffer_float
- The 3-D view's shader no longer indexes a uniform array by plane (Direct3D 11 expands that into a long branch chain inside the ray march) and reads the field glow's links directly, a likely cause of Chrome on Windows dropping the page

## 2.13.4 — 2026-10-27

### Fixed

- The live simulator is lighter on weaker GPUs: it starts at a lower render resolution, takes at most 120 solver steps per frame, uses a shorter ray march, and drops resolution further if frames stay slow; after the GPU stops responding it restarts with half the step budget and a lower resolution, and remembers that on the device
- When WebGL2 is unavailable, the 3-D view itself says so and shows the browser's own reason and whether WebGL1 works, and gives the Chrome steps to turn it back on (restart, graphics acceleration setting, chrome://gpu)

## 2.13.3 — 2026-10-26

### Fixed

- The live simulator no longer leaves a blank white 3-D view without explanation: it reports a lost GPU context (and restores it), a frame that did not draw, or a solver that went unstable, naming the GPU; the GPU check line names the GPU too
- Its |ψ| map tops out at a pale blue instead of white, with stronger face shading, so a vortex-free film still reads as a solid block; the translucent colour key no longer uses `backdrop-filter`, which some browsers mishandle over a WebGL canvas

## 2.13.2 — 2026-10-25

### Changed

- The live simulator has a small xyz axis triad in the corner of the 3-D view that turns with the camera, and the I–V curve now sits under the time traces, beside the controls

## 2.13.1 — 2026-10-25

### Changed

- The live simulator's I–V ramp is a bipolar triangle (0 → +peak → 0 → −peak → 0, repeating) that waits at each zero crossing until the film is below about 4.4 K and superconducting again; the I–V plot covers all four quadrants, the time traces span the whole cycle, and switching and retrapping currents are given for both signs

## 2.13.0 — 2026-10-25

### Changed

- The live simulator shows the TDGL order parameter directly: the film is coloured by |ψ| (the new default) or by the phase of ψ, with a colour key on the view; vortex tubes remain as a third view
- A more polished look for the live simulator: metallic gold contacts, glassy oxide with edge highlights, bevel glints, a soft shadow and a gradient backdrop
- The current, voltage and temperature traces now sit right under the 3-D view; the controls use a segmented bias switch and a collapsible "Material and display" group
- The TDGL page's poster for the simulator shows the new |ψ| view

## 2.12.0 — 2026-10-25

### Added

- A Flux flow preset in the live simulator (20 nm block, 0.5 Hc2, 0.2 I_dep): about ten vortices stream across without latching, at the real SiO₂ cooling
- A Joule heating on/off switch in the live simulator, for isothermal flux flow

### Changed

- The live simulator's vortex surface is drawn at a fraction of each layer's bulk |ψ|, so a field no longer paints false sheets along the film faces; one light model for tubes and solids
- One colour scheme across the 3-D views: vortex cores are teal everywhere (live simulator and the gallery scenes), the field glow is violet, heat stays red to yellow; gallery posters re-rendered
- A flux-flow paragraph in the TDGL page's live simulator section

## 2.11.1 — 2026-10-25

### Changed

- The TDGL page links the live simulator near the top, not only from its section under Circuits

## 2.11.0 — 2026-10-24

### Added

- A live 3-D TDGL simulator at `/projects/tdgl/live/nbn-3d.html`: an NbN block on SiO₂/Si at 4.2 K with bias current, field, penetration depth, heat, click-to-absorb photons, current/voltage/temperature traces and a ramped I–V curve, solved on the reader's GPU (WebGL2), about 470 KB, self-contained
- A "detector block you can run" section on the TDGL page linking it, with a rendered poster

## 2.10.2 — 2026-10-16

### Changed

- The site icon is now an "OM" monogram (Liberation Serif Bold outlines, off-white on the site's `#1c1c1a`) instead of a photo: `favicon.svg`, a 16/32/48 px `favicon.ico`, and a 180 px `apple-touch-icon.png`, about 20 KB in all

### Removed

- `public/logo.png`, the 1 MB photo that was served as the favicon

## 2.10.1 — 2026-10-06

### Added

- A copyright line in the site footer, "© <year> Owen Medeiros. All rights reserved.", with the year taken at build time
- A `LICENSE` file: the site's source code is MIT; its writing, images and data stay all rights reserved; vendored third-party files keep their own licenses

## 2.10.0 — 2026-10-03

### Added

- **Single-photon detection** on `/projects/tdgl-simulation`: the Zotova & Vodolazov NbN replication (detection current against photon energy, absorption position and width, and one detection event frame by frame) and latency against absorption position in wide WSi strips after Patel *et al.*
- **Heater nanocryotrons** on the same page: a planar hTron switching and resetting, the same pulse latching under a larger load, a stacked 3-D hTron with heat crossing the oxide, and its switching current against heater current
- Both capabilities in the page's "What it simulates" list

## 2.9.0 — 2026-10-03

### Added

- **Interactive 3-D scenes on `/projects/tdgl-simulation`**: an S/I/S stack screening a perpendicular field, vortex lines in a normal and a 45°-tilted field, flux flow through a 3 ξ strip, and a field-cooled S/I/S ground plane with a 3×3 moat grid seen three ways (vortex cores, supercurrent, field lines). Each is a rendered image until *Explore in 3-D* loads the scene, which can then be rotated, panned and zoomed, with layers toggled from the legend; the tilted-field figure switches between its two field directions. plotly's gl3d bundle is vendored under `public/projects/tdgl/3d/` and fetched only on that click, so reading the page loads nothing new
- A **Circuits** section on the same page: the notched-wire vortex diode and the four-diode bridge rectifier run as one TDGL device, a self-heating hotspot that switches and latches, and the inductance, AC impedance and capacitance solvers

### Changed

- The TDGL page now opens by describing tdgl3d as what it has become — a fully 3-D superconducting circuit simulator with vortex dynamics, transport current, heating and line-parameter extraction — with a short list of what it simulates, rather than as a solver for vortex dynamics alone
- The **Scale** table carries the current timings at double and single precision, and the integrator advice now points to IMEX where the field evolves, instead of forward Euler throughout
- The projects index describes TDGL Simulation as a 3-D superconducting circuit simulator

## 2.8.4 — 2026-09-17

### Changed

- The `/habits` summary table now scores each habit in the direction it is meant to move. Screen time is the one of the five to be cut back, so counting a day the moment usage was recorded measured the sync rather than the habit — its "best streak" was simply the length of its history, and grew by one every night whatever the numbers said. A day of screen time now counts only when the Mac and the phone together stay at or under 2h, so the streak and best columns read as runs of days under target; a habit supplies that rule as `counts` and the other four keep the old "did it at all". A day with no record counts for neither direction — an unsynced day is unknown, not good
- Screen time's **Amount** cell carries the lightest day beside the daily average (`2h 10m a day · lightest 0h 07m`), which is the number worth beating when the goal is less. The **Days** column is now **Good days**, since for screen time it counts days on target rather than days with data, and a note under the table says which way each habit is scored

## 2.8.3 — 2026-09-12

### Added

- An **ORCID** link in the site footer and in the `/about` contact list, after Google Scholar

## 2.8.2 — 2026-09-12

### Added

- A **Google Scholar** link in the site footer and in the `/about` contact list, after LinkedIn. The profile id is the one `scripts/fetch_scholar.py` already defaults to, so the link and the publication-fetching script now point at the same profile rather than only the script knowing it

## 2.8.1 — 2026-09-12

### Changed

- Push-ups now sit in the rightmost column on `/habits` rather than second from the left. It is the newest habit and the shortest history, so leading with it put the emptiest block next to the longest one; moving it to the end lets the columns read roughly oldest-first. The summary table and the SVG `aria-label` follow the same order

## 2.8.0 — 2026-09-10

### Added

- A **push-ups** column on `/habits`, the fifth heatmap, counting reps a day. The Puuush app posts each set to Strava, so the data arrives on the nightly Strava refresh with no new credential and no new transport — but it arrives awkwardly. Puuush files sets as a generic `Workout`, which an Apple Watch strength circuit also is, so `fetch_strava.py` matches on the activity **name** rather than on `sport_type`; and the count exists only as free text in the description (`Total Reps: 15`), which `/athlete/activities` does not return at all. There is no structured field to read instead — Strava's strength-workout breakdown comes back with an empty set list for these — so every session costs a second, per-activity call
- `build_pushup_days` therefore treats `pushups.json` as a cache rather than an output: a day already recorded with the same number of sessions is reused untouched and never re-read, so cost tracks what changed instead of how long the history is. The first run across the 730-day default window spent exactly one detail call, which is what keeps this inside Strava's 200-per-15-minutes limit as the column fills in. Days resolve newest first and stop at a budget, so a backlog sheds its oldest end rather than today's, and re-reading a day whose session count moved is what lets a set edited or deleted in the app correct itself afterwards
- A day whose description cannot be parsed is skipped with a warning rather than written as a zero. The page renders a zero as an ordinary rest day, so a Puuush release that reworded `Total Reps` would otherwise present as not having trained — the one fragile assumption here, made loud instead of plausible

### Changed

- `/habits` says five things rather than four, and names Strava as the source of both running and push-ups; the summary table, the SVG `aria-label`, and the page description follow
- `AGENTS.md`, `docs/habits-pipeline.md`, and the `habits-data` skill record why push-ups are matched by name, why the description is the only source of the count, and why the cache is load-bearing rather than an optimisation

## 2.7.2 — 2026-09-10

### Added

- Five Bend sessions the automated route never delivered — 2026-08-24, 09-02, 09-03, 09-06 and 09-09 — transcribed from the app's Recent History into `scripts/bend-history.csv`. Only the missing days were added: `write_habit` merges per day, so re-transcribing a day HealthKit already recorded would overwrite a measured count with a hand-typed 1

### Changed

- `/habits` no longer describes stretching as recorded by hand. It has arrived through Apple Health and the phone's Shortcut since 2.3.0; hand transcription is now the exception, for the routines Bend does not write to Health at all
- The heatmap legend said shading was relative to each habit's quartiles. Habits with four or fewer distinct values — stretching, nearly always one session — are mapped straight onto the ramp steps instead, so the legend now says "range"

### Fixed

- `docs/bend-stretching-shortcut.md` blamed a missing day on Toolbox Pro's Flexibility-only workout-type filter dropping a session Bend had filed as Yoga or Mind & Body. That is the wrong diagnosis for this account: **Bend writes no HealthKit record at all for Tech Neck**, confirmed by looking in Health on 2026-09-10, which is why all three Tech Neck days were empty while neighbouring routines arrived. Widening the type filter cannot help — the workout does not exist to be filtered. The doc and the `habits-data` skill now record the signature that tells the two apart: a type-filter miss loses scattered days, a routine Bend never writes is missing on every day it appears in Recent History

## 2.7.1 — 2026-09-06

### Fixed

- `scripts/habits_daily.py` rebases onto `origin/main` before pushing. A push to a branch that has moved on is rejected outright, and the agent swallows the failure to stay alive, so the commit sat unpushed while every run still reported success — three days of screen time were stranded that way at the start of September, surfacing only when someone read the log. Nothing upstream prevents it: `habits.yml` and `stretching.yml` push habit data of their own, so `main` moves without this machine involved. The pull carries `--autostash`, because collection can leave unrelated files dirty and a rebase refuses to start on a dirty tree, and `--no-edit`, so nothing can open `$EDITOR` on an agent with no terminal attached. A conflict aborts the rebase rather than leaving it half-applied, which would make `busy()` refuse to commit on every later run and turn one bad day into a silent permanent stall

## 2.7.0 — 2026-09-05

### Added

- `/maths/mandelbrot` — an interactive Mandelbrot and Julia viewer, and the fifth page on the site to carry JS. Drag to pan, pinch or scroll to zoom, **Orbit** to follow the sequence `z0, z1, z2, ...` under the pointer and read off the period of the cycle it settles into. Switching to **Julia** takes `c` from wherever the parameter plane is centred and puts a thumbnail of the Mandelbrot set in the corner; dragging its marker moves `c` live, so the Fatou-Julia dichotomy — connected inside `M`, Cantor dust outside — becomes a gesture rather than a claim. The fragment records mode, centre and magnification, so a view is a link, and is applied on `hashchange` as well as at load
- `public/maths/mandelbrot.js` — the viewer. Escape time is smoothed to a fractional count, `nu = n - log2(ln|z_n| / ln R)` at `R = 256`, which is `-log2` of the escape potential up to an additive constant: checked against a reference at `R = 1e8` over 60,000 parameters, the two agree to `4e-6` (at `R = 4` the error is `0.07`, enough to see the bands move). The image is built by progressive refinement — 16x16 blocks, then 8, 4, 2, 1, each pass computing only what the last one skipped, which totals exactly one image, so the coarse preview costs nothing — and the work is time-sliced across frames, with the last finished image blitted under the new transform while a gesture is live
- Interior points are shortcut three ways: closed-form tests for the main cardioid and the period-2 disc, then Brent-style period checking for everything else. Over 200,000 random parameters at a budget of 6,000 iterations the shortcuts and plain iteration disagree nowhere, and pixel-counting the area with the same kernel gives 1.509 against the accepted 1.5065
- `.mandel-*` styles in `Base.astro`, including the five palette stops the script bakes into a 2,048-entry lookup table. The inset thumbnail ramps towards `--mandel-mark` rather than towards the ink, which is what keeps it legible in dark mode where the ink and the panel background are both nearly black

### Changed

- The `/maths` index lists four pages rather than three and gains a `description` of its own; it had been falling back to the site-wide one, which is about superconducting electronics. With Bertrand now sampling live, all four run in the browser
- The zoom stops at `x1e14`, measured rather than guessed: at `x1e13` a pixel near `c = -0.74` is `5e-16` against a `1.6e-16` gap between doubles and the image is clean, at `x1e14` it goes grainy, and at `x1e15` whole rows of pixels collapse onto one value and the view is bands of noise. The readout says when the view is into that range
- `AGENTS.md` and the habits CSS comment count five JS pages; the habits block still described itself as the only one

## 2.6.5 — 2026-09-05

### Added

- Every entry in the `/research` publications list is now a link, resolved to the publisher of record: DOIs (`doi.org`) for journal articles, `opg.optica.org` abstracts for the three CLEO papers, IEEE Xplore for the two conference papers without a findable DOI, arXiv for the two preprints, and the DSpace handles already used above for the two theses

### Changed

- The two theses duplicated in the publications list now point at the same MIT handles as the entries in the Theses section
- Both Nature Electronics entries now carry the journal's own citation, checked against Nature's "Cite this article" block. The 2026 memory-array paper moves from the advance-online `1–9` to its final `9, 69–77`, and the 2025 rectifier loses the `(5)` — Nature cites by volume and page only, and that issue number came from Google Scholar rather than the publisher

### Removed

- *Control of bulk superconductivity via surface-bound electric fields in ion-gated niobium nitride thin films* (Proc. 11th Conf. "Solid State Surfaces and Interfaces", 2020). The proceedings volume has no DOI or publisher record anywhere online, so the entry could not be linked like the rest. It remains in `references.bib`

## 2.6.4 — 2026-09-03

### Fixed

- The `com.owenmedeiros.habits` LaunchAgent template named the wrong Python. 2.6.3 pointed it at the resolved Command Line Tools binary on the theory that `/usr/bin/python3` is a shim whose Full Disk Access grant can never apply; that reasoning is wrong on this machine, and the change broke the agent the first time it was installed from the template — two consecutive runs on 2026-09-03 died with "cannot open knowledgeC.db (authorization denied)". TCC keys the decision to the path launchd is told to execute, and `/Library/Application Support/com.apple.TCC/TCC.db` allows `/usr/bin/python3` while holding no row of any kind for the CLT binary. Back to `/usr/bin/python3`, which is what AGENTS.md documented all along and what read `knowledgeC.db` nightly through 2026-09-02. The comment now records the evidence and the `sqlite3` query to re-check it, instead of an argument from how the binary is built
- The template had no `EnvironmentVariables` key, so every push the agent made aborted. launchd starts jobs with `PATH=/usr/bin:/bin:/usr/sbin:/sbin`, which does not contain `git-lfs` (`/opt/homebrew/bin/git-lfs`); this repo tracks PDFs through LFS and its `pre-push` hook tests for the binary with `command -v git-lfs`, so the run committed, logged `push failed ... 'git-lfs' was not found on your path`, and nothing reached GitHub. Setting `PATH` to put Homebrew first fixed it on the next run. Independent of the interpreter, and needed by any future agent that pushes
- The documented install redirected `sed` output straight onto `~/Library/LaunchAgents/com.owenmedeiros.habits.plist`. The shell truncates the target before the command on the left runs, so a failure — most easily the template not being on the branch you have checked out — leaves a 0-byte plist, which unloads the service silently. That is how the agent went dark on 2026-09-03. Now it builds into a temp file, runs `plutil -lint`, and moves the result into place, so a working install survives a failed reinstall

## 2.6.3 — 2026-09-03

### Changed

- The screen-time LaunchAgent now collects **three times a day** — at login, at 12:00 and at 23:00 — instead of only at 23:00. `knowledgeC.db` and Biome are pruned to roughly four weeks, so a night the Mac was shut is a day of history no later run can recover, and a single 23:00 slot meant one closed lid cost a day. The noon run picks up a missed night; `RunAtLoad` catches a Mac that was off through both. Repeat runs are free by construction: `write_habit` merges, so the noon run's partial day is overwritten by the fuller number at 23:00, and `habits_daily.py` skips the commit when no day changed
- The nightly staleness check **fails the run** rather than printing a warning annotation, and screen time's window drops from 4 days to 2. Annotating was no better than nothing: screen time stopped delivering after 2026-08-30 and sat stale for days with every run green, because a `::warning::` is only visible to someone who opens the run. Stretching keeps the 4-day window — it only has days on which a session happened, and rest days are real (three 2-day gaps in August 2026), so 2 days there would cry wolf every weekend. Both habits are checked before the step exits, so one stall cannot hide another

### Added

- `scripts/com.owenmedeiros.habits.plist`, the LaunchAgent as a checked-in template with `{{HOME}}`/`{{REPO}}` placeholders and a one-line `sed` install in AGENTS.md. It was previously only ever a file on one Mac, which is how it came to point at `/usr/bin/python3` — a shared Xcode shim that re-execs the real interpreter, so the Full Disk Access grant on it never applied and `knowledgeC.db` failed with a bare "authorization denied". The template names the resolved Command Line Tools binary and says why, so a reinstall cannot quietly reintroduce that

### Fixed

- `habits_daily.py`'s docstring named a plist and a log file that have not existed since the agent stopped being screen-time-only (`com.owenmedeiros.screentime.plist`, `screentime-daily.log`), and still recommended pointing launchd at `/usr/bin/python3`, which is the exact configuration that failed

## 2.6.2 — 2026-09-01

### Fixed

- The guide told you to schedule the Shortcut as a daily time-of-day automation at 11:30 PM. That cannot work: HealthKit refuses to read while the device is locked — access is relinquished ten minutes after the screen locks and returns only on unlock — so a fixed-time automation fires on a locked phone, `Get Workouts` cannot reach the Health store, and the Shortcut dies before it sends anything. The failure presents as a request that never arrives, which looks like a network or token fault and is neither. Documented the **Bend → Is Closed** app trigger instead, where the phone is unlocked by construction and the session is pushed seconds after it happens. Also spelled out why last-25-events scoping is what makes an unreliable trigger tolerable: any single successful run recomputes ~25 days, so a run of failures is repaired completely by the next success

## 2.6.1 — 2026-09-01

### Fixed

- The Shortcut guide told you to set Toolbox Pro's Get Workouts to a seven-day date range. It scopes by a count of recent events instead, so that setting does not exist. Documented as **last 25 events**, which suits the pipeline better than a window would: at roughly a session a day it reaches back about 25 days, so a missed run is repaired by the next one for weeks rather than for a week

## 2.6.0 — 2026-08-31

### Added
- Bend → `/habits` now updates on its own, without the Mac. A scheduled iOS Shortcut reads the last seven days of Bend workouts out of Apple Health and POSTs them as a `repository_dispatch`; `.github/workflows/stretching.yml` merges them into `stretching.json`, commits, and the usual Cloudflare deploy follows. HealthKit is on-device only and Health does not reach the Mac, so a push from the phone is the only transport that exists — the previous route had one, but it landed in iCloud Drive and was picked up by a LaunchAgent, so it only ran when the Mac happened to be on. That is why stretching stopped at 2026-08-22
- `docs/bend-stretching-shortcut.md` — the phone-side build guide that `AGENTS.md` has referred to since 2.2.0 without it existing: token scope, every action in the Shortcut, how to test the route with no phone involved, and what each failure mode looks like. Leads with a five-action Shortcut that sends only today's count, since it proves the whole pipe with no loop and no date arithmetic; the seven-day span version is a drop-in replacement, and a span overwrites the day-count for the same date, so upgrading needs no cleanup
- A date-only fallback, so a payload of workout *display strings* still counts correctly. Shortcuts coerces a list variable dropped into a text field to strings like `Flexibility 2026-08-31 at 8:35 AM` rather than to JSON, and that is a plausible shape for what Toolbox Pro's `Get Workouts` hands over. A line carrying a bare `YYYY-MM-DD` and nothing else parseable now counts as one session on that date, and two such lines on one date count as two — summed, where an explicit `date,count` is still taken at its word. Deliberately narrow: it needs a full ISO date, so a line in any other date format still fails loudly rather than being quietly half-read. Session counts, which is what the heatmap buckets on, come out exact; only the tooltip minutes are lost, and a later object payload overwrites the day and restores them
- The ingest workflow logs the first 400 bytes of the payload. The shape of what the phone sends is the one thing that cannot be checked from a laptop, and a run that parsed nothing was otherwise indistinguishable from a run that received nothing. No new exposure — the same timestamps are committed to `stretching.json`
- Workout **objects** as a payload, not just text lines. Bend writes only `HKWorkout` records, which stock Shortcuts cannot read at all, so the payload realistically comes from a tool that hands back objects (Toolbox Pro's `Get Workouts`, Health Auto Export). The importer unwraps a `sessions`/`workouts`/`data` wrapper, accepts whichever spelling of `startDate` the producer uses, survives a payload JSON-encoded twice (what Shortcuts does to a list variable dropped into a text field), and filters on source itself via `--source` (default `Bend`), so a Strava run in the same window is dropped rather than counted as stretching. This is what keeps the phone side to two actions — date formatting and source matching both fail silently in Shortcuts, so neither belongs there
- `--payload-file` on `import_shortcut_stretching.py`, reading the same session lines from a file or stdin instead of the drop folder. The drop folder, the dispatch payload, and a full `export.zip` all reach the same `union()` and `stretch_days()`, so a session counts identically however it arrived and the routes can overlap without disagreeing
- A staleness warning in the nightly job when `stretching.json` or `screentime.json` has not moved in more than four days. Neither has a schedule CI can check up on, so a deleted Shortcut or a stopped LaunchAgent previously showed up only as a column that quietly stopped growing

### Fixed

- Stock Shortcuts cannot enumerate workouts at all: `Find Health Samples` covers quantity and category samples, an `HKWorkout` is neither, and *Workouts* is simply absent from its Type list (Toolbox Pro sells a `Get Workouts` action for exactly this gap). The guide now says so plainly and redirects to what *is* readable — Mindful Minutes, a category sample carrying start and end dates that feeds the span format unchanged, or Active Energy filtered by source — with the three paid/manual fallbacks if Bend writes only workouts. Recorded in the `habits-data` skill as a dead end
- The guide named a "Find Workouts" Shortcuts action that does not exist. The real action is **Find Health Samples** with its *Type* set to Workouts, and per-item dates come from **Get Details of Health Sample** rather than off the repeat item directly. It now also opens by running that one action bare, which is the only reliable way to learn what Bend calls itself in the *Source* field — guessing that string is the likeliest way to end up with a Shortcut that runs cleanly and sends nothing
- An explicit zero-session day (`2026-08-29,0`) was rejected as an unparseable line, so the simplest possible Shortcut — one that sends today's count once a day — would have failed its run every rest day, which is exactly the false alarm `--empty-ok` exists to prevent. A zero count is now recognised and dropped; the heatmap already reads an absent day as zero
- Sessions were counted against the runner's local date, which on a UTC runner files a 22:30 session under the following day. `stretching.yml` pins `TZ: America/New_York`
- A JSON payload collapsed into one unparseable line. `split_lines` now decodes a JSON object or array properly before falling back to stripping delimiters as noise; it also splits on semicolons, since joining lines with a separator is markedly less fiddly in Shortcuts than building a multi-line text variable

### Changed

- `AGENTS.md`, `docs/habits-pipeline.md`, and the `habits-data` skill all recorded that Bend does not sync to Apple Health. That described the 2026-08-23 export, taken before the connection was on, and it is no longer true — all three now point at `import_health.py --list-sources` as the way to settle it for a given export rather than asserting either answer

## 2.5.0 — 2026-08-30

### Added

- `/maths/bertrand-paradox` is interactive. Four ways of drawing a chord at random — two points on the circle, a point along a random radius, a point anywhere in the disc, and the line through two interior points — each sampled live, with a **Compare all four** mode that puts them side by side. **Show → Midpoints** swaps each chord for its own midpoint, which is where the methods separate most clearly, and **Run** streams the sample in so the estimate can be watched settling
- `public/maths/bertrand-paradox.js` — the sampler. Every rotation-invariant method reduces to a density on `p`, the chord's distance from the centre, and the chord beats the triangle side exactly when `p < 1/2`; all four densities are known in closed form, so the strip under the circle draws the sampled histogram against the exact curve and shades the half whose area *is* the answer. Sampling runs off a seeded generator, one stream per method, so raising the count extends the sample rather than drawing an unrelated one
- A fourth method Bertrand did not list: the line through two uniform points in the disc. Pairs of interior points on a chord number as the cube of its length, so the induced density is `(16/3pi)(1-p^2)^(3/2)` and the answer is `1/3 + 3*sqrt(3)/(4*pi) ~ 0.7468`, checked against 4e6 Monte Carlo samples
- The page now says outright that the question has every answer in `(0,1)`, not three: `f(p) = (a+1)p^a` gives `P = (1/2)^(a+1)`, and two of Bertrand's own answers are already in that family. Plus Jaynes' invariance argument for `1/2`, and why it does not make the other constructions wrong

### Changed

- The `/maths` index no longer singles Bertrand out as the static one; all three pages run live

### Fixed

- The old listing's second method — *fix one endpoint, choose the other at random* — was labelled `P = 1/2`. It is the first method with the rotation already applied, and gives `1/3`. The page now makes that the point of its own section, since it is the most common way to get the paradox wrong

### Removed

- The MATLAB listing and `bertrand_paradox.m`. The four methods run live, at any sample count. `bertrand.png` stays as the page's opening figure, with a caption noting that its third panel's colours are inverted — the code coloured `|y| > r/2` as the long case when that is exactly the short one

## 2.4.2 — 2026-08-30

### Changed

- `/projects/tdgl-simulation` is rebuilt around the current solver. The page had one MATLAB gif and a code sample for an API (`TDGLSolver`) that no longer exists; it now carries eight figures from [`omedeiro/nanowire_tdgl`](https://github.com/omedeiro/nanowire_tdgl) and the results they demonstrate — the 3x3 array of 4 um holes where the flux front stalls at the array perimeter and field-cooling is the only way to trap anything, the S/I/S ring that expels flux to 9.2 mT because the plane screens rather than because the hole is small, vortex nucleation, screening currents around a hole, and the cross-sections against the London and pair-breaking-wall solutions. Every number on the page comes from the repo's own figures
- Source link points at `nanowire_tdgl` (the Python package) rather than `simulation6336`, which is now credited as the MATLAB original. The install and quick-start snippets are the real `tdgl3d` API
- Both MATLAB gifs are kept, moved into a closing provenance section

### Added

- `public/projects/tdgl/` gains six PNGs and two gifs. Every figure links to its full-resolution file, since the four- and six-panel ones are not legible at 42rem, and every image is `loading="lazy"` — the page is 8 MB of figures and only the first one is above the fold
- `nb-hole-array-trapped.gif` is requantised to a 64-colour palette with dithering off: 8.4 MB to 3.1 MB with no visible change to the physics panel, since dithering adds exactly the per-pixel noise GIF's run-length coding cannot compress

## 2.4.1 — 2026-08-30

### Changed

- The running habit is measured in miles rather than kilometres. `fetch_strava.py` divides Strava's metres by 1609.344 on the way out and writes `"unit": "mi"`, and the existing 853 days in `running.json` were converted in place — `extra.distance_m` still carries the raw metres, so the conversion is reversible

## 2.4.0 — 2026-08-30

### Added

- `/maths/euler-spiral` is interactive. One curve reached three ways, each with its own sliders: the Fresnel integrals, the turtle walk the page used to show in MATLAB, and the road transition the curve exists for. Drag to pan, pinch or scroll to zoom, **Trace** to walk a point along the curve with the circle matching its curvature at each moment. The strip under the plot draws curvature against arc length, which is the definition of the curve as a straight line
- `public/maths/euler-spiral.js` — the viewer. Curves are sampled by tangent turn rather than by parameter, since the Fresnel phase grows quadratically and the coils at `s = 8` need 25x the samples per unit length that the straight middle does; the midpoint rule then lands within `2e-5` of tabulated `C(t)` and `S(t)` across the whole slider range. Every sample carries its own closed-form curvature rather than having it differenced back out of the polyline

### Changed

- The transition comparison holds both alignments between the **same two straights**, the way the choice actually presents itself, rather than starting both from one straight. Sharing an entry tangent instead makes the two curves diverge by roughly the tangent distance — half a radius at 90° — which swamps the shift `p = L²/24R` the comparison exists to show. Between fixed tangents the difference is exactly that shift plus the earlier start, and both are checked against the geometry rather than taken from the series
- The `/maths` index now calls out Bertrand as the one page that is still a MATLAB listing; the tiling and Euler spiral pages both run live

### Fixed

- A display equation too wide for the 42rem column now scrolls in its own box rather than pushing the page sideways on a phone (`.katex-display { overflow-x: auto }`)

### Removed

- The MATLAB listing, `euler_spiral.m` and `euler.png`. The turtle mode is that loop, running live

## 2.3.0 — 2026-08-29

### Added
- `/maths/aperiodic-tiles` — a tiling builder you can pan and zoom on a phone or a desktop. Three tilings, built three different ways: Penrose P3 rhombs by substitution of the two Robinson triangles, Ammann–Beenker by cut and project from `Z^4` through an octagonal window, and the hat from a stored patch. Pointer events cover mouse, trackpad and touch through one code path, so a drag pans, two fingers pinch and a flick glides; the canvas centre is clamped to stay over the patch, since one determined scroll otherwise leaves a blank canvas with no clue which way to come back
- `public/maths/hat-search.mjs` — the derivation of the hat, as a runnable script. It enumerates all 10,209 8-kite polykites, keeps the 341 whose outline is a simple 13-gon, asks an exact-cover solver which of those can fill discs of radius 5, 12 and 30, and picks out the one that is forced to mix reflections in the ratio `1 : phi^4`. That one is the hat. Runs in about eight seconds, standard library only. The page's hat patch (475 tiles, radius 44) comes from the same solver, and is stored rather than generated because the search grows exponentially — that radius took three random restarts and `8.8e8` nodes, and four restarts at radius 50 each gave up after `2.5e9`

### Changed

- `/maths` index no longer claims every page is MATLAB, which stopped being true with the tiling page

## 2.2.0 — 2026-08-26

Released without a changelog entry; recorded here after the fact.

### Added

- `scripts/import_shortcut_stretching.py` — merges Bend sessions dropped into `iCloud Drive/habits/stretching/` by a scheduled iOS Shortcut, wired into the nightly LaunchAgent. Reuses `import_health`'s `union()` and `stretch_days()` so a session imported from a Shortcut and the same session from a full Health export produce the same number. Spans dedupe on the exact `(start, end)` pair, so a 7-day window run daily cannot double-count

### Changed

- `/habits` column order: running, commits, screen time, stretching

## 2.1.5 — 2026-08-25

### Fixed

- Missing space before several links on the home page ("work developed<a>", "and some<a>", "publications</a>,<a>"). Astro's HTML compressor drops whitespace-only runs that span a newline, so any link the source starts on its own line lost the space in front of it. `compressHTML` is now off — the pages are small and JS-free, so keeping the authored whitespace costs less than reflowing prose around the compressor

## 2.1.4 — 2026-08-24

### Changed

- `/habits` tooltips latch open on tap: tapping a cell keeps it up, tapping it again dismisses it, and tapping another cell moves it there. Previously a tap showed the tooltip only while the finger was down, because a touch pointer is destroyed on release and fires `pointerleave` immediately after `pointerdown`.
- The tapped cell is outlined while its tooltip is open, since touch has no hover state to show which cell is being read.
- Dismissing on page scroll is replaced by dismissing on horizontal scroll of the chart, which is the case that actually leaves the tooltip misaligned. Vertical scroll needs no handling — the tooltip travels with the chart.

## 2.1.3 — 2026-08-23

### Fixed

- Empty `package.json`, committed in 2.1.2 by a version-bump one-liner that opened the file for writing before reading it. `main` could not build until this landed

### Added

- Full history on `/habits`: running back to 2019-01-01 (228 → 851 days) and commits to 2020-06-04 (275 → 418), re-fetched with a wider window. The chart no longer spans a hardcoded 104 weeks — it derives its span from the earliest day any habit holds, so older data stops being clipped as it accumulates
- `implausible_sleep()` in `import_health.py` — refuses to write when the median night is under three hours, the shape an Apple Watch worn for afternoon naps but not overnight produces. A guard, not a filter, matching `fetch_screentime.implausible()`

### Removed

- The sleep column. There is no night sleep data to show: `InBed` records stop 2024-09-20, sleep staging stops 2023-12-13, and the only two records since May 2026 are afternoon naps. The importers and `sleep.json` stay, so restoring the column is a one-line change once sleep tracking is on

### Changed

- `habits_daily.py` commits a habit file only if its own importer just wrote it. Previously it committed any change to those paths, so a hand-run import would have been auto-committed unreviewed

## 2.1.2 — 2026-08-23

### Added

- `scripts/import_shortcut_sleep.py` — merges sleep dropped into `iCloud Drive/habits/sleep/` by a scheduled iOS Shortcut. Apple Health has no API and no local store on the Mac (it syncs through CloudKit's private database, not as files), so the only route is a phone-side push; iCloud Drive is the one such surface readable without Full Disk Access. Reuses `import_health.sleep_days` and `union` so a night from a drop file and the same night from a Health export cannot disagree, and filters tagged `InBed`/`Awake` samples, which Apple files under the same sleep type as the asleep stages and which would otherwise overstate a night

### Changed

- `screentime_daily.py` becomes `habits_daily.py` and now collects screen time *and* sleep, independently — one failing does not stop the other — committing whichever habit files changed. The LaunchAgent is relabelled `com.owenmedeiros.habits`, logging to `~/Library/Logs/habits-daily.log`

## 2.1.1 — 2026-08-23

### Fixed

- iPhone screen time, which the previous release recorded as unusable. `read_biome` now parses the `SEGB` segments under `~/Library/Biome/streams/restricted/App.InFocus/` as protobuf records rather than sweeping the bytes for anything that decodes as a plausible timestamp. Three things were wrong, not one: `tombstone/` directories hold sync bookkeeping rather than usage and were being read as sessions; StandBy — the charging clock face — is logged like an app and was a third of the total; and a synced Apple Watch is indistinguishable from a synced iPhone by path alone. Real data now gives a 1.78 h/day median over 29 days, against the 18 h/day and 2033 dates the old heuristic produced
- `read_knowledge` catching only `sqlite3.OperationalError` when opening the database. A Full Disk Access denial raises the parent `DatabaseError`, so the one failure the FDA hint exists for produced an unhandled traceback instead

### Added

- `scripts/screentime_daily.py` and a `com.owenmedeiros.screentime` LaunchAgent — daily collection at 23:00, committing `screentime.json` to `main` only, path-limited and skipped mid-rebase. Runs under `/usr/bin/python3` so the Full Disk Access grant lands on that interpreter rather than on `/bin/sh` and every shell script with it

### Changed

- iPhone screen time is on by default; `--iphone` becomes `--no-iphone`. `implausible()` still gates every write

## 2.1.0 — 2026-08-23

### Added

- `/habits` page: five GitHub-style heatmaps (running, stretching, screen time, commits, sleep) as side-by-side vertical columns, newest week at the top, with a hover/tap tooltip showing that day's numbers and a summary table of totals and streaks
- `scripts/fetch_strava.py` — OAuth fetch for the running habit
- `scripts/fetch_github.py` — contribution calendar via the GitHub GraphQL API
- `scripts/fetch_screentime.py` — Mac and iPhone screen time from local `knowledgeC.db` and Biome data (Apple exposes no web API)
- `scripts/import_health.py` — stretching (from the Bend app) and sleep, in one pass over an Apple Health `export.zip`
- `scripts/backfill_stretching.py` and `scripts/bend-history.csv` — hand-recorded Bend sessions predating the Apple Health connection, which does not backfill
- `scripts/habits_common.py` — shared env parsing and merge-on-write habit file handling
- `.github/workflows/habits.yml` — nightly refresh of the Strava and GitHub habits, committing to `main` to trigger a deploy; warns and skips rather than failing when credentials are not yet configured
- Two years of running (227 days) and GitHub commit (273 days) history, plus three weeks of backfilled Bend sessions

### Changed

- `Base.astro` gains a `Habits` nav entry and an opt-in `wide` prop (52rem) used only by `/habits`
- `/habits` is the one page carrying client-side JS, for the heatmap tooltip

### Removed

- `habits-wip.md`, superseded by the implemented page

## 2.0.1 — 2026-07-25

### Removed

- budget.owenmedeiros.com and wedding.owenmedeiros.com links from the homepage "Live apps" section

## 2.0.0 — 2026-07-25

Complete rebuild: migrated from MyST/Jupyter Book on GitHub Pages to Astro on Cloudflare Workers.

### Added

- Astro static site with minimal single-column design (serif body, small sans-serif nav, dark-mode aware, no client-side JS)
- `src/layouts/Base.astro` (site shell + all global CSS) and `src/layouts/Md.astro` (markdown page wrapper)
- Cloudflare Workers deployment (`wrangler.jsonc`) serving `dist/` as static assets on the custom domain `owenmedeiros.com`
- "Live apps" section on the homepage linking grafana., budget., and wedding.owenmedeiros.com
- Redirects: `/contact` → `/about`, `/publications` → `/research`, `/thesis` → `/research`
- Custom 404 page
- KaTeX math rendering in markdown (remark-math + rehype-katex)

### Changed

- Content reorganized: Contact merged into About; Publications and both thesis abstracts combined into a single Research page; projects and maths pages ported to `src/pages/` with assets in `public/`
- Maths pages now show their figure at the top
- Homepage title changed to "Owen Medeiros — Technical Profile" and duplicate on-page name heading removed
- Publications converted from a `{cite}`-based bibliography to a static markdown list (sources kept in `references.bib`)
- TDGL animation GIF downscaled from 28 MB to 4.5 MB; QNN blog PDF (46 MB) split into two parts to fit the Workers 25 MiB asset limit

### Removed

- MyST/Jupyter Book tooling: `myst.yml`, `_toc.yml`, `_config.yml`, `requirements.txt`, `_build/`, `_static/`
- GitHub Pages deploy workflow (`.github/workflows/deploy.yml`) and `DEPLOYMENT.md`
- `old-html-site/` legacy site
