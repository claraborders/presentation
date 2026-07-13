# Informus Landing Page Design System

**Version:** 1.0  
**Last Updated:** July 2026  
**Source:** `informus-web/app/globals.css` (source of truth)

---

## Brand Philosophy

Dark-first navy background with a single gold accent. Warm, sophisticated, grounded in executive presence. The design communicates organizational clarity and transformation readiness.

---

## Color Palette

### Primary Backgrounds (Navy Stack)

| Name | Hex | Usage |
|------|-----|-------|
| **Deepest** | `#010f1f` | Absolute black footer, deepest backgrounds |
| **Background** | `#051424` | Primary page background, primary text foreground |
| **Surface** | `#0c1c30` | Secondary surfaces, panels |
| **Surface Elevated** | `#162a3f` | Elevated cards, modals, hover states |
| **Card** | `#13273d` | Card backgrounds, contained sections |
| **Card High** | `#16314c` | Hover/active card state, emphasis |

### Borders

| Name | Hex | Usage |
|------|-----|-------|
| **Border Standard** | `#26354a` | Default borders, dividers, subtle lines |
| **Border Strong** | `#33455c` | Emphasized borders, stronger visual separation |

### Gold Accents

| Name | Hex | Usage |
|------|-----|-------|
| **Primary Gold** | `#c6a45b` | Product gold — borders, small accents, UI details |
| **Display Gold** | `#d4af5a` | Marketing gold — large display type, hero headlines, deck warmth |
| **Soft Gold** | `#ecd9a8` | Highlight gold — turn-lines, emphasis, softer accents |

### Text

| Name | Hex | Usage |
|------|-----|-------|
| **Foreground Primary** | `#e8eef6` | Main body text, strong text |
| **Foreground Secondary** | `#cbd5e1` | Secondary text, reduced emphasis |
| **Muted Foreground** | `#94a3b8` | Tertiary text, captions, metadata |
| **Subtle Foreground** | `#6b7c93` | Subtle text, quiet background information |

### Semantic Colors

| Name | Hex | Usage |
|------|-----|-------|
| **Positive** | `#5bd08a` | Success states, affirmative actions |
| **Positive Deep** | `#12351f` | Positive background/context |
| **Info** | `#6aa8f5` | Informational highlights, blue accent |
| **Info Deep** | `#13283f` | Info background/context |
| **Negative** | `#f08a8a` | Error states, warnings |
| **Negative Deep** | `#3a1f23` | Error background/context |

---

## Typography

### Font Stack

- **Sans Serif (UI & Body):** Geist Sans (from Next.js), fallback to system UI sans-serif
- **Monospace (Data/Code):** Geist Mono (for labels, structured information)

### Display Scale (Marketing)

The landing page extends beyond the dense product UI scale to create visual hierarchy for hero sections and feature blocks.

| Level | Size | Line Height | Usage |
|-------|------|-------------|-------|
| **Display** | 4.5rem (72px) | 1.04 | Hero headlines, section introductions |
| **H1** | 3rem (48px) | 1.08 | Major section titles |
| **H2** | 2.125rem (34px) | 1.12 | Feature section headers |
| **H3** | 1.5rem (24px) | 1.2 | Subsection titles |
| **Lead** | 1.25rem (20px) | 1.5 | Lead paragraphs, introductory copy |

### Product UI Scale (for reference)

The Flow product uses a dense 10/12/14/20px scale for mobile-first UI. Landing pages layer the display scale on top for visual contrast.

---

## Spacing & Radii

| Property | Value | Usage |
|----------|-------|-------|
| **Radius Small** | 3px | Tight corners, minimal rounding |
| **Radius Medium** | 4px | Default card and button rounding |
| **Radius Large** | 8px | Generous panels, larger containers |
| **Radius Full** | 9999px | Fully rounded (pills, circles) |

---

## Motion & Effects

### Scrolling

- **Lenis Smooth Scroll:** The page uses Lenis.js for custom scroll behavior (overrides native smooth-scroll)
- **Accessibility:** Respects `prefers-reduced-motion` — all animations disabled for users who opt in

### Marquee Animation

```css
animation: marquee 36s linear infinite;
```
- **Usage:** Endless brand marquee strip (logo loop, testimonial carousel)
- **Duration:** 36s for a slow, confident rhythm
- **Effect:** Horizontal scroll at `-50%` transform

### Dashing Flow Lines (Async Connectors)

Two variants for directional flow diagrams:

```css
.dash-flow /* left-to-right */ 
animation: dash-flow 1.1s linear infinite;

.dash-flow-reverse /* right-to-left (refine loop feeding back) */
animation: dash-flow-reverse 1.1s linear infinite;
```

- **Pattern:** Repeating dashed line using `repeating-linear-gradient`
- **Color:** Semi-transparent display gold (`rgba(212, 175, 90, 0.75)`)
- **Dash Width:** 9px on, 9px off
- **Speed:** 1.1s per cycle (brisk, not frenetic)

