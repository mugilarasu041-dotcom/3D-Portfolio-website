---
name: Blueprint Minimalist
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c8'
  surface-tint: '#5d5f5f'
  primary: '#5d5f5f'
  on-primary: '#ffffff'
  primary-container: '#ffffff'
  on-primary-container: '#747676'
  inverse-primary: '#c6c6c7'
  secondary: '#5a5f62'
  on-secondary: '#ffffff'
  secondary-container: '#dce0e4'
  on-secondary-container: '#5e6367'
  tertiary: '#566068'
  on-tertiary: '#ffffff'
  tertiary-container: '#ffffff'
  on-tertiary-container: '#6d7780'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#dfe3e7'
  secondary-fixed-dim: '#c3c7cb'
  on-secondary-fixed: '#171c1f'
  on-secondary-fixed-variant: '#43474b'
  tertiary-fixed: '#dae4ee'
  tertiary-fixed-dim: '#bec8d1'
  on-tertiary-fixed: '#131d24'
  on-tertiary-fixed-variant: '#3e4850'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 84px
    fontWeight: '600'
    lineHeight: 90px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 32px
    letterSpacing: '0'
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  section-gap: 160px
  content-gap: 24px
  margin-mobile: 20px
  margin-desktop: 80px
  gutter: 32px
---

## Brand & Style
The design system is anchored in high-end editorial aesthetics, blending the precision of architectural engineering with the effortless breathing room of premium luxury brands. It targets a sophisticated audience that values detail, intentionality, and technical mastery.

The visual style is **Minimalist with a Technical Edge**. It utilizes vast white space (high-key) to establish a "gallery" feel, where content is treated as art. This is contrasted by "blueprint" details—fine hairline strokes, monospaced metadata, and subtle grid coordinates—that hint at a meticulous engineering process. The emotional response should be one of calm authority, clarity, and uncompromising quality.

## Colors
The palette is intentionally restrained to maintain an "Apple-level" clean finish. 
- **Primary:** Pure White (#FFFFFF) acts as the canvas, driving the high-key aesthetic.
- **Secondary/Tertiary:** Soft pale blues are used sparingly for background washes, hover states, or subtle structural accents, mimicking the look of fresh blueprint paper or frosted glass.
- **Neutral:** Deep Graphite (#1A1A1A) is used for all primary typography to ensure high legibility without the harshness of pure black. 
- **Accent:** A "Technical Blue" (#2D5BFF) may be used exclusively for micro-interactions or active indicators.

## Typography
Typography is the primary vehicle for the brand's premium feel. This design system uses **Hanken Grotesk** (serving as the closest match to the requested geometric modern style) for all core messaging to provide a clean, approachable, yet authoritative voice. 

To introduce the "engineering blueprint" narrative, **JetBrains Mono** is utilized for labels, metadata, and technical specifications. 
- **Large Display:** Use tight tracking and generous leading for a striking, editorial look.
- **Technical Captions:** All labels should be set in monospaced caps with increased letter spacing to evoke a drafted-plan aesthetic.

## Layout & Spacing
The layout follows a **Fluid Editorial Grid**. It uses a 12-column structure on desktop with wide outer margins to center the viewer's focus. 

- **Airy Composition:** Sections are separated by massive vertical gaps (160px+) to allow the eye to rest and emphasize individual projects.
- **Asymmetry:** Content should occasionally break the grid or be offset to create a dynamic, modern editorial flow.
- **Blueprint Lines:** Use ultra-thin (0.5pt) horizontal and vertical lines to define grid boundaries or separate sections, reinforcing the "drafted" theme.

## Elevation & Depth
This design system avoids traditional heavy shadows in favor of **Tonal Layering and Flat Depth**.
- **Surface Strategy:** Use very subtle 1px borders in pale blue (#E0EAF4) to define containers rather than dropshadows.
- **Glassmorphism:** For floating navigation or overlays, use a high-density background blur (40px) with a semi-transparent white tint (80% opacity) to create a premium, "Apple-style" frosted effect.
- **Hover States:** Instead of lifting an element, use a subtle background color shift to the secondary pale blue or a slight expansion of the border-radius to indicate interactivity.

## Shapes
The shape language is **Precise and Softened**. Elements utilize a "Soft" (0.25rem) corner radius for most standard components (buttons, inputs) to retain a sense of technical precision without appearing sharp or aggressive. Larger containers and image cards can scale to `rounded-lg` (0.5rem) to maintain visual harmony with the airy layout.

## Components
- **Buttons:** Primary buttons are solid Graphite with White text, using a subtle hover transition to a "Technical Blue." Secondary buttons use a fine 1px border with no fill.
- **Cards:** Project cards are borderless with high-key imagery. Metadata (Role, Year, Tech) is displayed below the image in the `label-mono` style.
- **Inputs:** Minimalist bottom-border only fields. On focus, the border transitions from a light gray to the primary pale blue.
- **Blueprint Tooltips:** Small, monospaced labels that appear near the cursor or element corners, showing "coordinates" or "dimensions" to lean into the engineering aesthetic.
- **Navigation:** A fixed, glassmorphic top bar with a tiny hairline separator at the bottom.