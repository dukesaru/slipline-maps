# Slipline community maps

This repo is the online map list for [Slipline](https://github.com/dukesaru/slipline), a first-person surf and bhop game. In the game, press **B** to open the map browser, pick a map and click **Play**. The game downloads the map the first time, then plays it straight from your computer after that.

The game reads `catalog.json` from this repo's `main` branch:
`https://raw.githubusercontent.com/dukesaru/slipline-maps/main/catalog.json`

## What's here
- `catalog.json`: the list of maps (name, author, difficulty, file, size, sha256, preview).
- `*.map`: the maps, as TrenchBroom (Valve 220) or `.slmap` files.
- `previews/`: one picture per map, PNG, about 640×360.

## Adding or updating a map
1. Put the map file next to `catalog.json` and its picture in `previews/`.
2. Add an entry to `catalog.json` with at least `id`, `name` and `file`. The `id` uses only `a-z`, `0-9` and `_`.
3. From a Slipline checkout, run
   `godot --headless --path . --script res://tools/maps/make_catalog.gd -- /path/to/slipline-maps/catalog.json`
   to fill in `size` and `sha256` (and bump `version` for changed files).
4. Open a pull request.

Players get the new version automatically: the game re-downloads a map when its `sha256` changes.

The full format is in the game repo's `docs/MAP_FORMAT.md`, "Community map catalog".

## Rules
- **Original maps only.** No copies or remakes of maps from other games, and no assets from other games.
- Don't put spawns or start platforms over a ramp's sharp top edge; landing there kills your speed.
- Keep map files under 8 MB and pictures under 2 MB.
