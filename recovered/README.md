# Increment - source recovered from the deployed pack

This is the Godot 4.7.2 source of what is actually deployed, recovered from the live
web pack on 2026-12-15. It is not the `src/` on this branch: that tree is one
generation behind the deploy (see "What the deployed source has that src/ does not").

## Provenance

- URL: https://aeiouvcode.github.io/increment/index.pck
- size: 528,632 bytes
- sha256: `99c21d0c0f20a361b6080b56ba9b7a408fb4db1de961c4d4efc49827f478219f`
- pack format 4, engine 4.7.2, 27 files
- tool: GDRE Tools v2.7.4, full project recovery

The deployed page is `play.html`, which joins `pck/part0-6.b64` and base64-decodes them
in place of `index.pck`. Parts 0-6 decode to exactly the 528,632 bytes above, so this
is the pack the page runs. (`pck/part7.b64` is not referenced by `play.html` and is
left over from an older pack.)

## What came back

| file | from | size |
| --- | --- | --- |
| `main.gd` | `res://main.gdc` (33,461 B) | 34,268 B |
| `sim.gd` | `res://sim.gdc` (31,479 B) | 36,830 B |
| `station_view.gd` | `res://station_view.gdc` (26,209 B) | 27,073 B |
| `gauges.gd` | `res://gauges.gdc` (2,181 B) | 2,231 B |
| `main.tscn` | `.godot/exported/.../main.scn` | 298 B |
| `project.godot` | `res://project.binary` | - |
| `fonts/*.ttf` | imported font data | 4 faces |
| `build/web/*.png` | imported textures | 3 images |

4 of 4 scripts decompiled, 0 failed. 12 imported resources converted, 0 lossy, 0 failed.

## Verification

- Re-exporting this source with Godot 4.7.2 produces a pack of exactly 528,632 B in
  which `main.gdc`, `sim.gdc`, `station_view.gdc`, `gauges.gdc`, `project.binary`, the
  scene and every imported font/texture are **byte-identical** to the deployed pack.
  Only `.godot/uid_cache.bin` differs. The recovered source is the deployed source.
- Round trip: recompiling the recovered scripts and decompiling them again yields text
  identical to the recovered `.gd`, 4 of 4.
- The project imports, opens and runs in Godot 4.7.2 with no missing-file errors.
- `index.wasm` size in the export matches the deployed page's declared 39,514,754 B.

## What the deployed source has that `src/` does not

Building `src/` with the same engine gives a 488,876 B pack, so it is a different
generation. Decompiling both and diffing:

- `sim.gd` (~330 diff lines): `aftermath` state, `awaiting_event` / `awaiting_summary`,
  a day-3 CDRA follow-up activity inserted into the timeline, a day-5 UPA follow-up
  activity, and the branching around them.
- `main.gd` (~286 diff lines): persistence - `SAVE_TMP_PATH` atomic save, an autosave
  every 2 s while running, save on pause and on speed change, `pending_summary` /
  `pending_event`, `_valid_saved_mission`, `_valid_checkpoint_ui`,
  `_confirm_corrupt_reset`.
- `station_view.gd` and `gauges.gd` are identical in both.

## About the two crew figures

There is no second astronaut node anywhere: `main.tscn` has one node. The second figure
is `mate`, drawn procedurally by `_draw_person(mate, ...)` in `station_view.gd`, walking
`MATE_SPOTS = [150, 360, 560, 640, 830, 985]` on a 7-14 s timer. That code is identical
in this recovered source and in `src/`, so it cannot be what distinguishes them.

Whether two figures are visible depends on the viewport. The camera is clamped to
`W - size.x + 40` with `W = 1290`:

- at 390 px wide the camera pins at x=940 and only the cupola (x=1150) is in frame; over
  40 s the mate stayed between 230 and 827 and was never visible;
- at 1280 px wide the camera pins near x=50 and both the mate in the corridor and the
  astronaut in the cupola are in frame.

## Known gaps

- Decompiled output has no comments and not the original formatting.
- `*.gd.uid` files were generated during recovery, not recovered from the pack.
- `export_presets.cfg` is copied from `src/` (it is not shipped in a pack); it matches
  the live build: Web, thread support off, `tests/*` excluded.
