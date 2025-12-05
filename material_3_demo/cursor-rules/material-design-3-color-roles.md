---
description: Material Design 3 color roles guidelines. Use this rule when applying color roles in Material Design 3 applications to ensure proper color mapping, accessibility, pairing, and component integration.
alwaysApply: false
---

# Material Design 3 Color Roles

## When to Use

When implementing Material Design 3 color system in applications, follow these guidelines to ensure proper color role mapping, accessibility compliance, and visual consistency. Use color roles to map UI elements to colors systematically, ensuring accessible contrast and proper visual hierarchy.

## Overview

Color roles are like the "numbers" in a paint-by-number canvas. They're the connective tissue between elements of the UI and what color goes where. Material Design 3 defines 26 standard color roles organized into six groups: primary, secondary, tertiary, error, surface, and outline.

**Key characteristics**:

- Color roles are mapped to Material Components
- Color roles ensure accessibility (minimum 3:1 contrast)
- Color roles are tokenized for design and code
- Roles work with both baseline and dynamic color schemes
- Custom components must be properly mapped to color roles

## Quick Reference Checklist

When applying color roles, verify:

1. **Pairing**: Colors are used only in intended pairs (e.g., `primary` with `on primary`)
2. **Contrast**: All color pairs meet minimum 3:1 contrast ratio
3. **Consistency**: Same color mappings across window size classes
4. **Accessibility**: Dynamic color adjustments maintain contrast
5. **Purpose**: Each role is used for its intended purpose

## Core Concepts

### Terminology

- **Surface**: A role used for backgrounds and large, low-emphasis areas of the screen
- **Primary, Secondary, Tertiary**: Accent color roles used to emphasize or de-emphasize foreground elements
- **Container**: Roles used as a fill color for foreground elements like buttons. They should not be used for text or icons
- **"On"**: Roles starting with this term indicate a color for text or icons on top of its paired parent color. For example, `on primary` is used for text and icons against the `primary` fill color
- **Variant**: Roles ending with this term offer a lower emphasis alternative to its non-variant pair. For example, `outline variant` is a less emphasized version of the `outline` color

### Pairing and Layering

To ensure accessible visual contrast, apply colors only in the intended pairs or layering orders. Combining colors improperly may break contrast necessary for visual accessibility, particularly when colors are adjusted through dynamic color features.

**Do**: Pair and layer color roles as intended. For example, use `primary` with `on primary`, or `secondary container` with `on secondary container`.

**Don't**: Mix incompatible color roles. For example, don't use `primary container` with `on surface` as this breaks contrast requirements.

## Standard Color Roles

### Accent Color Roles

Accent color roles include primary, secondary, and tertiary. Assign them to elements in the UI based on importance and needed emphasis.

#### Primary (4 roles)

Use primary roles for the most prominent components across the UI, such as the FAB, high-emphasis buttons, and active states.

**Roles**:

- **Primary**: High-emphasis fills, texts, and icons against surface
- **On primary**: Text and icons against primary
- **Primary container**: Standout fill color against surface, for key components like FAB
- **On primary container**: Text and icons against primary container

**Usage examples**:

- FAB container: `primary container`, FAB icon: `on primary container`
- Filled button: `primary`, button text: `on primary`
- Active navigation state: `primary`

#### Secondary (4 roles)

Use secondary roles for less prominent components in the UI such as filter chips.

**Roles**:

- **Secondary**: Less prominent fills, text, and icons against surface
- **On secondary**: Text and icons against secondary
- **Secondary container**: Less prominent fill color against surface, for recessive components like tonal buttons
- **On secondary container**: Text and icons against secondary container

**Usage examples**:

- Tonal button: `secondary container`, button text: `on secondary container`
- Filter chip: `secondary`, chip text: `on secondary`
- Selected navigation icon: `secondary`

#### Tertiary (4 roles)

Use tertiary roles for contrasting accents that balance primary and secondary colors or bring heightened attention to an element such as an input field.

**Roles**:

- **Tertiary**: Complementary fills, text, and icons against surface
- **On tertiary**: Text and icons against tertiary
- **Tertiary container**: Complementary container color against surface, for components like input fields
- **On tertiary container**: Text and icons against tertiary container

**Usage examples**:

- Input field container: `tertiary container`, input text: `on tertiary container`
- Badge: `tertiary`, badge text: `on tertiary`
- Notification indicator: `tertiary`

**Note**: Tertiary color roles can be applied at the designer's discretion. They're intended to support broader color expression.

### Error (4 roles)

