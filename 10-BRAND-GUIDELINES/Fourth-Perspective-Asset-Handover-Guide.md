# Fourth Perspective — Brand Asset Handover Guide (Deliverable E)

**Purpose:** Technical inventory, file-format specification, audit findings, and production handover documentation for designers, web developers, and print vendors.

---

## 1. Stage 1 Asset Audit Summary (Authoritative Findings)

An inspection of the original files supplied in `DesignByAsfak/` and the three uploaded raster images revealed the following critical technical facts:

| Original File | Actual Technical Construction | Colour & Background | Production Assessment & Action Taken |
|---|---|---|---|
| `Wordmark.svg` (16.7 KB) | **Pure Vector** (18 `<path>` glyph outlines, no `<text>`, no raster). ViewBox `0 0 1500 1500` (exported at `2000×2000`). | `#292929` on transparent background. | **Production-ready.** Preserved intact; also copied as `fp-wordmark-charcoal.svg` with `#FFFFFF` / `#F7F5F0` fill-only reversed variants. |
| `Icon_Favicon.svg` (436 KB) | **Raster-in-SVG (NOT Vector).** Contains zero `<path>` elements; embeds two `5000×5000` PNGs (`L` mask + `RGB`) via `<feColorMatrix>` and `<mask>`. | `#292929` on transparent background (via SVG mask). | **Caution for large-format print/CAD.** Suitable up to `5000 px` raster print, but not a true vector. Extracted clean `5000 px` alpha mask to generate artifact-free `2000 px` PNGs and `32/64/180/512 px` favicons. |
| `Full-Logo.svg` (453 KB) | **Hybrid Vector + Raster.** Wordmark is 20 `<path>` elements; monogram symbol is two embedded `5000×5000` PNGs; includes solid `#FFFFFF` background `<rect>`. | `#292929` on `#FFFFFF` opaque background. | **Cannot be placed directly on coloured/navy backgrounds.** Use `02-LOGO/PRIMARY/fp-full-logo-charcoal.png` or `02-LOGO/REVERSED/fp-full-logo-offwhite.png` (transparent RGBA). |
| `Full-Logo-Original.jpg` (`2000×2000`) | Opaque RGB JPEG (`#FFFFFF` background) with minor JPEG compression artifacts. Content bbox `1455×1449 px` (`W:H = 1.004`). | `#292929` on `#FFFFFF`. | **Deprecated for dark/coloured backgrounds.** Replaced by clean transparent RGBA PNGs rendered from `Full-Logo.svg` (`W:H = 1.003`) into `02-LOGO/PRIMARY/` and `02-LOGO/REVERSED/`. |
| `Wordmark-Original.png` (`2000×2000`) | Transparent RGBA raster. Content bbox `1569×492 px` (`W:H = 3.196`), off-centre in original canvas. | `#292929`. | Cleanly centred and tight-cropped with `40 px` padding into `02-LOGO/WORDMARK/`. |
| `Monogram-Original.png` (`2000×2000`) | Transparent RGBA raster (`3,432,255` transparent px). Content bbox `1327×1713 px` (`W:H = 0.774`). | `#292929` with anti-aliasing. | Cleanly tight-cropped from the `5000×5000` mask in `Icon_Favicon.svg` into `02-LOGO/MONOGRAM/` and `32–512 px` favicons. |

**Recommended Next Step (Designer Action):** Because `Icon_Favicon.svg` and the symbol inside `Full-Logo.svg` contain embedded 5000 px PNGs rather than true Bézier paths, a graphic designer should trace the two 45-degree chamfered geometric strokes in Adobe Illustrator / Figma into pure SVG `<path>`s without altering their proportions (`W:H = 1.004`) to achieve infinite vector scalability.

---

## 2. Folder Structure & Naming Convention

```text
FOURTH-PERSPECTIVE/
├── 01-BRAND-STRATEGY/          # Brand Strategy Document (Deliverable A)
├── 02-LOGO/
│   ├── ORIGINAL-AUTHORITATIVE/ # Untouched original files (never overwrite)
│   ├── PRIMARY/                # Full lockup transparent PNG (#292929)
│   ├── MONOGRAM/               # Clean transparent PNG + favicons (32–512 px)
│   ├── WORDMARK/               # Pure vector SVG + transparent PNG (#292929)
│   ├── MONOCHROME/             # Pure #000000 black variants
│   └── REVERSED/               # #FFFFFF & #F7F5F0 variants for dark navy/charcoal
├── 03-COLOURS/                 # color-palette.json & color-tokens.css
├── 04-TYPOGRAPHY/              # typography-spec.css (EN + BN Google Fonts)
├── 05-STATIONERY/              # Print mockups (Business Card, Letterhead, Folder, Envelope)
├── 06-DIGITAL-ASSETS/          # Email signature HTML + preview PNG
├── 07-SOCIAL-MEDIA/            # Social covers & 1:1 post templates
├── 08-DOCUMENT-TEMPLATES/      # Reusable templates
├── 09-WEBSITE/                 # design-tokens.css + Homepage, Directory, Article mockups
└── 10-BRAND-GUIDELINES/        # Brand Book (PDF + DOCX) & Guides (C, D, E)
```

---

## 3. Print & Digital Production Checklist

- **Print Colour Mode:** Convert `#111E2E` (`CMYK 63/35/0/82`), `#292929` (`CMYK 0/0/0/84`), and `#B85D30` (`CMYK 0/49/74/28`) via ICC profile (FOGRA39 / ISO Coated v2 or Uncoated equivalent depending on paper stock). Always request a physical press proof before bulk runs.
- **Web Optimisation:** Serve `fp-wordmark-charcoal.svg` (or `fp-wordmark-offwhite.svg`) inline or via `<img>` in the navbar; serve `fp-favicon-32x32.png` and `fp-favicon-180x180.png` (Apple Touch Icon) in `<head>`.
- **Font Licensing:** All specified fonts (`Source Serif 4`, `Inter`, `Noto Sans Bengali`, `Noto Serif Bengali`, `JetBrains Mono`) are licensed under the **SIL Open Font License (OFL) 1.1**—free for commercial, institutional, web, and print embedding without per-seat fees.
