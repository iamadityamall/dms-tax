---
name: Institutional Green Design System
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#3f4940'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#6f7a70'
  outline-variant: '#bec9be'
  surface-tint: '#0b6d3c'
  primary: '#004d28'
  on-primary: '#ffffff'
  primary-container: '#006838'
  on-primary-container: '#8ee4a8'
  inverse-primary: '#83d99d'
  secondary: '#57605d'
  on-secondary: '#ffffff'
  secondary-container: '#dbe5e0'
  on-secondary-container: '#5d6663'
  tertiary: '#434343'
  on-tertiary: '#ffffff'
  tertiary-container: '#5b5a5a'
  on-tertiary-container: '#d4d2d1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#9ef5b8'
  primary-fixed-dim: '#83d99d'
  on-primary-fixed: '#00210e'
  on-primary-fixed-variant: '#00522b'
  secondary-fixed: '#dbe5e0'
  secondary-fixed-dim: '#bfc9c4'
  on-secondary-fixed: '#141d1b'
  on-secondary-fixed-variant: '#3f4945'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e3e2e2'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  sidebar-width: 260px
  container-max: 1440px
---

## Brand & Style

This design system is engineered for a high-stakes enterprise tax and compliance environment. The visual narrative balances **institutional trust** with **modern administrative efficiency**. It utilizes a "Corporate Modern" aesthetic—characterized by clean, structured layouts, ample white space, and a disciplined color application that avoids unnecessary visual noise.

The style prioritizes clarity and information density, using card-based architecture to organize complex regulatory data. The emotional response is one of stability, precision, and authority, ensuring users feel confident while navigating critical financial documentation.

## Colors

The palette is strictly governed by the primary brand green, eliminating all traces of blue or cool-toned purples to maintain brand purity.

- **Primary Green (#006838):** Used for primary actions, branding, and active indicators. It represents growth and institutional legacy.
- **Surface Green (#E6F0EB):** A light-green tint reserved for active navigation states, highlighting selected list items, and soft backgrounds for success badges.
- **Grayscale Hierarchy:** High-contrast blacks (#1D1D1D) are used for headlines to ensure maximum readability, while neutral grays (#717171) handle secondary metadata and labels.
- **Pure Backgrounds:** High-use areas utilize a pure white surface against a slightly off-white application background to create subtle depth without relying on heavy color blocks.

## Typography

The typography system employs a dual-sans-serif pairing to distinguish between structural hierarchy and data consumption.

- **Manrope (Headlines):** Used for page titles and section headers. Its geometric but refined construction provides a modern, fintech-adjacent feel that commands attention.
- **Hanken Grotesk (Body & Interface):** Selected for its exceptional legibility at small sizes. It handles the bulk of the application's data, forms, and secondary navigation items.
- **Scale:** On mobile devices, `display-lg` should scale down to 24px to prevent horizontal overflow, while maintaining the 700 weight for hierarchy.

## Layout & Spacing

The layout follows a **Fixed-Fluid Hybrid** model. A static sidebar navigation (260px) provides persistent access to global functions, while the content area utilizes a fluid grid that caps at 1440px for desktop legibility.

- **Grid:** A 12-column grid system is used for content areas, with 24px gutters.
- **Sidebar:** Navigation items use a 12px vertical padding rhythm. The "Active" state features a 4px primary green left-border "indicator" and a light-green (#E6F0EB) background flood.
- **Density:** High-density spacing (8px and 16px) is preferred for data tables and metadata panels, while larger 32px margins are used to separate major functional blocks like the document viewer and the metadata sidebar.

## Elevation & Depth

This design system uses a low-elevation approach to maintain a "flat" professional look while subtly defining interactive containers.

- **Level 0 (App Background):** #F8F9F8. Used for the base canvas.
- **Level 1 (Cards):** Pure White (#FFFFFF) with a very soft, diffused shadow (0px 2px 8px rgba(0,0,0,0.05)) and a 1px neutral border (#EAEAEA).
- **Interactive Depth:** Buttons and clickable cards do not increase shadow on hover; instead, they utilize a subtle background color shift or a slightly darker border to indicate interactivity, preserving the system's "institutional" stillness.

## Shapes

The shape language is "Rounded-Institutional." It avoids the sharp corners of traditional banking software to feel more modern, yet stops short of the hyper-round "pill" shapes found in consumer social apps.

- **Standard Radius:** 8px (0.5rem) for cards, input fields, and primary buttons.
- **Small Radius:** 4px (0.25rem) for badges and tags, ensuring they look distinct from buttons.
- **Navigation:** Active state indicators in the sidebar use a square-edged bar on the leftmost side (0px radius) contrasted against the rounded background flood.

## Components

### Buttons
- **Primary:** Solid #006838 with white text. 8px radius.
- **Secondary/Ghost:** Transparent background with #006838 border and text. 
- **Utility:** White background with a 1px #D1D1D1 border for actions like "Archive" or "Edit Metadata."

### Badges & Tags
- **Success:** #E6F0EB background with #006838 text. Used for "Published" or "Verified" statuses.
- **Neutral:** #F4F4F4 background with #717171 text. Used for categories (e.g., "GST", "Compliance") or version numbers.

### Sidebar Navigation
- Vertical list items with 14px Hanken Grotesk medium text.
- Active state: Light green background flood, Primary Green left-accent bar (4px width), and Primary Green text color.
- Group headers: All-caps, 11px bold text in neutral gray with increased tracking.

### Cards & Panels
- White background, 8px radius, subtle 1px border. 
- Internal padding follows the 24px (lg) spacing token for primary content and 16px (md) for side-panels.

### Input Fields
- 1px #D1D1D1 border that transitions to #006838 on focus. 
- Icons (like search) should be rendered in neutral gray (#717171) at 18px-20px size.