Use error roles to communicate error states, such as an incorrect password entered into a text field.

**Roles**:

- **Error**: Attention-grabbing color against surface for fills, icons, and text, indicating urgency
- **On error**: Text and icons against error
- **Error container**: Attention-grabbing fill color against surface
- **On error container**: Text and icons against error container

**Usage examples**:

- Error text field border: `error`
- Error message background: `error container`, error text: `on error container`
- Error icon: `error`

**Note**: Error is a static color (it doesn't change even in dynamic color schemes). Error color roles are made static by default with any dynamic color scheme. They still adapt to light and dark theme.

### Surface (8 roles)

Use surface roles for more neutral backgrounds, and container colors for components like cards, sheets, and dialogs.

#### Basic Surface Roles

**Roles**:

- **Surface**: Default color for backgrounds
- **On surface**: Text and icons against any `surface` or `surface container` color
- **On surface variant**: Lower-emphasis color for text and icons against any `surface` or `surface container` color

**Usage examples**:

- Main background: `surface`
- Body text: `on surface`
- Secondary text: `on surface variant`

#### Surface Container Roles

There are five surface container roles named based on their level of emphasis:

- **Surface container lowest**: Lowest-emphasis container color
- **Surface container low**: Low-emphasis container color
- **Surface container**: Default container color
- **Surface container high**: High-emphasis container color
- **Surface container highest**: Highest-emphasis container color

**Usage examples**:

- Navigation bar: `surface container`
- Card background: `surface container low`
- Dialog background: `surface container high`
- Input label background: `surface container highest`

**Default component mappings**:

- Elevated button and card: `surface container low`
- Top and bottom bar: `surface container`
- FAB and basic dialog: `surface container high`
- Input label and off switch: `surface container highest`

#### Inverse Colors

Inverse roles are applied selectively to components to achieve colors that are the reverse of those in the surrounding UI, creating a contrasting effect.

**Roles**:

- **Inverse surface**: Background fills for elements which contrast against surface
- **Inverse on surface**: Text and icons against inverse surface
- **Inverse primary**: Actionable elements, such as text buttons, against inverse surface

**Usage examples**:

- Snackbar background: `inverse surface`
- Snackbar text: `inverse on surface`
- Snackbar action button: `inverse primary`

### Outline (2 roles)

Use outline colors for boundaries and decorative elements against a surface.

**Roles**:

- **Outline**: Important boundaries, such as a text field outline
- **Outline variant**: Decorative elements, such as dividers, and when other elements provide 4.5:1 contrast

**Usage examples**:

- Text field border: `outline`
- Divider line: `outline variant`
- Card border (when decorative): `outline variant`

**Don't**:

- Don't use `outline` for dividers (use `outline variant`)
- Don't use `outline` for components containing multiple elements like cards (use `outline variant`)
- Don't use `outline variant` to create visual hierarchy or define visual boundary of targets (use `outline` or another color providing 3:1 contrast)

**Caution**: The `outline variant` color can be used for the border of targets like chips and buttons, provided that those targets contain elements inside them that provide visual contrast (e.g., icons and text meeting 4.5:1 contrast).

## Add-on Color Roles (Optional)

Most products won't need to use these add-on color roles. However, some products require the greater flexibility and control that add-on roles provide. If you aren't sure whether your product should use the add-on roles, it probably shouldn't and you can ignore them.

### Fixed Accent Colors

Primary fixed, secondary fixed, and tertiary fixed are fill colors used against surface. These colors maintain the same tone in light and dark themes, as opposed to regular container colors, which change in tone between these themes.

**Roles**:

- **Primary fixed, Secondary fixed, Tertiary fixed**: Fill colors that maintain same tone in light and dark themes
- **Primary fixed dim, Secondary fixed dim, Tertiary fixed dim**: Stronger, more emphasized tone relative to the equivalent fixed color

**Usage examples**:

- FAB container (when fixed color needed): `primary fixed`, FAB icon: `on primary fixed`
- Icon button container (deeper fixed color): `primary fixed dim`

**Don't**: Fixed colors don't change based on light or dark theme, so they're likely to cause contrast issues. Avoid using them where contrast is necessary. Use `primary`, `secondary`, and `tertiary` roles for accent colors where contrast is needed.

### On Fixed Accent Colors

On fixed colors are used for text and icons which sit on top of the corresponding Fixed color.

**Roles**:

- **On primary fixed, On secondary fixed, On tertiary fixed**: Text and icons against the corresponding fixed color
- **On primary fixed variant, On secondary fixed variant, On tertiary fixed variant**: Lower emphasis text and icons against the corresponding fixed color

**Usage examples**:

- Emphasized text on fixed background: `on primary fixed`
- Deemphasized text on fixed background: `on primary fixed variant`

### Bright and Dim Surface Roles

There are two add-on surface roles:

- **Surface dim**: Dimmest surface color in light and dark themes
- **Surface bright**: Brightest surface color in light and dark themes

**Usage examples**:

- Navigation rail background: `surface dim`
- Chat window background: `surface bright`

**Note**: While the default `surface` color automatically inverts between light and dark themes, `surface bright` and `surface dim` colors keep their relative brightness across both light and dark theme. `Surface bright` is the brightest in both themes, while `surface dim` is the dimmest in both themes.

## Usage Guidelines

### Accessibility Requirements

- **Minimum contrast**: All color pairs must provide at least 3:1 contrast ratio
- **Dynamic color**: Color roles maintain accessibility when adjusted through dynamic color features
- **Error states**: Error colors are static to ensure consistent visibility
- **Text on surfaces**: Use `on surface` or `on surface variant` for text against any surface color

### Pairing Rules

**Always pair colors correctly**:

- `primary` → `on primary`
- `primary container` → `on primary container`
- `secondary` → `on secondary`
- `secondary container` → `on secondary container`
- `tertiary` → `on tertiary`
- `tertiary container` → `on tertiary container`
- `error` → `on error`
- `error container` → `on error container`
- `surface` → `on surface` or `on surface variant`
- `surface container` → `on surface` or `on surface variant`
- `inverse surface` → `inverse on surface` or `inverse primary`

**Never mix incompatible pairs**:

- Don't use `primary container` with `on surface`
- Don't use `secondary container` with `on primary`
- Don't use `outline` for decorative elements (use `outline variant`)

### Window Size Class Consistency

All color mappings – but especially surface colors – should remain the same for layout regions across window size classes. For example, the body area will use the `surface` color and the navigation area will use the `surface container` color on both mobile and tablet.

**Guidelines**:

- Maintain consistent color roles across mobile, foldable, and tablet layouts
- Body area: `surface`
- Navigation area: `surface container`
- Additional surface container colors can be added at larger sizes for hierarchy

### Component Mapping

Default Material components are mapped to specific color roles, but these roles can be remapped by designers to suit user needs.

**Common mappings**:

- FAB: `primary container` (fill), `on primary container` (icon)
- Filled button: `primary` (fill), `on primary` (text)
- Tonal button: `secondary container` (fill), `on secondary container` (text)
- Text field: `outline` (border), `on surface` (text)
- Card: `surface container low` (background), `on surface` (text)
- Dialog: `surface container high` (background), `on surface` (text)
- Snackbar: `inverse surface` (background), `inverse on surface` (text), `inverse primary` (action)

## Examples

### Primary Color Usage

```typescript
// FAB component
const fabStyle = {
  backgroundColor: 'var(--md-sys-color-primary-container)',
  color: 'var(--md-sys-color-on-primary-container)',
};

// Filled button
const filledButtonStyle = {
  backgroundColor: 'var(--md-sys-color-primary)',
  color: 'var(--md-sys-color-on-primary)',
};
```

### Surface Color Usage

```typescript
// Main layout
const layoutStyle = {
  backgroundColor: 'var(--md-sys-color-surface)',
  color: 'var(--md-sys-color-on-surface)',
};

// Navigation bar
const navBarStyle = {
  backgroundColor: 'var(--md-sys-color-surface-container)',
  color: 'var(--md-sys-color-on-surface)',
};
```

### Error State Usage

```typescript
// Error text field
const errorTextFieldStyle = {
  borderColor: 'var(--md-sys-color-error)',
  color: 'var(--md-sys-color-on-surface)',
};

// Error message
const errorMessageStyle = {
  backgroundColor: 'var(--md-sys-color-error-container)',
  color: 'var(--md-sys-color-on-error-container)',
};
```

## Anti-patterns

**Don't**: Use `primary container` with `on surface` text. This breaks contrast requirements.

**Do**: Use `primary container` with `on primary container` text.

**Don't**: Use `outline` for dividers or decorative elements.

**Do**: Use `outline variant` for dividers and decorative borders.

**Don't**: Change surface color roles across window size classes.

**Do**: Maintain consistent surface color roles (e.g., `surface` for body, `surface container` for navigation) across all window sizes.

**Don't**: Use fixed colors where contrast is necessary.

**Do**: Use regular accent colors (`primary`, `secondary`, `tertiary`) where contrast is needed.
