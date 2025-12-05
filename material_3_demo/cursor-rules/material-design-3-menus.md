---
description: Material Design 3 menu component guidelines. Use this rule when implementing menus in Material Design 3 applications to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Menus

## When to Use

When implementing menus in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns. Menus show a temporary set of actions and appear in front of all other permanent UI elements.

## Overview

A menu is a temporary set of actions that appears in front of all other permanent UI elements. Menus take up less space than a set of radio buttons or chips. To show actions on screen at all times, use a toolbar instead.

## Usage Guidelines

### Purpose

Use a menu to show a temporary set of actions. Menus temporarily appear in front of all other permanent UI elements.

**Guidelines**:

- Menus show temporary sets of actions
- Menus take up less space than radio buttons or chips
- Use toolbars for actions that should be visible at all times
- Menus appear in front of all other UI elements

### Color Options

Menus have two color mappings:

1. **Standard**: Surface-based, lower visual emphasis
2. **Vibrant**: Tertiary-based, higher visual emphasis

**Guidelines**:

- Standard menus are more utilitarian and surface-based
- Vibrant menus are more expressive and prominent
- Use vibrant menus sparingly for higher visual emphasis
- Choose based on the importance and context of the menu

**Do**: Use vibrant menus for important actions that need emphasis

**Don't**: Don't overuse vibrant menus as they can be distracting

### Opening Menus

A menu should open when a person:

- Selects an element, such as an icon, button, or text field
- Performs a specific action to trigger the menu, like right-click or press-and-hold

**Use menus in situations that need extra actions, like**:

- Overflow menus
- Text field dropdown menus
- Select menus
- Context menus

**Guidelines**:

- Menus appear in front of all other UI elements
- Menus temporarily disable interaction with background content
- Use appropriate triggers based on context (click, right-click, press-and-hold)

### Menu Groups

Vertical menu items can be grouped by adding a divider or small gap. Use groups to bundle similar actions together.

**Guidelines**:

- Group similar actions together for better scannability
- Use gaps or dividers to separate groups
- Limit the number of groups to maintain clarity
- Groups help users understand relationships between items

**Do**: Group menu items to make them more scannable

**Don't**: Don't create too many groups as it can fragment the menu

### Context Menus

Context menus provide a list of additional actions a person can take on an item. A secondary click, like a right-click on a mouse or a two-finger tap on a trackpad, opens a context menu.

**Guidelines**:

- Use context menus for secondary actions on specific items
- Trigger with right-click or two-finger tap
- Reveal key actions related to the associated content
- Keep context menu actions relevant to the selected item

## Anatomy

The menu container is the only required element in a menu. Menu items can contain various optional elements to support different content types and actions.

### Container

Menu containers hold all menu items and their elements. The container appears in front of all other UI elements.

**Guidelines**:

- The container is the only required element
- Container appears above all other screen elements
- All other elements are optional
- See Specs for layout measurements

### Menu Items

Menu items can include label text, leading icons, trailing icons, badges, trailing text, supporting text, and keyboard commands.

**Elements**:

- **Menu item text**: Required text describing the action
- **Leading icon (optional)**: Icon placed at the start of the item
- **Trailing icon (optional)**: Icon placed at the end of the item
- **Badge (optional)**: Badge indicator
- **Trailing text (optional)**: Additional text at the end
- **Supporting text (optional)**: Additional context or description
- **Label text (optional)**: Label for the menu item

**Guidelines**:

- Menu item text is required
- All other elements are optional
- Use icons to enhance visual recognition
- Keep text concise and action-oriented
- When a menu item can only be used under specific conditions, it should appear disabled rather than be removed

**Do**: Show disabled actions to inform users of availability under the right conditions

**Don't**: Don't remove unavailable actions; disable them instead

### Gaps & Dividers

Gaps and dividers can be used to separate and group menu items.

#### Gaps

Use a gap to visually divide menu items into distinct groups. Gaps are more expressive than dividers and make the relationship between items clear.

**Guidelines**:

- Avoid changing the size of the gap
- Limit the number of gaps in a menu to one or two
- Don't use gaps in scrollable menus
- Gaps create more expressive visual separation

**Do**: Use gaps to separate menu items into distinct groups

**Don't**: Don't use gaps in scrollable menus (currently unsupported)

**Note**: Gaps are not currently available on web

#### Dividers

Dividers create a more subtle separation between items. Use a divider for:

- Scrollable menus
- Text fields with a dropdown menu, where a grouped treatment isn't appropriate

**Guidelines**:

- Use dividers for subtle separation
- Dividers work well in scrollable menus
- On web, use a divider to separate menu items
- Dividers are less expressive than gaps but more compatible

