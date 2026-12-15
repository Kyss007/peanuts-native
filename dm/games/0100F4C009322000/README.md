# Pikmin 3 Deluxe (`0100F4C009322000`)

Update 1.2.0 (`v327680`). A **32-bit** (AArch32) game: `main.npdm` flags 0x04.
Prepare translates its modules with the a32 translator (`dm/tools/a32`) and the
app's host runs them through `dm/host/a32`. Modules `main`, `subsdk0` and `sdk`
(a full 32-bit SDK).

Status (2026-12-15, Retroid Pocket Duo, Turnip Duo v5.1): boots to its title art
(the three Pikmin on the branch, the loading mark animating) at 30.1 fps, 5 draws
a frame. The SDK's own audio renderer plays with no underruns, and there was no
crash in the two minutes watched. Past the title is not checked yet. The shader
library is built from the tables here: 10,638 shaders (3 compute, 40 geometry,
3,848 vertex, 6,747 pixel), split from the BNSH / BAHS in the RomFS and main.
The pack was built with `scripts/pack_android.py`. The phone's own Prepare of
this game has not been run yet.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main subsdk0 sdk` | [`game.tsv`](game.tsv) | `main` imports from all three |
| `romfs_marker System` | `game.tsv` | provisional, not checked against the RomFS (only the iOS build reads it) |
| memory rows | `game.tsv` | the 64-bit layout's defaults; the 32-bit host lays out its own regions below 4 GB and does not read them |
