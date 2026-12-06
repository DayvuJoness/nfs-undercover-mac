# Need for Speed: Undercover — Native for Apple Silicon Macs (Setup)

**Need for Speed Undercover Setup** builds a native macOS version of *Need for Speed: Undercover* (PC, 2008) from
**your own personal Steam copy of the game**, on your own Mac. The game is not emulated and does not run under Wine:
its x86 code is translated to C ahead of time (static recompilation) and compiled for Apple Silicon, with a Metal
renderer, native sound and controller support, a settings page (F10) and five community mods built in
(settings mods only — see below).

> **You need your own personal Steam copy of the game** — *Need for Speed: Undercover* bought on **your** Steam
> account and installed by Steam on a Windows PC. Not just any copy: the port is made for the exact `nfs.exe` Steam
> installs (version 1.0.0.1, without SecuROM). A disc copy has a different, protected `nfs.exe` and cannot be used.
>
> This repository and its releases contain **no game code, no game files and nothing made from game files**. The
> Setup app carries the port's source code and the scripts of a few settings mods; the game itself is built from your
> `nfs.exe` on your Mac, and nothing is uploaded.

This project is not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Undercover* are
trademarks of Electronic Arts Inc.

**Developer:** DayvuJoness. **Tools:** Claude (Anthropic) and Craft Anything.
Based on **Need for Speed Carbon Setup**, the installer of the
[Need for Speed: Carbon Mac port](https://github.com/vasist15-source/nfs-carbon-mac) by vasist15-source.

---

## Mac requirements

| | Minimum | Recommended |
|---|---|---|
| Mac | Apple Silicon: M1 or later (MacBook Air / Pro, iMac, Mac mini, Mac Studio). **Intel Macs are not supported.** | M2 Pro / M3 or later |
| macOS | macOS 13 Ventura or later | the latest macOS (tested on macOS 26) |
| Memory | 8 GB | 16 GB or more (the game uses 3.5–4.5 GB while playing) |
| Free disk space | about 20 GB: your copied game folder (~6.2 GB), the setup's tools and build files (~6 GB, in `~/Library/NFSU-Native-Setup`), the finished game (~6.2 GB; much less when the game folder is on the same disk, because files are cloned) | 30 GB |
| Internet | needed for the **first** build only: it downloads its build tools (Python packages, Ghidra 12.1.3 and a Java runtime, about 800 MB) | |
| Apple Command Line Tools | free; the Setup app installs them for you (button **Install…**) | |
| Time | the first build: about 15–60 minutes depending on the Mac (the one-time analysis of `nfs.exe` is the long part); later builds are much quicker | |

Tested on an M4 Pro MacBook Pro with macOS 26: a full first build took about 15 minutes; in-game 100–120 fps at
3024×1964 on a 120 Hz screen.

## How to use

1. **Buy and install the game on Steam on a Windows PC** (your own Steam account).
2. **Copy the whole installed game folder to your Mac** (the folder with `nfs.exe`, `GLOBAL`, `TRACKS`, `CARS`, …;
   usually `C:\Program Files (x86)\Steam\steamapps\common\Need for Speed Undercover`).
3. Download **Need for Speed Undercover Setup** from the [latest release](../../releases/latest), unzip it and open
   it. The app is not notarized by Apple: the first time, open it, click **Done**, then go to
   **System Settings → Privacy & Security** and click **Open Anyway**.
4. Click **Choose…** and pick `nfs.exe` in your copied game folder (or drag it onto the window). The app checks it
   first and changes nothing if it can't be used.
5. If asked, click **Install…** to get Apple's Command Line Tools and finish Apple's installer.
6. Click **Build**. When it finishes, click **Open the game**. The game goes to `/Applications` (or a folder you
   choose).

Your saves and settings are kept in `~/Library/Application Support/NFS Undercover/`. Your game folder is never
written to. The setup's own files in `~/Library/NFSU-Native-Setup/` are safe to delete after building (an update is
quicker with them).

### What the build does (7 steps)

1. **Checks your game folder:** the SHA-256 of `nfs.exe` (`d1ecded0…c7d2e9`), `msvcr80.dll` and `msvcp80.dll`, and
   the folders the game needs.
