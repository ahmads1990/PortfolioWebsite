---
name: Ahmad Khaled Portfolio
description: Modern minimalist dark/light portfolio with a signature berry accent for a Fullstack .NET + React Engineer.
colors:
  electric-berry: "#ff7ad1"
  electric-berry-hover: "#ff9ee0"
  berry-ink: "#12070d"
  deep-plum: "#850056"
  deep-plum-hover: "#9f0067"
  pure-white: "#ffffff"
  void-ink: "#09080c"
  obsidian-surface: "#131118"
  obsidian-elevated: "#1c1824"
  porcelain-tint: "#faf8fb"
  frost-white: "#f8fafc"
  silver-slate: "#e2e8f0"
  muted-slate: "#94a3b8"
  charcoal-zinc: "#27272a"
  ash-zinc: "#52525b"
typography:
  display:
    fontFamily: "Outfit, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(2.4rem, 4.5vw, 3.5rem)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Outfit, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "clamp(1.75rem, 3vw, 2.25rem)"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Outfit, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Outfit, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "normal"
  label:
    fontFamily: "IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.05em"
rounded:
  sm: "6px"
  md: "10px"
  lg: "16px"
  full: "9999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "24px"
  lg: "40px"
  xl: "80px"
components:
  button-primary:
    backgroundColor: "{colors.electric-berry}"
    textColor: "{colors.berry-ink}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.electric-berry-hover}"
    textColor: "{colors.berry-ink}"
  button-secondary:
    backgroundColor: "{colors.obsidian-surface}"
    textColor: "{colors.frost-white}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
  chip-tech:
    backgroundColor: "{colors.obsidian-elevated}"
    textColor: "{colors.silver-slate}"
    rounded: "{rounded.sm}"
    padding: "5px 12px"
  card-surface:
    backgroundColor: "{colors.obsidian-surface}"
    textColor: "{colors.frost-white}"
    rounded: "{rounded.md}"
    padding: "28px"
  input-field:
    backgroundColor: "{colors.obsidian-elevated}"
    textColor: "{colors.frost-white}"
    rounded: "{rounded.sm}"
    padding: "11px 15px"
  icon-control:
    backgroundColor: "{colors.obsidian-surface}"
    textColor: "{colors.muted-slate}"
    rounded: "{rounded.sm}"
    width: "44px"
    height: "44px"
---

# Design System: Ahmad Khaled Portfolio

## Overview

**Creative North Star: "The Quiet Workbench"**

This design system frames engineering work the way a well-kept workbench frames tools: calm neutral surfaces, crisp hairline boundaries, and a single unmistakable berry accent reserved for decisions and focal points. Dark mode is the default canvas, with a full light-mode counterpart that preserves identical hierarchy and WCAG AA contrast.

Density stays purposeful and scannable so clients and hiring managers can evaluate architecture, test counts, and live links in under thirty seconds. Decorative noise—glassmorphism, colored glow halos, and gratuitous animation—is explicitly rejected in favor of flat solid surfaces, restrained elevation, and sharp typography.

**Key Characteristics:**
- Dark-first obsidian ground paired with a clean porcelain light theme and automatic OS color-scheme fallback.
- Signature berry accent used sparingly for primary actions, active states, and technical badges.
- Geometric sans display and body copy paired with monospace strictly for technical metadata and stack tags.
- Crisp 1px borders at rest with subtle neutral shadow lift on interactive hover—zero glassmorphism.

## Colors

A dual-theme neutral canvas anchored by a single signature berry accent that adapts luminance between dark and light modes.

### Primary
- **Electric Berry** (dark primary): Primary action buttons, hero accent span, active carousel indicators, focus rings, and interactive hover highlights in dark mode.
- **Electric Berry Hover** (dark hover): Subtle luminance step for primary button hover states in dark mode.
- **Berry Ink** (dark on-primary / light primary ink): High-contrast foreground text on Electric Berry buttons in dark mode, and primary display/body text in light mode.
- **Deep Plum** (light primary): Primary action buttons, accent highlights, active indicators, and focus rings in light mode, paired with **Pure White** button text.
- **Deep Plum Hover** (light hover): Hover shift for primary buttons and inline links in light mode.

