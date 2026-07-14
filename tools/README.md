# Build helpers

Optional scripts to configure and build the plug-in with CMake. Each writes a versioned, platform-tagged folder under `release/`.

| Script | Platform | Output folder |
|--------|----------|---------------|
| `macos/lutgen_build.sh` | macOS | `release/LSP_Simple_LUT_Generator_<version>_macos/` |
| `windows/lutgen_build.bat` | Windows | `release/LSP_Simple_LUT_Generator_<version>_windows/` |

Pass extra CMake configure flags after the script name on macOS (e.g. `-DLUTGEN_OFX_FAT_ARCHS=OFF`).

**Windows:** requires Visual Studio with MSVC and Ninja.
