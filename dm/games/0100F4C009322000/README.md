# Pikmin 3 Deluxe (`0100F4C009322000`)

Update 1.2.0 (`v327680`). A **32-bit** (AArch32) game: `main.npdm` flags 0x04.
Prepare translates its modules with the a32 translator (`dm/tools/a32`) and the
app's host runs them through `dm/host/a32`. Modules `main`, `subsdk0` and `sdk`
(a full 32-bit SDK).

Status (2026-12-15, Retroid Pocket Duo, Turnip Duo v5.1): in gameplay. Title, menus,
a new story file, the opening movie with its captions and sound (H.264 and AAC), and
the first level were played, about four minutes of it, with no crash. 30 fps in
the movie and the level, 15 to 17 fps on the title and its menus, where the game's own
threads take the time. The text is English (the default language).

Open:
- Window panes of the layouts (button prompts, dialogs, the squad counter's plates)
  show the wrong part of their texture in a corner piece in some frames and not in others.
- Nine shaders the title asks for are not in the tables: vertex 9cdee3743ebb2063,
  c38cba2c0d3e6c99, 173a128d62ef07f4, 189f696c05a84396, c0ce133e8ea10fa9; pixel
  3b8febb20b943b95, c0651b8a59ea1a43, 214c788398d72da0, 76460aa489f3e297. The logo is
  missing on the main menu; whether they are its shaders is not known.
- Not run yet: the phone's own Prepare of this game, German, the system driver.

The shader library is built from the tables here: 10,638 shaders (3 compute, 40
geometry, 3,848 vertex, 6,747 pixel), split from the BNSH / BAHS in the RomFS and
main. The pack was built with `scripts/pack_android.py`.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main subsdk0 sdk` | [`game.tsv`](game.tsv) | `main` imports from all three |
| `romfs_marker System` | `game.tsv` | provisional, not checked against the RomFS (only the iOS build reads it) |
| memory rows | `game.tsv` | the 64-bit layout's defaults; the 32-bit host lays out its own regions below 4 GB and does not read them |
