# Colour Cube — Chromatic Cube Studio

**An interactive, offline 3D colour-space explorer, perceptual colour analysis tool and palette workbench.**

Colour Cube visualises a sampled RGB colour lattice in three dimensions. Explore up to **32,768 individual colour samples**, switch between RGB, HSL and OKLab projections, inspect colour relationships, analyse text contrast, generate harmonies and export palettes — all inside a single, dependency-free HTML application.

Originally an RGB cube explorer built with Three.js, the current **Chromatic Cube Studio** evolves that concept into a native WebGL2 and Canvas 2D application without requiring a package manager, server or internet connection.

[View the application source](colour.html) · [Download the standalone HTML](https://raw.githubusercontent.com/kai9987kai/Colour-Cube/main/colour.html) · [MIT License](LICENSE)

![Language: JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Renderer: WebGL2](https://img.shields.io/badge/renderer-WebGL2-990000?logo=webgl&logoColor=white)
![Offline](https://img.shields.io/badge/offline-ready-16856B)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## Highlights

| Capability | Current implementation |
| --- | --- |
| Colour samples | 4–32 samples per RGB channel; 64–32,768 total |
| 3D projections | RGB cube, HSL cylinder and OKLab perceptual space |
| Rendering | Native WebGL2 instanced geometry, automatic Canvas 2D fallback |
| Colour matching | Euclidean RGB distance or perceptual OKLab distance |
| Exploration | Orbit, pan, zoom, auto-rotation, RGB slicing and outer-shell filters |
| Colour analysis | HEX, RGB, HSL, linear RGB, OKLab, luminance and contrast |
| Palette tools | Five colour harmony modes and a saved palette |
| Export | Scene PNG, sample CSV, palette CSV, CSS custom properties and session JSON |
| Dependencies | None at runtime; all HTML, CSS, JavaScript and shaders are embedded |

## Quick start

1. Download [`colour.html`](https://raw.githubusercontent.com/kai9987kai/Colour-Cube/main/colour.html).
2. Open the file in a modern desktop or mobile browser.
3. Drag the 3D scene to orbit, then click a colour sample to inspect it.
4. Enter a HEX colour or use the native colour picker to locate the nearest sample.

No installation, build step, account, network request or local server is needed for the application itself.

Alternatively, clone the repository:

```bash
git clone https://github.com/kai9987kai/Colour-Cube.git
cd Colour-Cube
```

Open `colour.html` directly, or optionally serve the directory using Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/colour.html`.

For an explicit software-rendering test, open `colour.html?renderer=cpu` (for example, `http://localhost:8000/colour.html?renderer=cpu`).

## Practical workflows

| Goal | Suggested workflow |
| --- | --- |
| Game art and UI palettes | Find a base HEX colour, compare RGB and OKLab matching, generate a harmony and export CSS or CSV. |
| Accessibility inspection | Select a foreground sample, set the custom background and inspect the contrast ratio against the intended text size. |
| Colour-space education | Switch between RGB, HSL and OKLab while retaining the same underlying lattice; isolate a channel slice to inspect its structure. |
| Reproducible experiments | Save a session JSON alongside the sample CSV and record the renderer and resolution used. |

The default session starts with a 10 × 10 × 10 RGB lattice, white selected, flat sRGB geometry and legacy RGB matching. The palette supports up to 256 unique colours; individual entries can be removed or selected again for nearest-sample search. Copy the entire palette as a comma-separated HEX list when a file export is unnecessary.

## Explore colour in three dimensions

The same underlying uniform RGB samples are retained across every projection. Changing the projection changes the spatial coordinates, not the colour values.

| Projection | Spatial representation |
| --- | --- |
| RGB | Red on X, green on Y and blue on Z |
| HSL | Hue around the vertical axis, saturation as radius, and lightness as height |
| OKLab | Perceptual chromatic dimensions `a` and `b` on X/Z, lightness `L` on Y |

The HSL cylinder may place different colours at nearby or overlapping coordinates. The OKLab axes are scaled for visual clarity; the scene is a representation, not a calibrated physical distance plot.

### Resolution and geometry

The RGB lattice contains `n³` samples. For indices `i, j, k` between 0 and `n − 1`, the normalised RGB colour is:

```text
R = i / (n − 1)
G = j / (n − 1)
B = k / (n − 1)
```

| Samples per axis | Total samples |
| ---: | ---: |
| 4 | 64 |
| 8 | 512 |
| 10 (default) | 1,000 |
| 16 | 4,096 |
| 18 (previous maximum) | 5,832 |
| 24 | 13,824 |
| 32 (current maximum) | 32,768 |

The new maximum is approximately **5.62 times** the original sample capacity. This is a capacity comparison, not a measured rendering-speed improvement.

Cube size is adjustable from 0.18 to 0.90, with a default of 0.46. The overall lattice extent remains approximately constant as resolution changes, with cube size scaled to the sample spacing. Flat geometry uses direct sRGB sample colours; optional face shading emphasises 3D structure.

### RGB cross-sections

- Choose red, green or blue as a fixed channel.
- Move the level slider to inspect the corresponding two-dimensional colour plane.
- Click the slice map to select a sample, or use its keyboard navigation.
- Enable **Isolate this slice in 3D** to show only that plane.
- Use **Slice through selection** to examine the selected sample's layer.
- Enable the outer-shell filter to inspect boundary samples.

A single isolated plane contains `n²` samples before any additional filtering. The visible count reflects the active filters.

## Colour search and science

### Nearest sample

Enter a three- or six-digit HEX code, with or without the leading `#`, such as:

```text
#7C3AED
00FF88
#FFFFFF
#abc
```

The requested colour is compared against every sample in the lattice using the selected distance metric.

**RGB (legacy):**

```math
d_{RGB}^{2}=(R_s-R_t)^2+(G_s-G_t)^2+(B_s-B_t)^2
```

**OKLab (perceptual):**

```math
d_{OKLab}^{2}=(L_s-L_t)^2+(a_s-a_t)^2+(b_s-b_t)^2
```

The sample with minimum squared distance is selected. The interface reports the requested target, the nearest sampled colour and the RGB/OKLab distance. The target may fall between lattice samples; increasing resolution improves sampling granularity, but does not guarantee an exact 24-bit HEX match.

The original RGB matching mode remains available. Exact lattice values are used for nearest-neighbour search, while displayed HEX/RGB values are rounded to 8-bit channels.

### Colour readouts

- HEX and 8-bit sRGB channels
- HSL hue, saturation and lightness
- Linear RGB and OKLab coordinates
- RGB lattice indices
- Relative luminance

### Accessibility and contrast

The contrast tools compare the displayed selected colour against black, white and a user-selected background colour.

Relative luminance is computed from linearised sRGB:

```math
Y=0.2126R_{linear}+0.7152G_{linear}+0.0722B_{linear}
```

Contrast ratio:

```math
C=\frac{Y_{lighter}+0.05}{Y_{darker}+0.05}
```

The interface labels ratios using common WCAG text thresholds: 3:1 for AA large text, 4.5:1 for AA normal text and 7:1 for AAA normal text. This is a colour-pair inspection tool, not a complete website accessibility audit; typography, transparency, layout and actual content also matter.

Read more about [OKLab](https://bottosson.github.io/posts/oklab/) and [WCAG contrast requirements](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

## Colour palettes and harmonies

Generate colours from the selected sample using HSL hue relationships:

| Mode | Hue offsets |
| --- | --- |
| Analogous | −30°, 0°, +30° |
| Complementary | 0°, 180° |
| Triadic | 0°, 120°, 240° |
| Split complementary | 0°, 150°, 210° |
| Tetradic | 0°, 90°, 180°, 270° |

Click a harmony swatch to find its nearest lattice sample, save an individual selection or add the complete harmony to a palette. Duplicate HEX values are omitted.

Use palette swatches for web design, game art, visualisation, UI prototypes and creative experiments.

## Controls

| Interaction | Action |
| --- | --- |
| Drag on scene | Orbit |
| Shift-drag, right-drag or middle-drag | Pan |
| Scroll wheel or two-finger pinch | Zoom |
| Click a sample | Select and lock the colour |
| Double-click scene or Escape | Unlock live hover selection |
| Hover while unlocked | Preview the sample under the pointer |
| Front / Top / 3D | Change camera orientation |
| Auto-rotate | Animate the camera around the lattice |
| Reset view | Restore the default orientation and position |
| `C` | Copy selected HEX |
| `R` | Select a random visible sample |
| Arrow keys | Orbit camera, or move selection when the slice map has focus |
| `+` / `−` | Zoom |
| `Home` | Reset view |

Keyboard shortcuts are suppressed while editing text or selecting form values, except Escape.

## Export and session management

| Export | Contents |
| --- | --- |
| `chromatic-view.png` | Rendered 3D scene |
| `chromatic-samples.csv` | Full RGB lattice, sample indices, HEX, RGB, OKLab and visibility flag |
| `chromatic-palette.csv` | Saved HEX colours |
| `chromatic-palette.css` | Palette as CSS variables inside `:root` |
| `chromatic-session.json` | Versioned state including camera, selection, projection, filters and palette |

Use **Save session** before closing the application if you want to retain your work. Use **Load session** to restore a compatible saved JSON file. Session loading validates supported fields, numeric ranges and palette values; malformed files are rejected.

## Architecture

```mermaid
flowchart TD
    UI[Controls and session state] --> Lattice[Uniform RGB sample lattice]
    Lattice --> Colour[Colour conversions and matching]
    Lattice --> Projection[RGB / HSL / OKLab coordinates]
    Projection --> Filter[Slice and shell filtering]
    Filter --> GPU[WebGL2 instanced rendering]
    Filter --> CPU[Canvas 2D fallback]
    UI --> Picker[Camera ray / box intersection]
    Filter --> Picker
    Picker --> Colour
    Colour --> Analysis[Readouts, contrast and harmonies]
    Analysis --> Palette[Palette management]
    UI --> Export[PNG, CSV, CSS and JSON]
    Palette --> Export
```

### Rendering and picking

- **WebGL2:** A shared cube geometry with per-instance position and colour data. Sample cubes are submitted in a single instanced draw call, with separate passes for axes and outlines.
- **Canvas 2D fallback:** Projects cube vertices and draws visible faces in back-to-front centre-depth order. Used when WebGL2 is unavailable, initialisation fails or the WebGL context is lost.
- **Analytical picking:** Mouse/touch coordinates generate a camera ray, which is tested against visible axis-aligned sample boxes. The closest intersection determines the selected sample.
- **Dirty rendering:** Frames are redrawn when scene state changes or auto-rotation is active, rather than continuously drawing an unchanged scene.

The CPU renderer is not pixel-identical to depth-buffered WebGL, especially with overlapping geometry. Both retain the same colour data and interaction model.

The on-screen render-submission timing is a CPU-side indicator, not a measured GPU execution time or a comprehensive FPS benchmark.

## Evolution from the original explorer

| Original | Chromatic Cube Studio |
| --- | --- |
| Three.js and OrbitControls loaded from a CDN | Native, self-contained rendering and camera controls |
| One mesh per cube | Instanced GPU geometry |
| Up to 5,832 RGB samples | Up to 32,768 samples |
| RGB projection | RGB, HSL and OKLab projections |
| Legacy RGB nearest search | Legacy RGB plus OKLab matching |
| HEX copy | Palette, scene, sample and session exports |
| No explicit software backend | Canvas 2D fallback |
| Reset selection on rebuild | Preserve or re-match selection when resolution changes |

The original cube exploration, size control, camera interaction, selection, HEX search, random colour and colour readouts remain core functionality.

## Verification and reproducibility

The development version of Chromatic Cube Studio passed a 12-group software/logic regression harness, including 384 deterministic RGB nearest-sample comparisons against the original exhaustive RGB calculation at resolutions 4, 10 and 18. Native Canvas rendering was exercised with simulated DOM events. The test harness and generated report are separate development artifacts and are **not currently included in this repository**.

Live WebGL shader compilation, cross-browser layout, physical touch input and browser-specific clipboard behaviour were not verified as part of that development run. No measured GPU speedup or exhaustive compatibility guarantee is claimed.

### Manual browser acceptance checks

1. Open `colour.html` and verify that the initial lattice has 1,000 samples.
2. Set the resolution to 18 and 32; confirm counts of 5,832 and 32,768.
3. Exercise orbit, zoom, pan, auto-rotate, hover, locked selection and reset.
4. Search for a HEX colour and compare the two matching metrics.
5. Switch projections, apply slice/shell filters and select a slice-map cell.
6. Generate a harmony, save colours and inspect contrast ratios.
7. Export PNG, CSV, CSS and session JSON; load the saved session again.
8. Repeat with `?renderer=cpu` and test on a narrow/mobile viewport.

The browser console exposes the read-only `window.ChromaticStudio` diagnostics interface, including state snapshots, colour math helpers, nearest-sample queries and sample projection/picking helpers.

### Developer diagnostics

Open the browser developer console after the application has initialised:

```javascript
const studio = window.ChromaticStudio;
console.log(studio.snapshot());
console.log(studio.nearest("#7C3AED", "rgb"));
console.log(studio.nearest("#7C3AED", "oklab"));
console.log(studio.math.contrast([0, 0, 0], [1, 1, 1]));
```

The last expression should return 21 for black against white. Nearest-sample results depend on the current lattice resolution.

| Diagnostic | Purpose |
| --- | --- |
| `snapshot()` | Inspect a copied session state, sample counts, renderer, viewport and rendered-frame count. |
| `nearest(hex, metric)` | Return the nearest sampled HEX using RGB or OKLab. |
| `math` | Access colour conversions, contrast, distance and ray-box intersection helpers. |
| `projectSample(index)` | Project a valid sample index into viewport coordinates and camera depth. |
| `pick(x, y)` | Return the visible sample index intersected by a viewport-local camera ray, or null if none. |
| `validateSession(object)` | Validate and return a normalised copy of a version-1 session; throws on invalid input. |

### Session interoperability

Session files use the format identifier `chromatic-cube-session` and version `1`. They include camera orientation and centre, resolution, selected sample index, target RGB, display options, slice settings, contrast background and palette. The loader validates these values before applying the session. Keep the original JSON when experimenting with external edits; unsupported versions are rejected.

## Troubleshooting

| Problem | Suggested action |
| --- | --- |
| Slow rendering | Reduce resolution, use a slice or outer-shell filter, disable auto-rotate |
| WebGL unavailable | Check the renderer status; Canvas 2D fallback should activate automatically |
| Unexpected overlap in HSL/OKLab | Reduce cube size or use RGB projection |
| HEX does not match exactly | Review target vs nearest sample and increase sampling resolution if appropriate |
| Clipboard permission denied | Export the palette or manually copy the displayed HEX |
| Session does not load | Check that the file is valid JSON from the supported session format |

## Repository structure

```text
Colour-Cube/
├── colour.html           # Complete standalone application
├── README.md             # Project documentation
├── LICENSE               # MIT license
├── CODE_OF_CONDUCT.md    # Community standards
├── SECURITY.md           # Security policy
└── .github/              # GitHub configuration
```

## Possible future work

The following are **proposed**, not implemented features:

- Continuous colour-volume and wide-gamut visualisation (Display P3 and other spaces).
- Image-to-palette extraction and clustering.
- Additional colour models, such as HSV, CIELAB, LCh and CMYK.
- Colour-vision deficiency simulation and gamut clipping analysis.
- Spatial acceleration for picking very large sample sets.
- GPU benchmark and cross-browser automated regression suite.
- Palette interoperability with design tools and game engines.

## Contributing

Issues, reproducible bug reports and focused pull requests are welcome. When changing rendering or colour mathematics, include the browser, renderer mode, sample resolution, steps to reproduce and expected vs observed behaviour. See the [Code of Conduct](CODE_OF_CONDUCT.md) and [security policy](SECURITY.md).

## License and author

Released under the [MIT License](LICENSE).

Copyright © 2026 [Kai Piper](https://github.com/kai9987kai).
