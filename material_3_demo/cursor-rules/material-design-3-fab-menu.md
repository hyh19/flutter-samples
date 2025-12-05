---
description: Material Design 3 FAB Menu component guidelines. Use this rule when implementing FAB menus in Material Design 3 applications to ensure proper usage, placement, adaptive behavior, and interaction patterns.
alwaysApply: false
---

# Material Design 3 FAB Menu

## When to Use

When implementing FAB menus (Floating Action Button menus) in Material Design 3 applications, follow these guidelines to ensure proper usage, placement, adaptive behavior, and interaction patterns. FAB menus open from a FAB to display multiple related actions in a prominent, expressive style.

## Overview

The FAB menu opens from a FAB to display multiple related actions. It should always appear in the same place as the FAB that opened it. This makes actions immediately accessible and keeps the UI clean by concealing actions when they're not needed. FAB menus are designed for showing 2-6 closely related actions under a single action category.

## Usage Guidelines

### Opening from FAB Only

**Use when**: You need to show multiple related actions from a FAB.

**Rationale**: The FAB menu should always open from a FAB. It should always appear in the same place as the FAB that opened it.

**Do**: Open FAB menu from a FAB

**Don't**: Don't open a FAB menu from an extended FAB or any other component.

**Guidelines**:

- FAB menu must originate from a standard FAB
- Menu appears in the same position as the FAB
- Maintains visual consistency and user expectations

### Trailing Edge Alignment

**Use when**: Positioning the FAB menu on screen.

**Rationale**: The FAB menu should be aligned to the trailing edge of the window for consistency and proper visual hierarchy.

**LTR languages**:

- FAB and FAB menu aligned to the right edge
- Standard layout with icons and text in normal order

**RTL languages**:

- FAB and FAB menu aligned to the left edge
- Layout of elements should be mirrored
- Icon and text placement mirrored

**Guidelines**:

- Always align to trailing edge (right in LTR, left in RTL)
- Ensure proper mirroring for RTL languages
- Maintain consistent positioning across all screen sizes

### Item Count and Relatedness

**Use when**: Determining how many actions to include in a FAB menu.

**Rationale**: FAB menus can contain 2-6 items. These should be closely related under a single action, like "Share".

**Do**: Include 2-6 closely related items under a single action category

**Don't**: Avoid grouping unrelated actions in the same FAB menu. Don't use a FAB menu with one item.

**Guidelines**:

- Minimum 2 items, maximum 6 items
- All items should be related to a single action category
- Examples: Share actions (Email, Link, Copy), Create actions (Document, Folder, Template)
- Avoid mixing unrelated actions

### Component Pairing Restrictions

**Use when**: Deciding whether to use FAB menu with other components.

**Rationale**: When a FAB is paired with other components, like the floating toolbar or navigation rail, don't use the FAB menu.

**Do**: FABs can be placed next to toolbars

**Don't**: Don't add a FAB menu to a FAB next to a toolbar. Don't use FAB menu when FAB is paired with floating toolbar or navigation rail.

**Guidelines**:

- FAB menu should not be used when FAB is paired with floating toolbar
- FAB menu should not be used when FAB is paired with navigation rail
- Use standard FAB without menu when paired with these components

### Color Sets

**Use when**: Matching FAB menu color style to the FAB.

**Rationale**: FAB menus have three color sets: primary, secondary, and tertiary. Use the color set that best matches the FAB color style.

**Primary color set**:

- Use with primary or primary container FAB color styles
- Matches the primary color scheme of the application

**Secondary color set**:

- Use with secondary or secondary container FAB color styles
- Provides a secondary color scheme option

**Tertiary color set**:

- Use with tertiary or tertiary container FAB color styles
- Provides a tertiary color scheme option

**Guidelines**:

- Match FAB menu color set to FAB color style
- Maintain visual consistency between FAB and menu
- Use appropriate color set based on FAB styling

## Anatomy

### Components

The FAB menu consists of two main elements:

