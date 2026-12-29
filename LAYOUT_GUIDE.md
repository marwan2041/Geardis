# Geardis knob — Custom Layout Authoring Guide

**Applies to Latest Build:** `v0.0.8 (BETA)`  
**Product:** Geardis knob | **Official Repository:** https://github.com/marwan2041/Geardis

You can create and edit **Startup** and **Gearshift Layouts** directly on your computer using any plain-text editor (Notepad, VS Code, etc.) and import them into your **Geardis knob** via the **Import** button in the web panel (`Setup` tab).

> **Tip:** The fastest way to inspect a working file is to build a quick layout in the knob's web editor and click the **Export** button on its tile — you will receive a valid `.cfg` (or `.zip`) file ready to edit on your computer.

---

## 1. Quick-Start Templates (Copy & Paste)

Save either template below with a `.cfg` extension (UTF-8 plain text), then upload it via the **Import** tile in the **Startup** or **Gearshift Layout** section of the web panel.

### Template A — Startup Layout (`My_Startup.cfg`)

```ini
VER=3
NAME=My Custom Startup
COL=User Layouts
BG_MODE=COLOR
BG_COLOR=#000000
BG_MEDIA=
L=TEXT|#FFFFFF|#FFFFFF|#FFFF00|0|-16|0|0|0|0|0|2|0|SANS|3|MAKE|Title
L=TEXT|#FFFFFF|#FFFFFF|#FFFF00|0|16|0|0|0|0|0|2|0|SANS|2|model|Subtitle
```

### Template B — Gearshift Layout (`My_Gearshift.cfg`)

```ini
VER=3
NAME=My Custom Gear
COL=User Layouts
BG_MODE=COLOR
BG_COLOR=#000000
BG_MEDIA=
L=GEARS|#FF0000|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|NONE|5|#000000|
L=CIRCLE|#FF0000|#FFFFFF|#FFFF00|0|0|240|220|0|0|0|2|0|SANS|2||Outer Ring
```

---

## 2. Startup vs. Gearshift Layout — Twin Formats

**Startup** and **Gearshift Layout** files share the exact same `VER=3` twin format (`BG_*` background settings + `L=...` layers) and support the same shapes, text, solid colors, images, animated GIFs, masks, and collections. The only differences are:

| Aspect | Startup Layout | Gearshift Layout |
|---|---|---|
| **`GEARS` layer** | Not used (importing a Gearshift Layout into Startup prompts for automatic conversion, removing `GEARS` and incompatible layers) | Always present (importing a Startup into Gearshift Layout prompts for automatic conversion, adding all-white `GEARS` on top) |
| **Animated GIF playback** | Plays once during Startup duration | Loops continuously |
| **Transitions & Duration** | Stored globally in Startup settings (not inside layout `.cfg` files) | N/A |

---

## 3. Coordinate System & Layer Order

- **Canvas Coordinates:**
  - The center of the round display is **`(0, 0)`**.
  - **`X`** runs from **`-120`** (left edge) to **`+120`** (right edge).
  - **`Y`** runs from **`-120`** (top edge) to **`+120`** (bottom edge).
  - Because the display is circular (diameter `240`), points far from `(0, 0)` fall outside the visible circle (`X² + Y² > 120²`).
- **Layer Order (Top = Front):**
  - Layers (`L=...`) are listed in **top-to-bottom visual order**, just like most graphical editors.
  - The **first `L=` line** is drawn **in front of everything else** (topmost).
  - The **last `L=` line** sits directly above the fixed **Background** (`BG_MODE` / `BG_COLOR` / `BG_MEDIA`).

---

## 4. Header Fields Reference

| Key | Required | Description & Allowed Values |
|---|---|---|
| `VER` | Yes | Format version — always `3` for current builds. |
| `NAME` | Yes | Layout display name (`1–24` characters). Factory names (`Default Layout`, `Default Red/Green/Blue/White`, `Default Startup`) are reserved. |
| `COL` | No | Collection folder name (`1–24` characters). Defaults to `User Layouts`. |
| `BG_MODE` | Yes | Background mode: `COLOR`, `IMAGE`, or `GIF`. |
| `BG_COLOR` | Yes | Background hex color in `#RRGGBB` format (e.g., `#000000`). |
| `BG_MEDIA` | No | Background media filename when `BG_MODE` is `IMAGE` or `GIF` (leave empty for `COLOR`). |

---

## 5. Layer Line Format (`L=...`) & Clean Element Templates

Every layer is a single line with **17 pipe-separated (`|`) fields**:

```text
L=TYPE|C1|C2|C3|X1|Y1|X2|Y2|X3|Y3|SLOPE|THICK|FILLED|FONT_OR_FX|SIZE|TEXT_OR_REF|LABEL
```

### Copy-Paste Templates by Layer Type

Replace the uppercase placeholder names with your own values (fields containing `0`, `#FFFFFF`, `#FFFF00`, `SANS`, `2`, or `3` in a template are unused defaults for that layer type and can be left as shown):

