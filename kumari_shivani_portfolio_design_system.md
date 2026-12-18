---
name: "Shivani Analytics — Dark Navy Portfolio System"
description: "A dark-navy, technical-editorial design system for a Data Analyst portfolio with subtle blue and purple accents, crisp geometric typography, and high-contrast data clarity."
---

## Overview

Shivani Analytics is a modern, minimal, dark-mode-first portfolio design system built for a data analyst and aspiring data scientist. It pairs a deep navy canvas (`#0D1322`) with cool blue (`#4D8EFF`) and violet (`#6001D1`) accents, engineered to present analytical projects, KPI outcomes, internships, and technical skills to recruiters with effortless scannability and quiet authority.

The aesthetic blends **Minimalism** and **Corporate / Modern** precision: generous negative space, crisp 1px structural borders, subtle radial ambient lighting behind hero focal points, and zero visual clutter.

## Colors

The palette is dark-navy first. Deep slate-navy surfaces prevent pure-black halation while giving blue and purple accent gradients room to breathe.

- **Primary (`#ADC6FF` / container `#4D8EFF`):** Cool cobalt-blue for primary actions, active navigation states, and key analytical highlights.
- **Secondary (`#D2BBFF` / container `#6001D1`):** Electric violet used sparingly for subtle gradient pairings, featured project rings, and secondary accent badges.
- **Surfaces:** Step outward from `#080E1D` (deepest canvas) and `#0D1322` (base surface) to `#151B2B`, `#191F2F`, and `#242A3A` for elevated cards and interactive containers.
- **Status:** Semantic emerald (`#34D399` on `#064E3B`) is reserved strictly for the "Open to Opportunities" availability indicator.

```yaml
colors:
  availability-bg: "#064E3B"
  availability-text: "#6EE7B7"
  light:
    primary: "#0058BE"
    on-primary: "#FFFFFF"
    primary-container: "#2170E4"
    on-primary-container: "#FEFCFF"
    secondary: "#712AE2"
    on-secondary: "#FFFFFF"
    secondary-container: "#8A4CFC"
    on-secondary-container: "#FFFBFF"
    surface: "#FAF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F3FF"
    surface-container: "#EAEDFF"
    surface-container-high: "#E2E7FD"
    on-surface: "#151B2B"
    on-surface-variant: "#424754"
    outline: "#727785"
    outline-variant: "#C2C6D6"
  dark:
    primary: "#ADC6FF"
    on-primary: "#002E6A"
    primary-container: "#4D8EFF"
    on-primary-container: "#001C46"
    secondary: "#D2BBFF"
    on-secondary: "#3F008E"
    secondary-container: "#6001D1"
    on-secondary-container: "#EADDFF"
    surface: "#0D1322"
    surface-dim: "#080E1D"
    surface-bright: "#33394A"
    surface-container-lowest: "#080E1D"
    surface-container-low: "#151B2B"
    surface-container: "#191F2F"
    surface-container-high: "#242A3A"
    surface-container-highest: "#2F3445"
    on-surface: "#DDE2F8"
    on-surface-variant: "#C2C6D6"
    outline: "#8C909F"
    outline-variant: "#424754"
```

## Typography

A disciplined three-family pairing: **Red Hat Text** for geometric, authoritative headlines; **Instrument Sans** for clean, high-legibility body copy; and **Red Hat Mono** for dates, metrics, and technical tags. Every display/headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 60px
    letterSpacing: -1.0px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Red Hat Text"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Red Hat Text"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

A responsive **12-column Fixed-Max-Width Grid** (`max-w-7xl` / `1240px`) on desktop collapsing cleanly to 1–2 columns on tablet and single-column stacked sections on mobile. Built on an 8px spacing scale with a 4px micro-step.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
```

## Elevation & Depth

Hierarchy is established primarily through **tonal surface layering** (`#0D1322` → `#151B2B` → `#191F2F` → `#242A3A`) paired with subtle `1px` ghost borders (`outline-variant` at low opacity). Sticky navigation uses a clean translucent dark-navy backdrop (`backdrop-blur-md`) so scrolling content passes smoothly underneath. Subtle blue-to-purple radial lighting is reserved for the hero portrait frame and featured project highlight.

## Shapes

Consistent, modern rounded geometry: `8px` for buttons and inputs, `12px` for skill/certification cards, `16px` for featured project cards and timeline containers, and `9999px` (pill) for status badges and portrait frames.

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

Smooth scrolling (`scroll-behavior: smooth`), crisp `150ms` hover color/border transitions, and subtle `250ms` card lift (`-translate-y-1`) on interactive project cards. All motion respects `prefers-reduced-motion` and animates only `transform`, `opacity`, and color.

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
```

## Voice & Content Strategy

Direct, metrics-backed, and recruiter-focused. Every project and internship entry leads with the business problem, concrete analytical action, and verified quantitative outcome—never generic buzzwords. Buttons use clear action verbs ("Explore My Work", "Download Resume", "View Project", "Send Message").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## Do's and Don'ts

- **Do** use dark navy surfaces (`dark-surface`, `dark-surface-container`, `dark-surface-container-low`) as the default polarity.
- **Do** keep skill cards factual with icons and labels only—never invent percentage bars or proficiency scores.
- **Do** use `tabular-nums` for all metrics, dates, and financial or statistical outcomes.
- **Don't** invent unverified project results, companies, or certifications.
