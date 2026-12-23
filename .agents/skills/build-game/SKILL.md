---
name: build-game
description: Universal builder for compiling and verifying any supported game in MacNativeGames (Switch 1, Switch 2, and Windows games) into a native Mac app. Verifies feasibility, checks title IDs and versions, and routes to the correct builder with customizable work and output directories.
---

# Universal Game Builder (`build-game`)

This skill inspects, verifies, and compiles **any supported game** in the `MacNativeGames` repository into a native macOS application. It verifies feasibility before building, determines the appropriate build pipeline, enforces repository guardrails, and manages background compilation.

---

## 1. Input Parameters

When invoking this skill, collect or identify these parameters:

| Parameter | Flag | Description | Default |
| :--- | :--- | :--- | :--- |
| **Game File** | positional / `--game` | Path to the base game dump (`.xci`, `.nsp`, `.nup`, or dump folder). Required. | *(None)* |
| **Update File** | `--update` | Path to the cumulative update (`.nsp` / `.nsz`), if required by the game. | *(Optional / game-specific)* |
| **Keys** | `-k` / `--keys` | Path to your own keys file. Required for Switch 1 games; **not** required for Switch 2 dumps. | *(Ask user for path)* |
| **Work Directory** | `--work` | Location for intermediate extraction, code rewriting, and build caches. | `/Volumes/lyr-data/carlosarauz/GameBuilds/<game_id>_build` |
| **Output App** | `-o` / `--out` | Final destination of the generated `.app` bundle. | `/Applications/<Game Name>.app` |

---

## 2. Core Guardrails

1. **Only the player's own files:** Never search the internet for, download, or solicit game dumps, keys files, or firmware.
2. **Never expose or print keys:** Pass `-k "<path>"` directly; do not `cat`, print, or echo key contents.
3. **Never weaken hash or integrity checks:** Never edit `expected-*.json`, `game_version.h`, or build scripts to bypass an error. If a hash mismatches, halt and explain that the version or dump is unsupported or corrupted.
4. **Volume consistency:** Keep `--work` on an APFS volume (such as `/Volumes/lyr-data/` or internal storage) so large 17–26 GB game data uses instantaneous APFS copy-on-write cloning instead of duplicating storage.
5. **Memory Gate (8 GB Macs):** Tears of the Kingdom NS2 (`tk2`, 4512 MiB pool) and Pokémon Pokopia (`pkp`, 4361 MiB pool) require a 16 GB+ Mac (`tools/mac_memory.py` stops the build on 8 GB Macs unless `MNG_BUILD_FOR_ANOTHER_MAC=1` is set to cross-build for another Mac).
6. **Dependencies & Metal Toolchain:** Codecs (`opus`, `libvpx`, `dav1d`) are compiled automatically from pinned sources via `tools/deps` (no Homebrew packages required). Offline shader compilation (`compile-shader-libraries`) requires Xcode's Metal toolchain component; if missing (`[RED] no Metal compiler`), install it via:
   ```bash
   xcodebuild -downloadComponent MetalToolchain
   ```

---

## 3. Step 1: Pre-Flight Feasibility & Routing Matrix

Before launching any build command, inspect the input file to identify its **Title ID**, **Type** (Base vs. Update), and **Version**:

```sh
# Inspect file existence and size:
ls -lh "<game_path>"
```

### Title ID Role Detection:
* Ends in **`...000`**: **Base Game** (required to build).
* Ends in **`...800`**: **Cumulative Update** (an update alone cannot be compiled without the matching base game).

Match the input against the supported game engines and builders (or use `python3 tools/mng.py check "<files...>"` to classify automatically):

### Tier 1: Mainline & Switch 2 Games (`build_app.py` / `tools/mng.py`)
These are integrated into `build_app.py` and package directly into `/Applications/<Name>.app`:

