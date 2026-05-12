---
name: Fintech Design System
colors:
  surface: '#fcf8fa'
  surface-dim: '#dcd9db'
  surface-bright: '#fcf8fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f5'
  surface-container: '#f0edef'
  surface-container-high: '#eae7e9'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#45464d'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#0058be'
  on-secondary: '#ffffff'
  secondary-container: '#2170e4'
  on-secondary-container: '#fefcff'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#0b1c30'
  on-tertiary-container: '#75859d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#fcf8fa'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The brand personality is rooted in institutional stability blended with the agility of a modern technology startup. The design system prioritizes a **Modern Corporate** aesthetic, emphasizing precision, clarity, and "high-integrity" visuals. It targets business owners and financial operators who require a tool that feels as secure as a traditional bank but as intuitive as a consumer app.

The UI avoids decorative clutter, opting for a clean, card-based architecture. It leverages generous whitespace to reduce cognitive load during complex financial tasks. Visual interest is generated through purposeful color accents and ultra-refined motion rather than ornamental graphics.

## Colors
The palette is engineered for professional trust and clear action hierarchy.
- **Deep Navy (#0F172A):** Used for primary headings, sidebars, and high-level navigation to establish authority.
- **Vibrant Blue Accents (#3B82F6 / #2563EB):** Reserved for primary actions (CTAs), focus states, and progress indicators to draw the eye to interactive elements.
- **Soft Slate Grays:** A range of neutrals used for secondary text, borders, and icon fills to create subtle contrast without harshness.
- **Functional Colors:** Standardized semantic colors for status (Success Green, Warning Amber, Error Red) are slightly desaturated to maintain the high-end professional feel.

## Typography
This design system utilizes **Hanken Grotesk** for headings to provide a contemporary, sharp edge that distinguishes the platform from more generic enterprise tools. **Inter** is used for all body text and UI labels due to its exceptional legibility at small sizes and extensive character support for financial data.

- **Scale:** High contrast between headings and body text to create clear information hierarchy.
- **Numerical Data:** For tabular data and balance displays, use `font-variant-numeric: tabular-nums` to ensure financial figures align vertically.
- **Weights:** Use Semibold (600) for interactive labels and Bold (700) sparingly for display headlines.

## Layout & Spacing
The layout follows a **Fixed-Grid** logic for large screens (1280px max-width) to ensure financial dashboards remain readable and organized. 

- **Grid:** A 12-column system with a 24px gutter. 
- **Rhythm:** An 8px linear scale (referenced as 0.5rem units) governs all padding and margins to maintain consistent vertical and horizontal rhythm.
- **Card-Based Architecture:** Information is grouped into distinct white cards against a light slate background (`#F8FAFC`).
- **Mobile Adaptivity:** On mobile devices, side margins shrink to 16px, and 12-column desktop layouts reflow into a single column. Cards transition from having visible margins to full-width "edge-to-edge" containers with subtle bottom borders.

## Elevation & Depth
Depth is created through **Ambient Shadows** and **Tonal Layering** rather than heavy outlines. 

- **Resting State:** Primary cards use a very soft, diffused shadow: `0 1px 3px rgba(15, 23, 42, 0.03), 0 4px 6px rgba(15, 23, 42, 0.05)`.
- **Hover State:** Interactive cards lift slightly with a more pronounced shadow: `0 10px 15px rgba(15, 23, 42, 0.08)`.
- **Depth Levels:**
  - **Level 0 (Background):** Soft slate (`#F8FAFC`).
  - **Level 1 (Cards):** Pure white surface with soft shadow.
  - **Level 2 (Modals/Popovers):** Pure white with high-diffusion shadow and 1px border in slate-200.

## Shapes
The shape language is defined as **Rounded**, utilizing a consistent 8px to 12px radius system to soften the "corporate" edge while remaining professional.

- **Standard Elements (8px):** Buttons, input fields, and small UI components.
- **Large Containers (12px):** Dashboard cards, modal containers, and feature sections.
- **Pill (Full Round):** Used exclusively for status chips (e.g., "Paid", "Pending") and notification badges.

## Components
- **Buttons:** Primary buttons use the Vibrant Blue background with white text. Secondary buttons use a white background with a 1px slate-200 border. Both feature an 8px corner radius and a subtle 1px inner-top highlight for a slightly tactile feel.
- **Input Fields:** Default state is a white background with a slate-200 border. The **Focus State** is critical: a 1px vibrant blue border with a 3px soft blue outer glow (`ring-offset`).
- **Cards:** White surfaces with 12px rounded corners. Headers within cards should have a subtle 1px bottom border in slate-100 to separate title from content.
- **Chips/Badges:** Small, pill-shaped elements with low-opacity background colors (e.g., Success Green at 10% opacity) and high-contrast text for status indicators.
- **Lists:** Data tables and lists use "zebra striping" on hover rather than permanent alternating colors. Row heights are generous (min-height: 56px) to maintain the high-end startup feel.
- **Progress Bars:** Use a thick 8px track in slate-100 with a vibrant blue fill, featuring rounded caps.