---
name: Institutional Fidelity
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
  on-surface-variant: '#404941'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#eff1f2'
  outline: '#707970'
  outline-variant: '#c0c9bf'
  surface-tint: '#296a42'
  primary: '#003419'
  on-primary: '#ffffff'
  primary-container: '#004d28'
  on-primary-container: '#7bbd8e'
  inverse-primary: '#92d6a4'
  secondary: '#016b54'
  on-secondary: '#ffffff'
  secondary-container: '#9bf0d3'
  on-secondary-container: '#0c7058'
  tertiary: '#4c2000'
  on-tertiary: '#ffffff'
  tertiary-container: '#6e3100'
  on-tertiary-container: '#ff944d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#adf2bf'
  primary-fixed-dim: '#92d6a4'
  on-primary-fixed: '#00210e'
  on-primary-fixed-variant: '#08522c'
  secondary-fixed: '#9ef3d6'
  secondary-fixed-dim: '#82d7ba'
  on-secondary-fixed: '#002118'
  on-secondary-fixed-variant: '#00513f'
  tertiary-fixed: '#ffdbc8'
  tertiary-fixed-dim: '#ffb68b'
  on-tertiary-fixed: '#321200'
  on-tertiary-fixed-variant: '#753400'
  background: '#f8fafb'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  status-green-bg: '#E6F0EA'
  status-orange-bg: '#FEF1E9'
  mint-bg: '#E6F4F1'
  text-charcoal: '#1A1A1A'
  border-neutral: '#DDE2E5'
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
The brand identity is rooted in **Corporate Modernism**, specifically tailored for high-stakes financial and tax administration. It evokes a sense of "Institutional Fidelity"—a feeling of absolute precision, security, and organized scale. 

The visual style is characterized by a "High-Utility Professionalism." It utilizes a structured, information-dense layout that avoids visual clutter through a strict color hierarchy and systematic grid. The primary emotional response is one of calm control over complex data. It borrows from Material Design 3 for its functional surfaces but injects a distinct "banking" gravitas through deep forest greens and sharp, high-contrast secondary accents.

## Colors
The palette is dominated by **IDBI Primary Green (#004d28)**, which serves as the anchor for the sidebar and primary actions, providing a sense of stability. 

- **Primary:** Deep forest green for high-level navigation and primary calls to action.
- **Secondary:** A lighter teal-green used for "Success" states and secondary information markers.
- **Tertiary:** A vivid orange used sparingly for "Pending" states, notifications, and accents that require immediate attention without signaling "Error."
- **Neutral:** A cool-toned background (#f8fafb) with clean white containers to maintain high legibility.
- **Functional Tints:** Soft background tints (Mint, Orange-Wash, Green-Wash) are used for semantic labeling (e.g., status badges) to ensure the interface remains accessible and scannable.

## Typography
The system uses **Inter** exclusively to ensure a utilitarian, neutral, and highly legible experience across dense data sets. 

The hierarchy is strictly enforced:
- **Display styles** are reserved for page titles and large KPI numbers to provide immediate context.
- **Title styles** use semibold weights for card headers and table rows to aid scanning.
- **Label styles** are often used in uppercase with tracking for secondary metadata or status indicators.
- **Body styles** are kept lean (13px-14px) to maximize information density while maintaining comfortable line heights.

## Layout & Spacing
The system utilizes a **12-column Fluid Grid** for the main content area, with a **Fixed Sidebar** navigation.

- **Breakpoints:** The layout transitions from a single column (Mobile) to a stacked bento grid (Tablet/Laptop) and finally to a multi-column dashboard on XL screens (1280px+).
- **Rhythm:** A 4px base unit controls all internal spacing. Gutters between cards are set to 12px to maintain a tight, efficient relationship between data blocks, while page margins are a generous 24px to provide "breathing room" against the screen edges.
- **Sidebar:** A fixed 240px width ensures navigation is always accessible without infringing significantly on data visualization space.

## Elevation & Depth
The system uses **Tonal Layers and Ambient Shadows** to define hierarchy. 

- **Surface 0:** The global background is a cool light-gray (#f8fafb).
- **Surface 1 (Cards):** Pure white (#ffffff) containers use a `shadow-sm` (subtle 1-2px blur) to appear slightly lifted.
- **Interactive Surfaces:** Active sidebar items and buttons utilize high-contrast fills rather than shadows to denote priority.
- **Hover States:** Cards use a `shadow-md` on hover to provide tactile feedback without utilizing excessive depth or blur, maintaining the "flat-professional" aesthetic.

## Shapes
The shape language is **Soft & Geometric**. 

- **Containers:** Cards and large blocks use an 8px (0.5rem) or 12px (0.75rem) radius to soften the high-density information.
- **Interactive Elements:** Buttons and input fields use a consistent 4px (0.25rem) radius for a sharper, more precise feel.
- **Status Pills:** Small badges utilize "Full" rounding (pill-shaped) to distinguish them from structural elements like buttons or cards.

## Components
- **Buttons:** 
  - *Primary:* Solid forest green, white text, 4px radius. 
  - *Secondary:* Soft gray fill (#e6e8e9) with charcoal text.
  - *Tertiary:* Ghost style or tinted background (e.g., orange-tint for "File Now") to suggest urgency.
- **Data Tables:** Use a header with a tinted background (Mint #E6F4F1) and 1px horizontal borders (#eceeef) to separate records.
- **KPI Cards:** Feature a "Ghost Icon" background (large material icon at 10% opacity) in the corner to provide visual categorization.
- **Sidebar Nav:** High-contrast active state with a 4px left-border in Tertiary Orange and a tonal background shift.
- **Badges:** Small, pill-shaped, using a light background tint of the status color with a centered 6px dot of the solid status color.
- **Inputs:** Clean borders (#DDE2E5) with a light-gray background (#f2f4f5) to differentiate the field from the card surface.