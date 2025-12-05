---
description: Material Design 3 icon button component guidelines. Use this rule when implementing icon buttons in Material Design 3 applications to ensure proper usage, color styles, sizing, placement, and interaction patterns.
alwaysApply: false
---

# Material Design 3 Icon Buttons

## When to Use

When implementing icon buttons in Material Design 3 applications, follow these guidelines to ensure proper usage, color styles, sizing, placement, and interaction patterns. Icon buttons help people take minor actions with one tap and are the most compact and subtle type of button.

## Overview

Icon buttons are compact buttons that display actions using icons. They can be a wide variety of sizes, shapes, and colors. When placed in a button group, adjacent icon buttons respond to one another when pressed. Icon buttons can be placed directly on the background or in most container components, such as cards, app bars, and toolbars.

## Usage Guidelines

### Two Types of Icon Buttons

There are two types of icon buttons: **default** and **toggle**.

#### Default Icon Buttons

**Use when**: You need buttons for actions that open other elements or perform single actions.

**Rationale**: Default icon buttons can open other elements, such as a menu or search, or perform immediate actions.

**Example actions**:

- Open menu
- Search
- Share
- Print
- More options

**Guidelines**:

- Use for actions that don't have a selected state
- Should use filled icons
- Actions should be clear and unambiguous

#### Toggle Icon Buttons

**Use when**: You need buttons for binary actions that can be toggled on and off.

**Rationale**: Toggle icon buttons can represent binary actions that can be toggled on and off, such as favorite or bookmark.

**Example actions**:

- Favorite (add/remove from favorites)
- Bookmark (save/unsave)
- Like (like/unlike)
- Star (star/unstar)

**Guidelines**:

- Use for actions with a selected/unselected state
- Should transition from outlined (unselected) to filled (selected)
- If filled version doesn't exist, use semibold or bold weight
- Don't use for actions that don't have a selected state

**Do**: Use toggle icon buttons when the icon can be selected

**Don't**: Don't use toggle icon buttons for actions that don't have a selected state, such as an icon button for an overflow menu

### Placement in Components

Icon buttons can be placed directly on the background or in most container components.

**Common placements**:

- **App bars**: Icon buttons are commonly used in app bars for navigation and actions
- **Cards**: Icon buttons can be placed on cards for card-specific actions
- **Toolbars**: Multiple icon buttons can be grouped in toolbars
- **Button groups**: Icon buttons can be placed in standard button groups to add interaction and motion

**Guidelines**:

- These buttons should be used for common, easily understandable actions
- Only use a few icon buttons at once
- In dense layouts, group popular actions by placing many icon buttons next to each other in components like a toolbar or button group

## Color Styles

There are four icon button color styles, in order of emphasis:

1. **Filled** (highest emphasis)
2. **Tonal** (medium-high emphasis)
3. **Outlined** (medium emphasis)
4. **Standard** (lowest emphasis)

Both default and toggle icon buttons are available in all four color styles.

### Filled Style

**Use when**: You need the highest visual impact and key actions that require high emphasis.

**Rationale**: The filled style provides the most visual impact. Use it for high emphasis actions that need to stand out.

**Example actions**:

- Download
- Delete
- Primary actions in a set

**Guidelines**:

- Use for visual impact and key actions that require high emphasis
- Avoid overusing the filled style on a screen
- Use them sparingly
- Best for actions like downloading or deleting

**Do**: Use filled icon buttons for high emphasis actions, such as downloading or deleting

### Tonal Style

**Use when**: You need a middle ground between filled and outlined icon buttons for secondary actions.

**Rationale**: The tonal style is useful for secondary actions paired with a high emphasis action. It provides more emphasis than outlined but less than filled.

**Example actions**:

- Raise hand (in video meeting)
- Secondary actions paired with filled buttons

**Guidelines**:

- Use as a middle ground between filled and outlined
- Useful for secondary actions paired with a high emphasis action
- When selected, its visual emphasis is greater than the outlined menu button, but less than the filled primary button
- Good for establishing emphasis hierarchy

**Example**: Use the tonal style for actions like "Raise hand" in a video meeting. When selected, its visual emphasis is greater than the outlined menu button, but less than the filled "End call" button.

### Outlined Style

**Use when**: You need medium-emphasis buttons that aren't the main focus of the interaction.

