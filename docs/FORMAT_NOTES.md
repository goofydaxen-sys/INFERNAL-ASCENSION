# Level-data format notes

The starter data is a text serialization candidate, not a standalone `.gmd` file.

## Raw string

The raw file contains a starting metadata prefix followed by semicolon-separated object records. Each ordinary object record is represented as comma-separated key/value pairs.

The current starter records use:
- `1`: object ID
- `2`: X coordinate
- `3`: Y coordinate

The prototype includes standard block records and spike records. The precise import mechanism and in-game interpretation still need to be verified in Geometry Dash 2.2091 with the user's installed Geode setup.

## Encoded payload

The companion payload is gzip-compressed raw text, then standard Base64-encoded. It was round-trip checked during generation: Base64 decode + gzip decompress reproduces the raw starter string.

That validation proves only that the two files match. It does **not** prove that the game accepts this payload through any particular mod or import screen.

## Validation checklist

- [ ] Identify a compatible in-game level-string import workflow.
- [ ] Import into a new disposable level.
- [ ] Confirm object count and positions in the editor.
- [ ] Confirm the start state and floor behave as expected.
- [ ] Confirm spike positions and collision behavior.
- [ ] Capture any error message if import fails.
- [ ] Only then expand into portals, triggers, and decoration.

Never overwrite an existing level during initial import testing.
