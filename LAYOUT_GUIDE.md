# Geardis knob — Custom Layout Authoring Guide

**Applies to Latest Build:** `v0.0.7 (BETA)`  
**Product:** Geardis knob | **Official Repository:** https://github.com/marwan2041/Geardis

You can create and edit **Startup** and **Gearshift Layouts** directly on your computer using any plain-text editor (Notepad, VS Code, etc.) and import them into your **Geardis knob** via the **Import** button in the web panel (`Setup` tab).

> **Tip:** The fastest way to learn the format is also to build a quick layout in the knob's web editor and click the **Export** button on its tile — you will get a valid `.cfg` (or `.zip`) file ready to inspect and modify.

---

## 1. Quick-Start Templates (Copy & Paste)

Save any template below with a `.cfg` extension (UTF-8 plain text, e.g., `My_Custom_Layout.cfg`), then upload it using the **Import** tile in the **Gearshift Layout** or **Startup** section of the web panel.

### Template A — Gearshift Layout (`My_Gearshift.cfg`)

```ini
VER=3
NAME=My Custom Gear
COL=User Layouts
BG_MODE=COLOR
BG_COLOR=#000000
BG_MEDIA=
L=GEARS|#FF0000|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|NONE|5|#000000|
L=CIRCLE|#FF0000|#FFFFFF|#FFFF00|0|0|240|220|0|0|0|2|0|SANS|2||Outer Ring
L=TEXT|#CCCCCC|#FFFFFF|#FFFF00|0|72|0|0|0|0|0|2|0|SANS|1|SPORT|Label
```

### Template B — Startup Layout (`My_Startup.cfg`)

```ini
VER=3
NAME=My Custom Startup
COL=User Layouts
BG_MODE=COLOR
BG_COLOR=#000000
BG_MEDIA=
L=TEXT|#FFFFFF|#FFFFFF|#FFFF00|0|-16|0|0|0|0|0|2|0|SANS|3|GEARDIS|Title
L=TEXT|#AAAAAA|#FFFFFF|#FFFF00|0|18|0|0|0|0|0|2|0|ITALIC|2|READY|Subtitle
L=LINE|#FF0000|#FFFFFF|#FFFF00|-65|42|65|42|0|0|0|3|0|SANS|2||Accent
```

---

## 2. Coordinate System & Layer Order

- **Canvas Coordinates:**
  - The center of the round display is **`(0, 0)`**.
  - **`X`** runs from **`-120`** (left edge) to **`+120`** (right edge).
  - **`Y`** runs from **`-120`** (top edge) to **`+120`** (bottom edge).
  - Because the display is circular (diameter `240`), corners far from `(0, 0)` fall outside the visible circle (`X² + Y² > 120²`).
- **Layer Order (Top = Front):**
  - Layers (`L=...`) are listed in **top-to-bottom visual order** (just like GIMP or Photoshop).
  - The **first `L=` line** is drawn **in front of everything else** (topmost).
  - The **last `L=` line** sits directly above the fixed **Background** (`BG_MODE` / `BG_COLOR` / `BG_MEDIA`).
  - In **Gearshift Layouts**, a `GEARS` layer is always present (if omitted on import, a default `GEARS` layer is automatically inserted on top). In **Startup Layouts**, `GEARS` layers are ignored.

---

## 3. Header Fields Reference

| Key | Required | Description & Allowed Values |
|---|---|---|
| `VER` | Yes | Format version — always `3` for current builds. |
| `NAME` | Yes | Layout display name (`1–24` characters). Factory names (`Default Layout`, `Default Red/Green/Blue/White`, `Default Startup`) are reserved. |
| `COL` | No | Collection folder name (`1–24` characters). Defaults to `User Layouts`. |
| `BG_MODE` | Yes | Background mode: `COLOR`, `IMAGE`, or `GIF`. |
| `BG_COLOR` | Yes | Background hex color in `#RRGGBB` format (e.g., `#000000`). |
| `BG_MEDIA` | No | Background media filename when `BG_MODE` is `IMAGE` or `GIF` (leave empty for `COLOR`). |

---

## 4. Layer Line Format (`L=...`)

Every layer is a single line with **17 pipe-separated (`|`) fields**:

```text
L=TYPE|C1|C2|C3|X1|Y1|X2|Y2|X3|Y3|SLOPE|THICK|FILLED|FONT_OR_FX|SIZE|TEXT_OR_REF|LABEL
```

