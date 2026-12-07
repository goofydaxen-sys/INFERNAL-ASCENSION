# INFERNAL ASCENSION

A Geometry Dash 2.2091 Android level project with a volcanic / fire theme.

## Project target

- **Game:** Geometry Dash 2.2091
- **Geode:** 6.1.0 (the user's reported installed version)
- **Target length:** approximately 150 seconds (XL)
- **Difficulty goal:** Top Extreme Demon *target*, not yet verified or rated
- **Visual direction:** black volcanic stone, glowing lava, orange/red pulses, ash and fire motifs

## Current status

The repository contains a small serialization test and the first cube-section layout draft. Neither has yet been imported into Geometry Dash or playtested. This is not yet the complete 2–3 minute level.

## Files

- `data/starter_level_inner.txt` — initial raw test string
- `data/starter_level_gzip_base64.txt` — encoded initial test string
- `sections/01-awakening-cube.raw.txt` — first section's readable level string
- `sections/01-awakening-cube.levelstring.txt` — gzip + URL-safe Base64 encoding of that section
- `sections/01-awakening-cube/NOTES.md` — section scope and validation notes
- `docs/BUILD_PLAN.md` — planned level sections and milestones
- `docs/FORMAT_NOTES.md` — data-format and validation notes

## Safe testing

1. Back up important existing levels.
2. Test only in a new disposable level slot.
3. Do not treat a raw or encoded text file as a standalone `.gmd` export. The correct import workflow still needs to be confirmed for the installed game/mod setup.
4. Confirm the game decodes and displays the starter objects before expanding.
5. Playtest gameplay and collisions before adding heavy decoration.

## Development rule

Gameplay comes first. Decoration and effects are added only after each section is playable and tested. A Top Extreme Demon label remains a design goal until the level is independently playtested and verified.
