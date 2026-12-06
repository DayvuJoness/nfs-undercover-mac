# payload/

What the Setup app carries besides its program (copied into `Contents/Resources` by `make_setup_app.sh`):

- `source.tar.gz` — made by `build.rs` from `../port-undercover/` (not in git).
- `mods_to_add/` — the settings mods' VltEd scripts and readmes: Undercover Redux (`UCPO.nfsms`, its parameters only),
  Revamped Pursuits (the Vanilla / Cop Performance variant) and Hard Drivers (Easy, Normal, Hard). No game files and
  nothing made from game files.
- `mods_to_add.sha256` — every mod file's SHA-256 (made by `build.rs`; the port's setup checks it in step 6).
- `pgo/game.profdata` — the speed profile the tested build was compiled with (no game code).