| # | Field | General Rule |
|---|---|---|
| 1 | `TYPE` | One of: `GEARS`, `TEXT`, `LINE`, `CIRCLE`, `RECT`, `TRI`, `SPLINE`, `COLOR`, `IMAGE`, `MASK` |
| 2 | `C1` | Primary color `#RRGGBB` (Neutral `N` color for `GEARS`) |
| 3 | `C2` | Secondary color `#RRGGBB` (Forward gears `1–5`/`1–6` color for `GEARS`; `#FFFFFF` for others) |
| 4 | `C3` | Tertiary color `#RRGGBB` (Reverse `R` color for `GEARS`; `#FFFF00` for others) |
| 5 | `X1` | Primary X coordinate (`-120` to `120`) |
| 6 | `Y1` | Primary Y coordinate (`-120` to `120`) |
| 7 | `X2` | Point 2 X (`-120..120`), Outer Diameter for `CIRCLE` (`4..240`), or Scale X % for `IMAGE` (`10..300`) |
| 8 | `Y2` | Point 2 Y (`-120..120`), Inner Diameter for `CIRCLE` (`0..X2-2`), or Scale Y % for `IMAGE` (`10..300`) |
| 9 | `X3` | Point 3 X for `TRI` or Middle Point X for `SPLINE` (`-120..120`) |
| 10 | `Y3` | Point 3 Y for `TRI` or Middle Point Y for `SPLINE` (`-120..120`) |
| 11 | `SLOPE` | Middle-point tangent tilt angle in degrees for `SPLINE` (`-180` to `180`) |
| 12 | `THICK` | Line/outline thickness (`1..12` px; for `GEARS` effect size: `1..8` px) |
| 13 | `FILLED` | `0` = Outline, `1` = Filled (`RECT`/`TRI`); for `IMAGE`: `1` = Uniform Scale Lock, `0` = Independent |
| 14 | `FONT_OR_FX` | Text font (`SANS`, `ITALIC`, `SERIF`, `MONO`), `GEARS` effect (`NONE`, `OUTLINE`, `SHADOW`, `GLOW`), `IMAGE` subtype (`IMG` or `GIF`), `COLOR`, or `MASK` |
| 15 | `SIZE` | `TEXT`: `1` (Small), `2` (Medium), `3` (Large); `GEARS`: `1` (XS) through `5` (XL) |
| 16 | `TEXT_OR_REF` | `TEXT` string (max 18 chars, no `\|`), `GEARS` effect color `#RRGGBB`, `IMAGE` media filename, or `MASK` ID (`m_1`..`m_8`) |
| 17 | `LABEL` | Optional custom layer label shown in brackets in the editor (max 12 chars, no `\|`) |

---

## 5. Layer-by-Layer Examples

### `GEARS` (Gearshift Layouts Only)
Controls the live gear indicator (`N`, `1–5`/`1–6`, `R`). Can be moved anywhere in the layer stack.
- `C1` = Neutral (`N`), `C2` = Forward gears, `C3` = Reverse (`R`)
- `X1, Y1` = center position (`-120..120`)
- `THICK` = effect radius/offset (`1..8`), `FONT_OR_FX` = `NONE` | `OUTLINE` | `SHADOW` | `GLOW`, `SIZE` = `1..5`, `TEXT_OR_REF` = effect color `#RRGGBB`

```ini
L=GEARS|#FF0000|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|OUTLINE|5|#000000|
```

### `TEXT`
Centered text string (up to 18 characters).
- `C1` = text color, `X1, Y1` = center position, `FONT_OR_FX` = `SANS` | `ITALIC` | `SERIF` | `MONO`, `SIZE` = `1` | `2` | `3`, `TEXT_OR_REF` = text

```ini
L=TEXT|#FFFFFF|#FFFFFF|#FFFF00|0|-50|0|0|0|0|0|2|0|SANS|2|SHIFT|Header
```

### `LINE`
Straight segment from `(X1, Y1)` to `(X2, Y2)` with thickness `THICK` (`1..12`).

```ini
L=LINE|#FF0000|#FFFFFF|#FFFF00|-60|40|60|40|0|0|0|4|0|SANS|2||Divider
```

### `CIRCLE`
Centered at `(X1, Y1)`. `X2` = Outer Diameter (`4..240`), `Y2` = Inner Diameter (`0` = solid filled circle; `> 0` and `<= X2 - 2` = hollow ring).

```ini
L=CIRCLE|#00FF00|#FFFFFF|#FFFF00|0|0|240|220|0|0|0|2|0|SANS|2||Ring
```

