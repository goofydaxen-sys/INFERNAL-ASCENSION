# INFERNAL ASCENSION

A Geometry Dash 2.2091 Android level project with a volcanic / fire theme.

## Project target

- **Game:** Geometry Dash 2.2091
- **Geode:** 6.1.0 (the user's reported installed version)
- **Target length:** approximately 150 seconds (XL)
- **Difficulty goal:** Top Extreme Demon *target*, not yet verified or rated
- **Visual direction:** black volcanic stone, glowing lava, orange/red pulses, ash and fire motifs

## Current status

This repository currently contains **starter level data only**. It is not yet the complete 2–3 minute level, and successful import into the game has not been verified.

The starter prototype is a serialization/import-format test: a basic floor and spaced spikes. It is deliberately kept small before adding portals, mode changes, triggers, decoration, and more difficult gameplay.

## Files

- `data/starter_level_inner.txt` — readable raw level-data string
- `data/starter_level_gzip_base64.txt` — gzip-compressed, standard-Base64 version of the same string
- `docs/BUILD_PLAN.md` — planned level sections and implementation milestones
- `docs/FORMAT_NOTES.md` — data-format and validation notes

## Safe testing

1. Back up any important existing levels before testing imports.
2. Test only in a new disposable level slot.
3. Do not treat the encoded text file as a directly importable `.gmd` file. It is a payload candidate; the correct import path still needs to be confirmed for the installed game/mod setup.
4. Confirm the game can decode and display the starter objects before expanding the project.
5. Playtest gameplay and check collisions before adding heavy decoration.

## Development rule

Gameplay comes first. Decoration and effects are added only after each section is playable and tested. A Top Extreme Demon label must remain a design goal until the level is independently playtested and verified.

