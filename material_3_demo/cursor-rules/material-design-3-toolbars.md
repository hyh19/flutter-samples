---
description: Material Design 3 toolbar component guidelines. Use this rule when implementing toolbars in Material Design 3 applications to ensure proper usage, anatomy, position, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Toolbars

## When to Use

When implementing toolbars in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, position, adaptive design, and behavior patterns. Use toolbars to provide actions related to the current page.

## Overview

Toolbars display frequently used actions relevant to the current page. They can contain many actions and can scale to show more actions in larger windows. Toolbars provide a way to organize and present contextual actions that are specific to the current page or content.

**Key characteristics**:

- Display frequently used actions related to the current page
- Can contain many actions and scale to show more in larger windows
- Two types: docked (full width) and floating (above content)
- Two color configurations: standard (low-emphasis) and vibrant (high-emphasis)
- Flexible container with slots for various component types

## Usage Guidelines

### Purpose

Use a toolbar to provide actions related to the current page.

**Common use cases**:

- Global actions that remain the same across multiple pages (docked toolbar)
- Contextual actions relevant to body content or specific page (floating toolbar)
- Editing controls for content
- Navigation between related pages
- Action groups that need to be easily accessible

**Guidelines**:

- Toolbars can contain many actions and scale to show more actions in larger windows
- When actions don't fit in a toolbar, add a menu
- Choose the most essential actions to show on screen by default
- Use overflow menus for additional actions

### Toolbar Types

There are two types of toolbars:

#### Docked Toolbar

**Use when**: You need global actions that remain the same across multiple pages.

**Rationale**: The docked toolbar spans the full width of the window. It's best used for global actions that remain the same across multiple pages.

**Guidelines**:

- Spans the full width of the window
- Always placed at the bottom of the window
- Best for global actions that remain consistent across pages
- Should not be used with navigation bars at the same time

#### Floating Toolbar

**Use when**: You need contextual actions relevant to the body content or the specific page.

**Rationale**: Floating toolbars float above the body content. They're best used for contextual actions relevant to the body content or the specific page.

**Guidelines**:

- Floats above the body content
- Can be horizontal or vertical
- Best for contextual actions specific to the current page
- Container should be fully visible on screen
- If more actions are needed, use an overflow menu

### Deprecated Component

The original **bottom app bar** is no longer recommended, but is still supported.

### Color Configurations

There are two color configurations:

#### Standard

**Use when**: You want to focus attention on the body content.

**Rationale**: A low-emphasis color scheme best used for focusing attention on the body content.

**Guidelines**:

- Low-emphasis color scheme
- Draws focus to content outside the toolbar
- Best for standard action presentation

#### Vibrant

**Use when**: You want to draw attention to the controls or indicate a temporary change in page behavior.

**Rationale**: A high-emphasis color scheme that draws attention to the controls. It can also indicate a temporary change in the page behavior, such as entering edit mode.

**Guidelines**:

- High-emphasis color scheme
- Emphasizes controls or actions
- Can indicate temporary behavior changes (e.g., edit mode)
- Consider using alternative color roles to create greater or lesser emphasis

**Do**: Use the standard color scheme to draw focus to content outside the toolbar

**Do**: Use the vibrant color scheme to emphasize controls or actions

### Toolbars & Navigation Bars

The toolbar and navigation bar are both placed at the bottom of the window, so should **not** be shown at the same time.

**Guidelines**:

- Show the navigation bar on primary pages
- Show toolbars on subsequent pages with actions
- Don't show a navigation bar and a toolbar with navigation controls at the same time

**Do**: Keep navigation distinct, and use a toolbar to display local navigation on a specific page

**Don't**: Don't show a navigation bar and a toolbar with navigation controls at the same time

### Floating Toolbars as Navigation

Floating toolbars can be used as tabs between related subsequent pages in the product hierarchy.

**Guidelines**:

- Helps group similar pages together
- Shows that the selection affects the body content underneath
- Consider the existing app hierarchy when using a toolbar for local navigation
- Avoid redundant or confusing navigation combinations in the same view

