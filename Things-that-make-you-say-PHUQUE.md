# Things that make you say PHUQUE (even with the quiet inside your mind voice).

I went through a long process of setting up the ZAA scripts, creating a post processing app for ZAA for Mac Silicon to forking 2.4.0 ZAA and adding some features I wanted. Some problems I ran into when using Mac Silicon when building from scratch are listed below.

Common issues and solutions for OrcaSlicerZAA+ features.

---
## What is that grinding noise? 
**Your printer is most likely not broken. ZAA requires Z motion that the Z is not used to and it can be quite noisy and make you think something is wrong. 

### Poor extrusion quality / blobbing on top surfaces
**Cause:** Print speed too high for Z Contouring.
**Fix:** Slow outer wall and top surface speeds to 20mm/s or less. This is the most common issue and the first thing to try.

## Z Contouring Issues

### Poor extrusion quality / blobbing on top surfaces
**Cause:** Print speed too high for Z Contouring.
**Fix:** Slow outer wall and top surface speeds to 20mm/s or less. This is the most common issue and the first thing to try.

### Stringing or surface damage
**Cause:** Nozzle colliding with previously printed ZAA extrusions.
**Fix:**
- Reduce wall loops to 1
- Switch to outer/inner wall order
- Use concentric top surface pattern instead of rectilinear

### No visible improvement on top surfaces
**Cause:** Z Contouring only affects curved or angled surfaces — flat tops won't show improvement.
**Fix:** Test on a model with curved top surfaces like a Benchy or a sphere. Also verify Z contouring is actually enabled in Process → Quality → Z Contouring.

### Very rough or uneven surface
**Cause:** Minimum z height too low for your printer's capabilities.
**Fix:** Increase minimum z height from 0.02mm to 0.05mm. Not all printers can reliably move in 0.02mm increments.

### Gaps or holes in top surface
**Cause:** Extrusion ratio calculation issue at very low z heights.
**Fix:** Increase minimum z height to 0.05mm and slow down top surface speed.

---

## Ironing Issues

### Ironing leaving marks or gouges
**Cause:** Ironing flow too high or speed too fast.
**Fix:** Reduce ironing flow to 8-9% and slow ironing speed to 20-25mm/s.

### Ironing pattern not appearing in dropdown
**Cause:** Using an older version of OrcaSlicer, not OrcaSlicerZAA+.
**Fix:** Confirm you are running OrcaSlicerZAA+ by checking Help → About. The about dialog will mention OrcaSlicerZAA+.

### Ironing not covering full surface
**Cause:** Ironing inset too large.
**Fix:** Reduce ironing inset or increase ironing expansion slightly.

### Archimedean Chords ironing looks uneven
**Cause:** Ironing speed too high for the spiral pattern.
**Fix:** Slow ironing speed to 20mm/s. Spiral patterns are more sensitive to speed than rectilinear.

---

## Build Issues (macOS Tahoe)

### Linker error: library 'System' not found
**Fix:** Set SDKROOT explicitly before building:
```bash
export SDKROOT=$(xcrun --show-sdk-path)
export CFLAGS="-isysroot $SDKROOT"
export CXXFLAGS="-isysroot $SDKROOT"
export LDFLAGS="-isysroot $SDKROOT"
```

### GMP configure error: could not find a working compiler
**Fix:** Make sure deployment target is set to 14.0 in build_release_macos.sh and use clang explicitly:
```bash
export CC=/usr/bin/clang
export CXX=/usr/bin/clang++
```

### Build succeeds but app won't launch
**Fix:** Clear quarantine attributes and re-sign:
```bash
find /path/to/OrcaSlicer.app -exec xattr -c {} \; 2>/dev/null
codesign --force --deep --sign - /path/to/OrcaSlicer.app
```

---

## General Issues

### Network printing fails on first attempt
**Cause:** Known timing issue with network connection in dev builds.
**Fix:** Cancel and try again — it connects successfully on the second attempt.

### Settings reset after update
**Cause:** Profile format changes between versions.
**Fix:** Always save your profiles before updating. Use File → Export → Export Config to back up settings.

---

## Still Stuck?

- Check the [[Z-Contouring-ZAA]] wiki page for detailed settings guidance
- Check the [[Ironing-Patterns]] wiki page for pattern-specific tips
- For Z Contouring algorithm issues, comment on [[adob's PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736)](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736)
- For [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer/issues) general issues, open an issue at [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer/issues)

A reminder that I am not a developer — if you find a solution to something not listed here, please feel free to fork the repo and have at it. The community is always welcome to improve on this work!

---

## Credits

Troubleshooting guide and macOS Tahoe build documentation by [[@jfromel](https://github.com/jfromel)](https://github.com/jfromel).

---

## Support This Project

If OrcaSlicerZAA+ has improved your prints, a small donation is always appreciated!

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue.svg)](https://paypal.me/jfromel)