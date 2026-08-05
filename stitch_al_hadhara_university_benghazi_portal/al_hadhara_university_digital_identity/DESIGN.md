---
name: Al-Hadhara University Digital Identity
colors:
  surface: '#f8f9ff'
  surface-dim: '#ccdbf4'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dde9ff'
  surface-container-highest: '#d5e3fd'
  on-surface: '#0d1c2f'
  on-surface-variant: '#43474e'
  inverse-surface: '#233144'
  inverse-on-surface: '#ebf1ff'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#455f88'
  primary: '#002045'
  on-primary: '#ffffff'
  primary-container: '#1a365d'
  on-primary-container: '#86a0cd'
  inverse-primary: '#adc7f7'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#1d2123'
  on-tertiary: '#ffffff'
  tertiary-container: '#333638'
  on-tertiary-container: '#9c9fa1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#adc7f7'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0d1c2f'
  surface-variant: '#d5e3fd'
typography:
  display-lg:
    fontFamily: Cairo
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Cairo
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Cairo
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Cairo
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Cairo
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Cairo
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base-unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The design system for Al-Hadhara University - Benghazi Branch is built upon the pillars of **Heritage, Excellence, and Innovation**. It aims to evoke a sense of prestigious academic authority while remaining accessible to a modern student body. 

The aesthetic follows a **Modern Academic** movement: a blend of high-end corporate reliability and contemporary digital clarity. It utilizes generous white space to facilitate focus and deep, rich tones to signify stability. The interface should feel "architectural"—structured, intentional, and enduring. Motion should be used sparingly but with high quality, utilizing smooth, physics-based transitions that mimic the weight and grace of a physical campus.

## Colors
The palette is centered on a foundation of **Deep Academic Blue**, representing trust and intellectual depth. **Heritage Gold** is used exclusively for highlights, call-to-actions, and accents that denote achievement or high-value information.

- **Primary (Deep Blue):** Used for navigation, headers, and primary buttons.
- **Secondary (Gold):** Used for micro-interactions, active states, and decorative "prestige" lines.
- **Neutral Scale:** A range of cool grays (Slate) to maintain a professional atmosphere without feeling stark black-and-white.
- **Surface Strategy:** In Light Mode, surfaces are predominantly white with Slate-50 backgrounds. In Dark Mode, surfaces use a deep navy tint (#0f172a) rather than pure black to maintain the professional brand identity.

## Typography
Cairo is selected for its exceptional legibility and modern geometric structure, which bridges the gap between traditional calligraphic roots and contemporary digital interfaces.

- **Headlines:** Use Bold and Semi-Bold weights. Tracking should be slightly tightened for Display sizes to create a "locked-in" editorial feel.
- **Body Text:** Use Regular weight with a generous line height (1.6) to ensure long-form academic content remains readable.
- **Labels:** Use uppercase (where applicable) or Semi-Bold with increased tracking for metadata, breadcrumbs, and tags to create a distinct visual hierarchy from body copy.

## Layout & Spacing
The design system employs a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The layout philosophy is "Content First," prioritizing vertical rhythm and clear separation of sections.

- **Rhythm:** All spacing (padding, margins, gaps) must be multiples of 8px.
- **Sectioning:** Large sections of content should be separated by 80px to 120px of vertical whitespace to allow the eye to rest.
- **Alignment:** Right-to-Left (RTL) is the primary orientation. Content should be logically grouped into containers with a maximum width of 1280px to prevent excessive line lengths on ultra-wide monitors.

## Elevation & Depth
This design system uses **Tonal Layers** and **Ambient Shadows** to create a structured hierarchy without visual clutter.

- **Surfaces:** Use a subtle 1px border (#e2e8f0 in light mode) on cards to define boundaries, supplemented by a very soft, diffused shadow (Blur 20px, Opacity 4%) for interactive elements.
- **Depth Levels:**
  - **Level 0 (Background):** Flat.
  - **Level 1 (Cards/Sections):** Subtle border + minimal shadow.
  - **Level 2 (Dropdowns/Modals):** Medium shadow with a slight vertical offset to simulate "floating" over the page.
- **Glassmorphism:** Reserved exclusively for the global navigation bar (10px backdrop blur, 80% opacity) to maintain context while scrolling through high-quality photography.

## Shapes
The shape language is **Soft** and professional. While sharp corners feel too aggressive and fully rounded "pill" shapes feel too casual/playful, the 0.25rem (4px) to 0.75rem (12px) range provides a modern, approachable sophistication.

- **Standard Elements:** Buttons and small inputs use a 4px radius.
- **Container Elements:** Large cards and informational modals use an 8px or 12px radius to soften the overall layout.
- **Photography:** Images should feature the same 8px radius to integrate seamlessly with the UI components.

## Components
- **Buttons:** Primary buttons are Solid Deep Blue with white text. Secondary buttons are Outlined Gold. On hover, primary buttons should have a subtle scale-up (1.02x) and a slight increase in shadow depth.
- **Cards:** Academic cards feature a 1px border and a gold top-accent-line (2px) for "Featured" items. Content is padded by 24px.
- **Navigation:** The main menu uses a clean, horizontal layout with gold underlines for active states. On mobile, a full-screen overlay with staggered text animations (Framer Motion) should be used.
- **Input Fields:** Minimalist design with a 1px bottom border that transforms into a full-height focus state in Deep Blue.
- **Chips/Tags:** Used for academic categories (e.g., "Engineering", "Enrollment Open"). These use low-saturation background tints of the primary color with bolded text for readability.
- **Photography Treatment:** All institutional photography should have a slight "cool" temperature adjustment to align with the Deep Blue brand color.