## Anatomy

The toolbar consists of the following elements:

1. **Container**: Holds all toolbar elements
2. **Elements**: Buttons, icon buttons, images, text fields, or custom components

### Container

The toolbar container holds all information and actions.

#### Docked Toolbar Container

The docked toolbar's container spans the full width of the window.

**Guidelines**:

- Spans the full width of the window
- Avoid applying rounded corners to the container (this can imply the container expands or changes upon interaction)
- Use straight corners for docked toolbars
- Minimum 16dp padding on leading and trailing edges
- 32dp padding between items is the default
- All elements need a minimum 48x48dp target area to be accessible
- Be cautious of including too many controls as it can be overwhelming

**Do**: Use straight corners for docked toolbars

**Don't**: Avoid modifying the container shape (don't use rounded corners)

**Don't**: Don't overwhelm people with too many controls

#### Floating Toolbar Container

The floating toolbar's container should be fully visible on screen.

**Guidelines**:

- Container should be fully visible on screen
- If more actions are needed, use an overflow menu
- Choose the most essential actions to show on screen by default
- Container should only be as big as needed to hold the items inside before reaching the 16dp margin

**Do**: Choose the most essential actions to show on screen by default

**Don't**: Floating toolbars shouldn't exceed the edge of the window or pane

**Don't**: Don't add extra space to a toolbar beyond its necessary items

#### Elevation

Floating toolbars have elevation by default.

**Guidelines**:

- Floating toolbars have elevation by default
- If the content beneath the toolbar is visually distinct, elevation can be removed
- The elevation on floating toolbars can be removed if on a visually distinct background

### Flexibility & Slots

When configuring a toolbar, think of it as a container with several slots.

**Guidelines**:

- These slots can be populated by buttons, icon buttons, images, text fields, or any kind of custom component
- Icon buttons provide an even hierarchy of controls
- Mixing in a filled icon button can help add emphasis to a single action
- As long as there's a minimum of 16dp padding on the leading and trailing edge, arrange controls inside however you see fit

### Emphasis

Visually emphasizing a single action more than others is an effective way to create hierarchy and guide people to controls they use most often.

**Guidelines**:

- Avoid emphasizing more than one action at a time
- Some common ways to add emphasis to toolbar actions include:
  - Use different icon button color styles, such as filled, tonal, and standard
  - Customize the color roles of a single action, such as a primary or secondary palette
  - Use wide and narrow icon buttons
  - Pair the toolbar with a FAB

**Do**: Emphasize one action at a time to create hierarchy

**Don't**: Don't emphasize multiple buttons with bold, primary colors, such as a button and FAB together

**Don't**: Avoid mixing too many different controls in the same toolbar. A consistent control design keeps things clear

**Don't**: Don't use square filled icon buttons in floating toolbars (their square shape conflicts with the fully-rounded shape of the floating toolbar container). Square buttons can be used in the docked toolbar

### Floating Toolbar with FAB

A FAB can be placed next to a floating toolbar to present one high-priority action alongside a unified set of toolbar actions.

**Guidelines**:

- Use a FAB for the highest-priority action in the view, or to complement the controls
- Floating toolbars can be paired with FABs
- The FAB should represent the primary action

## Position & Orientation

### Docked Toolbar Position

Only place docked toolbars at the bottom of the window.

**Guidelines**:

- Docked toolbars are always at the bottom of the window
- If using other bottom-aligned elements, such as a navigation bar, don't use a docked toolbar

### Floating Toolbar Position

Floating toolbars can be horizontal or vertical.

#### Horizontal Floating Toolbars

Horizontal toolbars should have a minimum 16dp margin from the edge of the window.

**Guidelines**:

- Horizontal floating toolbars should be at least 16dp from the edge of the window
- Container should only be as big as needed to hold the items inside before reaching the 16dp margin

#### Vertical Floating Toolbars

In larger window sizes, floating toolbars can be vertical and placed on either side of the screen.

