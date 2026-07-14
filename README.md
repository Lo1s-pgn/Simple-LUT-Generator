# LSP - Simple LUT Generator (OFX)

**Simple LUT Generator** is an OFX plug-in for DaVinci Resolve. Use one instance to fill the frame with a 3D LUT table and another after your grade to analyze the graded image and export a matching **`.cube`** LUT.

## What it does

- **Generate LUT Table** — Draws the largest feasible n×n×n LUT table for the current resolution.
- **Analyze & export LUT** — Uses **Source** (graded table), solves at max size, then optionally box-downsamples to **Export LUT size** when that size divides the max.
- **Export LUT** — Writes a **`.cube`** to a chosen folder; base **LUT name** with automatic `_001`, `_002`, … suffixes if files already exist.

![Example node tree setup for LSP - Simple LUT Generator](./doc/node-tree.png)

## Platform

| OS | Notes |
|----|-------|
| **macOS** 11.0+ | Universal arm64 + x86_64 by default |
| **Windows** | 64-bit (DaVinci Resolve) |

Build on each platform separately. Each build writes a versioned release folder:

| Platform | Release folder |
|----------|----------------|
| macOS | `release/LSP_Simple_LUT_Generator_<version>_macos/` |
| Windows | `release/LSP_Simple_LUT_Generator_<version>_windows/` |

## Build

**CMake** is the only build system. See [tools/README.md](tools/README.md) for helper scripts.

### Prerequisites

- **CMake** 3.22+
- **macOS:** Xcode Command Line Tools
- **Windows:** Visual Studio 2022 (MSVC), **Ninja**

### macOS

```bash
./tools/macos/lutgen_build.sh
```

Or manually:

```bash
cmake -S . -B build/macos -DCMAKE_BUILD_TYPE=Release
cmake --build build/macos --target lutgen_all --parallel
```

Configure options: `-DLUTGEN_OFX_FAT_ARCHS=OFF` (single-arch), `-DOFX_SDK_PATH=...`

### Windows

```powershell
tools\windows\lutgen_build.bat
```

Or manually (Developer Command Prompt or after `vcvars64.bat`):

```powershell
cmake -S . -B build/windows -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=cl -DCMAKE_CXX_COMPILER=cl
cmake --build build/windows --target lutgen_all --parallel
```

## GitHub Actions

**Build OFX release** (`.github/workflows/build-ofx-release.yml`) — trigger manually from GitHub → Actions → Run workflow. Uploads macOS and Windows artifacts.

## Installation

Copy the bundle from your platform’s release folder into the host OFX plug-ins directory, then restart DaVinci Resolve.

| Platform | OFX folder |
|----------|------------|
| macOS (all users) | `/Library/OFX/Plugins/` |
| macOS (current user) | `~/Library/OFX/Plugins/` |
| Windows | `C:\Program Files\Common Files\OFX\Plugins\` |

**Resolve OFX cache** (delete if the plug-in does not appear after upgrade):
- macOS: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/OFXPluginCacheV2.xml`
- Windows: `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\OFXPluginCacheV2.xml`

## Log file

| Platform | Path |
|----------|------|
| macOS | `~/Library/Application Support/LSP/LutGenerator.log` |
| Windows | `%APPDATA%\LSP\LutGenerator.log` |

Use **Open Log** in the plug-in SUPPORT section.

## macOS Gatekeeper (unsigned builds)

```bash
BUNDLE="/Library/OFX/Plugins/LSP_Simple_LUT_Generator_<version>.ofx.bundle"

sudo chmod -R 755 "$BUNDLE"
sudo chown -R root:wheel "$BUNDLE"   # skip for ~/Library/OFX/Plugins/
sudo xattr -dr com.apple.quarantine "$BUNDLE"
sudo codesign --force --deep --sign - "$BUNDLE"
```

Quit and relaunch Resolve.

## SDK

Vendored minimal OpenFX SDK in `openfx-sdk/`. Override with `-DOFX_SDK_PATH=...` if needed.
