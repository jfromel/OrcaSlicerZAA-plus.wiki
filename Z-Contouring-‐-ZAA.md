<head></head><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Z Contouring (Z Anti-Aliasing)</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Z Contouring, also called Z Anti-Aliasing (ZAA), is a non-planar slicing technique that dramatically improves top surface quality by dynamically varying the Z height of extrusions within a single layer to follow the actual surface geometry of your model.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Instead of printing every extrusion at a flat, uniform height, Z Contouring raises and lowers the nozzle continuously to match the model's surface — eliminating the stair-stepping artifacts that are normally visible on curved and angled top surfaces.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>All Z Contouring work is by<span class="Apple-converted-space"> </span><a href="https://github.com/adob">@adob</a>.</strong><span class="Apple-converted-space"> </span>See<span class="Apple-converted-space"> </span><a href="https://github.com/OrcaSlicer/OrcaSlicer/pull/12736">PR #12736</a><span class="Apple-converted-space"> </span>for the implementation being reviewed for official OrcaSlicer.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">How to Enable</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>Open<span class="Apple-converted-space"> </span><strong>Process settings → Quality tab</strong></li><li>Scroll to the<span class="Apple-converted-space"> </span><strong>Z Contouring</strong><span class="Apple-converted-space"> </span>section</li><li>Check<span class="Apple-converted-space"> </span><strong>Z contouring enabled</strong></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Settings</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Z contouring enabled</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Master on/off switch. Enable this to activate Z Contouring on top surfaces.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Minimize wall height angle</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Controls which surfaces get ZAA applied based on their angle. At<span class="Apple-converted-space"> </span><strong>0°</strong><span class="Apple-converted-space"> </span>ZAA applies to all surfaces. Increase this value to only apply ZAA to shallower angled surfaces and leave steep walls alone. Start at 0 and experiment upward if you see issues on vertical walls.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Minimum z height</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The smallest Z variation allowed. Lower values produce smoother surfaces but require slower print speeds and a well-tuned printer.</p>
Value | Result
-- | --
0.02mm | Excellent smoothness, requires slow speeds and well-tuned printer
0.05mm | Good balance, safe starting point for most printers
0.10mm | Faster, less detail

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Common Issues</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Poor extrusion quality / blobbing</strong><span class="Apple-converted-space"> </span>Slow down. Outer wall and top surface speed should be 20mm/s or less.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>Stringing</strong><span class="Apple-converted-space"> </span>Caused by nozzle collisions. Reduce wall loops to 1, or switch to outer/inner wall order.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><strong>No visible improvement</strong><span class="Apple-converted-space"> </span>Check that Z contouring is actually enabled and that your model has curved or angled top surfaces — flat tops won't show improvement.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Credits</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">Z Contouring was implemented by<span class="Apple-converted-space"> </span><a href="https://github.com/adob">@adob</a>, based on the research paper<span class="Apple-converted-space"> </span><a href="https://arxiv.org/abs/1609.03032">Anti-aliasing for fused filament deposition</a><span class="Apple-converted-space"> </span>by Hai-Chuan Song et al., and the original post-processing script by<span class="Apple-converted-space"> </span><a href="https://github.com/Theaninova">@Theaninova</a>.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The following contributions to OrcaSlicerZAA+ were made by<span class="Apple-converted-space"> </span><a href="https://github.com/jfromel">@jfromel</a>:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li>Improved tooltips for all Z Contouring settings</li><li>Optimized default values based on real-world testing (0.02mm minimum z height)</li><li>This wiki documentation</li></ul>---

# Z Contouring (Z Anti-Aliasing)

Z Contouring, also called Z Anti-Aliasing (ZAA), is a non-planar slicing technique that dramatically improves top surface quality by dynamically varying the Z height of extrusions within a single layer to follow the actual surface geometry of your model.

Instead of printing every extrusion at a flat, uniform height, Z Contouring raises and lowers the nozzle continuously to match the model's surface — eliminating the stair-stepping artifacts that are normally visible on curved and angled top surfaces.

**All Z Contouring work is by [[@adob](https://github.com/adob)](https://github.com/adob).** See [[PR #12736](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736)](https://github.com/OrcaSlicer/OrcaSlicer/pull/12736) for the implementation being reviewed for official OrcaSlicer.

---

## How to Enable

1. Open **Process settings → Quality tab**
2. Scroll to the **Z Contouring** section
3. Check **Z contouring enabled**

---

## Settings

### Z contouring enabled
Master on/off switch. Enable this to activate Z Contouring on top surfaces.

### Minimize wall height angle
Controls which surfaces get ZAA applied based on their angle. At **0°** ZAA applies to all surfaces. Increase this value to only apply ZAA to shallower angled surfaces and leave steep walls alone. Start at 0 and experiment upward if you see issues on vertical walls.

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

## Tips for Best Results

- **Slow down** — outer wall and top surface speeds of **20-30mm/s** give the best results. Higher speeds cause poor extrusion quality with ZAA enabled.
- **Reduce wall loops** — use 1 wall loop or outer/inner wall order to avoid nozzle collisions with previously printed ZAA extrusions.
- **Combine with ironing** — ZAA gets the surface geometry right, ironing smooths it further. Together they produce exceptional surface quality.
- **Use Archimedean Chords or Concentric** top surface patterns for best visual results with ZAA.
- **Start conservative** — begin with 0.05mm minimum z height and slow speeds, then push lower once your printer is dialed in.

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

Z Contouring was implemented by [[@adob](https://github.com/adob)](https://github.com/adob), based on the research paper [[Anti-aliasing for fused filament deposition](https://arxiv.org/abs/1609.03032)](https://arxiv.org/abs/1609.03032) by Hai-Chuan Song et al., and the original post-processing script by [[@Theaninova](https://github.com/Theaninova)](https://github.com/Theaninova).

The following contributions to OrcaSlicerZAA+ were made by [[@jfromel](https://github.com/jfromel)](https://github.com/jfromel):
- Improved tooltips for all Z Contouring settings
- Optimized default values based on real-world testing (0.02mm minimum z height)
- This wiki documentation