**Rationale**: Use the outlined style for medium-emphasis buttons. It's useful when the button isn't the main focus of the interaction, such as browsing through sets of cards.

**Example actions**:

- Navigation arrows (previous/next)
- Browse content
- Secondary navigation

**Guidelines**:

- Use for medium-emphasis buttons
- Useful when the button isn't the main focus
- Indicates that more content is available without grabbing attention
- Good for browsing and navigation actions

**Do**: Use outlined buttons to indicate that more content is available without grabbing attention

### Standard Style

**Use when**: You need low-emphasis buttons, or when placing buttons on a colorful surface.

**Rationale**: Use the standard style for low-emphasis buttons, or when placing buttons on a colorful surface where other styles might not have sufficient contrast.

**Guidelines**:

- Use for the lowest emphasis
- Good for optional or supplementary actions
- Works well on colorful surfaces
- Minimal visual weight

### Color Style Selection

**General principles**:

- Use a filled, tonal, or outlined icon button when the button needs more visual separation from the background
- Choose the right style and emphasis for the situation
- Use icons with a background to make them easy to see on any surface
- When mixing button types together, use color styles to make the primary action clear

**Do**: Use icons with a background to make them easy to see on any surface

**Do**: When mixing button types together, use color styles to make the primary action clear

## Size & Width

### Sizes

Icon buttons are available in five different sizes:

- **Extra small**: 32dp
- **Small**: 40dp (default)
- **Medium**: 56dp
- **Large**: 96dp
- **Extra large**: 136dp

### Widths

Icon buttons are available in three widths:

- **Default**: Standard width
- **Narrow**: Reduced width
- **Wide**: Expanded width

### Size Selection Guidelines

**Use size and width to provide emphasis and visual hierarchy** in a page with multiple buttons. The main action should be the most visually prominent, whether through color or size, like starting and stopping a timer or playing and pausing a song.

**Do**: Use different button colors and sizes to provide visual hierarchy and emphasize primary actions

**When buttons have similar importance, they should be the same size**:

- Not all icon buttons will need to emphasize a primary and secondary action
- When buttons have a similar importance, they should be the same size
- Use uniform sizes when all actions have equal emphasis

**Do**: When everything should have the same emphasis, use icon buttons that are the same size

## Anatomy

### Components

The icon button consists of two main elements:

1. **Icon**: Visually communicates the button's action
2. **Container**: Provides increased contrast and hierarchy (optional, depending on color style)

### Icon

Icons visually communicate the button's action. Their meaning should be clear and unambiguous.

**Guidelines**:

- Icon meaning should be clear and unambiguous
- Default icon buttons should use filled icons
- Toggle buttons should use an outlined icon when unselected, and a filled version of the icon when selected
- Browse popular icons from Material Icons library

**Do**: Ensure the meaning of the icon is clear, such as a heart indicating Favorite

#### Icon Accessibility Requirements

For selected toggle buttons, if a filled version of an icon doesn't exist, increase the icon weight to semibold. If semibold doesn't provide enough visual change, use bold.

**Rationale**: This ensures that selection is communicated through at least two properties, rather than just color. This requirement doesn't apply to default non-toggle buttons.

**Guidelines**:

- Selected toggle buttons must communicate selection through at least two properties
- Use filled icon when available
- If filled version doesn't exist, use semibold weight
- If semibold doesn't provide enough visual change, use bold
- This requirement only applies to toggle buttons, not default buttons

**Do**: Icons without a fill should be semibolded when selected

### Container

The container provides increased contrast and hierarchy in places that need more visual separation from the background or other elements.

**Guidelines**:

- Container provides visual separation from the background
- Used in filled, tonal, and outlined styles
- Standard style may not have a visible container
- Helps buttons stand out on complex backgrounds

**Do**: The container provides visual separation from the background image

## Placement

### Common Placements

Icon buttons are commonly used in other components, such as app bars and cards.

**Guidelines**:

- These buttons should be used for common, easily understandable actions
- Only use a few icon buttons at once
- App bars often contain icon buttons

**Do**: App bars often contain icon buttons

### Grouping in Toolbars

In dense layouts, group popular actions by placing many icon buttons next to each other in components like a toolbar or button group.

**Guidelines**:

- Toolbars are collections of icon buttons and other components
- These components draw attention or add interaction between buttons
- Use button groups to add interaction and motion between buttons when pressed

**Do**: A toolbar is a collection of icon buttons and other components

