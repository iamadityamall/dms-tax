---
name: Institutional Trust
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
  on-surface-variant: '#3f4940'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#eff1f2'
  outline: '#6f7a70'
  outline-variant: '#bec9be'
  surface-tint: '#0b6d3c'
  primary: '#004d28'
  on-primary: '#ffffff'
  primary-container: '#006838'
  on-primary-container: '#8ee4a8'
  inverse-primary: '#83d99d'
  secondary: '#006b54'
  on-secondary: '#ffffff'
  secondary-container: '#81f8d1'
  on-secondary-container: '#007259'
  tertiary: '#6e3100'
  on-tertiary: '#ffffff'
  tertiary-container: '#924300'
  on-tertiary-container: '#ffc5a4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#9ef5b8'
  primary-fixed-dim: '#83d99d'
  on-primary-fixed: '#00210e'
  on-primary-fixed-variant: '#00522b'
  secondary-fixed: '#81f8d1'
  secondary-fixed-dim: '#63dbb6'
  on-secondary-fixed: '#002117'
  on-secondary-fixed-variant: '#00513e'
  tertiary-fixed: '#ffdbc8'
  tertiary-fixed-dim: '#ffb68b'
  on-tertiary-fixed: '#321200'
  on-tertiary-fixed-variant: '#753400'
  background: '#f8fafb'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  mint-bg: '#E6F4F1'
  card-white: '#FFFFFF'
  text-charcoal: '#1A1A1A'
  border-neutral: '#DDE2E5'
  status-green-bg: '#E6F0EA'
  status-orange-bg: '#FEF1E9'
typography:
  display-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  headline-md-mobile:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 22px
  title-sm:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-xs:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 12px
  margin-page: 24px
  card-padding: 16px
  sidebar-width: 240px
---

## Brand & Style

This design system is engineered for the "Centralized Tax Repository & Query Management System," prioritizing absolute reliability, professional rigor, and high-stakes operational accuracy. The brand personality is **authoritative, structured, and resilient**, reflecting the institutional weight of IDBI Bank.

The design style is **Corporate / Modern**, specifically optimized for enterprise-grade information density. It follows a "Compact Ledger" philosophy—balancing extreme data utility with visual clarity. The aesthetic is utilitarian and disciplined, utilizing a rigid grid and a conservative color application to ensure focus remains on complex financial workflows and regulatory compliance.

## Colors

The palette is strictly functional, utilizing high-contrast pairings to ensure professional legibility in data-heavy environments.

- **Primary Green (#006838):** The core brand identifier, used for the global navigation sidebar and structural branding.
- **Teal-Green (#009B7A):** The action color, used for primary buttons, active links, and interactive states to provide a distinct visual path for users.
- **Institutional Orange (#FF7A00):** An accent color used strictly for focus states, high-priority status highlights, and critical alerts.
- **Neutral Layers:** The system employs **#F7F9FA** for the main page canvas and **#FFFFFF** for cards and tables to create subtle depth without relying on heavy shadows.

## Typography

The system utilizes **Inter** for its neutral tone and exceptional legibility at small sizes. The typographic scale is condensed to support high information density required for tax repository management.

- **Legibility:** Primary body text is set at 14px, with 13px utilized for dense table rows and secondary metadata.
- **Numeric Data:** For all financial tables and tax values, utilize `tabular-nums` (monospaced numbers) to ensure columns align perfectly for rapid scanning.
- **Hierarchy:** Use semi-bold (600) for labels and headers to provide a clear distinction from regular data values.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to ensure complex dashboard widgets and data tables remain predictable across sessions.

- **Grid System:** A 12-column grid with 12px gutters. Components should span multiples of these columns to maintain vertical rhythm.
- **Density:** Spacing is built on a 4px module. Vertical padding in tables and lists should be kept tight (8px-12px) to maximize the amount of information visible without scrolling.
- **Breakpoints:**
  - **Desktop (1280px+):** Fixed sidebar (240px) with centered or fluid content area.
  - **Tablet (768px - 1279px):** Sidebar collapses to icons only; margins reduce to 16px.
  - **Mobile (< 767px):** Single column stack; margins reduce to 12px; navigation moves to a top bar with a hamburger menu.

## Elevation & Depth

To maintain a flat, institutional banking aesthetic, the design system minimizes the use of shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Tiering:** Depth is communicated by placing #FFFFFF cards on a #F7F9FA background. This creates enough contrast to define containers without adding visual "weight."
- **Outlines:** All containers, inputs, and cards use a 1px border (#DDE2E5). This provides a crisp, "blueprint" feel that suggests precision.
- **Soft Shadows:** Shadows are reserved exclusively for transient elements like dropdowns, tooltips, or modals. Use a single, low-opacity shadow: `0px 4px 12px rgba(0, 0, 0, 0.08)`.

## Shapes

The shape language is **Soft (Level 1)**. This conservative approach balances modern UI trends with the traditional stability expected from a banking institution.

- **Component Corners:** A standard 4px radius is applied to buttons, input fields, and cards.
- **Selection & Focus:** Focus rings should follow the 4px radius and use the Institutional Orange (#FF7A00) for high visibility.
- **Badges:** Status badges use a slightly higher roundedness (8px) to differentiate them from interactive buttons.

## Components

### Buttons
- **Primary:** Brighter Teal-Green (#009B7A) with white text. 4px corner radius. High density (32-36px height).
- **Secondary:** Outlined with a 1px Teal-Green border and text.
- **Accent:** Institutional Orange (#FF7A00) reserved for "Submit Query" or critical error-correction actions.

### Data Tables
- **Header:** Light Mint (#E6F4F1) or subtle grey (#F1F3F5) background with 12px bold labels.
- **Rows:** 1px bottom border only. Hover states use #F7F9FA. Row height should be compact (approx. 40px).

### Input Fields
- **Default:** White background, 1px grey border, 14px text.
- **Focus:** 1px border shift to Primary Green (#006838) or Orange for critical fields.
- **Labels:** 12px Semi-bold charcoal text positioned above the field with 4px spacing.

### Status Indicators
- **Style:** Small badges with a light tinted background and dark text of the same hue (e.g., Success: #E6F0EA background with #006838 text).

### Application Shell
- **Header:** White background, thin bottom border. Must include the IDBI Bank logo (left) and "Centralized Tax Repository & Query Management System" in 16px Semi-bold charcoal.
- **Sidebar:** Solid Deep Green (#006838) background. Icons should be white with 70% opacity for inactive and 100% for active states.