1. **Close button**: Transforms from the FAB when menu opens
2. **List items**: Individual menu items with icon and label

### Close Button

The close button is the transformed FAB. When the FAB menu opens, the FAB transforms into the close button, maintaining visual continuity.

**Characteristics**:

- Originates from the FAB
- Positioned at the same location as the FAB
- Used to close the menu and return to FAB state

### List Items

FAB menu items should always have label text. The icons shouldn't be removed since they make each item easy to identify.

**Required elements**:

- **Icon**: Visual representation of the action (should not be removed)
- **Label text**: Descriptive text for the action (always required)

**Do**: Always include both icon and label text in FAB menu items

**Caution**: Only remove the icon if necessary. The icon provides differentiation between items.

**Don't**: Don't remove the label text. Don't use icons without labels.

**Guidelines**:

- Every item must have label text
- Icons should be included for clarity and differentiation
- Icons help users quickly identify actions
- Label text ensures accessibility and clarity

### Layout and Spacing

The list item should always hug its contents and look consistent. Avoid truncating text or setting fixed widths.

**Do**: Keep the padding between the container and icon, icon and text, and text and container consistent

**Don't**: Don't expand container sizes. Don't change FAB menu shapes (should be rounded).

**Guidelines**:

- Items should hug their contents (no fixed widths)
- Maintain consistent padding throughout
- All FAB menu elements should be rounded
- Avoid truncating text
- Don't force equal-width containers

## Adaptive Layout

### FAB Size Compatibility

**Use when**: Pairing FAB menu with different FAB sizes.

**Rationale**: The FAB menu can open from any sized FAB. Use with a FAB size suitable for the window size class.

**Size guidelines**:

- Works with small, medium, and large FABs
- Larger FABs are recommended for larger windows
- Choose FAB size appropriate for window size class

**Guidelines**:

- FAB menu works with any FAB size
- Match FAB size to window size class
- Larger windows can use larger FABs
- Maintain proportional sizing

### Anchoring

**Use when**: Positioning FAB menu across different window sizes.

**Rationale**: The FAB menu should remain anchored to the same corner or edge regardless of window size.

**Guidelines**:

- Menu stays anchored to the same position as FAB
- Position remains consistent across window sizes
- Maintains visual consistency during resizing

### Margins

**Use when**: Setting spacing for FAB menu on different screen sizes.

**Rationale**: In large and extra large windows, the FAB and FAB menu margins should increase from 16dp to 24dp.

**Mobile (compact/medium windows)**:

- Use 16dp margins from screen edge

**Desktop (large/extra large windows)**:

- Use 24dp margins from screen edge

**Guidelines**:

- Compact/medium windows: 16dp margins
- Large/extra large windows: 24dp margins
- Provides appropriate spacing for different screen sizes

## Behavior

### Appearing

**Use when**: Animating the FAB menu appearance.

**Rationale**: The FAB should transform into the close button of the FAB menu. The menu items should appear using the enter and exit transition.

**Animation pattern**:

- FAB transforms into close button
- Menu items appear using enter and exit transition
- Originate the transition from one of the FAB's trailing corners, preferably the top-aligned corner

**Guidelines**:

- Use enter and exit transition for menu items
- FAB transforms smoothly into close button
- Animate from top-aligned corner of FAB
- Ensure smooth, coordinated animation

### Accessibility Considerations

**Use when**: Ensuring keyboard navigation and focus management.

**Rationale**: To ensure accessibility for keyboard users on the web, avoid positioning the FAB menu to completely obscure the focus indicator of an actionable element.

**Do**: Ensure the actionable element and its focus indicator are visible behind the FAB menu

**Don't**: Don't block an actionable element and its focus indicator completely with the FAB menu

**Guidelines**:

- Partially covering desired element is fine
- Focus indicator must remain visible
- Don't completely obscure actionable elements
- Maintain keyboard navigation accessibility

### Scrolling

**Use when**: Handling limited window height scenarios.

**Rationale**: When window height is limited, like when viewing phones in horizontal orientation, FAB menu items can scroll.

