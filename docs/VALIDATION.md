# Validation of the public source release

## v1.1 — complete installation from scratch (2026-12-06)

A fresh clone of this repository, with the Xbox 360 packages copied unmodified into `input/`
(base XBLA package, Title Update #3 package, five DLC packages, a `.zip` that must be ignored and
an `icon.png`), built with `build.bat` from a plain `cmd.exe`. Every dependency was downloaded by
`tools/fetch_thirdparty.py`; nothing came from the development tree.

Toolchain: Windows 11, Visual Studio 2022 Build Tools (its CMake 3.31.6, Ninja and clang
19.1.5), devkitPro (devkitA64, libnx, deko3d, uam), Python 3.9, Git for Windows.

| Check | Result |
|---|---|
| Packages found in `input/` by SHA-256, game and TU extracted, `.zip` reported and ignored | Passed |
| Downloaded plume/uam/imgui/XenosRecomp + overlay, compared with the tree the port was built and played with | Identical (2751 files) |
| Downloaded SPIRV-Cross compared with the copy used for the port | Identical (4412 files) |
| Downloaded SDK libraries + this repository's FFmpeg files, compared with the earlier validated tree | Identical (except editor caches) |
| Button icons, menu scripts, asset pack | Passed; carousel and content-enumeration scripts byte-identical to the tested console build |
| Code generation from the user's XEX/TU, worker backoff | Passed |
| Shaders: SPIRV-Cross build, extraction, translation, deko3d package | Passed: 496 shaders, 431 byte-identical to the tested build |
| Switch NRO compile and link, SD folder and SHA256 manifest | Passed (`READY`) |
| NRO metadata from `settings.ini` and `input/icon.png` | Passed: name, author, version and square-cropped icon read back from the NRO |
| Changing name (with ñ/accents), author and icon, then running `build.bat` again | Passed: only the NRO is relinked (about 5 minutes); UTF-8 name read back |
| The author is fixed (2026-12-06): `settings.ini` has no author line and an old `author = ...` line is ignored | Passed: `build.bat` relinked the NRO and every language entry of its NACP reads `Nispero` |
| Resuming after failures (each fixed problem re-run without repeating finished steps) | Passed |

Problems found and fixed by this test (all present in v1.0.0): missing FFmpeg fork files
(`#error "no config"` on Switch), undocumented `--thirdparty` sources, a shader-tool script that
needed an MSYS2 clang64 that devkitPro does not install, the asset pack's missing output folder and
`fnv64.c`, the SDK taking the port repository's Git tags as its own version, PC builds without the
Visual Studio environment, a MinGW clang or MSYS2 ninja being picked from `PATH`, and `rexglue.exe`
looked for in the wrong folder.

## Known gaps

- **Six runtime vertex shaders.** The development build also contains six vertex shaders that the
  game only creates while it runs (captured on PC; they are not stored in the XEX, the WADs or the
  DLC). A fresh installation does not have them. Their visible effect on Switch is not known yet.
- The asset pack omits the XBLA store images (`0001.png`, `BoxArt.png`, ...), which the game does
  not read.
- The new Settings wrapper (`menus.help_options.settings.basic.lua`) and this NRO have not been
  played on hardware yet.
- Built with Visual Studio's clang 19; the current official LLVM release was not tried.

## v1.0.0 (2026-11-17)

The first release was checked piece by piece (hashes, menu patches, icon variants, shader
extraction, code generation, NRO link) with host tools, shaders and dependencies from the
development environment; a complete installation from an empty tree was not run, and it would
have failed for the reasons above.