**Do**: Use dividers in scrollable menus or when gaps aren't appropriate

## Flexibility & Slots

Menus have custom slots that support more flexible item layouts. When creating a complicated menu, think of the menu item as a container with a swappable slot.

**Slots work best with simple content such as**:

- Images
- Progress indicators
- Color swatches

**Guidelines**:

- Use slots for simple, visual content
- Keep slot content simple and scannable
- Maintain menu item padding consistency
- Ensure slots don't break menu functionality

### Slot Accessibility

Use caution when adding slots to menus:

**Guidelines**:

- Make sure the menu remains accessible
- Elements must follow the rules and interaction patterns of the menu component
- Keep the same menu item padding
- Targets should be 48x48dp or larger
- Don't add buttons, switches, or other direct actions into the menu item
- Nested elements should only perform one action
- Adding multiple actions can break keyboard navigation and screen reader functionality

**Do**: Reserve the use of slots for use cases that maintain the menu's accessibility and functionality

**Don't**: Don't add multiple interactive elements that break keyboard navigation

## Placement

A menu is positioned relative to the window edge. It typically appears below, next to, or in front of the element that generates it.

**Guidelines**:

- Position menus relative to the triggering element
- If a menu is in a position to be cut off, it should automatically reposition
- Menus can appear to the left, right, above, or below the element
- Automatic repositioning prevents menus from being cut off

**Do**: Automatically reposition menus if they would be cut off by screen edges

### Submenus

Submenus should open next to the parent menu item without overlapping it.

**Guidelines**:

- Submenus open to the side of the parent item
- Don't overlap the parent menu item
- Submenus are best used on large screens where there's space
- For mobile, consider alternatives (see adaptive design)

**Do**: Position submenus to the side of the parent item

**Don't**: Don't overlap submenus with parent menu items

**Note**: Submenus are not currently available on Jetpack Compose

## Adaptive Design

### Compact Window Sizes

Consider adapting menus into bottom sheets on small screens. They have more space to display additional items and longer labels.

**Guidelines**:

- Consider bottom sheets for compact window sizes
- Bottom sheets provide more space for longer labels
- Better readability on small screens
- More appropriate for mobile interactions

**Do**: Use bottom sheets on compact window sizes when menus would be too constrained

### Other Window Sizes

On medium and expanded windows, menus are most effective as they appear in context with the content. On larger screens, menus can also display more items, and can use submenus to organize complex sets of options.

**Guidelines**:

- Use menus in context with content on medium and expanded windows
- Menus can display more items on larger screens
- Use submenus to organize complex option sets
- Menus are more appropriate than bottom sheets on larger screens

**Do**: Use menus on medium and expanded window sizes

**Don't**: Don't use bottom sheets on large screens when menus are more appropriate

## Behavior

### Appearing

A menu can appear when a person interacts with an element on the page, like a button, text field, filter chip, or highlighted text.

**Guidelines**:

- Menus appear based on user interaction
- A menu's position on screen affects where and how it appears
- If opened at the top of the screen, it expands downwards to avoid being cropped
- If opened at the bottom, it expands upwards
- Menus adapt to available space

**Do**: Adapt menu direction based on available screen space

### Motion

Menus use an enter and exit transition. This animation creates a relationship between the menu and the element that generates it.

**Guidelines**:

- Use enter and exit transitions
- When a menu expands, the trigger element becomes pressed
- When an item is selected, a ripple appears on touch
- Transitions create visual relationship between menu and trigger

**Do**: Use transitions to show the relationship between menu and trigger element

**Note**: In dense products, such as on desktop, menus can open instantly to reduce motion.

### Filtering

A menu can include a text field to filter options. This pattern is also known as autocomplete.

**Guidelines**:

- As someone types, the list of menu options filters to show relevant results
- This helps people quickly find the right option from a long list
- Menu items ease into their new position as the menu is filtered
- Use filtering for menus with many options

**Do**: Use filtering for menus with long option lists

### Scrolling

Menus can scroll when all menu items can't display at once. In this state, menus show a persistent scrollbar.

**Guidelines**:

- Menus can scroll when content exceeds available space
- Show persistent scrollbar when scrolling is available
- Don't use gaps if a menu scrolls (currently unsupported)
- Ensure scrollable menus remain accessible

**Do**: Show persistent scrollbars in scrollable menus

**Don't**: Don't use gaps in scrollable menus

### Selecting

When a menu is opened, the corresponding button or icon button should remain the same visually, with the addition of a pressed state.

**Guidelines**:

- Trigger element shows pressed state when menu is open
- This should happen even when opening from a keyboard shortcut
- The icon or button doesn't change after selecting a menu option
- Maintain visual consistency of trigger element