**Scrolling behavior**:

- Items scroll behind the close button
- Close button remains fixed at top
- Enables access to all items even in limited space

**Guidelines**:

- Enable scrolling when height is limited
- Items scroll behind close button
- Close button stays fixed
- Maintains usability in horizontal phone orientation

### Expanding

**Use when**: Transitioning from FAB menu item to another surface.

**Rationale**: Any FAB menu item can expand and adapt to any shape using a container transform transition pattern.

**Expansion options**:

- Expand to surfaces that are part of the app structure
- Expand to surfaces that span the entire screen
- Use container transform transition pattern

**Guidelines**:

- Use container transform transition
- Can expand to any shape or surface
- Supports full-screen expansion
- Maintains smooth transition animation

## Best Practices

1. **Open from FAB only**: Always open FAB menu from a standard FAB, never from extended FAB or other components
2. **Related actions**: Include 2-6 closely related items under a single action category
3. **Always include labels**: Every menu item must have label text for accessibility
4. **Keep icons**: Icons should be included to help differentiate items
5. **Trailing edge alignment**: Align to trailing edge (right in LTR, left in RTL) with proper mirroring
6. **Match color sets**: Use color set that matches FAB color style (primary, secondary, or tertiary)
7. **Hug contents**: Items should hug their contents, don't expand container sizes
8. **Rounded shapes**: All FAB menu elements should be rounded
9. **Consistent padding**: Maintain consistent padding between container, icon, and text
10. **Proper margins**: Use 16dp on mobile, 24dp on desktop
11. **Animation origin**: Animate from top-aligned corner of FAB
12. **Accessibility**: Don't completely obscure focus indicators
13. **Component pairing**: Don't use with floating toolbar or navigation rail
14. **Scrolling support**: Enable scrolling when window height is limited
15. **Container transform**: Use container transform for expanding items

## Quick Reference

### FAB Menu vs Extended FAB

| Aspect | FAB Menu | Extended FAB |
|--------|----------|--------------|
| Opens from | Standard FAB only | N/A (is the component) |
| Actions | 2-6 related actions | Single primary action |
| Label | Required for each item | Required (1-2 words) |
| Icon | Required for each item | Optional |
| Use case | Multiple related options | Single prominent action |

### Item Count Guidelines

| Count | Use Case | Example |
|-------|----------|---------|
| 2-6 items | Related actions under single category | Share: Email, Link, Copy |
| 1 item | Don't use FAB menu | Use standard FAB instead |
| 7+ items | Too many items | Consider other UI patterns |

### Color Set Matching

| FAB Color Style | FAB Menu Color Set |
|----------------|-------------------|
| Primary | Primary |
| Primary Container | Primary |
| Secondary | Secondary |
| Secondary Container | Secondary |
| Tertiary | Tertiary |
| Tertiary Container | Tertiary |

### Margin Guidelines

| Window Size | Margin |
|-------------|--------|
| Compact | 16dp |
| Medium | 16dp |
| Large | 24dp |
| Extra Large | 24dp |

### Component Pairing Rules

| Component | Can Use FAB Menu? |
|-----------|------------------|
| Standard FAB | Yes |
| Extended FAB | No |
| Floating Toolbar | No |
| Navigation Rail | No |
| Standalone FAB | Yes |

## Common Patterns

### Share Actions

- **FAB Menu**: Share options (Email, Link, Copy, Social media)
- **Items**: 3-5 related share actions
- **Placement**: Bottom right (LTR) or bottom left (RTL)
- **Color**: Match FAB color style

### Create Actions

- **FAB Menu**: Create options (Document, Folder, Template, File)
- **Items**: 2-4 related create actions
- **Placement**: Bottom right (LTR) or bottom left (RTL)
- **Color**: Primary color set typically

### Content Actions

- **FAB Menu**: Content options (Edit, Delete, Archive, Share)
- **Items**: 2-6 related content actions
- **Placement**: Bottom right (LTR) or bottom left (RTL)
- **Color**: Match context and FAB style
