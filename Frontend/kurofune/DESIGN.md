---
name: Kurofune
colors:
  surface: '#121411'
  surface-dim: '#121411'
  surface-bright: '#383a36'
  surface-container-lowest: '#0d0f0c'
  surface-container-low: '#1a1c19'
  surface-container: '#1e201d'
  surface-container-high: '#292a27'
  surface-container-highest: '#333532'
  on-surface: '#e3e3de'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e3e3de'
  inverse-on-surface: '#2f312e'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#121212'
  on-primary-container: '#7e7d7d'
  inverse-primary: '#5f5e5e'
  secondary: '#ffb3ac'
  on-secondary: '#680008'
  secondary-container: '#a40213'
  on-secondary-container: '#ffaea6'
  tertiary: '#e9c349'
  on-tertiary: '#3c2f00'
  tertiary-container: '#181100'
  on-tertiary-container: '#987a00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb3ac'
  on-secondary-fixed: '#410003'
  on-secondary-fixed-variant: '#930010'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#121411'
  on-background: '#e3e3de'
  surface-variant: '#333532'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  japanese-anchor:
    fontFamily: Noto Serif
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0.1em
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1200px
---

## Brand & Style

The design system is rooted in the "Dark Wabi-Sabi" aesthetic—a fusion of modern minimalism and traditional Japanese craft. It prioritizes the beauty of imperfection, shadow, and focused contrast. The target audience is sophisticated diners seeking an elevated, immersive culinary experience.

The UI follows a **Modern-Minimalist** style with **Tactile** accents. It utilizes deep, ink-like voids contrasted against sharp, high-precision accents. Surfaces are not perfectly flat; they incorporate subtle organic textures like Seigaiha patterns and brush-stroke motifs to evoke the feel of handcrafted ceramics and traditional calligraphy.

**Key Visual Principles:**
- **Ma (Negative Space):** Generous use of whitespace (or "darkspace") to let content breathe and emphasize high-quality food photography.
- **Wabi-Sabi:** Subtle textures and non-uniform borders that feel human rather than industrial.
- **Directionality:** Vertical Japanese text elements act as anchors for horizontal Portuguese labels, creating a rhythmic, bilingual grid.

## Colors

The palette is anchored in **Sumi Ink Black**, providing a deep, infinite canvas that makes food photography "pop."

- **Primary (#121212):** The foundation for all surfaces and backgrounds.
- **Accent 1: Torii Red (#D32F2F):** Used for primary actions, critical alerts, and significant cultural markers.
- **Accent 2: Warm Gold (#D4AF37):** Reserved for premium elements, highlighting special menu items, and delicate decorative borders.
- **Surface/Text (#F5F5F0):** A soft, unbleached rice paper tone used for maximum legibility without the harshness of pure white.

Apply color with restraint. Gold and Red should never compete; use Red for functional urgency and Gold for aesthetic refinement.

## Typography

This design system utilizes a dual-font strategy to balance utility and atmosphere.

- **Primary (Portuguese):** *Plus Jakarta Sans* provides a clean, modern, and highly legible experience for navigation and descriptions.
- **Secondary (Japanese):** *Noto Serif* (supporting Kanji/Kana) is used for decorative anchors. 

**Typography Rules:**
- Japanese characters should be set at **40-60% opacity** compared to their Portuguese counterparts.
- For headlines, place the Japanese translation vertically to the right or horizontally immediately below the main label at a significantly smaller scale.
- Maintain wide tracking for Japanese characters to emphasize the "Ma" philosophy.

## Layout & Spacing

The layout follows a **Fluid Grid** model with high-margin "safe zones" to simulate the structured yet open feel of a Japanese tatami room.

- **Grid:** 12-column grid for desktop, 4-column for mobile.
- **Spacing Rhythm:** Based on an 8px linear scale. Use 24px (3 units) as the standard gutter between content cards.
- **Composition:** Avoid center-aligning everything. Use asymmetrical layouts where text blocks are balanced by large imagery or vertical Japanese typographic elements.
- **Mobile Adaptivity:** On mobile, horizontal padding reduces to 16px, and vertical spacing between sections increases to ensure a focused, single-column reading experience.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surface Tiers:** Background is #121212. Cards and overlays use a slightly lighter "Off-Black" (#1A1A1A) to create a subtle lift.
- **Outlines:** Instead of shadows, use 1px solid borders in #D4AF37 (Gold) at 20% opacity for standard elements, or 100% opacity for hovered/active states.
- **Texture Overlays:** Use a subtle Seigaiha (wave) pattern as a background mask on secondary containers. The pattern should be near-black, visible only as a rhythmic play of light.
- **Glassmorphism:** Use sparingly for sticky navigation bars (Background: #121212 at 80% with 10px blur) to maintain visibility of the content underneath as the user scrolls.

## Shapes

The shape language is **Soft (0.25rem)**. While modern, it avoids the hyper-roundness of social apps to maintain a sense of formal precision.

- **Cards/Inputs:** 4px (0.25rem) corner radius.
- **Decorative Elements:** Use "Brush-stroke" masks on image containers to create an organic, non-linear edge that feels like ink on paper.
- **Buttons:** Sharp or subtly rounded (4px) to reflect the precision of a sushi knife (Yanagiba).

## Components

### Buttons
- **Primary:** Solid #D32F2F (Red) with Rice Paper text. Includes a small Japanese translation (e.g., 注文 - Order) placed subtly inside the trailing edge of the button.
- **Secondary:** Outline #D4AF37 (Gold) with 1px thickness.

### Cards
- **Menu Card:** Dark background (#1A1A1A) with a gold border-top (2px) and a subtle Seigaiha pattern watermark in the bottom corner.
- **State:** Hovering on a card should brighten the gold border and slightly increase the opacity of the Japanese watermark.

### Inputs
- **Style:** Underlined or ghost-style inputs with a #F5F5F0 (Rice Paper) bottom border. 
- **Watermark:** Each input field features a faint, light-grey Japanese icon (e.g., an ink-wash style magnifying glass for search).

### Sticky Navigation
- A top or bottom-docked bar using backdrop-blur. 
- Active states are indicated by a small Torii-Red dot below the icon/label.

### Skeleton Loaders
- Use a shimmering gradient that moves from #121212 to #1A1A1A. The movement should be slow and meditative, rather than fast and mechanical.

### Vertical Anchors
- Specialized "Side-Labels" for section titles that run vertically (Right-to-Left) in Noto Serif Japanese, serving as a structural guide for the user's eye.