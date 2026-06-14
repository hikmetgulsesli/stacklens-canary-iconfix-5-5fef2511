---
name: Technical Observability Core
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
  on-surface-variant: '#d0c6ab'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#999077'
  outline-variant: '#4d4732'
  surface-tint: '#e9c400'
  primary: '#fff6df'
  on-primary: '#3a3000'
  primary-container: '#ffd700'
  on-primary-container: '#705e00'
  inverse-primary: '#705d00'
  secondary: '#7bd0ff'
  on-secondary: '#00354a'
  secondary-container: '#00a6e0'
  on-secondary-container: '#00374d'
  tertiary: '#defcff'
  on-tertiary: '#00363a'
  tertiary-container: '#00f1ff'
  on-tertiary-container: '#006a70'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe16d'
  primary-fixed-dim: '#e9c400'
  on-primary-fixed: '#221b00'
  on-primary-fixed-variant: '#544600'
  secondary-fixed: '#c4e7ff'
  secondary-fixed-dim: '#7bd0ff'
  on-secondary-fixed: '#001e2c'
  on-secondary-fixed-variant: '#004c69'
  tertiary-fixed: '#79f5ff'
  tertiary-fixed-dim: '#00dbe8'
  on-tertiary-fixed: '#002022'
  on-tertiary-fixed-variant: '#004f54'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  headline-sm:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '450'
    lineHeight: 16px
  label-caps:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '700'
    lineHeight: 12px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 24px
  column-gutter: 16px
---

## Brand & Style
The design system is engineered for high-velocity technical monitoring and module analysis. The brand personality is **precise, vigilant, and authoritative**, designed to instill confidence in engineers managing complex stack health. 

The aesthetic follows a **Modern Corporate** approach with a **Dense but Calm** philosophy. It prioritizes information density over white space, ensuring that critical data is visible at a glance without overwhelming the user. The UI uses sharp lines and subtle tonal shifts to maintain order within complex data environments, evoking a "mission control" atmosphere.

## Colors
The palette is centered on a high-contrast "Canary" yellow used sparingly for primary actions, focus states, and critical highlights. 

- **Surface:** The primary background is a deep navy-charcoal (`#0F172A`). Secondary surfaces use incremental tonal shifts to create depth without relying on heavy shadows.
- **Accents:** The Primary Yellow (`#FFD700`) is the signature brand color. Secondary Blue (`#38BDF8`) is used for informational elements and links.
- **Functional:** Status colors (Healthy, Risk, Critical) are highly saturated to ensure immediate recognition against the dark backdrop.
- **Typography:** Primary text is off-white (`#F8FAFC`) to reduce eye strain, while secondary metadata uses muted greys (`#94A3B8`).

## Typography
The system uses **Inter** for all UI elements to ensure maximum legibility at small sizes. For technical strings, stack traces, and version numbers, **JetBrains Mono** is utilized to provide clear character distinction.

Typography scales are tight, favoring smaller sizes to accommodate data density. Vertical rhythm is strictly enforced through a 4px baseline grid to ensure that tabular data aligns perfectly across multiple columns.

## Layout & Spacing
A **fixed-fluid hybrid grid** is employed. Sidebars and inspectors use fixed widths (240px and 320px respectively), while the central dashboard area uses a 12-column fluid grid.

The spacing rhythm is built on a **4px base unit**. Dashboards use "Compact" padding (8px internal card padding) to maximize the amount of information visible above the fold. On mobile devices, the 12-column grid collapses into a single column, and padding increases to 16px to accommodate touch targets.

## Elevation & Depth
Depth is communicated through **Tonal Layering** rather than traditional shadows. 
- **Level 0 (Background):** `#0F172A` - The base canvas.
- **Level 1 (Cards/Panels):** `#1E293B` - Used for the primary content containers.
- **Level 2 (Popovers/Modals):** `#334155` - Elevated surfaces that sit above the main UI.

A **1px subtle border** (`rgba(255, 255, 255, 0.1)`) is applied to all cards and interactive elements to provide definition in the dark environment. Active states use a Primary Yellow glow with a 4px blur for high-visibility focus.

## Shapes
The system utilizes a **Soft (4px)** corner radius for most UI components. This provides a professional, modern feel that remains efficient for stacking elements closely. 

Badges and status indicators use a fully rounded (Pill) shape to distinguish them from structural elements like cards and buttons.

## Components

### Module Cards
Cards are the primary container for stack data. They feature a 1px border and a top-aligned status accent bar (2px height). Titles use `headline-sm`, while metrics are displayed using `code-sm` for technical precision.

### Status Badges
Badges use a "Low-Alpha" background of the status color (e.g., 10% opacity Green) with a solid 1px border and high-contrast text. This ensures they are visible but do not distract from primary content.

### Data Tables
Tables are designed for high density. Rows have a fixed height of 32px. Hover states trigger a subtle background shift (`#1E293B` to `#334155`). Inline actions appear as icon-only buttons on hover to reduce visual noise.

### Buttons
- **Primary:** Solid `#FFD700` background with black text.
- **Secondary:** Transparent with `#94A3B8` border and white text.
- **Ghost:** No border or background, used for utility actions.

### Form Fields
Inputs use a dark inset background (`#020617`) with a 1px border. On focus, the border transitions to the Primary Yellow with a subtle outer glow. Validation errors are displayed immediately below the field in `body-sm` using the Critical Red color.