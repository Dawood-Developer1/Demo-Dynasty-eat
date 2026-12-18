---
name: "Dynasty Charcoal & Champagne"
description: "An editorial, dark-mode luxury dining design system pairing deep charcoal surfaces with warm champagne-gold accents and high-contrast serif typography."
---

## Overview

Dynasty Charcoal & Champagne embodies the warmth and prestige of an upscale Pakistani & Continental family dining room. Built around deep obsidian-charcoal grounds, warm champagne-gold accents, and cream-white editorial typography, it rejects noisy food-delivery templates in favor of cinematic food photography, generous breathing room, and tactile, understated micro-interactions.

The design style blends **Editorial Minimalism** with **Tonal Layering** — using subtle surface elevation steps and hairline champagne borders instead of heavy drop shadows or glowing gradients.

## Colors

The palette is anchored in deep warm charcoal (`#16130E`) rather than pure `#000000` to prevent light-text halation, elevated through warm espresso-charcoal container tiers (`#1E1B16`, `#221F1A`, `#2D2924`) and paired with a luminous champagne-gold primary (`#E8C177` / `#C8A45D`) and cream-ivory text (`#E9E1D9`).

- **Primary (`#E8C177` / `#C8A45D`):** Reserved for primary CTAs, active category indicators, price highlights, and key brand moments.
- **Surfaces (`#16130E` → `#2D2924`):** Stepped tonal dark surfaces create depth without drop shadows.
- **On-Surface (`#E9E1D9` / `#D1C5B4`):** Warm cream-ivory for primary copy and muted sand for secondary metadata.

```yaml
colors:
  accent: "#C8A45D"
  success: "#6EE7B7"
  warning: "#FCD34D"
  light:
    primary: "#775A1A"
    on-primary: "#FFFFFF"
    primary-container: "#C8A45D"
    on-primary-container: "#261900"
    secondary: "#6C5C3F"
    on-secondary: "#FFFFFF"
    secondary-container: "#F6E0BB"
    on-secondary-container: "#3B2F15"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FFF8F2"
    on-background: "#1E1B16"
    surface: "#FFF8F2"
    surface-container-low: "#FBF2E9"
    surface-container: "#F5EDE4"
    surface-container-high: "#EFE7DE"
    on-surface: "#1E1B16"
    on-surface-variant: "#4D4639"
    outline: "#7F7667"
    outline-variant: "#D1C5B4"
  dark:
    primary: "#E8C177"
    on-primary: "#402D00"
    primary-container: "#C8A45D"
    on-primary-container: "#261900"
    secondary: "#D9C4A0"
    on-secondary: "#3B2F15"
    secondary-container: "#55472C"
    on-secondary-container: "#F6E0BB"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#16130E"
    on-background: "#E9E1D9"
    surface: "#16130E"
    surface-container-lowest: "#110E09"
    surface-container-low: "#1E1B16"
    surface-container: "#221F1A"
    surface-container-high: "#2D2924"
    surface-container-highest: "#38342E"
    on-surface: "#E9E1D9"
    on-surface-variant: "#D1C5B4"
    outline: "#9A8F80"
    outline-variant: "#4D4639"
```

## Typography

A high-contrast editorial pairing: **Playfair Display** brings timeless culinary authority to display titles and dish headings, while **Raleway** delivers crisp geometric legibility for descriptions, navigation, and controls. **Spline Sans Mono** handles tabular PKR pricing, order codes, and preparation times.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 62px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "Playfair Display"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.8px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

A **12-column Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) on desktop with generous `24px`–`32px` gutters, collapsing to a clean single-column or 2-column fluid grid on mobile (`16px`–`20px` page margins). Sections breathe with `48px`–`72px` vertical rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is expressed through **tonal surface stepping** (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) paired with subtle `1px` hairline borders (`outline-variant` at low opacity). Heavy drop shadows and neon glows are strictly avoided.

## Shapes

Refined, architectural corners: crisp `4px`–`8px` radii on buttons, inputs, and dish cards, with `9999px` pill radii reserved exclusively for category filter chips and status indicators.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is restrained, tactile, and GPU-composited (`transform`, `opacity`, and color only). Interactive states respond within `150ms`, while drawers and modals decelerate smoothly over `250ms`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Warm, hospitable, proud of craft, and unpretentious. No hype buzzwords ("elevate", "reimagine", "mouth-watering").
- **Capitalisation:** Title Case for dish names and section headings; Sentence case for descriptions and helper text.
- **Currency & Units:** Always formatted as `Rs 1,450` with `tabular-nums`.
- **Demonstration Transparency:** Every unverified editorial element and the checkout flow carry a clear, understated "Demo" / "Demonstration" indicator.

## Components

The design system originally referenced individual component sticker sheets in
`components/`, but those files are not included in this project package. The
screens contain their component markup inline.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
