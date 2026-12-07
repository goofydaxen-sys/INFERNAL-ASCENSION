# Section 01 — Awakening (Cube)

Status: **layout draft; not yet imported or playtested in Geometry Dash**.

- Target role: opening 0–12% of the level.
- Start mode: cube, normal size, 1x speed.
- Layout span: X=15 through X=5535.
- Objects: 185 floor blocks and 20 spikes (205 total).
- Hazard rhythm: mostly single spikes, with a few double/triple clusters to establish the opening rhythm.
- Theme direction: dark basalt floor, distant lava glow, ember particles, restrained orange/red pulses.

## Data files

- `01-awakening-cube.raw.txt`: readable inner level string.
- `01-awakening-cube.levelstring.txt`: gzip + URL-safe Base64 encoding of that exact raw string.

## Validation

The encoded payload was round-trip checked (URL-safe Base64 decode + gzip decompress reproduces the raw text). This validates the encoding pair only; it does not prove in-game import compatibility or gameplay balance. Import into a disposable new level and playtest before expanding.
