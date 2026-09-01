---
name: Modern Financial Integrity
colors:
  surface: '#f8fafb'
  surface-dim: '#d8dadb'
  surface-bright: '#f8fafb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f5'
  surface-container: '#eceeef'
  surface-container-high: '#e6e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#3d4944'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#eff1f2'
  outline: '#6d7a74'
  outline-variant: '#bccac2'
  surface-tint: '#006b54'
  primary: '#006952'
  on-primary: '#ffffff'
  primary-container: '#008468'
  on-primary-container: '#f5fff8'
  inverse-primary: '#63dbb6'
  secondary: '#54615f'
  on-secondary: '#ffffff'
  secondary-container: '#d7e5e2'
  on-secondary-container: '#5a6765'
  tertiary: '#994034'
  on-tertiary: '#ffffff'
  tertiary-container: '#b8584a'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#81f8d1'
  primary-fixed-dim: '#63dbb6'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#00513e'
  secondary-fixed: '#d7e5e2'
  secondary-fixed-dim: '#bcc9c7'
  on-secondary-fixed: '#121e1c'
  on-secondary-fixed-variant: '#3d4947'
  tertiary-fixed: '#ffdad4'
  tertiary-fixed-dim: '#ffb4a8'
  on-tertiary-fixed: '#410100'
  on-tertiary-fixed-variant: '#7d2c21'
  background: '#f8fafb'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  idbi-deep: '#00836C'
  idbi-accent: '#F16522'
  text-primary: '#222222'
  white: '#FFFFFF'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  sidebar-width: 260px
  sidebar-indent: 12px
  container-margin: 24px
  gutter: 16px
  component-padding-x: 16px
  component-padding-y: 12px
---

## Brand & Style
The design system is engineered to project stability, accessibility, and modern banking efficiency. It targets a broad demographic of retail and corporate users who prioritize clarity and speed in their financial management. 

The aesthetic is **Corporate Modern**, leaning into a structured, highly legible interface that minimizes cognitive load. By utilizing a restrained color palette dominated by the specific brand green and soft neutrals, the system creates an environment of calm authority. Elements are characterized by subtle depth, clear boundaries, and professional precision, eschewing decorative flourishes in favor of functional clarity.

## Colors
The palette is strictly anchored in the IDBI brand ecosystem. 

- **Primary Green (#009B7A):** Used for primary actions, branding, and active navigational elements. 
- **Secondary Light Green (#E6F4F1):** Utilized for active states, message bubbles, and background highlights to provide contrast without the harshness of high-saturation colors.
- **Workspace Light Grey (#F7F9FA):** The foundation for all application backgrounds to reduce eye strain.
- **Surface White (#FFFFFF):** Reserved for card containers and input backgrounds to create a "lifted" hierarchy.
- **Prohibited:** No shades of blue, purple, or navy are to be used in any capacity, ensuring clear differentiation from competitors.

## Typography
The system uses **Montserrat** as the primary typeface to ensure a clean, geometric, and professional appearance. 

Headlines should use SemiBold or Bold weights to establish a clear hierarchy, while body text remains at Regular weight for maximum legibility in data-dense tables and long-form financial statements. Labels and small identifiers use a slightly increased letter spacing and a medium-to-bold weight to ensure readability at smaller scales. Avoid any condensed variants to maintain the approachable banking feel.

## Layout & Spacing
The layout follows a **Fixed-Fluid Hybrid** model. The sidebar is fixed at 260px, while the main content area expands to fill the remaining screen real estate.

- **Sidebar Structure:** Navigation items feature a 12px indentation for nested levels, ensuring clear visual nesting.
- **Grid:** A 12-column grid is used for dashboard layouts with 16px gutters.
- **Padding:** Standardized padding of 12px (vertical) and 16px (horizontal) is applied to interactive elements to ensure a touch-friendly interface.
- **Breakpoints:** Transitions occur at 768px (Mobile to Tablet) and 1280px (Tablet to Desktop). On mobile, the sidebar collapses into a hamburger menu or bottom navigation bar.

## Elevation & Depth
Depth is achieved through **Low-contrast outlines** rather than aggressive shadows. 

- **Cards:** Use a white background with a 1px border (#E0E4E6) and a very soft, diffused shadow (0px 2px 4px rgba(0,0,0,0.04)) to create a subtle lift from the Workspace Grey background.
- **Active States:** Elevation is conveyed through color shifts (IDBI Green) rather than increased shadow depth.
- **Layering:** Modals and overlays use a 15% opacity black backdrop with a centered, high-radius container to focus user attention.

## Shapes
The design system employs a **Soft (0.25rem)** rounding strategy. This provides a professional balance—avoiding the clinical feel of sharp corners while maintaining the serious tone required for a banking institution.

- **Standard Buttons & Inputs:** 4px (0.25rem) corner radius.
- **Cards & Larger Containers:** 8px (0.5rem) corner radius.
- **Status Pills:** Fully rounded (pill-shaped) to distinguish them from actionable buttons.

## Components
- **Buttons:** Primary buttons use #009B7A with white text. Secondary buttons use #E6F4F1 with #009B7A text. Ghost buttons use no fill with a primary green border.
- **Inputs:** IDBI-styled inputs feature a white background, 1px grey border, and 4px radius. Upon focus, the border transitions to IDBI Green with a subtle 2px outer glow of the same color.
- **Cards:** Content is housed in white cards. These must have a consistent internal padding of 24px.
- **Sidebar Icons:** Use a consistent 20px size with a stroke weight that matches the Montserrat Medium font weight. Active icons should transition to IDBI Green.
- **Chips/Status:** Use #E6F4F1 for "neutral" or "info" statuses, while maintaining high-contrast text for accessibility.
- **Lists:** Data lists should use alternating row highlights or subtle dividers (#E0E4E6) to maintain vertical rhythm in complex tables.