# Geiger Counter Starting Loadout

Goal: offer the Geiger counter (`detector_geiger`) as an optional pick in the new game loadout screen.

## Decisions

- Cost 100 points, amount 1: **fixed** (ltx). All factions, all economy difficulties. No MCM, no scripts, no strings.
- DLTX `![shared]` (every faction loadout inherits it), never a copy of `new_game_loadouts.ltx`.

## Files

- `src\gamedata\configs\items\settings\mod_new_game_loadouts_expand_geiger.ltx`

## Dependencies and conflicts

- Base GAMMA `G.A.M.M.A. Starting Loadouts`. No mods to disable.

## Related installed mods

- G.A.M.M.A. Starting Loadouts: `new_game_loadouts.ltx`.
- G.A.M.M.A. Magazine Pouches: wraps `UINewGame.LoadLoadout` (keeps existing items and their points).
- WearableDevices, fatal-error: DLTX on `[shared]` (other keys).

## Open items

- In-game check by Expand.
