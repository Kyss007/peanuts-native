# Pikmin 3 Deluxe (`0100F4C009322000`)

Update 1.2.0 (`v327680`). A **32-bit** (AArch32) game: `main.npdm` flags 0x04.
Prepare translates its modules with the a32 translator (`dm/tools/a32`) and the
app's host runs them through `dm/host/a32`. Modules `main`, `subsdk0` and `sdk`
(a full 32-bit SDK).

Status (2026-12-15, Retroid Pocket Duo, Turnip Duo v5.1): the boot loading screen
draws correctly (the three Pikmin on the branch, the loading mark turning) at 30 fps.
The SDK's own audio renderer runs: the host renders it and its update event
reaches the game. Loading continues to `CMCmn/demo/Title_indirect.szs`, and the
title music stream plays. The title scene then stays black: the main thread
spins at main+0x10f0ea8, polling a job queue (`main/[Slave]`, vtable
main+0x1744874) whose done counters (+0x4c/+0x50/+0x54) have passed its pushed
count (+0x70), for example 0+2+2 against 3. The poll (main+0x91e394) waits for
them to be equal. Still open: `DM_CORE_PREEMPT=lock` does not change it, and
`DM_A32_WHERE=30` shows where every thread is. There was no crash in the two
minutes watched. The shader library is built from the tables here: 10,638
shaders (3 compute, 40 geometry, 3,848 vertex, 6,747 pixel), split from the
BNSH / BAHS in the RomFS and main. The pack was built with
`scripts/pack_android.py`. The phone's own Prepare of this game has not been
run yet.

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main subsdk0 sdk` | [`game.tsv`](game.tsv) | `main` imports from all three |
| `romfs_marker System` | `game.tsv` | provisional, not checked against the RomFS (only the iOS build reads it) |
| memory rows | `game.tsv` | the 64-bit layout's defaults; the 32-bit host lays out its own regions below 4 GB and does not read them |
