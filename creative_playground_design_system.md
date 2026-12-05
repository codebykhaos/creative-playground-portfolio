---
name: "Creative Playground — Serhat Solmaz"
description: "Expressive, colorful bento-studio and experimental playground design system for Serhat Solmaz (CODEBYKHAOS®), with dark-first polarity and warm off-white light mode."
---

## Overview

**Creative Playground** is the personal portfolio design system for **Serhat Solmaz** (`CODEBYKHAOS®`), an emerging Digital Designer, UI/UX Explorer, and Creative Developer. The system blends three distinct directions: an **Experimental Playground** of oversized expressive typography and abstract 3D visual fragments, a **Colorful Bento Studio** with modular varied-size project cards and strong editorial hierarchy, and an **Immersive Creative World** with layered depth, subtle floating elements, and fluid dark/light theme transitions.

- **Audience:** Design-forward founders, creative directors, product teams, and fellow explorers.
- **Personality:** Imaginative, candid, playful, and craft-obsessed—never corporate or agency-like.
- **Default Polarity:** Dark mode (`#171522`), paired with a complete warm off-white Light mode (`#FAF8F5`) toggled from the top-right header.

## Colors

Deep midnight-plum surfaces (`#171522`, `#211D2D`, `#292438`) anchor the default dark canvas so six high-energy studio accents—Purple (`#9B5DE5`), Pink (`#F15BB5`), Electric Blue (`#00BBF9`), Yellow (`#FEE440`), Orange (`#FF7043`), and Green (`#65D69A`)—pop cleanly without muddy gradients. Light mode swaps to warm paper off-whites (`#FAF8F5`, `#F2EFE9`, `#FFFFFF`) and deep charcoal ink (`#1C1A24`) while keeping the same six accents.

- **Mode-Independent Accents:** Used for category tags, bento card highlights, floating 3D shapes, interactive states, and concept badges.
- **Mode-Specific Surfaces & Ink:** Paired strictly with their `on-` tokens to guarantee WCAG AA contrast in both themes.

```yaml
colors:
  accent-purple: "#9B5DE5"
  on-accent-purple: "#13121C"
  accent-pink: "#F15BB5"
  on-accent-pink: "#171522"
  accent-blue: "#00BBF9"
  on-accent-blue: "#171522"
  accent-yellow: "#FEE440"
  on-accent-yellow: "#171522"
  accent-orange: "#FF7043"
  on-accent-orange: "#171522"
  accent-green: "#65D69A"
  on-accent-green: "#171522"
  dark:
    background: "#171522"
    on-background: "#F8F5FF"
    background-secondary: "#211D2D"
    on-background-secondary: "#F8F5FF"
    surface: "#292438"
    on-surface: "#F8F5FF"
    surface-elevated: "#332D45"
    on-surface-elevated: "#F8F5FF"
    text-secondary: "#B8AEC9"
    border-subtle: "#3E3654"
    primary: "#9B5DE5"
    on-primary: "#13121C"
  light:
    background: "#FAF8F5"
    on-background: "#1C1A24"
    background-secondary: "#F2EFE9"
    on-background-secondary: "#1C1A24"
    surface: "#FFFFFF"
    on-surface: "#1C1A24"
    surface-elevated: "#F7F4EE"
    on-surface-elevated: "#1C1A24"
    text-secondary: "#5C566E"
    border-subtle: "#E2DDD5"
    primary: "#7B3BC3"
    on-primary: "#FFFFFF"
```

## Typography

A three-family editorial pairing: **Space Grotesk** drives oversized display headlines and architectural section titles; **Plus Jakarta Sans** carries warm, readable body copy and card descriptions; **Space Mono** stamps technical metadata, category indices, concept/exploration labels, and the `CODEBYKHAOS®` signature.

```yaml
typography:
  display-xl:
    fontFamily: "Space Grotesk"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 76px
    letterSpacing: -2px
  display-xl-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -1px
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.75px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.75px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.25px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Space Grotesk"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.6px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.8px
```

## Layout & Spacing

Desktop uses an asymmetrical **12-column Bento & Editorial Grid** bounded at `max-w-7xl` (`1280px` viewport) with generous `24px`–`32px` gutters and `64px`–`96px` vertical section rhythm. Tablet collapses 12-column bento spans into 2-column modular rows; mobile (`390px`) stacks into a single-column rhythm with `16px`–`24px` gutters and `-mobile` display tokens so oversized headlines remain punchy without horizontal overflow.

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

Hierarchy is built through **Tonal Layers** (`background` → `background-secondary` → `surface` → `surface-elevated`) paired with crisp `1px` `border-subtle` hairlines. Avoid heavy drop shadows or muddy neon blurs; let solid accent borders, playful geometric cutouts, and layered 3D artwork create depth.

## Shapes

Modular bento cards use generous `24px` (`lg`) and `32px` (`xl`) radii, while interactive chips, category pills, and primary CTAs use `full` (`9999px`) pill geometry. Nested media frames inside padded cards step down to `16px` (`md`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is tactile, springy, and purposeful—animating only `transform`, `opacity`, and `color`. Bento cards lift gently (`-4px`) on hover, floating 3D fragments drift with subtle parallax, and dark/light theme transitions cross-fade smoothly. All motion respects `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.8, 0.2, 1)
  surface-enter:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  theme-switch:
    duration: 300ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of Voice:** Curious, personal, imaginative, and direct. Write in first person ("I explore...", "Concept exploration") rather than agency plural ("We deliver...").
- **Truthfulness Rule:** Never invent fake clients, awards, or completed commercial launches. Clearly tag every project or product idea as `CONCEPT`, `EXPLORATION`, or `EXPERIMENT` alongside its category.
- **Signature & Handle:** Use **Serhat Solmaz** as the primary identity everywhere; reserve `CODEBYKHAOS®` strictly as the creative signature mark and `@khaoswav` as the Instagram handle.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
