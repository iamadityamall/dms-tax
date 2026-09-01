---
name: Institutional Trust Design System
colors:
  surface: '#FFFFFF'
  surface-dim: '#dadadc'
  surface-bright: '#f9f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f6'
  surface-container: '#eeeef0'
  surface-container-high: '#e8e8ea'
  surface-container-highest: '#e2e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#3d4944'
  inverse-surface: '#2f3133'
  inverse-on-surface: '#f0f0f3'
  outline: '#6d7a74'
  outline-variant: '#bccac2'
  surface-tint: '#006b54'
  primary: '#006952'
  on-primary: '#ffffff'
  primary-container: '#008468'
  on-primary-container: '#f5fff8'
  inverse-primary: '#63dbb6'
  secondary: '#914c00'
  on-secondary: '#ffffff'
  secondary-container: '#ff8a00'
  on-secondary-container: '#613100'
  tertiary: '#525f5d'
  on-tertiary: '#ffffff'
  tertiary-container: '#6a7775'
  on-tertiary-container: '#f3fffc'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#81f8d1'
  primary-fixed-dim: '#63dbb6'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#00513e'
  secondary-fixed: '#ffdcc4'
  secondary-fixed-dim: '#ffb77f'
  on-secondary-fixed: '#2f1500'
  on-secondary-fixed-variant: '#6f3900'
  tertiary-fixed: '#d7e5e2'
  tertiary-fixed-dim: '#bcc9c7'
  on-tertiary-fixed: '#121e1c'
  on-tertiary-fixed-variant: '#3d4947'
  background: '#f9f9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e2e2e5'
  page-bg: '#F5F7F8'
  success: '#009B7A'
  pending: '#FF8A00'
  critical: '#D32F2F'
  info: '#0288D1'
  inactive: '#9E9E9E'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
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
  unit: 4px
  gutter-desktop: 24px
  margin-desktop: 32px
  margin-mobile: 16px
  card-padding: 24px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is tailored for a premier enterprise banking experience, balancing the heritage of a established financial institution with the agility of modern fintech. The brand personality is **authoritative, precise, and transparent**, aiming to evoke a sense of absolute security and professional efficiency.

The design style is **Corporate / Modern** with a high-density information architecture. It prioritizes clarity and functional hierarchy over decorative elements. The aesthetic utilizes a "Clean Enterprise" approach—leveraging a light, airy background with high-contrast surfaces to ensure that complex financial data remains legible and actionable. The overall feel is one of institutional permanence, delivered through a structured, grid-based layout and a refined color application.

## Colors

The palette is anchored by a **Primary Green (#009B7A)**, which signifies growth and trust. This is used for global headers, primary actions, and branding elements. 

- **Primary Green:** The cornerstone of the identity. Used for high-level navigation and primary interactive states.
- **Selective Orange:** An intentional accent color reserved for high-urgency notifications, primary CTAs in marketing contexts, or specific status highlights. It should not exceed 5% of the total UI real estate.
- **Light Green Surface:** Used for active state backgrounds in sidebars and subtle highlights to provide a cohesive brand feel without the heaviness of the primary green.
- **Surface & Background:** A subtle distinction is made between the **Page Background (#F5F7F8)** and **Surface (#FFFFFF)** cards to create a natural layering effect.
- **Semantic Statuses:** Use a "Light Background / Dark Text" pattern for status badges (e.g., a pale red background with dark red text for critical alerts) to maintain high readability within dense data tables.

## Typography

The design system exclusively uses **Inter** for its neutral, highly legible characteristics. In an enterprise banking context, the typography must remain "invisible"—facilitating the reading of numbers and labels without stylistic distraction.

- **Numeric Data:** Ensure the use of tabular numsets where possible to keep columns of figures perfectly aligned in banking ledgers.
- **Hierarchy:** Use bold weights (700) sparingly for primary headlines and medium weights (500-600) for interactive labels.
- **Contrast:** Body text should always utilize the Dark Charcoal (#1A1C1E) for maximum accessibility against white surfaces.
- **Mobile Adaptivity:** Large display titles are reduced for mobile to ensure account balances and transaction details remain visible "above the fold."

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop to ensure a consistent, professional viewing experience on large monitors, transitioning to a fluid model for tablet and mobile devices.

- **Grid Model:** 12-column grid for desktop (1440px max-width), 8-column for tablet, and 4-column for mobile.
- **Density:** The system is designed for **High Visual Density**. Spacing is compact to allow for maximum data visibility, but structured through a 4px base unit to prevent a cluttered appearance.
- **Layout Rhythm:** Use `stack-md (16px)` for internal element spacing within cards and `stack-lg (32px)` to separate distinct functional modules on a page.

## Elevation & Depth

To convey a sense of security and stability, the design system avoids trendy, deep shadows in favor of **Tonal Layers** and **Low-contrast outlines**.

- **Surface Tiering:** Depth is primarily created by placing white surface cards (`#FFFFFF`) on the off-white page background (`#F5F7F8`).
- **Outlines:** All containers and interactive inputs use a subtle 1px border. This "Ghost Border" technique defines boundaries without the visual "weight" of heavy shadows.
- **Shadows:** Reserved only for floating elements like dropdown menus or modals. These should be "Ambient Shadows"—extremely soft (10-15% opacity), large blur radius, and no spread, creating a subtle lift rather than a harsh drop.

## Shapes

The shape language is **Rounded (Level 2)**. This subtle rounding (8px to 12px) balances the rigid, professional nature of banking with a modern, user-friendly touch.

- **Components:** Standard buttons and input fields utilize an 8px radius.
- **Containers:** Large surface cards and modals utilize a 12px radius (`rounded-lg`) to provide a clear visual distinction from smaller UI elements.
- **Consistency:** Avoid pill-shaped buttons; maintaining a rectangular-but-softened profile reinforces the "Institutional Trust" narrative.

## Components

### Header & Sidebar
- **Header:** Use the Deep Green (#009B7A) for the global header. Icons and text must be pure white.
- **Sidebar:** Light theme. Use White background with a 1px right-border. Active states should use the Light Green (#E6F4F1) for the background and Primary Green for the text/icon, paired with a 4px vertical "active bar" on the far left.

### Buttons
- **Primary:** Solid Green background, white text, 8px radius.
- **Accent:** Solid Orange (FF8A00) used only for critical path completion (e.g., "Confirm Transfer").
- **Secondary/Ghost:** 1px Green border with Green text.

### Form Elements
- **Inputs:** White background, 1px border (#E0E0E0). On focus, the border shifts to Primary Green with a soft green outer glow (2px).
- **Checkboxes/Radios:** Use Primary Green for selected states.

### Cards & Tables
- **Cards:** White background, 12px radius, 1px subtle border. No shadow unless hovering.
- **Tables:** Enterprise-grade density. Use `body-sm` for row data. Alternate row striping using the Light Green at 20% opacity for better scannability in large datasets.

### Status Indicators
- **Semantic Chips:** Rounded-full (pill) badges with high-contrast text against a desaturated version of the status color (e.g., Success badge: #E6F4F1 background with #009B7A text).