# INCV6 incubator — heat & airflow 3D

Interactive 3D result of the INCV6 CO₂ incubator heater simulation (Elmer FEM, CAD-based model):
chamber wall temperatures vs the dew point at 37 °C / 90 %RH, airflow streamlines, sensors and heater zones Z1–Z12.

**Open it:** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/

**Final heater setup (8 Dec, journal rev 16):** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/journal/ —
400 W electrical limit with every heater on (350 W with the flange leg caps); four front-flange leg loops with MOSFET caps
for balanced headroom; reserve wire Z2 on the left wall centre (normally off); wiring diagram (which zones are in series,
which runs are in parallel), wire to install per zone, power of every zone in each room, and the front flange original vs
tuned in a 22 °C room.

**Original vs tuned heaters, by room (7 Dec, final layout C):** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/rooms/ —
one page per room (15, 22 and 30 °C): original heater layout against the tuned layout (wall zones + corner strips, four
front-flange leg loops, room-scheduled channels), full Elmer runs on the fixed heat mesh. Buttons: Original / Tuned /
Difference, temperature or margin to the dew point, heater zone maps, streamlines. Files in `rooms/<room>/`.

**Journal:** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/journal/ — method (why Elmer, CAD to
simulation, how far the model is trusted), the original layout and its problem, the fix, the comparison in each room
with the 3D views embedded, firmware settings and the heater build table.

Current page: steady state of run v19 (room 18 °C, 26 Nov).

**v28 — original heater layout on the accepted model (4 Dec):** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/v28/ —
your original layout (MOSFET weight² rule, Z10 20 %, chamber air mixing ×4) against the old model v20. Teal markers: your measured
points with the real value and the model value (right/top wall middle, back-right corner, glass corners, bottom-back corner).
Buttons: Old model (v20) / Accepted model (v28) / Difference; Temperature / vs dew point / Heater zone map. Files in `v28/`.

**Before vs after tuning (current result):** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/compare/ —
original heater layout (v26, every MOSFET as built, PWM power rule) against the tuned layout (v25: wall face centres,
12 corner/edge strips, front flange and door bands, autoport heaters), room 18 °C. Buttons: Before / After / Difference,
Temperature / vs dew point / **Heater zone map** (every zone coloured and labelled with its W and W/m²), streamlines
coloured by temperature or speed, cut planes, click any wall for its temperature. Files in `compare/`.

**Play:** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/player/ — sliders for the room and every
heater (walls Z1–Z5, front flange Z7, door Z8, electronics); sensors, wall maps vs the dew limit, flange, pan and a
room-step time chart, computed instantly from the v19 per-heater responses of the 3D model (no new simulation).

Files: `index.html` (three.js viewer), `surfaces.json` (wall temperatures), `flow.json` (streamlines),
`zones.json` (heater zones, loops, operating condition), `player/` (slider player + `data.json`). No build step; any static host works.
