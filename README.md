# ACE 2 Pro on the Elegoo Centauri Carbon 1

Config files and printed parts for an Anycubic ACE 2 Pro on an Elegoo Centauri Carbon 1
running [OpenCentauri COSMOS](https://github.com/OpenCentauri/cosmos) with
[AFC](https://github.com/AFCProject/AFC-Klipper-Add-On).

These files match one printer. Don't copy them unchanged: the serial port, tube lengths
and the SAVE_CONFIG block (PID, bed mesh, input shaper, Z) differ on every machine.

## config/

| File | What it does |
|---|---|
| `ace2.cfg` | ACE 2 Pro, hub, dryer menu, purge, bypass, hot unload, print end, sensor popup |
| `grumpyscreen.cfg` | Buttons on the printer's screen |
| `printer.cfg` | Main config, includes `ace2.cfg` and `smart_spoolscan.cfg` (not in this repo) |

Requires `elegoo_canvas = False` under `[extras]` in `cosmos.conf`, then `REBOOT_MACHINE`.

`ace2.cfg` on this branch needs the patched AFC (see patches/). Without the patch, remove the
two `synced_unload_` lines, or Klipper won't start.

To install: with the printer idle, back up the old file, replace it, run `FIRMWARE_RESTART`.

`PURGE`, `MANUAL_UNLOAD_FILAMENT` and `PRINT_END` in `ace2.cfg` replace the COSMOS macros
with the same names. Compare them with COSMOS after an update.

**Being tested:** the `PRINT_END` change, which unloads the ACE lane right after the last
line because the filament jammed at the end of prints.

## patches/

| File | What it does |
|---|---|
| `afc-synced-unload.patch` | AFC change for the ACE 2: the ACE pulls while the extruder retracts, then a slow pull if the toolhead sensor still sees filament, then full speed. The ACE never pushes during or after a failed unload. |

**Being tested on the printer since 1 Jan 2027:** single loads and unloads work (PLA and
matte PLA), a long print with many colour changes is still running. An unload takes about
27-28 s instead of 23 s. AFC's test suite passes, including 14 new tests.

Made for the AFC that COSMOS ships (ebecaed) with `AFC_ACE.py` / `AFC_ACE2.py` from
AFC commit 16bfb2b (first version of PR 1002). It does not apply to current AFC main.
Apply with `git apply`. The patch contains CRLF line endings on purpose (AFC's files use
them), so don't copy it as text.

On by default for the ACE 2. Switch it off with `synced_unload: False` in `[AFC_ACE2 Ace2_1]`.
Optional: `synced_unload_speed` (default 20 mm/s, 30 used here), `synced_unload_length`
(default 60 mm, 40 used here),
`synced_unload_tries` (3). Remove these lines if you go back to an unpatched AFC, because
Klipper refuses options it doesn't know.

## models/

| File | What it is |
|---|---|
| `ACE_shelf_cover_full.stl` | Cover that stiffens the shelf under the ACE feet (print two) |
| `ACE_shelf_cover_x2.3mf` | The same cover, two on one plate |
| `ACE_cover_band_sleeve.stl` | Sleeve that hides a print fault on the cover |
