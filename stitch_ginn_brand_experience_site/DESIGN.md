---
name: Mind Space Minimalist
colors:
  surface: '#fff8ef'
  surface-dim: '#e1d9cb'
  surface-bright: '#fff8ef'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf3e4'
  surface-container: '#f5edde'
  surface-container-high: '#efe7d8'
  surface-container-highest: '#e9e2d3'
  on-surface: '#1e1b12'
  on-surface-variant: '#404847'
  inverse-surface: '#343026'
  inverse-on-surface: '#f8f0e1'
  outline: '#717977'
  outline-variant: '#c0c8c6'
  surface-tint: '#3d6660'
  primary: '#002824'
  on-primary: '#ffffff'
  primary-container: '#143f3a'
  on-primary-container: '#80aaa3'
  inverse-primary: '#a4cfc8'
  secondary: '#006b5c'
  on-secondary: '#ffffff'
  secondary-container: '#8ff1dc'
  on-secondary-container: '#007060'
  tertiary: '#3a1a0f'
  on-tertiary: '#ffffff'
  tertiary-container: '#542f22'
  on-tertiary-container: '#cb9684'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bfebe4'
  primary-fixed-dim: '#a4cfc8'
  on-primary-fixed: '#00201d'
  on-primary-fixed-variant: '#244e48'
  secondary-fixed: '#92f4df'
  secondary-fixed-dim: '#75d8c3'
  on-secondary-fixed: '#00201b'
  on-secondary-fixed-variant: '#005045'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#f2baa7'
  on-tertiary-fixed: '#311308'
  on-tertiary-fixed-variant: '#643d2f'
  background: '#fff8ef'
  on-background: '#1e1b12'
  surface-variant: '#e9e2d3'
  surface-cream: '#F4ECDD'
  ink-deep: '#16181C'
  forest-primary: '#143F3A'
  mint-accent: '#5FC2AE'
  glass-border: rgba(20, 63, 58, 0.08)
typography:
  display-xl:
    fontFamily: Hanken Grotesk
    fontSize: 80px
    fontWeight: '600'
    lineHeight: 90px
    letterSpacing: -0.04em
  display-xl-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '500'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 38px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 32px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style

This design system is built on the principles of **Sophisticated Minimalism**. It creates a digital "Mind Space" that feels intelligent, human, and calm. Drawing inspiration from high-end hardware and elite productivity software, the interface prioritizes clarity, intentionality, and a sense of "magical" utility that doesn't rely on flashy gimmicks.

The visual language avoids the cluttered tropes of typical AI tools. Instead of neon glows and robotic avatars, it utilizes a "Cinematic Editorial" style: expansive whitespace, precise Swiss-inspired typography, and organic, high-end material effects. The goal is to evoke the feeling of a premium physical notebook or a quiet, well-lit gallery—a sanctuary for one's thoughts and memories.

## Colors

The palette is grounded in an organic, high-contrast relationship between **Ink** and **Cream**. 

- **Primary Teal (#143F3A):** Used for primary actions and structural emphasis. It provides a more intellectual, grounded feeling than standard blue or black.
- **Accent Mint (#5FC2AE):** A soft, luminous highlight used sparingly for success states, active indicators, and high-priority call-to-actions.
- **Cream Background (#F4ECDD):** The canvas. This warmer neutral reduces eye strain and distinguishes the product from generic "white-label" SaaS tools.
- **Ink (#16181C):** Used for all primary text and iconography to ensure maximum legibility and a classic, printed feel.

## Typography

The typographic hierarchy is designed for an editorial feel. **Hanken Grotesk** serves as the headline face, providing a sharp, contemporary edge with tight kerning for large-scale displays. **Inter** is utilized for body copy to ensure flawless legibility across all devices. **JetBrains Mono** is used as a utility font for metadata, timestamps, and "brain-processing" states to subtly reference the AI's technical foundation without breaking the premium aesthetic.

- **Oversized Display:** Use `display-xl` for hero sections with significant negative space.
- **Readable Body:** Maintain a line-height of 1.5x minimum for body text to keep the "spacious" feel.
- **Technical Accents:** Use the mono font for small labels and tags to create a "file system" organization vibe.

## Layout & Spacing

This design system uses a **Fixed Grid** approach for desktop to maintain a controlled, gallery-like composition, transitioning to a fluid layout for mobile. 

- **Desktop (1440px+):** 12-column grid with 32px gutters and large 64px side margins. 
- **Sectional Breathing Room:** Use large vertical gaps (120px+) between major sections to allow the user's mind to rest.
- **Alignment:** Content is generally center-aligned for marketing pages and left-aligned for functional "Memory" views to emphasize utility.
- **Mobile:** Reduce margins to 20px and stack columns vertically, maintaining the 24px corner radius on all cards.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Subtle Glassmorphism**. We avoid heavy, muddy shadows.

1.  **Base Layer:** The Cream (#F4ECDD) surface.
2.  **Floating Elements:** Use extremely soft, high-diffusion shadows (Blur: 40px, Opacity: 4% Ink) to lift cards slightly off the base.
3.  **Glass Surfaces:** For navigation bars and overlays, use a backdrop blur (20px) with a semi-transparent Cream fill (80% opacity) and a 1px solid Ink border at 5% opacity.
4.  **Interactive Depth:** On hover, elements should not "pop" out with shadows; instead, they should use a subtle background color shift (e.g., Cream to a slightly darker tint) or a slight scale-up (1.02x) to feel tactile and responsive.

## Shapes

The shape language is characterized by **Generous Radii**. 

- **Cards & Containers:** Use a consistent 24px (`rounded-xl`) radius to create a soft, friendly, and premium feel.
- **Buttons:** Use fully rounded (pill-shaped) profiles for primary actions to distinguish them from content containers.
- **Input Fields:** 12px (`rounded-lg`) to maintain a professional, structured appearance within the softer layout.
- **Visual Metaphor:** Elements should feel like "smooth stones" or high-end industrial design (think Apple hardware), avoiding any sharp, aggressive corners.

## Components

- **Buttons:**
    - *Primary:* Forest Teal background, Cream text, pill-shaped, no shadow.
    - *Secondary:* Transparent background, 1px Ink border (20% opacity), Ink text.
- **Cards:** Cream background, 24px radius, 1px subtle border (#143F3A at 5% opacity). No heavy shadows; use a 2px offset "ambient" shadow for depth.
- **Inputs:** Soft cream-tinted background (slightly darker than the main surface), 1px border that darkens on focus, Inter Medium for placeholder text.
- **Memory Chips:** Small, pill-shaped tags using the Mint Accent at 15% opacity with Mint text. Used for categorizing thoughts/memories.
- **Glass Nav:** A top-sticky bar with `backdrop-filter: blur(20px)` and a thin bottom border to separate it from the content flow.
- **The "Pulse" Indicator:** A small, solid Mint dot used near active AI processing areas—replaces glowing "magic" effects with a clean, functional status light.