# Pikmin 3 Deluxe (`0100F4C009322000`)

Update 1.2.0 (`v327680`). A **32-bit** (AArch32) game: `main.npdm` flags 0x04.
Prepare translates its modules with the a32 translator (`dm/tools/a32`) and the
app's host runs them through `dm/host/a32`. Modules `main`, `subsdk0` and `sdk`
(a full 32-bit SDK).

Status (2026-12-14, Retroid Pocket Duo, Turnip Duo v5.1): the modules load
below 4 GB and the SDK startup runs to its first call of a function the host
replaces, `nndiagStartup` (in `nninitInitializeSdkModule`), where the host stops
it: the 32-bit SDK bridges are the next step. Nothing is drawn yet, and there
is no shader library (the launcher takes a 32-bit pack without one).

## What it needs

| Setting | Where | Why |
|---|---|---|
| `modules main subsdk0 sdk` | [`game.tsv`](game.tsv) | `main` imports from all three |
| `romfs_marker System` | `game.tsv` | provisional, not checked against the RomFS (only the iOS build reads it) |
| memory rows | `game.tsv` | the 64-bit layout's defaults; the 32-bit host lays out its own regions below 4 GB and does not read them |