| Layer Type | Clean Copy-Paste Format |
|---|---|
| **`GEARS`** | `L=GEARS\|COLOR_N\|COLOR_GEARS\|COLOR_R\|X\|Y\|0\|0\|0\|0\|0\|FX_SIZE\|0\|FX\|SIZE\|FX_COLOR\|LABEL` |
| **`TEXT`** | `L=TEXT\|COLOR\|#FFFFFF\|#FFFF00\|X\|Y\|0\|0\|0\|0\|0\|3\|0\|FONT\|SIZE\|TEXT\|LABEL` |
| **`LINE`** | `L=LINE\|COLOR\|#FFFFFF\|#FFFF00\|X1\|Y1\|X2\|Y2\|0\|0\|0\|THICK\|0\|SANS\|2\|\|LABEL` |
| **`CIRCLE`** | `L=CIRCLE\|COLOR\|#FFFFFF\|#FFFF00\|X\|Y\|OUTER_D\|INNER_D\|0\|0\|0\|3\|0\|SANS\|2\|\|LABEL` |
| **`RECT`** | `L=RECT\|COLOR\|#FFFFFF\|#FFFF00\|X1\|Y1\|X2\|Y2\|0\|0\|0\|THICK\|FILLED\|SANS\|2\|\|LABEL` |
| **`TRI`** | `L=TRI\|COLOR\|#FFFFFF\|#FFFF00\|X1\|Y1\|X2\|Y2\|X3\|Y3\|0\|THICK\|FILLED\|SANS\|2\|\|LABEL` |
| **`SPLINE`** | `L=SPLINE\|COLOR\|#FFFFFF\|#FFFF00\|X1\|Y1\|X2\|Y2\|MID_X\|MID_Y\|SLOPE\|THICK\|0\|SANS\|2\|\|LABEL` |
| **`COLOR`** | `L=COLOR\|COLOR\|#FFFFFF\|#FFFF00\|0\|0\|0\|0\|0\|0\|0\|3\|0\|COLOR\|2\|\|LABEL` |
| **`IMAGE`** | `L=IMAGE\|#FFFFFF\|#FFFFFF\|#FFFF00\|X\|Y\|SCALE_X\|SCALE_Y\|0\|0\|0\|3\|LOCK\|IMG_OR_GIF\|2\|MEDIA_REF\|LABEL` |
| **`MASK`** | `L=MASK\|#FFFFFF\|#FFFFFF\|#FFFF00\|0\|0\|0\|0\|0\|0\|0\|3\|0\|MASK\|2\|MASK_ID\|LABEL` |

### General Field Ranges

| # | Field | Allowed Values |
|---|---|---|
| 1 | `TYPE` | `GEARS`, `TEXT`, `LINE`, `CIRCLE`, `RECT`, `TRI`, `SPLINE`, `COLOR`, `IMAGE`, `MASK` |
| 2–4 | `C1`, `C2`, `C3` | Hex colors `#RRGGBB` (`GEARS` uses all three: `N`, forward gears, `R`; other shapes use `C1`) |
| 5–6 | `X1`, `Y1` | `-120` to `120` |
| 7–8 | `X2`, `Y2` | `-120..120` (points), `4..240` & `0..X2-2` (`CIRCLE` diameters), or `10..300` (`IMAGE` scale %) |
| 9–10 | `X3`, `Y3` | `-120` to `120` (`TRI` 3rd vertex / `SPLINE` middle point) |
| 11 | `SLOPE` | `-180` to `180` degrees (`SPLINE` middle-point tilt) |
| 12 | `THICK` | `1..12` px (`GEARS` effect size: `1..8` px) |
| 13 | `FILLED` | `0` = Outline, `1` = Filled (`RECT`/`TRI`); for `IMAGE`: `1` = Uniform Scale Lock, `0` = Independent |
| 14 | `FONT_OR_FX` | `TEXT`: `SANS`\|`ITALIC`\|`SERIF`\|`MONO`; `GEARS`: `NONE`\|`OUTLINE`\|`SHADOW`\|`GLOW`; `IMAGE`: `IMG`\|`GIF`; `COLOR`: `COLOR`; `MASK`: `MASK` |
| 15 | `SIZE` | `TEXT`: `1` (Small), `2` (Medium), `3` (Large); `GEARS`: `1` (XS) to `5` (XL) |
| 16 | `TEXT_OR_REF` | `TEXT` string (max 18 chars, no `\|`), `GEARS` effect color `#RRGGBB`, `IMAGE` filename/ID, or `MASK` ID (`m_1`..`m_8`) |
| 17 | `LABEL` | Optional custom label shown in brackets in the editor (max 12 chars, no `\|`) |

---

## 6. Default Layer Examples (Web Editor Defaults)

Each example below uses the **exact default values** created when clicking **`+ Add Layer`** (or **New Blank** for `GEARS`) in the built-in web editor:

