# Warscape — The Cogfall Coast (map 913)

This folder contains the saved Noggit map snapshot copied on 6 December 2026.
It includes the WDT, WDL, and all 121 enabled ADTs for tiles X/Y 27–37. These
files contain the saved terrain, liquid data, and placed-object references.
The project was closed during the copy; each file was checked against the saved
project by SHA-256.

This is a **map-only snapshot**, not a complete playable client package. Placed
objects reference project-local custom assets (including Summer Glow models)
that are not included here. The saved project's lighting/fog DBCs and ground
effect tables are also not included. Obtain the matching custom assets and
tables separately; without them, objects, textures, effects, or lighting may be
missing or different. No client archives or server data are included.

## Get the snapshot

Clone the friend-testing branch or download that branch from GitHub:

```text
git clone --branch codex/cogfall-coast-913-friend-test https://github.com/Kiiwii1990/warscape.git
```

The map files are under this folder's `World/Maps/WarscapeCogfallCoast` path.

## Test it

Use this package with a WoW 3.3.5a client and the Warscape TrinityCore server.
Install the map files under `World/Maps/WarscapeCogfallCoast` in a client MPQ
that has priority over the base game archives. Add map ID 913, directory
`WarscapeCogfallCoast`, display name `Warscape - The Cogfall Coast` to your own
client and server `Map.dbc` files, preserving every existing row. Do not replace
your DBCs with a copy from another installation.

The repository's `contrib/warscape/worldgen/generate.py` provides
`map_dbc(original, cfg)` for this additive registration. Use your own original
3.3.5a `Map.dbc` bytes and this configuration:

```python
cfg = {
    "map_id": 913,
    "directory": "WarscapeCogfallCoast",
    "display_name": "Warscape - The Cogfall Coast",
}
```

It refuses to overwrite an existing map ID. Use the generated DBC as the
client's locale patch input and the server's `dbc/Map.dbc` input.

Run the normal 3.3.5a server data pipeline against your own game assets to
extract the map, build VMaps, and generate MMaps. Start the server and client,
then teleport with:

```text
.go xyz -166.720 -362.360 105.300 913
```

Check the edited terrain, water, placed rocks, collision, and walkability.
The arrival area is Larkhaven; the map covers an 11×11 tile square.

## Package contents

- `World/Maps/WarscapeCogfallCoast/WarscapeCogfallCoast.wdt`
- `World/Maps/WarscapeCogfallCoast/warscapecogfallcoast.wdl`
- 121 `WarscapeCogfallCoast_X_Y.adt` files for X/Y 27–37

Use your own licensed 3.3.5a client assets for registration and server-data
extraction. Appearance and traversal require in-game review in the target
client, with the matching custom assets and lighting installed.
