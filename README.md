# INCV6 incubator — heat & airflow 3D

Interactive 3D result of the INCV6 CO₂ incubator heater simulation (Elmer FEM, CAD-based model):
chamber wall temperatures vs the dew point at 37 °C / 90 %RH, airflow streamlines, sensors and heater zones Z1–Z12.

**Open it:** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/

Current page: steady state of run v19 (room 18 °C, 26 Nov).

**Play:** https://yogisetiawan-eng.github.io/yogisetiawan-eng-incv6-heater-play/player/ — sliders for the room and every
heater (walls Z1–Z5, front flange Z7, door Z8, electronics); sensors, wall maps vs the dew limit, flange, pan and a
room-step time chart, computed instantly from the v19 per-heater responses of the 3D model (no new simulation).

Files: `index.html` (three.js viewer), `surfaces.json` (wall temperatures), `flow.json` (streamlines),
`zones.json` (heater zones, loops, operating condition), `player/` (slider player + `data.json`). No build step; any static host works.
