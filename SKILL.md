---
name: pyonfx-fansubbing
description: >-
  Create Advanced SubStation Alpha (ASS) subtitle effects, karaoke (KFX), and
  vector animations using PyonFX, and guide users on fansubbing, typesetting,
  and Aegisub workflows. Use when working with .ass files, PyonFX scripts,
  karaoke/sign effects, typesetting tags, or Aegisub usage.
---

# PyonFX, Fansubbing & Aegisub Skill

This skill provides workflows, API patterns, and best practices for creating `.ass` subtitle effects with **PyonFX**, **typesetting/fansubbing**, and **Aegisub**.

---

## 1. PyonFX (Python ASS Effects & KFX)

**Official Docs:** https://pyonfx.readthedocs.io/en/latest/

### Core Workflow
1. **Load ASS data** with `Ass(input_path, output_path)`.
2. **Extract metadata, styles, and lines** via `meta, styles, lines = io.get_data()`.
3. **Iterate** over `lines` (and their `words`, `syls`, or `chars`).
4. **Generate new lines** (copying `line.copy()`), modify `start_time`, `end_time`, `layer`, and `text` with ASS override tags.
5. **Write output** with `io.write_line(l)` and `io.save()`.

### Key Modules & Utilities
- **`Ass` (`pyonfx.ass_core`)**:
  - `io = Ass("in.ass", "out.ass")`
  - `meta, styles, lines = io.get_data()`
  - `Line` / `Word` / `Syllable` / `Char` expose positioning (`x`, `y`, `left`, `center`, `right`, `top`, `middle`, `bottom`, `width`, `height`), timing (`start_time`, `end_time`, `duration`), and `inline_fx`.
  - `@io.track`: Decorator for frame-by-frame or timeline tracking.
- **`Convert` (`pyonfx.convert`)**:
  - `Convert.text_to_shape(obj)`: Converts a `Line`, `Word`, `Syllable`, or `Char` into a vector `Shape`.
  - `Convert.text_to_clip(obj)`: Converts text into an ASS `\clip(...)` string.
  - `Convert.shape_to_pixels(shape, supersampling=1, output_rgba=False)`: Converts a `Shape` into a `PixelCollection` of `Pixel(x, y, ...)` for pixel-by-pixel grid effects.
  - Color & Alpha: `Convert.color_ass_to_rgb()`, `Convert.color_rgb_to_ass()`, `Convert.alpha_ass_to_dec()`, `Convert.alpha_dec_to_ass()`.
- **`Shape`**: Vector path manipulation for `\p1` drawings and `\clip` masks.

### Minimal PyonFX Template
```python
from pyonfx import Ass, Convert

io = Ass("input.ass", "output.ass")
meta, styles, lines = io.get_data()

for line in lines:
    if line.comment:
        continue
    for syl in line.syls:
        l = line.copy()
        l.start_time = line.start_time + syl.start_time
        l.end_time = line.start_time + syl.end_time
        l.text = (
            f"{{\\an5\\pos({syl.center},{syl.middle})"
            f"\\t(0,100,\\fscx120\\fscy120)"
            f"\\t(100,{syl.duration},\\fscx100\\fscy100)}}"
            f"{syl.text}"
        )
        io.write_line(l)

io.save()
```

---

## 2. Fansubbing & Typesetting (TS) Principles

**References:**
- Phos's Fansubbing Guide: https://phoscity.github.io/Phos-Fansubbing-Guide/Typesetting/Introduction/
- arch1t3cht's Gist / Resources: https://gist.github.com/arch1t3cht/b5b9552633567fa7658deee5aec60453

### Core Typesetting Goals
- **Blend natively**: Match the original on-screen sign's font, weight, color, border (`\bord`), shadow (`\shad`), and blur (`\blur`).
- **Frame-accurate timing**: Signs must appear and disappear on exact keyframes/scene changes—never leave 1-frame overlaps or flickers.
- **Layering**: Place signs on higher layers than dialogue so they don't collide; use multiple layers when stacking outlines, fills, or masks.
- **Readability**: Preserve legibility without obscuring important visual action.

### Essential ASS Override Tags
- **Position & Alignment**: `\an1`–`\an9` (numpad layout; `\an5` = center), `\pos(x,y)`, `\move(x1,y1,x2,y2[,t1,t2])`.
- **Rotation & Perspective**: `\org(x,y)`, `\frx`, `\fry`, `\frz`, `\fax`, `\fay` (shearing).
- **Scale & Spacing**: `\fscx`, `\fscy`, `\fsp` (letter spacing).
- **Clipping**: `\clip(x1,y1,x2,y2)` (rectangular) or `\clip(m ...)` (vector), `\iclip(...)` (inverted).
- **Blur & Edges**: `\blur<val>` (Gaussian blur, preferred for smooth blending), `\be<val>`, `\bord<val>`, `\shad<val>`.
- **Animation & Fades**: `\t([t1,t2,][accel,]tags)`, `\fad(t1,t2)`.

---

## 3. Aegisub Workflow & Best Practices

**Official Docs:** https://aegisub.org/docs/latest/

### Recommended Setup
- Use an actively maintained modern fork (such as **arch1t3cht's Aegisub fork**) for 64-bit support, modern video/audio backends, and **DependencyControl** for managing Lua/MoonScript automation scripts.
- Use a font manager (e.g., FontBase, NexusFont) when working with large sign font collections.

### Key Aegisub Workflows
1. **Timing**: Use audio spectrum/waveform view for dialogue; use video keyframes (`Ctrl+Left/Right` or `Shift+Left/Right` for frames) for signs.
2. **Styling**: Define clean base styles in **Style Manager** (Script Resolution should match the target video, e.g., `1920x1080`).
3. **Visual Typesetting Tools** (left toolbar on video):
   - **Drag** (`\pos`), **Rotate Z** (`\frz`), **Rotate XY** (`\frx/\fry`), **Scale** (`\fscx/\fscy`), **Rectangular/Vector Clip** (`\clip`).
4. **Automation**:
   - Run Lua/MoonScript macros from the **Automation** menu for perspective fitting, motion tracking (e.g., Mocha/Aegisub-Motion), and karaoke templating.
   - For complex programmatic effects, export/save the `.ass` file and process it with **PyonFX**.
