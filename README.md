# Fourth Perspective — Brand Identity & Guidelines

Complete brand strategy, visual identity system, verbal identity, digital design tokens, mockups, and institutional brand guidelines for **Fourth Perspective** — an independent, graduate-led legal community and legal knowledge platform originating from the **4th Batch, Department of Law, Bangladesh Army International University of Science and Technology (BAIUST)**, Cumilla, Bangladesh.

> **Important Organizational Notice:** Fourth Perspective is an independent professional network and legal knowledge community. It is **not** a law firm, legal consultancy, advocates' partnership, Bar Association, or official organ of the Bangladesh Bar Council or BAIUST.

---

## Repository Structure

```text
FOURTH-PERSPECTIVE/
├── 01-BRAND-STRATEGY/          # Brand Strategy Document (Deliverable A)
├── 02-LOGO/
│   ├── ORIGINAL-AUTHORITATIVE/ # Untouched original supplied SVG, PNG & JPG files
│   ├── PRIMARY/                # Primary full lockup transparent PNG (#292929)
│   ├── MONOGRAM/               # Transparent monogram PNG + favicons (32–512 px)
│   ├── WORDMARK/               # Pure vector SVG & transparent PNG (#292929)
│   ├── MONOCHROME/             # Pure #000000 variants for single-colour print
│   ├── REVERSED/               # #FFFFFF & #F7F5F0 variants for dark surfaces
│   ├── diagram-logo-anatomy.png
│   └── diagram-logo-misuse.png
├── 03-COLOURS/                 # Official colour palette (JSON + CSS custom properties)
├── 04-TYPOGRAPHY/              # Bilingual English & Bengali typography specification (CSS)
├── 05-STATIONERY/              # Business card, A4 letterhead, folder, envelope & cover mockups
├── 06-DIGITAL-ASSETS/          # HTML email signature & preview mockup
├── 07-SOCIAL-MEDIA/            # LinkedIn/Facebook covers & 1:1 feed post mockups
├── 08-DOCUMENT-TEMPLATES/      # Document template workspace
├── 09-WEBSITE/                 # Website design tokens + Homepage, Profile & Article mockups
└── 10-BRAND-GUIDELINES/        # Complete Brand Book (PDF + DOCX) & standalone guides (C, D, E)
```

---

## Key Deliverables

- **Brand Guidelines (Brand Book — PDF, 24 pp.):** [`10-BRAND-GUIDELINES/Fourth-Perspective-Brand-Guidelines.pdf`](10-BRAND-GUIDELINES/Fourth-Perspective-Brand-Guidelines.pdf)
- **Brand Guidelines (Editable DOCX):** [`10-BRAND-GUIDELINES/Fourth-Perspective-Brand-Guidelines.docx`](10-BRAND-GUIDELINES/Fourth-Perspective-Brand-Guidelines.docx)
- **Brand Strategy Document:** [`01-BRAND-STRATEGY/Fourth-Perspective-Brand-Strategy.md`](01-BRAND-STRATEGY/Fourth-Perspective-Brand-Strategy.md)
- **Application Guide:** [`10-BRAND-GUIDELINES/Fourth-Perspective-Application-Guide.md`](10-BRAND-GUIDELINES/Fourth-Perspective-Application-Guide.md)
- **Voice & Communication Guide:** [`10-BRAND-GUIDELINES/Fourth-Perspective-Voice-and-Communication-Guide.md`](10-BRAND-GUIDELINES/Fourth-Perspective-Voice-and-Communication-Guide.md)
- **Asset Handover Guide & Audit:** [`10-BRAND-GUIDELINES/Fourth-Perspective-Asset-Handover-Guide.md`](10-BRAND-GUIDELINES/Fourth-Perspective-Asset-Handover-Guide.md)

---

## Core Visual System

| Token | Name | HEX | RGB | CMYK | Role |
|---|---|---|---|---|---|
| `--fp-charcoal` | **Fourth Charcoal** | `#292929` | `41, 41, 41` | `0, 0, 0, 84` | Official logo ink & primary body copy |
| `--fp-navy` | **Chamber Navy** | `#111E2E` | `17, 30, 46` | `63, 35, 0, 82` | Dark covers, folders, headers & footers |
| `--fp-parchment` | **Parchment Off-White** | `#F7F5F0` | `247, 245, 240` | `0, 1, 3, 3` | Stationery & editorial backgrounds |
| `--fp-sienna` | **Terracotta Sienna** | `#B85D30` | `184, 93, 48` | `0, 49, 74, 28` | Restrained accent (≤ 5% layout area) |

- **Typography (SIL Open Font License 1.1):** `Source Serif 4` (editorial/display), `Inter` (UI/body), `Noto Serif Bengali` & `Noto Sans Bengali` (Bengali support), `JetBrains Mono` (references/tokens).

---

## Logo Integrity & Governance

1. **Preserve Original Artwork:** Never stretch, rotate, recolour with gradients, or alter the supplied letterforms or two-stroke geometric monogram.
2. **Audit Note:** `Wordmark.svg` is pure vector (`18` `<path>` elements), whereas `Icon_Favicon.svg` and the symbol inside `Full-Logo.svg` contain embedded `5000×5000 px` raster PNGs. Use the clean transparent PNG exports in `02-LOGO/` for production, and consult [`Fourth-Perspective-Asset-Handover-Guide.md`](10-BRAND-GUIDELINES/Fourth-Perspective-Asset-Handover-Guide.md) for vector-tracing guidance.
3. **Bangladesh Bar Council Compliance:** Member profiles and communications must accurately distinguish `Enrolled Advocate`, `Pupillage Trainee`, `Bar Council Candidate`, and `Law Graduate`, and must not solicit legal employment in violation of the *Bangladesh Bar Council Canons of Professional Conduct and Etiquette*.
