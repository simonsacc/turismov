---
name: Horizonte
colors:
  surface: '#fcf9f6'
  surface-dim: '#dcdad7'
  surface-bright: '#fcf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f0'
  surface-container: '#f0edea'
  surface-container-high: '#eae8e5'
  surface-container-highest: '#e5e2df'
  on-surface: '#1c1c1a'
  on-surface-variant: '#3c4947'
  inverse-surface: '#31302f'
  inverse-on-surface: '#f3f0ed'
  outline: '#6c7a78'
  outline-variant: '#bbc9c7'
  surface-tint: '#006a64'
  primary: '#006a64'
  on-primary: '#ffffff'
  primary-container: '#00a89e'
  on-primary-container: '#003531'
  inverse-primary: '#59dacf'
  secondary: '#2c694e'
  on-secondary: '#ffffff'
  secondary-container: '#aeeecb'
  on-secondary-container: '#316e52'
  tertiary: '#9b4500'
  on-tertiary: '#ffffff'
  tertiary-container: '#e5782f'
  on-tertiary-container: '#502000'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#79f7eb'
  primary-fixed-dim: '#59dacf'
  on-primary-fixed: '#00201e'
  on-primary-fixed-variant: '#00504b'
  secondary-fixed: '#b1f0ce'
  secondary-fixed-dim: '#95d4b3'
  on-secondary-fixed: '#002114'
  on-secondary-fixed-variant: '#0e5138'
  tertiary-fixed: '#ffdbc9'
  tertiary-fixed-dim: '#ffb68d'
  on-tertiary-fixed: '#331200'
  on-tertiary-fixed-variant: '#763300'
  background: '#fcf9f6'
  on-background: '#1c1c1a'
  surface-variant: '#e5e2df'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

The design system is crafted to position Venezuela as a premier, high-fidelity travel destination. It bridges the gap between raw natural wonder and modern luxury, evoking an emotional response of awe, warmth, and refined adventure. The target audience includes international eco-tourists, luxury travelers, and digital nomads seeking "untouched" yet accessible experiences.

The visual style is **Corporate Modern with a Tropical Editorial edge**. It utilizes expansive white space to let high-resolution photography breathe, paired with sophisticated UI elements that feel "light" and premium. The aesthetic avoids "touristy" clutter, opting instead for a minimalist structure that highlights the vivid colors of the landscape through strategic accents and immersive glassmorphic overlays.

## Colors

The palette is derived from the Venezuelan landscape:
- **Caribbean Turquoise (Primary):** Used for primary actions, active states, and essential navigational elements. It represents the pristine waters of Los Roques.
- **Jungle Green (Secondary):** Used for grounding elements, footers, and environmental iconography. It reflects the Amazonian and Tepui landscapes.
- **Sunset Orange (Tertiary):** An accent color used sparingly for high-visibility call-to-actions, badges, and "Golden Hour" highlights.
- **Sandy Neutral (Background):** A warm, off-white base that reduces eye strain and provides a more organic feel than pure white, reminiscent of the coastal sands.

Text is rendered in a deep Charcoal (#1A1A1A) for maximum legibility, while functional states (Success, Error) follow standard conventions but are slightly desaturated to match the natural palette.

## Typography

This design system utilizes **Plus Jakarta Sans** for headlines to provide a modern, friendly, and optimistic character. Its geometric yet soft curves mirror the "inviting" brand pillar.

**Manrope** is selected for body copy and UI labels due to its exceptional legibility and professional, balanced structure. It maintains a clean, "tech-forward" feel that ensures travel details and itineraries are easy to consume.

- Use **Display** sizes exclusively for hero sections over high-contrast imagery.
- Use **Label** styles for overlines, categories, and small metadata.
- Maintain generous line heights (1.6) for body text to support an airy, editorial reading experience.

## Layout & Spacing

The layout follows a **12-column Fixed Grid** for desktop to maintain a premium, structured editorial feel. 

- **Desktop (1440px+):** 1280px max-width container, 64px outside margins, 24px gutters. Content should be centered.
- **Tablet (768px - 1024px):** 8-column fluid grid, 32px margins.
- **Mobile (Up to 767px):** 4-column fluid grid, 20px margins.

Spacing follows an 8px linear scale. Section vertical padding should be aggressive (80px - 120px) to reinforce the sense of "luxury through whitespace." Components should use dynamic internal padding to ensure they never feel cramped.

## Elevation & Depth

Depth is achieved through **Tonal Layers** and **Glassmorphism**, avoiding heavy, dark shadows that would muddy the vibrant color palette.

- **Level 0 (Base):** Sandy Neutral background.
- **Level 1 (Cards):** White surfaces with a very soft, high-diffusion shadow (0px 4px 20px, 4% opacity of the Primary color).
- **Level 2 (Overlays):** Glassmorphic panels used for search bars or image captions. These use a 12px backdrop-blur, 80% opacity white fill, and a subtle 1px white inner border.
- **Interactions:** Elements lift slightly on hover using a more pronounced, colored shadow (Primary color at 10% opacity) to create a "glow" effect.

## Shapes

The design system uses a **Rounded** shape language to appear approachable and organic. 

- **Standard Elements:** 0.5rem (8px) for input fields, small cards, and buttons.
- **Featured Elements:** 1rem (16px) for large hero images, main content cards, and modal containers.
- **Interactive Accents:** 1.5rem (24px) or full-pill shapes for tags, badges, and specialized selection chips.

Avoid sharp corners entirely to maintain the "friendly" brand voice.

## Components

### Buttons
- **Primary:** Solid Caribbean Turquoise with white text. Pill-shaped or 8px rounded. No border.
- **Secondary:** Transparent with a 2px Turquoise border.
- **Ghost:** Minimalist, using Jungle Green for text, appearing only on hover with a light sand background.

### Cards
Cards are the primary vehicle for "Immersive Imagery." Use a 16:9 or 4:5 aspect ratio for images. Text should be placed either below the image on a white surface or overlaid using a glassmorphic bottom-aligned panel.

### Input Fields
Soft white backgrounds with 8px rounded corners. The active state uses a 2px Turquoise border. Labels should be placed above the field in the **label-md** typography style.

### Navigation
A floating header using the glassmorphic style (backdrop blur) ensures the brand identity is present without obscuring the photography.

### Chips & Badges
Used for travel categories (e.g., "Beach," "Mountain"). Use light tints of the Secondary or Tertiary colors with high-contrast text.