## Behavior

### Hover

On hover, the icon button displays a tooltip describing its action, rather than the name of the icon itself.

**Guidelines**:

- Tooltip should describe the action, not the icon name
- Tooltip label text should be clear and concise
- Example: "Add to favorites" instead of "Heart icon"

**Do**: The tooltip label text should be clear and concise

### Selection

Toggle icon buttons allow a single choice to be selected or deselected, such as adding or removing something from favorites.

**Selection behavior**:

- The icon should become filled to represent selection
- If a filled version of the icon doesn't exist, use semibold weight instead
- When placed in a button group, icon buttons change shape to help the selected button stand out

**Icon transitions**:

When making a selection, such as bookmarking or saving a video, the icon transitions from outlined (unselected) to filled (selected).

**Guidelines**:

- Toggle buttons transition from outlined to filled when selected
- Selection must be communicated through at least two properties (color and fill/weight)
- Button groups can change shape to help selected buttons stand out

**Do**: Use toggle icon buttons when the icon can be selected

**Do**: When making a selection, such as bookmarking or saving a video, the icon transitions from outlined (unselected) to filled (selected)

## Best Practices

1. **Choose the right type**: Use default buttons for actions, toggle buttons for binary states
2. **Use appropriate color style**: Match color style to emphasis level needed
3. **Size for hierarchy**: Use different sizes to create visual hierarchy when needed
4. **Uniform sizes for equal importance**: When actions have similar importance, use the same size
5. **Clear icons**: Use clear, unambiguous icons that users will understand
6. **Accessibility**: Ensure selected toggle buttons communicate selection through multiple properties
7. **Tooltips**: Display tooltips that describe the action, not the icon name
8. **Limit quantity**: Only use a few icon buttons at once
9. **Group related actions**: Use toolbars or button groups for related actions
10. **Visual separation**: Use filled, tonal, or outlined styles when buttons need visual separation from background
11. **Primary action clarity**: When mixing button types, use color styles to make the primary action clear
12. **Avoid overuse**: Don't overuse filled style on a screen

## Quick Reference

### Icon Button Types

| Type | Use For | Icon Style | Selection State |
|------|---------|-----------|-----------------|
| Default | Actions (menu, search) | Filled | N/A |
| Toggle | Binary actions (favorite, bookmark) | Outlined (unselected) / Filled (selected) | Yes |

### Color Styles by Emphasis

| Style | Emphasis | Use When | Example |
|-------|----------|----------|---------|
| Filled | Highest | High emphasis actions | Download, Delete |
| Tonal | Medium-High | Secondary actions paired with filled | Raise hand |
| Outlined | Medium | Medium emphasis, not main focus | Navigation arrows |
| Standard | Lowest | Low emphasis, colorful surfaces | Optional actions |

### Sizes

| Size | Dimensions | Use For |
|------|-----------|---------|
| Extra small | 32dp | Dense layouts |
| Small | 40dp | Default, most common |
| Medium | 56dp | More prominent actions |
| Large | 96dp | High emphasis actions |
| Extra large | 136dp | Maximum prominence |

### Widths

| Width | Use For |
|-------|---------|
| Default | Standard use |
| Narrow | Space-constrained layouts |
| Wide | Expanded touch targets |

## Common Patterns

### App Bar Actions

- **Type**: Default icon buttons
- **Style**: Standard or Outlined
- **Size**: Small (40dp)
- **Placement**: App bar
- **Actions**: Menu, Search, More options

### Card Actions

- **Type**: Default or Toggle
- **Style**: Standard, Outlined, or Tonal
- **Size**: Small (40dp)
- **Placement**: Card surface
- **Actions**: Share, Favorite, Bookmark

### Toolbar Actions

- **Type**: Default
- **Style**: Various (based on emphasis)
- **Size**: Small to Medium
- **Placement**: Toolbar
- **Actions**: Format, Align, List options

### Button Group Controls

- **Type**: Default or Toggle
- **Style**: Various
- **Size**: Small to Large (for hierarchy)
- **Placement**: Button group
- **Actions**: Play/Pause, Previous/Next, Favorite/Bookmark

### Video Player Controls

- **Type**: Default
- **Style**: Filled (primary), Tonal (secondary)
- **Size**: Medium to Large
- **Placement**: Video overlay
- **Actions**: Play, Pause, Fullscreen