### Neutral
- **Void Ink** (dark base): Page ground and solid sticky header background in dark mode.
- **Obsidian Surface** (dark surface): Primary card ground for project case studies, skill/service cards, contact form, and footer in dark mode.
- **Obsidian Elevated** (dark elevated): Recessed media frames and form input backgrounds in dark mode.
- **Porcelain Tint** (light base): Warm-plum-tinted off-white page ground and sticky header in light mode.
- **Pure White** (light surface): Card, form, and input surface in light mode.
- **Frost White** & **Silver Slate** (dark ink): Primary headings and secondary checklist/tag copy in dark mode.
- **Muted Slate** (dark muted): Body leads, descriptions, and inactive navigation links in dark mode.
- **Charcoal Zinc** & **Ash Zinc** (light ink): Secondary checklist/tag copy and muted descriptions in light mode.

### Named Rules
**The One Accent Rule.** Berry (`Electric Berry` in dark, `Deep Plum` in light) is the only chromatic hue in the system. Reserve it for primary actions, active states, focus rings, and small icon accents—never flood whole sections with it.

**The Solid Surface Rule.** Never use translucent blur or glassmorphism on headers or cards; every surface sits on an opaque neutral token separated by a 1px hairline border.

## Typography

**Display Font:** Outfit (system sans-serif fallback)
**Body Font:** Outfit (system sans-serif fallback)
**Label/Mono Font:** IBM Plex Mono (system monospace fallback)

**Character:** Clean geometric sans-serif headings with tight negative tracking communicate modern engineering precision, while IBM Plex Mono grounds technical tags, badges, and metadata without turning body copy into a terminal costume.

### Hierarchy
- **Display** (ExtraBold 800, fluid `clamp(2.4rem, 4.5vw, 3.5rem)`, line-height 1.15, tracking -0.035em): Hero headline only; balanced line wraps.
- **Headline** (Bold 700, fluid `clamp(1.75rem, 3vw, 2.25rem)`, line-height 1.25, tracking -0.025em): Section titles (`Featured Projects`, `Technical Competence & Stack`, `Services & Solutions`, `Let's Connect`).
- **Title** (Bold 700, `1.25rem`–`1.625rem`, line-height 1.35, tracking -0.02em): Case study titles (`1.625rem`) and skill/service card headings (`1.1875rem`–`1.25rem`).
- **Body** (Regular 400, `1rem` base / `1.125rem` hero lead, line-height 1.6–1.7): Paragraphs and summaries, constrained to `54ch`–`65ch` for comfortable scanning.
- **Label** (SemiBold 600, `0.75rem`–`0.8125rem`, uppercase `0.05em` tracking for badges): Monospace stack tags, project category pills, and brand monogram badge.

### Named Rules
**The Numeric Alignment Rule.** Apply tabular numerals (`font-variant-numeric: tabular-nums`) to all metrics, counts, and years (e.g., `337`, `260+`, `2026`) so numbers align cleanly and read as data.

## Layout

Centered single-column page rhythm with a `1140px` maximum container width and `24px` horizontal gutters. Sections are separated by `1px` subtle bottom dividers and generous vertical padding (`80px` desktop, `56px` mobile).

- **Hero & Contact:** Two-column balanced `1fr 1fr` grids (`40px`–`48px` gap) collapsing to a single column at `960px`.
- **Featured Projects Carousel:** Full-width horizontal track inside an overflow-clipped viewport (`touch-action: pan-y`), with each case study card arranged as an asymmetric `1.1fr 0.9fr` media-to-copy split collapsing to `1fr` at `960px`.
- **Skills & Services:** Auto-fitting responsive grids using `minmax(min(280px, 100%), 1fr)` and `minmax(min(300px, 100%), 1fr)` with `24px` gaps so narrow `320px` viewports never overflow horizontally.
- **Navigation:** Sticky `68px` header (`scroll-padding-top: 84px` for anchor links); collapses into a full-width dropdown drawer below `768px`.

## Elevation & Depth

Surfaces rely primarily on tonal contrast (`Void Ink` → `Obsidian Surface` → `Obsidian Elevated`) and `1px` hairline borders, reinforced by restrained neutral drop shadows. No colored glow halos exist anywhere in the system.

### Shadow Vocabulary
- **Card Rest** (`0 4px 20px -2px rgba(0, 0, 0, 0.6), 0 2px 6px -1px rgba(0, 0, 0, 0.4)` dark; `0 4px 20px -2px rgba(18, 7, 13, 0.06), 0 2px 6px -1px rgba(18, 7, 13, 0.04)` light): Grounds major cards and forms softly above the canvas.
- **Card Hover** (`0 12px 30px -4px rgba(0, 0, 0, 0.8), 0 4px 10px -2px rgba(0, 0, 0, 0.5)` dark; `0 12px 28px -4px rgba(18, 7, 13, 0.12), 0 4px 8px -2px rgba(18, 7, 13, 0.06)` light): Paired with a `-3px` vertical lift and berry accent border on hoverable skill and service cards.
- **Hero Illustration Shadow** (`0 12px 24px rgba(0, 0, 0, 0.35)` dark; `0 12px 24px rgba(18, 7, 13, 0.1)` light): Subtle ambient drop shadow anchoring the hero workspace SVG.