### Aurora Atmosphere (Background Animation)

Three layered, slowly drifting blur fields create depth:

| Aurora | Blend | Duration | Transform |
|--------|-------|----------|-----------|
| **A** (Gold) | 9% opacity | 38s | Slight upward-rightward drift |
| **B** (Blue) | 8% opacity | 47s | Downward-leftward drift |
| **C** (Gold soft) | 5% opacity | 56s | Subtle leftward drift |

- **Easing:** `ease-in-out`
- **Blur:** 72px (very soft, atmospheric)
- **Size:** 58vw circles
- **Effect:** Subtle depth layer, never distracting

### Glow Breathe (Memory/Emphasis Bar)

```css
animation: glow-breathe 3.4s ease-in-out infinite;
```

- **Effect:** Soft box-shadow pulsing (18% → 32% opacity)
- **Duration:** 3.4s (slow, meditative rhythm)
- **Color:** Semi-transparent display gold
- **Usage:** Highlight important interactive elements (memory bar, key CTAs)

### Focus Indicator

- **Outline:** 2px solid, 60% opacity display gold
- **Offset:** 2px
- **Radius:** 3px (inherits --radius-sm)

---

## Composition Patterns

### Dark-First, Layered

1. **Deep navy background** (`#010f1f` to `#051424`)
2. **Aurora atmosphere layer** (barely perceptible animated gradient)
3. **Content surface** (card or elevated surface colors)
4. **Gold accents** (borders, highlights, interactive elements)

### Visual Hierarchy

- **Display gold** (`#d4af5a`) for large type and hero moments
- **Primary gold** (`#c6a45b`) for UI elements and smaller accents
- **Soft gold** (`#ecd9a8`) for emphasis lines and transitions

### Grain Overlay

Subtle film grain (5% opacity, SVG-based) creates texture without distraction. Applied to atmospheric backgrounds.

---

## Usage Guidelines for PowerPoint

### Color Application

1. **Backgrounds:** Use `#051424` (primary) or `#010f1f` (dramatic) as your base
2. **Text:** `#e8eef6` for primary content, `#cbd5e1` for secondary
3. **Accents:** Gold `#d4af5a` in headlines, `#c6a45b` for UI/borders
4. **Emphasis:** Soft gold `#ecd9a8` for highlight lines or pull-quotes

### Typography

- **Slide Titles:** Display gold (`#d4af5a`) in large Raleway or Geist Sans (48px+)
- **Section Headers:** White/primary text (`#e8eef6`) in Raleway, 34px
- **Body Copy:** Secondary text (`#cbd5e1`) in Raleway or sans-serif, 20-24px
- **Data/Labels:** Geist Mono in muted foreground (`#94a3b8`), 14-16px

### Layout Principles

- **Lots of breathing room.** The landing page favors whitespace (navy-space) over dense layouts
- **Large, confident type.** Display scale dominates; use 48px+ for hero moments
- **Gold as a guide.** A single gold accent per visual area — borders, underlines, or highlights
- **Subtle motion cues.** If building animations, use slow durations (36s marquee, 3.4s breathe)

---

## Example Color Combinations

| Use Case | Primary | Secondary | Accent |
|----------|---------|-----------|--------|
| Hero Section | `#010f1f` bg | `#e8eef6` headline | `#d4af5a` underline |
| Feature Card | `#162a3f` bg | `#cbd5e1` body | `#c6a45b` border |
| Call-to-Action | `#051424` container | `#e8eef6` text | `#d4af5a` button fill |
| Quote/Testimonial | `#0c1c30` bg | `#cbd5e1` text | `#ecd9a8` left border |

---

## Accessibility

- **Contrast:** All text meets WCAG AA standards (15:1 on primary gold, 12+:1 on text over navy)
- **Reduced Motion:** All animations respect `prefers-reduced-motion` and disable automatically
- **Focus Indicators:** Gold focus outline with 2px offset ensures keyboard navigation is visible

---

## Implementation Notes

- **Fonts:** Use `@next/font/google` to load Raleway and Geist from Google Fonts
- **CSS Variables:** All values are defined as CSS custom properties in `:root` for easy theme updates
- **Tailwind Integration:** The landing page extends Tailwind with these tokens via `@theme` directive
- **No Hardcoded Colors:** Always reference the CSS variables; don't inline hex values

---

## Quick Reference

```
Deepest Navy:    #010f1f
Primary Navy:    #051424
Gold (Display):  #d4af5a
Gold (Primary):  #c6a45b
Text (Primary):  #e8eef6
Text (Secondary): #cbd5e1
Border:          #26354a

Font Sans: Raleway or Geist Sans
Font Mono: Geist Mono
```

---

**For questions or updates:** Refer to `/informus-web/app/globals.css` as the canonical source.
