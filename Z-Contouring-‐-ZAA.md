# Z Contouring (Z Anti-Aliasing)

Z Contouring, also called Z Anti-Aliasing (ZAA), is a non-planar slicing technique that dramatically improves surface quality by dynamically varying the Z height of extrusions within a single layer to follow the actual surface geometry of your model.

Instead of printing every extrusion at a flat, uniform height, Z Contouring raises and lowers the nozzle continuously to match the model's surface — eliminating the stair-stepping artifacts that are normally visible on curved and angled surfaces.

**Top surface Z Contouring work is by [@adob](https://github.com/adob).** See [PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736) for the implementation being reviewed for official OrcaSlicer. **Bottom surface Z Contouring, UI reorganization, and support interface contouring by [@jfromel](https://github.com/jfromel).**

---

## How to Enable

1. Open **Process settings -> Quality tab**
2. Scroll to the **Z Contouring** section
3. Enable **Z Contour Top** for top surface contouring
4. Enable **Z Contour Bottom** for bottom surface contouring (requires support material)

---

## Top Surface Settings

### Z Contour Top
Master on/off switch for top surface Z Contouring. When unchecked, all top surface sub-settings are hidden.

### Minimize wall height angle
Reduces height of top surface perimeters to match the model edge. Effects perimeters whose slope is less than this angle in degrees. A value of **35** is recommended. Set to **0** to disable.

### Don't alternate fill direction
Disables alternating fill direction when using Z Contouring. Can improve surface consistency on some models.

### Minimum z height
The smallest Z variation allowed. Lower values produce smoother surfaces but require slower print speeds and a well-tuned printer.

| Value | Result |
|---|---|
| 0.02mm | Excellent smoothness, requires slow speeds and well-tuned printer |
| 0.05mm | Good balance, safe starting point for most printers |
| 0.10mm | Faster, less detail |

### Ironing expansion
Expands the Z Contouring area when ironing is also enabled. Leave at **0mm** unless you see a sharp edge where the ZAA region meets the ironed area — in that case increase slightly to 0.1-0.2mm.

---

## Bottom Surface Settings

### Z Contour Bottom
Enable Z Contouring on bottom surfaces. Requires support material to be enabled. The nozzle will follow the bottom surface geometry for improved bottom surface quality. When unchecked, all bottom surface sub-settings are hidden.

### Bottom wall height angle
Same as Minimize wall height angle but for bottom surfaces. Controls which bottom perimeters get height adjustment based on slope angle. Set to **0** to disable.

### Don't alternate fill direction
Same as the top surface setting but applied to bottom surface fills.

### Bottom minimum z height
Minimum Z height variation for bottom surface contouring. Controls how closely the nozzle follows bottom surface geometry. Default **0.02mm**.

### Z contouring support interface enabled
Enable Z Contouring on support interface top surfaces. This contours the support interface to better match the bottom of the model being supported.

### Support interface minimum z height
Minimum Z height variation for support interface contouring. Default **0.1mm**.

---

## Per-Object Disable

You can disable Z Contouring for a specific object while keeping it enabled globally. Right-click on an object on the build plate and look for **Disable Z contouring for region** in the quality overrides.

---

## Tips for Best Results

- **Slow down** — outer wall and top surface speeds of **20-30mm/s** give the best results. Higher speeds cause poor extrusion quality with ZAA enabled.
- **Reduce wall loops** — use 1 wall loop or outer/inner wall order to avoid nozzle collisions with previously printed ZAA extrusions.
- **Combine with ironing** — ZAA gets the surface geometry right, ironing smooths it further. Together they produce exceptional surface quality.
- **Use Archimedean Chords or Concentric** top surface patterns for best visual results with ZAA.
- **Start conservative** — begin with 0.05mm minimum z height and slow speeds, then push lower once your printer is dialed in.
- **Bottom surface trick** — Try printing with a TPU support base and PLA model with zero clearance. The conformable TPU combined with bottom ZAA can produce extremely smooth bottom surfaces.

---

## Comparison

| Method | Surface Quality |
|---|---|
| Standard OrcaSlicer | Baseline flat layers, visible stair-stepping |
| SmoothStep post-processor | Improved, ZAA applied after slicing |
| OrcaSlicerZAA+ 0.05mm | Native ZAA, significantly smoother |
| OrcaSlicerZAA+ 0.02mm | Maximum smoothness on well-tuned printers |

---

## Common Issues

**Poor extrusion quality / blobbing**
Slow down. Outer wall and top surface speed should be 20mm/s or less.

**Stringing**
Caused by nozzle collisions. Reduce wall loops to 1, or switch to outer/inner wall order.

**No visible improvement**
Check that Z contouring is actually enabled and that your model has curved or angled top surfaces — flat tops won't show improvement.

---

## Credits

Z Contouring (top surfaces) was implemented by [@adob](https://github.com/adob), based on the research paper [Anti-aliasing for fused filament deposition](https://arxiv.org/abs/1609.03032) by Hai-Chuan Song et al., and the original post-processing script by [@Theaninova](https://github.com/Theaninova).

The following contributions to OrcaSlicerZAA+ were made by [@jfromel](https://github.com/jfromel):
- Bottom surface Z Contouring with support interface contouring
- UI reorganization (Top/Bottom sections with toggle controls)
- Per-object disable Z contouring override
- Don't alternate fill direction setting
- Bottom wall height angle and bottom don't alternate fill direction settings
- Improved tooltips for all Z Contouring settings
- Optimized default values based on real-world testing (0.02mm minimum z height)
- This wiki documentation
