# MacNativeGames Workspace Rules

## Legal & Security Guardrails
- **Only the player's own files:** Never search the internet for, download, or ask anyone for game files (`.xci`, `.nsp`, `.nsz`), keys files, title keys, or firmware. Never name a keys file or explain how to obtain keys in repository documents (`tests/test_docs_no_keys_howto.py`).
- **Never expose keys:** Never read, print, `cat`, copy, or paste the contents of a keys file or ticket files. Pass the path to `build_app.py` or `tools/mng.py` via `-k "<path>"`.
- **Never commit game content:** Never commit game binaries, ExeFS/RomFS files, art, audio, translated shaders, keys, or `.app`/`.ipa` bundles.
- **Never weaken integrity checks:** Never edit `expected-*.json`, `sha256.txt`, `game_version.h`, `build_app.py`, or Makefiles to bypass a SHA-256 or signature check.

## Architecture & Repository Isolation
- **No CPU emulation:** Game ARM64 code runs natively after ahead-of-time rewriting (`patch_nso.py`). Fix platform bugs in the runtime/NVN-on-Metal layer, not by hiding symptoms in game code.
- **Per-game folder isolation:** `games/totk` is shared by Tears of the Kingdom, Breath of the Wild, Donkey Kong Bananza, Pokémon Pokopia, Tears of the Kingdom NS2, Breath of the Wild NS2, and Splatoon Raiders. Every other port in `games/<name>/` is strictly self-contained and must never reference `../totk` or another game's folder in scripts, Makefiles, or imports.

## Build & Verification Workflows
- Use the `build-game` skill as the universal entry point to inspect, verify, and compile any game in the repository with default paths (`/Volumes/lyr-data/carlosarauz/GameBuilds/<game_id>_build` and `/Applications/<Name>.app`).
- **Unified Entry Points:** Prefer `tools/mng.py`, `build_app.py`, or a port's official `games/<name>/build.py` (which integrate with `tools/port_app`, `update_runtime.py`, and MNG Launcher) over ad-hoc wrapper scripts.
- **Intermediate Build Storage:** Always default intermediate extraction and work directory (`--work`) to `/Volumes/lyr-data/carlosarauz/GameBuilds/<game_id>_build` to utilize APFS copy-on-write cloning and avoid exhausting primary internal drive storage.
- **Title ID Role Verification:** Inspect Title IDs before initiating builds. Suffix `...000` designates a Base Game; suffix `...800` designates a Cumulative Update (cannot build independently without its base).
- **Memory & Toolchain Prerequisites:** Tears of the Kingdom NS2 and Pokémon Pokopia require a 16 GB+ Mac (`tools/mac_memory.py`; override with `MNG_BUILD_FOR_ANOTHER_MAC=1` when building for another Mac). Codecs (`opus`, `libvpx`, `dav1d`) come from `tools/deps` without Homebrew. Ensure the offline Metal compiler toolchain is installed via `xcodebuild -downloadComponent MetalToolchain` if `compile-shader-libraries` fails.
- Use dedicated skills `install-zelda`, `install-oot`, or `install-ra2` when working directly on those specific titles.
- Run offline unit and C UBSan tests with `make check` (uses `python3.14 -m unittest discover -s tests`).
