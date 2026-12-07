# Section 02 layout target — Lava Ascent

This is the construction specification for the second gameplay chapter. It is not an importable level string.

## Intended progression

| Beat | Approx. section share | Gameplay purpose |
|---|---:|---|
| Ship entry | 0–12% | Establish ship handling after the cube opening |
| Rising shaft | 12–38% | Alternating ceiling/floor control |
| Magma chamber | 38–62% | Briefly widen the route, then offset hazards |
| Pressure climb | 62–88% | Increase precision without hiding hazards |
| Exit | 88–100% | Controlled acceleration and transition to wave |

## Construction rules

- Keep the safe flight corridor visually distinct from decoration.
- Place decorative lava, embers, and background structures outside collision paths.
- Introduce one new pressure point at a time; avoid combining a speed change with an unreadable transition.
- Keep hazard spacing consistent enough to learn, then vary it deliberately.
- Test the section at the intended refresh rate and on Android hardware before increasing object density.

## Serialization gate

Before producing a final level string, verify the ship portal object ID, speed portal IDs, object rotations, and trigger syntax in Geometry Dash 2.2091. Then create the raw object string, encode it using the verified level-string format, round-trip decode it, and test it in a new disposable level.