### Named Rules
**The Neutral Shadow Rule.** Shadows are strictly neutral dark tints—never tinted with the berry accent color.

## Shapes

Controlled geometric rounding scales proportionally with surface size:
- **Small controls (`6px` radius):** Buttons, inputs, icon buttons, tech tags, and brand badge.
- **Medium containers (`10px` radius):** Skill cards, service cards, and case-study media frames (`16:10` aspect ratio).
- **Large containers (`16px` radius):** Featured case-study cards, carousel viewport, and contact form container.
- **Full pills (`9999px` radius):** Project category badges, carousel indicator bars, and custom scrollbar thumbs.

## Components

Restrained and tactile: crisp `1px` borders at rest, `44×44px` minimum hit targets on all icon controls, scoped `0.2s` ease-out transitions, and high-contrast focus rings.

### Buttons
- **Shape:** Gently rounded (`6px` radius), `12px 24px` padding, `10px` icon gap.
- **Primary:** Solid `Electric Berry` background with `Berry Ink` Bold text in dark mode (`Deep Plum` + `Pure White` in light mode).
- **Secondary:** `Obsidian Surface` (`Pure White` in light) with `1px` strong border and primary ink text.
- **Hover / Focus:** `-2px` lift (`0` on `:active`), berry hover shift; `2px solid` berry `:focus-visible` ring with `3px` offset; `0.65` opacity when disabled.

### Chips
- **Style:** Monospace `0.8125rem` tags (`5px 12px` padding, `6px` radius) over subtle tinted neutral ground with `1px` subtle border.
- **State:** Shifts border and text to berry accent on hover. Project category pills use `9999px` radius, uppercase monospace, and berry subtle tint.

### Cards / Containers
- **Corner Style:** `10px` radius for grid cards (`28px` padding), `16px` radius for featured case studies (`36px` desktop / `24px` mobile padding).
- **Background:** `Obsidian Surface` (dark) / `Pure White` (light) with `1px` subtle border and Card Rest shadow.
- **Hover:** Interactive skill/service cards lift `-3px` with berry accent border and Card Hover shadow.

### Inputs / Fields
- **Style:** Full-width `11px 15px` padding, `6px` radius, elevated surface background, `1px` subtle border, berry caret color.
- **Focus:** Berry border, `3px` berry subtle focus ring, and `outline: 2px solid transparent` to remain visible in Windows High Contrast (`forced-colors`) mode.

### Navigation
- **Style:** Sticky `68px` opaque header on page base ground with `1px` subtle bottom border, monogram badge (`AK`) + name on left, horizontal links (`32px` gap) in center, `44×44px` theme toggle and mobile menu buttons on right.
- **Mobile:** Below `768px`, menu opens as a stacked surface drawer dismissing on link click, `Escape`, or outside click.

### Projects Carousel
Full-width single-slide showcase with `44×44px` Prev/Next arrow buttons, `44×44px` hit-area pill indicators (`24×4px` inactive, `40×4px` active berry bar), keyboard `ArrowLeft`/`ArrowRight` navigation, `inert` + `aria-hidden` off-screen slides, `aria-live="polite"` status announcements, and horizontal-dominant touch swipe with `touchcancel` reset.

## Do's and Don'ts

### Do:
- **Do** keep all icon buttons and carousel indicators at `≥ 44×44px` touch targets, even when the visible glyph or bar is smaller.
- **Do** use scoped CSS transitions (`color`, `background-color`, `border-color`, `transform`, `box-shadow`) and disable only spatial motion under `prefers-reduced-motion: reduce`.
- **Do** preconnect Google Fonts in `<head>` and ship compressed WebP imagery with explicit `width` and `height` attributes.
- **Do** preserve `tabular-nums` on counts/metrics and `aria-hidden="true"` on decorative icons.

### Don't:
- **Don't** add `backdrop-filter` glassmorphism to headers, cards, or drawers.
- **Don't** use colored glow shadows (`box-shadow` with berry/magenta hue) on cards or buttons.
- **Don't** use `transition: all` or a blanket `0.01ms` `prefers-reduced-motion` reset that strips color feedback.
- **Don't** use `minmax(300px, 1fr)` without `min(..., 100%)` wrapping on narrow mobile grids.