**Do**: Keep trigger element visually consistent, showing pressed state when menu is open

### Single- and Multi-select Menus

Menus can allow either single-select or multi-select actions:

**Single-select**: Menus can have one item selected at a time. When a new item is selected, the previously selected item is automatically unselected.

**Multi-select**: Menus can have many selected items. They stay open until the person dismisses the menu.

**Guidelines**:

- Use single-select for mutually exclusive options
- Use multi-select when multiple options can be selected simultaneously
- Multi-select menus remain open until dismissed
- Single-select menus can close after selection

**Do**: Choose appropriate selection mode based on use case

## Focus

When a menu has multiple submenus, focus follows the current hovered or focused submenu.

### Shape Morphing

As a person moves from one submenu to the next, the corners of the focused submenu become more rounded, while the unfocused submenu becomes less rounded. This adds a dynamic quality to menu interactions.

**Guidelines**:

- Focus follows hover or keyboard navigation
- Corner shape changes indicate focus state
- Focused submenu has more rounded corners
- Unfocused submenu has less rounded corners
- Shape morphing adds visual feedback for focus changes

**Do**: Use shape morphing to indicate focus changes in submenus

## Density

On web only, density levels control the spacing between elements. Increasing density decreases the top and bottom padding.

**Guidelines**:

- Density levels range from 0 to -3
- Higher density (lower number) means less padding
- Density is web-only feature
- Use density to optimize space in dense interfaces

**Do**: Adjust density based on interface needs and available space

## Best Practices

1. **Use for temporary actions**: Menus show temporary sets of actions, not permanent UI
2. **Choose appropriate color**: Use standard for utilitarian, vibrant for emphasis (sparingly)
3. **Group related items**: Use gaps or dividers to group similar actions
4. **Show disabled actions**: Display disabled actions rather than removing them
5. **Position intelligently**: Automatically reposition menus to avoid being cut off
6. **Adapt to screen size**: Consider bottom sheets on compact, menus on larger screens
7. **Use transitions**: Create visual relationship between menu and trigger element
8. **Support filtering**: Use filtering for menus with many options
9. **Maintain accessibility**: Ensure slots and custom content maintain accessibility
10. **Handle focus properly**: Focus follows hover/keyboard navigation in submenus

## Quick Reference

### Color Options

| Type | Visual Style | Use When |
|------|--------------|----------|
| Standard | Surface-based, lower emphasis | Utilitarian menus, common actions |
| Vibrant | Tertiary-based, higher emphasis | Important actions, sparing use |

### Menu Item Elements

| Element | Required | Description |
|---------|----------|-------------|
| Menu item text | Yes | Action description |
| Leading icon | No | Icon at start of item |
| Trailing icon | No | Icon at end of item |
| Badge | No | Badge indicator |
| Trailing text | No | Additional text at end |
| Supporting text | No | Additional context |
| Label text | No | Item label |

### Grouping Methods

| Method | Use For | Characteristics |
|--------|---------|----------------|
| Gap | Distinct groups, non-scrollable | More expressive, visual separation |
| Divider | Scrollable menus, subtle separation | More compatible, less expressive |

### Selection Types

| Type | Behavior | Use For |
|------|----------|---------|
| Single-select | One item at a time | Mutually exclusive options |
| Multi-select | Multiple items | Non-exclusive options |

### Adaptive Design

| Window Size | Component | Characteristics |
|-------------|-----------|----------------|
| Compact | Bottom sheet (consider) | More space, longer labels |
| Medium/Expanded | Menu | In context, can use submenus |

### Behavior Patterns

| Pattern | Trigger | Use For |
|---------|---------|---------|
| Overflow menu | Icon button click | Secondary actions |
| Context menu | Right-click, two-finger tap | Item-specific actions |
| Dropdown menu | Text field, select | Form inputs, selections |
| Filter menu | Filter chip | Filtering options |

## Common Patterns

### Overflow Menu

- **Elements**: Icon button trigger, menu with grouped actions
- **Use case**: Secondary actions in app bars, toolbars
- **Action**: Click icon to reveal menu, select action

### Context Menu

- **Elements**: Right-click trigger, menu with item-specific actions
- **Use case**: Actions on selected text, images, or items
- **Action**: Right-click to open, select action

### Dropdown Menu

- **Elements**: Text field or select trigger, menu with options
- **Use case**: Form inputs, selection from list
- **Action**: Click field to open, select option

### Filter Menu

- **Elements**: Filter chip trigger, menu with filter options
- **Use case**: Filtering content, applying filters
- **Action**: Click chip to open, select filter options

### Selection Menu

- **Elements**: Button trigger, single- or multi-select menu
- **Use case**: Choosing from options, settings
- **Action**: Click to open, select one or more options