2. **Links the game** (nothing in it is changed).
3. **Prepares the game's runtime DLLs** (relocated copies).
4. **Analyses `nfs.exe`** with Ghidra (once).
5. **Translates and builds** the game for Apple Silicon.
6. **Checks the built-in mods** (every script against its SHA-256).
7. **Packages** `Need for Speed Undercover.app` with your game data and the mods' scripts.

## In the game

- **F10** (fn+F10 on a Mac keyboard) opens the settings: window mode (full screen, borderless, windowed), frame-rate
  limit and vertical sync, resolution scale and MetalFX, sharpening, motion blur, draw distance, HDR and more, and a
  **Mods** page where every built-in mod can be switched on or off.
- Any Mac resolution, including the notch-free full screen, in the game's own Options → Video.
- Controllers (Xbox, PlayStation, Switch Pro) with rumble.

## Built-in mods and their authors

Thank you to every one of them. Each mod can be switched in the game's F10 menu (Mods page). This release includes
only mods that change the game's settings — their scripts are carried as they are — and two mods whose effect the
port reproduces in its own code:

| Mod | Author | What is included |
|---|---|---|
| Undercover Redux: parameters | Miscellaneous | its VltEd script (cameras, glow, physics values); since 1.2.1 without its 24 values for the car menus' scene (`zone_visual_style fe`), which made cars in the garage flicker to a colour negative on this port |
| Revamped Pursuits | Splash45 | its VltEd script (Vanilla, Cop Performance variant) |
| Hard Drivers | Wurf | its three VltEd scripts (Easy, Normal, Hard) |
| Photorealistic look | Miscellaneous | its colour grading, redone in the port's shaders (no files of the mod) |
| Extra Options | ExOpts Team | its options (Collector's Edition, hotkeys, heat level…), redone in the port's code |

**Not included:** mods that ship game files or files made from game files — Redux's texture pack and its
`InGameA.bun`, the ProStreet sky, the High Contrast HUD, add-on cars (including the Porsche Pack) and Police Career.

## Credits

- **DayvuJoness** — developer of this Setup app and of the Undercover port.
- **Claude** (Anthropic) and **Craft Anything** — the tools it was made with.
- **vasist15-source** — the [Need for Speed: Carbon Mac port](https://github.com/vasist15-source/nfs-carbon-mac) and
  its installer, *Need for Speed Carbon Setup*, which this Setup app and the Undercover port are based on (MIT).
- **veritr1x** — recomp-kit, the static recompiler and runtime (in `port-undercover/kit/`, MIT).
- The mod authors listed above.
- Thanks also to nfsu360 (NFS-VltEd), whose tool the script mods are made for.

## Contact

Everything goes through this repository's [Issues](../../issues/new/choose) — there is no e-mail address:

- **Thanks and feedback** — say thank you, share how the game runs on your Mac, suggest improvements.
- **Bug reports** — something doesn't build or doesn't work in the game.
- **Removal requests** — if you are the author of a built-in mod or another rights holder and want something taken
  down or credited differently, please open a removal request first; it will be handled promptly.

## Building the Setup app from source

The repository holds the Setup app (Rust, eframe/egui), in `port-undercover/` the Undercover port's source (no game
files), and in `payload/` what the Setup app carries besides its program.

```sh
# build the Setup app (build.rs packs port-undercover/ into payload/source.tar.gz and lists the mods' SHA-256)
cargo build --release
# make "dist/Need for Speed Undercover Setup.app"
./make_setup_app.sh
```

`payload/mods_to_add/` holds the settings mods' scripts and readmes. `payload/pgo/game.profdata` is the speed profile
the tested build was compiled with (how often each translated function ran in play; no game code). Headless test:
`nfsu-setup --selftest /path/to/nfs.exe /path/to/output-folder --verbose`.

## License

The Setup app's own code is under the MIT license (see `LICENSE`). The port in `port-undercover/` keeps its own
`LICENSE` and `NOTICE` (MIT, vasist15-source and veritr1x). The mods belong to their authors. *Need for Speed:
Undercover* and its files belong to Electronic Arts; none of them, and nothing made from them, is in this repository
or its releases.