### `RECT`
Rectangle spanning corner `(X1, Y1)` to corner `(X2, Y2)`. `FILLED` = `0` (outline with `THICK` `1..12`) or `1` (solid fill).

```ini
L=RECT|#FFFFFF|#FFFFFF|#FFFF00|-46|-65|44|48|0|0|0|12|0|SANS|2||Frame
```

### `TRI`
Triangle with vertices `(X1, Y1)`, `(X2, Y2)`, `(X3, Y3)`. `FILLED` = `0` (outline with `THICK`) or `1` (solid fill).

```ini
L=TRI|#FFAA00|#FFFFFF|#FFFF00|0|-85|-22|-55|22|-55|0|3|1|SANS|2||Top Arrow
```

### `SPLINE`
Smooth curve from Start `(X1, Y1)` through Middle `(X3, Y3)` (with tangent angle `SLOPE` `-180..180°`) to End `(X2, Y2)`, thickness `THICK` (`1..12`).

```ini
L=SPLINE|#FFFFFF|#FFFFFF|#FFFF00|-70|30|70|30|0|-30|0|3|0|SANS|2||Wave
```

### `COLOR`
Movable full-screen solid color fill (`C1`). Behaves like `Background` but can be placed anywhere in the layer stack (especially useful with `MASK` layers).

```ini
L=COLOR|#1A1A1A|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|2|0|COLOR|2||Tint
```

### `IMAGE` (Static Image or Animated GIF)
- `X1, Y1` = center offset (`-120..120`)
- `X2, Y2` = X and Y scale percentage (`10..300`, `100` = original size)
- `FILLED` = `1` (lock uniform X/Y scaling) or `0` (independent)
- `FONT_OR_FX` = `IMG` (static image) or `GIF` (animated GIF — loops in Gearshift Layout, plays once in Startup)
- `TEXT_OR_REF` = bundled asset filename (e.g., `logo.gif`, `carbon.raw`) or an existing library ID (`img_1`..`img_8`, `g_1`..`g_8`)

```ini
L=IMAGE|#FFFFFF|#FFFFFF|#FFFF00|0|0|100|100|0|0|0|2|1|GIF|2|anim.gif|Intro
```

### `MASK`
Full-screen fixed-position black-and-white mask (`TEXT_OR_REF` = `m_1` through `m_8`, up to 8 masks per layout).
- **White pixels** reveal layers **above** the mask.
- **Black pixels** reveal layers **below** the mask.

```ini
L=MASK|#FFFFFF|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|2|0|MASK|2|m_1|Cutout
```

---

## 6. Packaging Layouts With Masks, Images, or Collections (`.zip`)

When a layout uses custom masks or media files — or when sharing an entire collection of layouts — pack them into a standard **`.zip`** archive and import via **Import** (single layout) or **Import Collection / Import All** in the web panel:

### Single Layout With Mask or Media (`.zip`)

```text
My_Masked_Layout.zip
├── My_Masked_Layout.cfg
├── m_1.bmp                  # Optional: 240×240 1-bit monochrome (black & white) BMP
└── anim.gif                 # Optional: max 240×240 px, max 128 KB animated GIF
```

### Multi-Layout Collection (`.zip`)

```text
Racing_Pack.zip
├── Layout_One/
│   ├── Layout_One.cfg       # Set COL=Racing Pack inside each .cfg
│   └── m_1.bmp
└── Layout_Two/
    ├── Layout_Two.cfg
    └── bg_texture.raw
```

> **Media Formatting Notes:**
> - **Mask files (`m_1.bmp`..`m_8.bmp`):** `240×240 px`, 1-bit monochrome (black & white) `.bmp`.
> - **Animated GIFs (`.gif`):** maximum `240×240 px`, maximum file size `128 KB`.
> - **Static Images (`.raw`):** The easiest way to generate a compatible static image file is to crop and import any PNG/JPG through the knob's web panel cropper, then click **Export** on the layout tile to obtain the ready-to-share `.zip` package.

---

## 7. Importing Into Your Geardis knob

1. Connect to your **Geardis knob** web panel (`http://shiftknob.local` or `http://192.168.4.1`).
2. Open the **Setup** tab and scroll to **Startup** or **Gearshift Layout**.
3. Click the **Import** tile inside **User Layouts** (for a single `.cfg` or `.zip`), or click **Import Collection** / **Import All** (for `.zip` collections).
4. Select your `.cfg` or `.zip` file — your new layout appears immediately in the gallery. Click it to preview, and click **Apply** to send it to the knob display.