### `GEARS` (Gearshift Layouts Only)
`COLOR_N` = Neutral (`N`), `COLOR_GEARS` = Forward gears (`1–5`/`1–6`), `COLOR_R` = Reverse (`R`), `SIZE` = `1..5`, `FX` = `NONE` | `OUTLINE` | `SHADOW` | `GLOW`, `FX_SIZE` = `1..8`, `FX_COLOR` = `#RRGGBB`.

```ini
L=GEARS|#FFFFFF|#FFFFFF|#FFFFFF|0|0|0|0|0|0|0|3|0|NONE|5|#000000|
```

### `TEXT`
Centered text string (up to 18 characters). `FONT` = `SANS` | `ITALIC` | `SERIF` | `MONO`, `SIZE` = `1` | `2` | `3`.

```ini
L=TEXT|#FFFFFF|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|SANS|2|TEXT 1|
```

### `LINE`
Straight segment from `(X1, Y1)` to `(X2, Y2)` with thickness `THICK` (`1..12`).

```ini
L=LINE|#FFFFFF|#FFFFFF|#FFFF00|-60|0|60|0|0|0|0|3|0|SANS|2||
```

### `CIRCLE`
Centered at `(X, Y)`. `OUTER_D` (`4..240`), `INNER_D` (`0` = filled circle; `> 0` and `<= OUTER_D - 2` = hollow ring).

```ini
L=CIRCLE|#FFFFFF|#FFFFFF|#FFFF00|0|0|140|120|0|0|0|3|0|SANS|2||
```

### `RECT`
Rectangle spanning `(X1, Y1)` to `(X2, Y2)`. `FILLED` = `0` (outline) or `1` (filled).

```ini
L=RECT|#FFFFFF|#FFFFFF|#FFFF00|-50|-30|50|30|0|0|0|3|0|SANS|2||
```

### `TRI`
Triangle with vertices `(X1, Y1)`, `(X2, Y2)`, `(X3, Y3)`. `FILLED` = `0` (outline) or `1` (filled).

```ini
L=TRI|#FFFFFF|#FFFFFF|#FFFF00|0|-60|-55|45|55|45|0|3|0|SANS|2||
```

### `SPLINE`
Smooth curve from Start `(X1, Y1)` through Middle `(MID_X, MID_Y)` (angle `SLOPE` `-180..180°`) to End `(X2, Y2)`.

```ini
L=SPLINE|#FFFFFF|#FFFFFF|#FFFF00|-70|30|70|30|0|-30|0|3|0|SANS|2||
```

### `COLOR`
Movable full-screen solid color fill (`COLOR`). Behaves like `Background` but can be positioned anywhere in the layer stack (especially useful with `MASK` layers).

```ini
L=COLOR|#FFFFFF|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|COLOR|2||
```

### `IMAGE` (Static Image or Animated GIF)
Centered at `(X, Y)` with `SCALE_X` / `SCALE_Y` (`10..300%`), `LOCK` (`1` = uniform, `0` = independent), `IMG_OR_GIF` = `IMG` | `GIF`, `MEDIA_REF` = bundled asset filename (e.g., `anim.gif`) or existing library ID (`img_1`..`img_8`, `g_1`..`g_8`).

```ini
L=IMAGE|#FFFFFF|#FFFFFF|#FFFF00|0|0|100|100|0|0|0|3|1|IMG|2||
```

### `MASK`
Full-screen fixed-position black-and-white mask (`MASK_ID` = `m_1`..`m_8`, up to 8 masks per layout). **White** reveals layers **above** the mask; **Black** reveals layers **below** the mask.

```ini
L=MASK|#FFFFFF|#FFFFFF|#FFFF00|0|0|0|0|0|0|0|3|0|MASK|2|m_1|
```

---

## 7. Packaging Layouts With Masks, Images, or Collections (`.zip`)

When a layout uses custom masks or media files — or when sharing an entire collection — pack them into a standard **`.zip`** archive and import via **Import** (single layout) or **Import Collection / Import All** in the web panel:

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

> **Media Notes:**
> - **Mask files (`m_1.bmp`..`m_8.bmp`):** `240×240 px`, 1-bit monochrome (black & white) `.bmp`.
> - **Animated GIFs (`.gif`):** maximum `240×240 px`, maximum `128 KB`.
> - **Static Images (`.raw`):** The easiest way to produce a compatible static image file is to crop and import any PNG/JPG through the knob's web panel cropper, then click **Export** on the layout tile to get a ready-to-share `.zip` package.

---

## 8. Importing Into Your Geardis knob

1. Connect to your **Geardis knob** web panel (`http://geardis.local` or `http://192.168.4.1`).
2. Open the **Setup** tab and scroll to **Startup** or **Gearshift Layout**.
3. Click the **Import** tile inside **User Layouts** (for a single `.cfg` or `.zip`), or click **Import Collection** / **Import All** (for `.zip` collections).
4. Select your `.cfg` or `.zip` file — your new layout appears immediately in the gallery. Click it to preview, and click **Apply** to send it to the knob display.
