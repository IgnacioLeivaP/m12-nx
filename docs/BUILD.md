# Building Magic 2012

For a normal installation follow the [README steps](../README.md#start-here): put your files in
`input\` and double-click `build.bat`. This page explains what happens underneath.

`build.bat` checks Python, installs the Python packages (Pillow, numpy, xxhash, zstandard) and
runs `install/install.py`, which reads the profile `install/games/mtg12.json`. Its steps
(`--list-steps`); finished steps are recorded in `output/work/.done/` and skipped next time:

1. **deps** — `tools/fetch_thirdparty.py` downloads, once and pinned to exact versions:
   the ReXGlue SDK v0.10.0 libraries into `sdk/thirdparty` (keeping this fork's files);
   plume, uam, imgui and reblue-XenosRecomp as published with renut-nx 1.0.0, plus the seven
   files this port changes (`install/thirdparty_overlay/`) and Microsoft's DirectX Shader
   Compiler v1.9.2607, into `deps/app-thirdparty`; and SPIRV-Cross `vulkan-sdk-1.3.296.0`
   into `deps/SPIRV-Cross`. `--thirdparty`, `--spirv-cross-source` and `--sdk` use local copies.
2. **verify** — searches `input/` for the Xbox 360 packages (identified by size and SHA-256)
   or loose files, extracts the game and Title Update packages with `tools/stfs_extract.py`
   into the work folder and checks the base XEX, TU patch, WADs and optional DLC by SHA-256.
3. **stage** — creates the work tree `output/work/` with `app/`, `tools/`, the dependencies,
   `assets/game_root/` and `out/`. The repository itself is never modified.
4. **icons** — generates PS/Switch button textures and WAD variants from the user's textures.
5. **lua** — patches the user's compiled Lua carousel and content-enumeration scripts and builds
   a Settings wrapper that loads the user's original BASIC.LOB and adds the port controls.
   No original bytecode or reconstructed original menu source is stored in this repository.
6. **pack** — builds and verifies the asset pack.
7. **codegen** — builds the host ReXGlue generator from the SDK, then translates the patched user
   XEX. `tools/prepare_codegen.py` adds the empty-worker polling backoff to the generated C++;
   a changed worker layout stops this stage.
8. **shaders** — builds SPIRV-Cross with the host compiler, takes devkitPro's `uam`, extracts the
   shader containers, configures the host renderer, builds `renut_shader_cache_gen`, translates to
   SPIR-V and GLSL and assembles the deko3d package.
9. **nro** — configures the Switch build with devkitA64 and builds the NRO with the name
   and icon from `settings.ini` (or `--name`, `--icon`); the author is always Nispero.
10. **assemble** — writes `output/switch/mtg12-nx/` and its SHA256 manifest.

Host tools use LLVM clang (18 or newer) with `-march=x86-64-v2` and the Visual Studio C++
libraries; CMake and Ninja must be native Windows builds (the MSYS2 ones fail with a signal-pipe
error and are skipped). The Switch uses Renut/deko3d; the old native Vulkan renderer and
hand-translated hot functions from other games are excluded.

The small handwritten shared-return compatibility hooks are specific to the 2012 TU.
The large worker function is generated from the user's executable and patched locally.

## Publication checks

```bat
py -3 tools/check_clean.py
py -3 tools/check_includes.py
py -3 tools/make_release_zip.py --version v1.1.0
```

The ZIP tool runs both audits again and aborts if either fails. Both look only at what Git
would publish (`input/`, `output/`, `deps/` and the downloaded SDK libraries are ignored). The
ZIP goes to `../work/release/`, outside the public tree, and never contains a prebuilt NRO or
game assets. Keep the validation status current.
