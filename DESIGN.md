---
name: Vivid Pulse
colors:
  surface: '#f9f9f7'
  surface-dim: '#dadad8'
  surface-bright: '#f9f9f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4f2'
  surface-container: '#eeeeec'
  surface-container-high: '#e8e8e6'
  surface-container-highest: '#e2e3e1'
  on-surface: '#1a1c1b'
  on-surface-variant: '#554334'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f1ef'
  outline: '#887361'
  outline-variant: '#dbc2ad'
  surface-tint: '#8c5000'
  primary: '#8c5000'
  on-primary: '#ffffff'
  primary-container: '#ff9500'
  on-primary-container: '#643700'
  inverse-primary: '#ffb874'
  secondary: '#006a62'
  on-secondary: '#ffffff'
  secondary-container: '#5ef6e6'
  on-secondary-container: '#006f66'
  tertiary: '#883ca6'
  on-tertiary: '#ffffff'
  tertiary-container: '#e18fff'
  on-tertiary-container: '#691a87'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcbf'
  primary-fixed-dim: '#ffb874'
  on-primary-fixed: '#2d1600'
  on-primary-fixed-variant: '#6a3b00'
  secondary-fixed: '#61f9e9'
  secondary-fixed-dim: '#3adccc'
  on-secondary-fixed: '#00201d'
  on-secondary-fixed-variant: '#005049'
  tertiary-fixed: '#f9d8ff'
  tertiary-fixed-dim: '#edb1ff'
  on-tertiary-fixed: '#320046'
  on-tertiary-fixed-variant: '#6e208c'
  background: '#f9f9f7'
  on-background: '#1a1c1b'
  surface-variant: '#e2e3e1'
  vibrant-orange: '#FF9500'
  soft-teal: '#40E0D0'
  playful-purple: '#9D50BB'
  warm-bg: '#F9F9F7'
  ink: '#1A1A1A'
typography:
  display-lg:
    fontFamily: Quicksand
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Quicksand
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Quicksand
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Quicksand
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

This design system is built on a foundation of energy, playfulness, and approachability. It departs from the rigid structures of corporate SaaS to embrace a "bubbly" aesthetic that feels community-driven and accessible. The design narrative centers on warmth and human connection, utilizing soft geometry and a vibrant palette to lower the barrier for user interaction.

The chosen style is a blend of **Soft Minimalism** and **Modern Tactile**. It features generous whitespace, large radius corners, and subtle depth through soft shadows rather than complex textures. The interface should feel "squishy" and inviting, encouraging engagement through physical metaphors like elevated cards and high-contrast, rounded buttons.

## Colors

The palette is anchored by a vibrant yellow-orange primary color, designed to draw attention and evoke optimism. To maintain a modern feel, the background is a warm-toned off-white rather than a stark sterile gray, providing a soft canvas for the energetic accents.

- **Primary (Orange):** Used for main actions, active states, and brand-critical highlights.
- **Secondary (Teal):** Used for success states, secondary features, and balance.
- **Tertiary (Purple):** Used for creative features, specialized tags, or community-centric elements.
- **Neutral (Warm White):** Used for the global background and container surfaces.

Text and high-contrast borders should use the "Ink" color to ensure legibility while maintaining the warmth of the overall system.

## Typography

The typography strategy pairs the friendly, rounded terminals of **Quicksand** for headlines with the clean, highly legible structure of **Plus Jakarta Sans** for body text. 

- **Headlines:** Should always use Quicksand with a bold or semi-bold weight to reinforce the playful brand identity.
- **Body Text:** Plus Jakarta Sans provides a contemporary feel that balances the roundness of the headlines, ensuring that long-form content remains easy to scan.
- **Labels:** Small labels and UI metadata use an increased font weight and slight letter spacing for clarity against the rounded UI elements.

## Layout & Spacing

The layout utilizes a **fluid grid** with an emphasis on generous white space to prevent the interface from feeling cluttered or "industrial." 

- **Grid:** A standard 12-column grid is used for desktop, collapsing to 1 column for mobile.
- **Spacing Rhythm:** Based on an 8px base unit. Components should use larger internal padding (e.g., 24px or 32px) to achieve the "bubbly" feel.
- **Breakpoints:**
  - **Mobile:** < 600px (16px side margins)
  - **Tablet:** 600px - 1024px (24px side margins)
  - **Desktop:** > 1024px (Up to 1200px max width)

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layers**. Instead of harsh borders, surfaces use soft, highly-diffused shadows with a slight warm tint (#000000 at 5-8% opacity with a high blur radius).

- **Level 0 (Base):** The warm white background.
- **Level 1 (Cards/Containers):** White surfaces with soft shadows, creating a "floating" effect.
- **Level 2 (Interactive):** Elements like buttons or active cards should have a slightly deeper shadow or a subtle lift effect on hover to simulate physical "squishiness."
- **Overlays:** Use a backdrop blur (glassmorphism) with a high transparency white tint to keep the interface feeling light and airy even when modals are present.

## Shapes

The shape language is the most distinctive part of the design system. All interactive elements use a **Pill-shaped (Level 3)** roundedness strategy. 

- **Standard Components:** Buttons and inputs use a 1rem (16px) radius or full pill-shape where appropriate.
- **Large Containers:** Cards and modals use a 2rem to 3rem radius to reinforce the approachable, non-intimidating aesthetic.
- **Icons:** Use line icons with a 2px stroke and rounded caps/joins to match the "soft" edges of the typography and components.

## Components

- **Buttons:** High-impact, fully rounded (pill-shaped). The primary button is vibrant orange with white text. Hover states should feature a subtle "scale-up" animation (e.g., scale 1.05) rather than just a color change.
- **Inputs:** Large, rounded fields with a 2px light gray border that turns primary orange on focus. Placeholder text should be soft and inviting.
- **Cards:** White backgrounds with a minimum 24px padding and a 32px corner radius. Use soft ambient shadows to separate them from the warm-white background.
- **Chips/Badges:** Small pill-shaped tags using secondary (teal) and tertiary (purple) colors with low-opacity backgrounds and high-saturation text.
- **Progress Bars:** Thick, rounded bars with the primary orange color for the fill, using a soft-gray background for the track.
- **Lists:** Items should be separated by whitespace rather than dividers. Each list item should feel like a subtle, clickable "tile" with a large corner radius.
- **Checkboxes/Radios:** Oversized and highly rounded. Use the primary orange for the "selected" state with a clear white checkmark or dot.