| Game | Title ID | Supported Base / Package | Supported Updates | Keys Needed? | Notes / Special Flags |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Zelda: Tears of the Kingdom** | `0100F2C0115B6000` | 1.0.0 (XCI / NSP) | 1.2.1, 1.4.3 (preferred) | Yes (`-k`) | `--update`, `--firmware` / `--shared-fonts` (if NSP) |
| **Zelda: Breath of the Wild** | `01007EF00011E000` | 1.6.0 card or base NSP | 1.6.0, 1.9.0 | Yes (`-k`) | `--shared-fonts` / `--firmware`, `--dlc` |
| **Zelda: Ocarina of Time (Switch 2)** | `0400486024DEC000` | Update 131072 (`.nup` or dump folder) | Bundled in package | **No** | `--shared-fonts` optional (uses Noto fallback) |
| **Zelda: Tears of the Kingdom NS2** | `0400F2C0115B6000` | 1.4.3 (`.nup` or dump folder) | Bundled in package | **No** | Requires 16 GB+ Mac |
| **Zelda: Breath of the Wild NS2** | `04007EF00011E000` | 1.9.0 (`.nup` with add-ons) | Update 1114112 | **No** | `--dlc` for Switch 1 expansion/upgrade packs |
| **Pokémon Pokopia (Switch 2)** | `0400A3A01EE4C000` | Update 655360 / 2.0.1 (`.nup` or dump folder) | Bundled in package | **No** | Requires 16 GB+ Mac |
| **Donkey Kong Bananza (Switch 2)** | `040074A01BF12000` | Update 458752 (`.nup` or dump folder) | Bundled in package | **No** | Supports add-on content |
| **Splatoon Raiders (Switch 2)** | `0400380020056000` | Update 65536 (`.nup` or dump folder) | Bundled in package | **No** | Experimental |
| **Fire Emblem: Fortune's Weave (Switch 2)** | `04007EF01F8AE000` | 1.1.1 / Update 131072 (`.nup` or dump folder) | Bundled in package | **No** | Community port via `build_app.py` |
| **Cyberpunk 2077 (Switch 2)** | `0400DDB020648000` | Update 262144 (`.nup`) | Bundled in package | **No** | Early; `build_app.py` only (not in Launcher catalog) |

*Shared Fonts Source on this Mac (optional override):*
`/Volumes/lyr-data/carlosarauz/GameBuilds/TOTK_build/totk/extracted/firmware/shared-fonts`

### Tier 2: Launcher-Integrated Community Ports (`games/<name>/build.py` or `tools/mng.py`)
These ports ship unified `games/<name>/build.py` packagers (integrated with `tools/port_app`, `update_runtime.py`, and MNG Launcher):

* **Zelda: Echoes of Wisdom (`games/eow`)**:
  * Base: `01008CF01BAAC000` (1.0.0 XCI or NSP) + Update: `01008CF01BAAC800` (1.1.0 / v196608 NSP)
  * Keys: Required (`-k`)
  * Builder: `python3.14 games/eow/build.py "<base>" -k "<keys file>" --update "<update>" --shared-fonts "<fonts>" --work "<work>" -o "<app>"`
* **Octopath Traveler 0 (`games/ot0`)**:
  * Base: `01005270232F2000` (XCI or NSP) + Update: `01005270232F2800` (**1.0.3** v196608, **1.0.4** v262144, or **1.0.5** v327680)
  * Keys: Required (`-k`)
  * Builder: `python3.14 games/ot0/build.py "<base>" -k "<keys file>" --update "<update>" --work "<work>" -o "<app>"`
* **Other Launcher-integrated Switch 1 ports** (each has `games/<name>/build.py` and `games/<name>/README.md`):
  * `acnh` (Animal Crossing), `alc` (Astral Chain), `ark` (ARK: Survival Evolved), `by3` (Bayonetta 3), `dread` (Metroid Dread), `jamboree` (Super Mario Party Jamboree), `kirby` (Kirby and the Forgotten Land), `lm3` (Luigi's Mansion 3), `mk8dx` (Mario Kart 8 Deluxe), `mvdk` (Mario vs. Donkey Kong), `odyssey` (Super Mario Odyssey), `ori` (Ori and the Blind Forest), `p5r` (Persona 5 Royal), `pla` (Pokémon Legends: Arceus), `pokesv` (Pokémon Violet), `ssbu` (Super Smash Bros. Ultimate), `tmnt` (TMNT: Shredder's Revenge), `unicorn` (Unicorn Overlord), `wonder` (Super Mario Bros. Wonder), `xc3` (Xenoblade Chronicles 3).

