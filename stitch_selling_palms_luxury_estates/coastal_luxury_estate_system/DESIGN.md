---
name: Coastal Luxury Estate System
colors:
  surface: '#fbf9fb'
  surface-dim: '#dbd9db'
  surface-bright: '#fbf9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f5'
  surface-container: '#efedef'
  surface-container-high: '#eae7ea'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#44474d'
  inverse-surface: '#303032'
  inverse-on-surface: '#f2f0f2'
  outline: '#75777e'
  outline-variant: '#c5c6cd'
  surface-tint: '#515f78'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#0d1c32'
  on-primary-container: '#76849f'
  inverse-primary: '#b9c7e4'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#002201'
  on-tertiary-container: '#609056'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#bcf0ae'
  tertiary-fixed-dim: '#a1d494'
  on-tertiary-fixed: '#002201'
  on-tertiary-fixed-variant: '#23501e'
  background: '#fbf9fb'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  section-padding-desktop: 120px
  section-padding-mobile: 64px
---

## Brand & Style

The design system is engineered to evoke an atmosphere of "Coastal Luxury"—an aesthetic that balances the serenity of a high-end seaside resort with the authoritative presence of an elite real estate brokerage. The target audience consists of high-net-worth individuals seeking exclusivity, architectural excellence, and a seamless lifestyle transition.

The visual style is **Sophisticated Minimalism** with **Editorial** influences. It prioritizes clarity and breathability, allowing high-quality architectural photography to serve as the primary window into the brand's world. The emotional response is one of calm confidence, refined taste, and effortless prestige. 

Key stylistic pillars include:
- **Expansive Whitespace:** Emulating the airy feel of open-concept coastal architecture.
- **Precision Detailing:** Using hairline strokes and gold accents to imply craftsmanship.
- **Architectural Framing:** A disciplined grid that organizes content with the structural integrity of a premium estate.

## Colors

The palette is a sophisticated interplay of maritime depth and organic warmth.

- **Primary (Deep Navy):** Used for core branding, primary typography, and structural elements to provide a grounded, authoritative foundation.
- **Secondary (Gold Accents):** Reserved for high-intent actions, subtle borders, and highlights. It represents sunlight and luxury.
- **Tertiary (Palm Green):** Used sparingly for lifestyle callouts and nature-oriented details, connecting the property to its environment.
- **Supporting Tones:** "Crisp White" serves as the primary canvas, while "Soft Sand" is used for subtle section backgrounds to break the clinical feel of pure white. "Slate" handles secondary body text and metadata.

## Typography

This design system utilizes a high-contrast typographic pairing to signal luxury.

- **Headlines:** Playfair Display provides a literary, high-fashion aesthetic. Use "Display" sizes for hero sections and property titles.
- **Body:** Montserrat offers a clean, modern counterpoint. It ensures legibility in property descriptions and technical specs.
- **Labels:** Small caps and increased letter-spacing are applied to Montserrat for navigational labels and property tags (e.g., "SQ FT", "BEDROOMS") to create an organized, technical feel without sacrificing style.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop to ensure a curated, "coffee-table book" experience.

- **Grid:** A 12-column grid with generous gutters (24px).
- **Rhythm:** Spacing follows an 8px base unit. However, vertical section spacing is intentionally oversized (120px+) to emphasize exclusivity and reduce cognitive load.
- **Mobile Adaption:** For mobile, the grid collapses to 1-2 columns with 16px margins. Headlines scale down significantly to maintain elegance without overwhelming the viewport.
- **Alignment:** Use asymmetrical layouts for image galleries—mixing full-width shots with inset, vertically-aligned smaller frames—to create a dynamic, editorial rhythm.

## Elevation & Depth

To maintain a "Coastal Luxury" feel, depth is achieved through **Tonal Layering** and **Minimalist Borders** rather than heavy shadows.

- **Layering:** Use the "Soft Sand" color to create subtle depth behind image cards or content sections.
- **Hairline Strokes:** Use 0.5pt to 1pt borders in "Gold" or "Light Gray" to define containers. This mimics the precision of architectural blueprints.
- **Shadows:** If used, they must be "Ambient Shadows"—extremely low opacity (2-4%), high blur (30px+), and tinted with the Primary Navy color to avoid a "muddy" appearance.
- **Image Overlays:** Use subtle linear gradients (Navy to transparent) over photography to ensure text legibility while maintaining the visual integrity of the image.

## Shapes

The shape language of this design system is **Sharp (0)**. 

Sharp corners reinforce the architectural theme, suggesting precision, structural integrity, and high-end modern construction. Every UI element—from buttons and input fields to image containers—must maintain a 0px border radius. This creates a rigorous, professional aesthetic that distinguishes the brand from more casual "friendly" consumer apps.

## Components

### Buttons
- **Primary:** Deep Navy background, White Montserrat text (uppercase), sharp corners. High-contrast hover state with a Gold bottom-border transition.
- **Secondary:** Transparent background, Gold 1px border, Gold Montserrat text. 

### Cards
- **Property Cards:** Full-bleed imagery with a sharp-edged container. Meta-data (price, location) is placed in a Soft Sand footer or overlaid with a Navy-to-transparent gradient.

### Input Fields
- Underline-only style or ultra-thin 1px Gray borders. Labels use the `label-md` uppercase style for a refined, minimal look.

### Navigation
- Top-tier navigation should be centered or split, using high-contrast Montserrat labels. Include a "Book a Private Tour" primary button that is always accessible.

### Refined Iconography
- Use 1px "Thin" or "Light" stroke icons. Avoid filled icons. Icons should be strictly functional (e.g., compass for location, floor plan icon for layout).