**Guidelines**:

- Vertical toolbars should have a minimum 24dp margin
- To keep vertical toolbars compact, don't use wide icon buttons
- Use narrow or default icon buttons instead
- Vertical toolbars should be positioned opposite the navigation rail to balance out the screen and keep actions easy to access
- When showing a navigation rail and vertical floating toolbar at once, use the centered configuration of the navigation rail

**Don't**: Using wide buttons with vertical toolbars can unnecessarily widen toolbar containers and hide other UI elements

## Adaptive Design

Adaptive design allows an interface to respond or change based on context, such as the user, device, and usage.

### Resizing

#### Docked Toolbar Resizing

The docked toolbar should always span 100% of the screen width.

**Guidelines**:

- The docked toolbar should always span 100% of the screen width
- In compact window sizes, elements in the toolbar should be evenly spaced
- In medium window sizes and larger, adjust the padding between controls to create a comfortable layout
- This can be achieved by:
  - Centering all elements
  - Customizing to center a key action, and aligning other elements to the edges

**Do**: Docked toolbar items should be evenly spaced in compact windows

**Do**: In medium window sizes and larger, create a spacious layout by centering all elements

**Do**: Align controls to the edge of the screen to make them easier to reach on tablets, and to better highlight a primary action in the middle

**Web-specific**: On Material (web), the docked toolbar is rounded by default, and can be placed in different parts of the page. Dividers can be used to organize large amounts of items. Only shrink the height and use extra small buttons if vertical space is limited.

#### Floating Toolbar Resizing

The container should only be as big as needed to hold the items inside before reaching the 16dp margin.

**Guidelines**:

- If there's not enough space for all items, put them in an overflow menu in the trailing slot
- As the window size expands, more actions can be revealed
- The floating toolbar width can also be capped to keep it smaller and hide more elements
- At larger screen sizes, the container can display more controls before hitting the 16dp margin

**Vertical toolbars**: Vertical toolbars aren't recommended for compact windows. They take up a significant area of the screen and may feel visually overwhelming, especially on screens with complex layouts. Only use them when the screen is simple or when the toolbar has a few controls.

**Caution**: Vertical toolbars can cover important content in compact windows

### Presentation

In larger window sizes, floating toolbars can be aligned to opposite edges of the screen so they're easy to reach and group similar actions.

**Guidelines**:

- For example, consider placing the undo and redo actions in one toolbar, and editing controls like highlight, erase, and select in another
- Stylistic differences can help emphasize each toolbar's purpose and clarify hierarchy
- Multiple toolbars with different stylistic treatments can create hierarchy and distinguish action types

**Don't**: Don't use multiple toolbars in compact windows. There typically isn't enough room on screen. Instead, use one toolbar for all actions

**Don't**: Avoid using multiple toolbars in smaller windows

### Overflow Menu

Actions at the trailing edge of the toolbar can collapse into an overflow menu at smaller window sizes, and become visible again at larger sizes.

**Guidelines**:

- Use overflow menu for actions that don't fit
- Actions collapse into overflow menu at smaller window sizes
- Actions become visible again at larger sizes

### Right-to-Left Languages

In right-to-left (RTL) languages, mirror individual items that need it, like icons and text direction.

**Guidelines**:

- If the order of actions is important, flip the order of the actions as well
- In LTR languages, the Next button is intentionally placed on the trailing (right) edge
- In RTL languages, reverse the order so Next remains on the trailing edge when flipped, now on the left

## Behavior

### Scrolling

#### Docked Toolbar Scrolling

Docked toolbars can either remain on the screen during scroll, or animate offscreen.

**Guidelines**:

- Docked toolbars can remain on the screen during scroll
- Docked toolbars can animate offscreen
- Choose based on the content and user experience needs

#### Floating Toolbar Scrolling

Floating toolbars can remain on the screen, animate offscreen, or collapse into a single, high-emphasis action on scroll.

**Guidelines**:

- Floating toolbars can remain on the screen
- Floating toolbars can animate off screen
- Floating toolbars can be customized to do other actions on scroll, like collapse into a single action
- Consider other scrolling behavior, like collapsing to a FAB or key action on scroll
- Note: Collapsing to a single action is not yet available in code

**Don't**: Don't collapse actions and scroll at the same time. Toolbars shouldn't both collapse and transition off page

## Best Practices

1. **Choose the right type**: Use docked toolbars for global actions, floating toolbars for contextual actions
2. **Limit actions**: Choose the most essential actions to show on screen by default
3. **Use overflow menus**: When actions don't fit, add a menu
4. **Emphasize one action**: Avoid emphasizing more than one action at a time
5. **Maintain consistency**: Avoid mixing too many different controls in the same toolbar
6. **Follow placement rules**: Docked toolbars at bottom, floating toolbars with proper margins
7. **Consider screen size**: Vertical toolbars not recommended for compact windows
8. **Use appropriate colors**: Standard for low-emphasis, vibrant for high-emphasis
9. **Don't mix with navigation bars**: Don't show navigation bar and toolbar at the same time
10. **Ensure accessibility**: All elements need minimum 48x48dp target area
11. **Adapt to window sizes**: Adjust spacing and layout based on window size classes
12. **Handle overflow properly**: Use overflow menus for extra actions at smaller sizes

## Quick Reference

### Toolbar Types

| Type | Use When | Key Features |
|------|----------|--------------|
| Docked | Global actions across pages | Full width, bottom placement |
| Floating | Contextual page actions | Floats above content, horizontal or vertical |

### Color Configurations

| Configuration | Emphasis | Use When |
|---------------|----------|----------|
| Standard | Low | Focus on body content |
| Vibrant | High | Emphasize controls, temporary states |

### Container Guidelines

| Type | Width | Corners | Margins |
|------|-------|---------|---------|
| Docked | 100% of window | Straight | 16dp padding (min) |
| Floating (horizontal) | As needed | Rounded | 16dp margin (min) |
| Floating (vertical) | As needed | Rounded | 24dp margin (min) |

### Element Requirements

- **Minimum target area**: 48x48dp for all elements
- **Default spacing**: 32dp between items
- **Minimum padding**: 16dp on leading and trailing edges

### Emphasis Methods

| Method | Description |
|--------|-------------|
| Icon button styles | Filled, tonal, standard |
| Color roles | Primary or secondary palette |
| Button width | Wide and narrow icon buttons |
| FAB pairing | Pair toolbar with FAB |

### Window Size Guidelines

| Window Size | Docked Toolbar | Floating Toolbar |
|-------------|----------------|-----------------|
| Compact | Even spacing | Overflow menu, avoid vertical |
| Medium+ | Centered or edge-aligned | Reveal more actions, vertical OK |

### Scrolling Behavior

| Type | Options |
|------|---------|
| Docked | Remain on screen, animate offscreen |
| Floating | Remain on screen, animate offscreen, collapse to single action |

## Common Patterns

### Global Actions Toolbar

- **Type**: Docked toolbar
- **Color**: Standard
- **Use case**: Global actions that remain consistent across pages
- **Guidelines**: Full width, bottom placement, even spacing

### Contextual Editing Toolbar

- **Type**: Floating toolbar (horizontal)
- **Color**: Vibrant
- **Use case**: Editing controls for content
- **Guidelines**: 16dp margin, overflow menu for extra actions

### Navigation Toolbar

- **Type**: Floating toolbar (horizontal)
- **Use case**: Local navigation between related pages
- **Guidelines**: Keep distinct from navigation bar, group similar pages

### Vertical Action Toolbar

- **Type**: Floating toolbar (vertical)
- **Use case**: Large screens with navigation rail
- **Guidelines**: 24dp margin, opposite navigation rail, narrow buttons only

### FAB-Paired Toolbar

- **Type**: Floating toolbar with FAB
- **Use case**: Primary action with supporting actions
- **Guidelines**: FAB for highest-priority action, toolbar for supporting actions
