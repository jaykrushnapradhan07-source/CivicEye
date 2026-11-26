---
name: "Civic Eye"
description: "A trustworthy, modern civic-tech design system combining social discovery, interactive mapping, and transparent municipal workflow tracking across Citizen, Admin, and Independent Verifier portals."
---

## Overview

Civic Eye is a social civic engagement platform that empowers citizens to report local infrastructure and community issues, discover nearby reports, collaborate with neighbors, and verify real-world resolutions. The design system balances the approachable visual discovery of modern social feeds with the clarity, precision, and accountability of enterprise SaaS dashboards.

- **Brand Personality:** Trustworthy, transparent, modern, community-driven, accessible, and technologically advanced.
- **Target Audience:** Everyday citizens reporting neighborhood issues, municipal administrators triaging and dispatching repairs, and independent verifiers auditing completed work.
- **Design Style:** **Modern Civic-Tech SaaS** — crisp white elevated cards on a cool, airy alabaster-grey canvas, anchored by deep royal indigo authority, electric blue interactive clarity, and teal verification signals.

## Colors

The palette pairs a **Deep Royal Indigo** primary for primary actions and brand authority with **Electric Blue** and **Teal** accents for interactive discovery, mapping, and verification states. Typography uses **Dark Navy** (`#0B1C30`) for high-legibility hierarchy rather than harsh pure black.

- **Primary (Deep Royal Indigo):** Used for primary CTAs, active navigation states, and key brand moments.
- **Secondary (Electric Blue):** Used for interactive links, map pins, active filters, and community engagement actions.
- **Tertiary & Teal Accent:** Used for verification badges, resolved/audited states, and environmental/civic highlights.
- **Status Tokens:** Dedicated semantic colors for issue lifecycle stages (`Reported`, `In Review`, `In Progress`, `Resolved`, `Verified`)—always paired with an icon and text label, never color alone.

```yaml
colors:
  electric-blue: "#0066FF"
  teal-accent: "#0D9488"
  success: "#0F766E"
  on-success: "#FFFFFF"
  success-container: "#CCFBF1"
  on-success-container: "#115E59"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#92400E"
  info: "#1D4ED8"
  on-info: "#FFFFFF"
  info-container: "#DBEAFE"
  on-info-container: "#1E40AF"
  light:
    primary: "#160084"
    on-primary: "#FFFFFF"
    primary-container: "#2F2798"
    on-primary-container: "#E2DFFF"
    secondary: "#0050CC"
    on-secondary: "#FFFFFF"
    secondary-container: "#DBEAFE"
    on-secondary-container: "#002B75"
    tertiary: "#005049"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#CCFBF1"
    on-tertiary-container: "#003732"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8F9FF"
    on-background: "#0B1C30"
    surface: "#F8F9FF"
    surface-dim: "#E5EEFF"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#EFF4FF"
    surface-container: "#E5EEFF"
    surface-container-high: "#DCE9FF"
    surface-container-highest: "#D3E4FE"
    on-surface: "#0B1C30"
    surface-variant: "#E4E0F1"
    on-surface-variant: "#464553"
    outline: "#777584"
    outline-variant: "#C8C4D5"
    inverse-surface: "#213145"
    inverse-on-surface: "#EAF1FF"
    inverse-primary: "#C3C0FF"
    shadow: "#0B1C30"
    scrim: "#0B1C30"
  dark:
    primary: "#C3C0FF"
    on-primary: "#24188E"
    primary-container: "#2F2798"
    on-primary-container: "#E2DFFF"
    secondary: "#B3C5FF"
    on-secondary: "#002B75"
    secondary-container: "#003FA4"
    on-secondary-container: "#DAE1FF"
    tertiary: "#6BD8CB"
    on-tertiary: "#003732"
    tertiary-container: "#00433D"
    on-tertiary-container: "#B3FFF3"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#031427"
    on-background: "#D3E4FE"
    surface: "#031427"
    surface-dim: "#000F21"
    surface-bright: "#2A3A4F"
    surface-container-lowest: "#000F21"
    surface-container-low: "#0B1C30"
    surface-container: "#102034"
    surface-container-high: "#1B2B3F"
    surface-container-highest: "#26364A"
    on-surface: "#D3E4FE"
    surface-variant: "#464553"
    on-surface-variant: "#C8C4D5"
    outline: "#918F9E"
    outline-variant: "#464553"
    inverse-surface: "#D3E4FE"
    inverse-on-surface: "#213145"
    inverse-primary: "#5450BD"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Civic Eye pairs **Manrope** for display and section headings with **Inter** for UI controls, body copy, and data tables, and **JetBrains Mono** for complaint IDs, GPS coordinates, and audit timestamps. All numeric metrics, timestamps, and ticket IDs use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Manrope"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Civic Eye uses a **desktop-first responsive application shell** built on a 12-column fluid grid with an 8px base spacing scale (4px half-step for micro-alignments).

- **Desktop Shell (`>= 1024px`):** Fixed-width left navigation rail (`256px`), sticky top utility bar (`64px` height), central primary workspace, and a contextual right sidebar (`340px`–`380px`) where live maps, duplicate checks, or audit checklists add clarity.
- **Tablet & Mobile (`< 1024px`):** Left sidebar collapses into a slide-over drawer; contextual right sidebar stacks cleanly below the primary form or feed; action bars remain thumb-reachable.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface layering** (`surface` `#F8F9FF` canvas beneath `surface-container-lowest` `#FFFFFF` cards) paired with **subtle hairline borders** (`outline-variant`) and **soft ambient navy-tinted shadows** (`0 4px 20px -2px rgba(11, 28, 48, 0.06)`). Interactive cards lift subtly on hover without heavy drop shadows or glassmorphism blur.

## Shapes

Cards, modals, and media containers use generous, approachable rounding (`12px`–`16px`) that feels modern and consumer-friendly while preserving structured form alignment (`8px`–`12px` for inputs and buttons, `9999px` pill badges for status indicators and category chips).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, purposeful, and reassuring. Interactive states (buttons, category chips, map pin selection) respond within `120ms`, while drawers, modals, and step transitions decelerate smoothly over `220ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color properties.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Clear, civic-minded, reassuring, and action-oriented. Write like a helpful neighbor and a transparent public-service platform—never bureaucratic ("Complaint #4819 Logged in Queue") and never overly casual.
- **Capitalisation:** Sentence case for headings, form labels, navigation items, and button labels; uppercase only for compact `label-sm` metadata tags if needed.
- **Terminology:** Consistently use **Issue** (or **Report**), **Neighborhood**, **Verify**, **Resolved**, and **Tracking ID** (`CE-YYYY-NNNN`).
- **Button Labels:** Use specific verb-object phrases: `Submit Civic Report`, `Pin Exact Location`, `Upload Photo Evidence`, `Verify Resolution`.
- **Numbers & Dates:** Use `tabular-nums` for all IDs, upvote counts, distances (`0.3 mi away`), and timestamps (`Nov 24, 2026 · 8:14 AM`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
