# Building from Source with my buddy Claude

This guide covers building OrcaSlicerZAA+ from source on macOS. OrcaSlicerZAA+ build based on a real session on macOS Tahoe (26.x) with Apple Silicon — including all the errors encountered, and how Claude and I fixed them.

---

## Tools Used

This build guide and the OrcaSlicerZAA+ additions were developed with AI assistance:

- **AI Assistant**: Claude Sonnet 4.6 by Anthropic
- **Interface**: Claude.ai
- **Date**: April 29, 2026
- **macOS**: Tahoe 26.2
- **Hardware**: Apple MacBook Pro M3 Pro 13"
- **Xcode**: 26.4 SDK
- **CMake**: 3.31.0
- **OrcaSlicer base**: 2.4.0-dev (adob's ZAA branch)

All strategic decisions, code review, real-world testing, and print validation were done by [[@jfromel](https://github.com/jfromel)](https://github.com/jfromel). Claude provided technical guidance, debugging assistance, code implementation, and assisted with documentation.

### Session Stats
- **Total time**: ~12 hours
- **Conversation length**: 350+ messages
- **Commits pushed**: 6+
- **Successful builds**: 5
- **Benchys printed**: 4 (baseline, SmoothStep, ZAA 0.05, ZAA 0.02)
- **Lines of code changed**: ~50 lines across 3 files
- **Errors encountered and solved**: 100+ across two days of development
- **Wiki pages written**: 5
- **Aliases created**: 2 (buildzaa, runzaa)
- **Coffees consumed**: Not tracked

---

## Prerequisites

### Required
- **macOS 11.3 or later** (tested on macOS Tahoe 26.x)
- **Full Xcode** (not just Command Line Tools) — download free from the Mac App Store
- **Homebrew** — install from [[brew.sh](https://brew.sh/)](https://brew.sh)
- **CMake 3.31.x** — must be 3.31.x specifically, not 4.x

### Important: Full Xcode Required
You must have full Xcode installed, not just Command Line Tools. After installing, open Xcode at least once to complete the setup, then run:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

Verify it worked:
```bash
xcode-select -p
# Should return: /Applications/Xcode.app/Contents/Developer
```

---

## Step 1 — Install Homebrew Dependencies

```bash
brew install git gettext libtool automake autoconf texinfo
```

---

## Step 2 — Install CMake 3.31.x

Homebrew only offers CMake 4.x which is incompatible. Download CMake 3.31.x manually:

1. Go to **https://cmake.org/files/v3.31/**
2. Download `cmake-3.31.10-macos-universal.dmg`
3. Open the DMG and drag CMake to `/Applications`
4. Add it to your PATH:

```bash
echo 'export PATH="/Applications/CMake.app/Contents/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify:
```bash
cmake --version
# Should report 3.31.x
```

---

## Step 3 — Clone the Repo

```bash
cd ~
git clone --branch zaa https://github.com/jfromel/OrcaSlicerZAA-plus.git OrcaSlicerZAA
cd OrcaSlicerZAA
```

---

## Step 4 — Fix Deployment Target

OrcaSlicer's build script defaults to macOS 11.3 which causes linker errors on Tahoe. Fix it:

```bash
sed -i '' 's/OSX_DEPLOYMENT_TARGET="11.3"/OSX_DEPLOYMENT_TARGET="14.0"/g' build_release_macos.sh
```

---

## Step 5 — Build Dependencies

This takes 15-20 minutes on first run. Subsequent builds use cached deps and are much faster.

```bash
export CC=/usr/bin/clang && export CXX=/usr/bin/clang++ && export SDKROOT=$(xcrun --show-sdk-path) && export CFLAGS="-isysroot $SDKROOT" && export CXXFLAGS="-isysroot $SDKROOT" && export LDFLAGS="-isysroot $SDKROOT" && ./build_release_macos.sh -d
```

---

## Step 6 — Build the Slicer

Add this alias to save typing — you'll use it every time you build:

```bash
echo 'alias buildzaa="cd ~/OrcaSlicerZAA && export CC=/usr/bin/clang && export CXX=/usr/bin/clang++ && export SDKROOT=\$(xcrun --show-sdk-path) && export CFLAGS=\"-isysroot \$SDKROOT\" && export CXXFLAGS=\"-isysroot \$SDKROOT\" && export LDFLAGS=\"-isysroot \$SDKROOT\" && ./build_release_macos.sh -s"' >> ~/.zshrc
source ~/.zshrc
```

Then just run:
```bash
buildzaa
```

First build takes 20-30 minutes. Incremental builds after small changes take seconds to minutes.

---

## Step 7 — Run It

Add a launch alias:
```bash
echo 'alias runzaa="open ~/OrcaSlicerZAA/build/arm64/OrcaSlicer/OrcaSlicer.app"' >> ~/.zshrc
source ~/.zshrc
```

Then just run:
```bash
runzaa
```

---

## Step 8 — Install to Applications

Once you're happy with the build:
```bash
cp -r ~/OrcaSlicerZAA/build/arm64/OrcaSlicer/OrcaSlicer.app /Applications/OrcaSlicerZAA+.app
```

---

## Common Build Errors

See the [[Things-that-make-you-say-PHUQUE]] wiki page for detailed solutions to build errors.

---

## Credits

Build process documented by [[@jfromel](https://github.com/jfromel)](https://github.com/jfromel), based on a real build session on macOS Tahoe with Apple Silicon — the hard way, so you don't have to.

---

## Support This Project

If OrcaSlicerZAA+ has improved your prints, a small donation is always appreciated!

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/jfromel)