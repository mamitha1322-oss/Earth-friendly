---
name: FitTrack Pro
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#bccbb9'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#869585'
  outline-variant: '#3d4a3d'
  surface-tint: '#4ae176'
  primary: '#4be277'
  on-primary: '#003915'
  primary-container: '#22c55e'
  on-primary-container: '#004b1e'
  inverse-primary: '#006e2f'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#ffb792'
  on-tertiary: '#552100'
  tertiary-container: '#ff8e4d'
  on-tertiary-container: '#6d2d00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6bff8f'
  primary-fixed-dim: '#4ae176'
  on-primary-fixed: '#002109'
  on-primary-fixed-variant: '#005321'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#ffdbca'
  tertiary-fixed-dim: '#ffb690'
  on-tertiary-fixed: '#341100'
  on-tertiary-fixed-variant: '#783200'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  stat-display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: -0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 20px
  gutter: 16px
---

## Brand & Style
The design system is built for a high-performance fitness environment that balances precision with motivation. The brand personality is authoritative yet encouraging, utilizing a **Minimalist** foundation augmented by **Glassmorphism** to create a sense of depth and technical sophistication. 

The visual language communicates "Vitality through Data." By combining a dark, focused interface with vibrant, energetic accents, the system provides a premium experience that feels both professional for athletes and accessible for casual users. Design elements should feel light and airy, avoiding heavy containers in favor of subtle blurs and high-contrast typography.

## Colors
This design system utilizes a high-contrast dark-mode default to reduce eye strain during workouts and to make performance data "pop." 

- **Primary (Vibrant Green):** Used for success states, completed goals, and primary action buttons. It represents growth and energy.
- **Secondary (Cyan):** Used for secondary metrics, hydration tracking, and recovery-related information.
- **Accent (Orange):** Reserved for high-intensity alerts, motivational triggers, and "burn" metrics (calories, heart rate zones).
- **Neutral/Background:** The deep slate background (#0F172A) provides the canvas for glassmorphic layers, while the light neutral (#F8FAFC) is used for high-legibility text and rare light-mode surfaces.

## Typography
The system relies exclusively on **Inter** to maintain a clean, systematic, and highly readable appearance across all devices. 

- **Headlines:** Set at 700 weight with slight negative letter-spacing to create a "dense" and powerful look for achievement titles and section headers.
- **Body:** Set at 400 weight with generous line height to ensure maximum legibility during movement.
- **Stats:** A custom `stat-display` role is used for primary performance metrics (e.g., BPM, Miles, Pace) to ensure they are the immediate focal point of the UI.
- **Labels:** Uppercase labels with increased letter-spacing are used for categorization and small metadata to distinguish them from actionable body text.

## Layout & Spacing
The layout follows a **8px square grid** system to ensure mathematical consistency. 

- **Mobile Strategy:** A 4-column fluid grid with 20px side margins. Elements should mostly span the full width or 2-column halves.
- **Spacing Rhythm:** Use `md` (16px) for internal padding within cards and `lg` (24px) to separate distinct content sections.
- **Density:** Information density should be moderate; white space (or "dark space") is used to prevent the user from feeling overwhelmed by complex data points.

## Elevation & Depth
This design system rejects heavy, muddy shadows in favor of **Glassmorphism** and **Tonal Layers**.

1.  **Level 0 (Background):** The base Slate (#0F172A) background.
2.  **Level 1 (Cards):** A slightly lighter surface or a semi-transparent blur (Backdrop Filter: blur 12px) with a subtle 1px inner border (10% white) to define edges.
3.  **Level 2 (Floating/Modals):** Elements that sit above the scroll must use a more pronounced glass effect with a soft, diffused shadow (0px 10px 30px rgba(0,0,0,0.5)).

Depth is primarily communicated through color luminosity and translucency rather than traditional skeuomorphic lifting.

## Shapes
The design system uses a **Rounded** shape language to feel approachable and modern.

- **Standard Elements:** Buttons and small input fields use a 0.5rem (8px) radius.
- **Cards & Containers:** All primary data cards and fitness modules use a **1rem (16px)** radius (`rounded-lg`), creating a soft, friendly silhouette that contrasts with the technical data inside.
- **Progress Bars:** Use fully rounded (pill-shaped) caps to denote movement and fluidity.

## Components

- **Buttons:** 
    - *Primary:* Solid Vibrant Green with white or dark-slate text. No shadow, 16px radius.
    - *Secondary:* Ghost style with a 1px Cyan border and subtle glass background.
- **Cards:** The hallmark of the system. Glassmorphic containers with 16px padding. Metrics inside should use the Primary or Secondary colors for the numerical values.
- **Chips/Badges:** Small, pill-shaped tags used for workout tags (e.g., "HIIT", "Strength"). Use low-opacity fills of the accent colors (e.g., 15% Green fill with 100% Green text).
- **Progress Rings:** Use Secondary (Cyan) for the track and Primary (Green) for the progress. Use a rounded stroke-cap for a premium feel.
- **Input Fields:** Darker than the background with a 1px border that glows (Cyan) when focused.
- **Charts:** Line charts should use a gradient stroke (Cyan to Green) with a soft glow effect beneath the line.