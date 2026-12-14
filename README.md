# 4WD RoboSoccer Bot

Arduino-based 4WD football robot (IKS project): two-tier 180x140x4 mm chassis, BO motors, curved ball scoop and servo kicker.

- `cad/` – interactive Three.js CAD viewer with view presets, exploded view, layer toggles and STL export
- `game/` – playable 3D game using the same robot model (WASD/arrows to drive, Space to kick, C to switch camera)
- `docs/` – presentation deck

Everything is plain HTML loading Three.js from a CDN, so no build step. Serve locally with `python3 -m http.server` or enable GitHub Pages (Settings > Pages > Deploy from branch > main / root).
