# GEM Brand Guidelines
## GlobalEdgeMarkets — Official Brand System

**Version:** 2023
**Website:** globaledgemarkets.com

---

## Color System

### Primary Colors

| Name | HEX | RGB | CMYK | Usage |
|---|---|---|---|---|
| GEM Teal | `#05CFAB` | 5 / 207 / 171 | 100 / 0 / 51 / 0 | Primary accent · CTAs · strong indicators · optimized tier |
| GEM Navy | `#2C365B` | 44 / 54 / 91 | 93 / 80 / 35 / 30 | Card/panel backgrounds · secondary UI |

### Secondary Colors

| Name | HEX | RGB | CMYK | Usage |
|---|---|---|---|---|
| GEM Deep Navy | `#172864` | 23 / 40 / 100 | 100 / 91 / 33 / 20 | Page backgrounds · dark surfaces |
| GEM Purple | `#2D1594` | 45 / 21 / 148 | 100 / 97 / 1 / 0 | Tertiary data · at-risk states · alert indicators |

### Tint Scale (both primary colors support 20/40/60/80/100% tints)

| Teal Tints | HEX |
|---|---|
| Teal 100% | `#05CFAB` |
| Teal 80% | `#04A98A` |
| Teal 60% | `#03876E` |
| Teal 40% | `#026F5A` |
| Teal 20% | `#013828` |

| Navy Tints | HEX |
|---|---|
| Navy 100% | `#2C365B` |
| Navy 80% | (desaturated lighter) |
| Navy 60% | (desaturated mid) |
| Navy 40% | (desaturated light) |
| Navy 20% | (near white) |

---

## Typography

### Primary Font — League Spartan Bold
- **Use:** All headings, subheadings, KPI numbers, panel titles, CTA text
- **Available:** Google Fonts (`font-family: 'League Spartan', sans-serif; font-weight: 700`)
- **Accent:** Headings and subheadings can use `#05CFAB` teal as color
- **Hierarchy:**
  - H1: League Spartan Bold 60pt
  - H2: League Spartan Bold 40pt
  - H3: League Spartan Bold 25pt

### Secondary Font — Didact Gothic
- **Use:** All body text, data labels, table content, captions, sub-labels
- **Available:** Google Fonts (`font-family: 'Didact Gothic', sans-serif; font-weight: 400`)
- **Size:** 18pt / 16px base

---

## Text Colors (ONLY these three are permitted)

| Color | HEX | Use |
|---|---|---|
| White | `#FFFFFF` | Primary text on dark backgrounds |
| Dark Blue | `#172864` | Text on light backgrounds |
| GEM Teal | `#05CFAB` | Accent text, headings, highlights |

**No other text colors are permitted.**

---

## Logo Usage

### Logo Variants
- **Light version** (on dark backgrounds): White "GE" + teal "M"
- **Dark version** (on light backgrounds): Dark navy "GE" + teal "M"

### Rules
- Do NOT stretch, rotate, or separate the logo
- Always surround with clear space
- Minimum digital size: 120px wide (favicon ICO: 16px)
- Minimum print size: 34mm wide

---

## CTA (Call-to-Action) Buttons

- **Background:** `#05CFAB` GEM Teal
- **Text:** White, League Spartan Bold
- **Shape:** Rounded corners (8px border-radius)
- **Rule:** ALL CTAs must follow this — no exceptions

---

## Highlight Element

The teal box (`#05CFAB`) can be used as a highlight/underline element beneath key words in headlines. Aspect ratio must be locked.

---

## Imagery Guidelines

- Use **high definition** photos only
- GEM logo placed in **upper right corner** when needed
- Use up to **60% blue, white, or green overlay** on images
- Do NOT place text on complex/busy backgrounds
- Place text only on solid-color areas of backgrounds

---

## Brand Voice

- **Tone:** Professional yet personable
- **Goal:** Appeal to a large demographic — demonstrate expertise without being excessively "corporate" or "lazy"
- **Application:** Consistent across PPC ads, social media, documents, and all communications

---

## GEM IQ Platform — Brand Application

### Dashboard Color Tokens (for Lovable/React CSS variables)

```css
:root {
  --gem-teal:        #05CFAB;   /* Primary accent, CTAs, optimized tier */
  --gem-teal-80:     #04A98A;   /* Hover states, secondary teal */
  --gem-teal-60:     #03876E;   /* Tertiary teal */
  --gem-teal-40:     #026F5A;   /* Subtle teal */
  --gem-teal-20:     #013828;   /* Darkest teal */
  --gem-navy:        #2C365B;   /* Card/panel backgrounds */
  --gem-navy-deep:   #172864;   /* Page background */
  --gem-purple:      #2D1594;   /* At-risk/critical states */
  --gem-purple-60:   #5B47BF;   /* Softer purple */
  --gem-white:       #FFFFFF;   /* Primary text */
  --gem-white-70:    rgba(255,255,255,0.7);  /* Secondary text */
  --gem-white-50:    rgba(255,255,255,0.5);  /* Muted text */
  --gem-white-20:    rgba(255,255,255,0.2);  /* Dividers */
}
```

### Tier Color Assignments

| Tier | Color | HEX |
|---|---|---|
| optimized | GEM Teal | `#05CFAB` |
| developing | GEM Teal 80% | `#04A98A` |
| at_risk | GEM Purple | `#2D1594` |

### Heatmap Scale (Dimension Weakness)

| Score Range | Label | Color |
|---|---|---|
| > 14 | Strong | `#05CFAB` |
| 8–14 | Developing | `#04A98A` at 60% |
| < 8 | Critical — Service Opportunity | `#2D1594` |
| No data | — | `#2C365B` |

### Assessment Brand Colors (for multi-series charts)

| Assessment | Color |
|---|---|
| ReadinessIQ | `#05CFAB` |
| TariffIQ | `#04A98A` |
| UXReadiness | `#03876E` |
| LogisticsIQ | `#172864` |
| HealthTechIQ | `#2D1594` |
| VentureIQ | `#5B47BF` |
| CommerceIQ | `#2C365B` |
| TechServicesIQ | `#013828` |
| **Total / Summary** | `#05CFAB` (3px bold) |

---

*GEM Brand Guidelines 2023 · GlobalEdgeMarkets · globaledgemarkets.com*