### Tier 3: Statically Recompiled Windows Games
* **Red Alert 2 & Yuri's Revenge (`windows_games/ra2`)**:
  * Input: Steam PC installation folder holding `GAME.EXE` / `gamemd.exe`.
  * Keys: None.
  * Builder: `cd windows_games/ra2 && scripts/build.sh <install_folder>`

### Tier 4: Diagnostic / Experimental Ports (`games/<name>`)
For ports without a unified `build.py` (such as `games/aocx`, `games/dave`, `games/mj2013`, `games/tomodachi`, `games/w3`, `games/xcx`), consult their respective `games/<name>/README.md`.

---

## 4. Step 2: Formulating the Build Command

Once the game is verified, assemble the exact command applying the default directory structure (or run `python3 tools/mng.py build "<files...>" --keys "<keys file>"` when using default Launcher paths):

### Example A: Tears of the Kingdom
```bash
python3.14 -u build_app.py "<base.xci>" \
  -k "<keys file>" \
  --update "<update.nsp>" \
  --work "/Volumes/lyr-data/carlosarauz/GameBuilds/TOTK_build" \
  -o "/Applications/Tears of the Kingdom.app" 2>&1 | tee ~/Library/Logs/MacNativeGames-build.log
```

### Example B: Ocarina of Time (Switch 2)
```bash
python3.14 -u build_app.py "<oot.nup>" \
  --work "/Volumes/lyr-data/carlosarauz/GameBuilds/OcarinaOfTime_build" \
  -o "/Applications/Ocarina of Time.app" 2>&1 | tee ~/Library/Logs/OcarinaOfTime-build.log
```

### Example C: Octopath Traveler 0
```bash
python3.14 -u games/ot0/build.py "<base.xci_or_nsp>" \
  -k "<keys file>" \
  --update "<update.nsp>" \
  --work "/Volumes/lyr-data/carlosarauz/GameBuilds/OT0_build" \
  -o "/Applications/Octopath Traveler 0.app" 2>&1 | tee ~/Library/Logs/Octopath0-build.log
```

### Example D: Echoes of Wisdom
```bash
python3.14 -u games/eow/build.py "<base.xci_or_nsp>" \
  -k "<keys file>" \
  --update "<update_1.1.0.nsp>" \
  --shared-fonts "/Volumes/lyr-data/carlosarauz/GameBuilds/TOTK_build/totk/extracted/firmware/shared-fonts" \
  --work "/Volumes/lyr-data/carlosarauz/GameBuilds/EoW_build" \
  -o "/Applications/The Legend of Zelda Echoes of Wisdom.app" 2>&1 | tee ~/Library/Logs/EchoesOfWisdom-build.log
```

---

## 5. Step 3: Execution and Monitoring

1. **Launch with Background Tasking:** Full builds take **20 to 40 minutes**. Execute via `run_command` with a wait timeout (e.g., `WaitMsBeforeAsync: 10000`).
2. **Monitor without Interruption:** Check progress periodically if requested, but do not kill or cancel the build during quiet phases (e.g. shader translation or GPU pipeline archive generation).
3. **Verify App Bundle:** Once the task finishes with code 0:
   ```sh
   ls -ld "<output_path>" && plutil -p "<output_path>/Contents/Info.plist" | head -n 20
   ```
4. **Updating Later:** For already-installed apps, prefer `python3 tools/mng.py update <game>` or `python3.14 update_runtime.py "<app>"` (express update) before running a full build.
5. **Notify the User:** Inform the user of completion, provide launch instructions (`open "<output_path>"`), and explain in-game controls (e.g. Key `1` settings panel).
