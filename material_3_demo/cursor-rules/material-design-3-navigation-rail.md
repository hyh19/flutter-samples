---
description: Material Design 3 navigation rail component guidelines. Use this rule when implementing navigation rails in Material Design 3 applications to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Navigation Rail

## When to Use

When implementing navigation rails in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns. Navigation rails provide access to primary destinations in apps when using tablet and desktop screens.

## Overview

Navigation rails let people switch between UI views on mid-sized devices. They can display navigation items, a menu, and a floating action button (FAB) in a vertical orientation. There are two types of navigation rails: **collapsed** and **expanded**, which can easily transform into each other when the menu button is selected.

**Key characteristics**:

- Display 3-7 navigation destinations
- Vertical orientation along the leading edge of the window
- Can be collapsed (icon-only) or expanded (with labels)
- Optional menu button to transition between states
- Optional FAB placement at the top
- Used for medium to extra-large window sizes

## Usage Guidelines

### Purpose

Navigation rails provide access to primary destinations in apps when using tablet and desktop screens. They should be the only visible navigation element on a screen.

**Guidelines**:

- Use for 3-7 navigation destinations
- Medium to extra-large window sizes only
- Always placed on the leading edge of the window
- Should not be hidden when collapsed
- Can work alongside tabs for additional navigation layers

**Do**: Use navigation rails for tablet and desktop navigation

**Don't**: Don't use navigation rails for compact window sizes. Use a navigation bar instead.

### Collapsed Navigation Rail

The collapsed nav rail runs along the leading edge of the window and should contain 3-7 navigation items. It should not be hidden.

**Guidelines**:

- Contains 3-7 navigation items
- Always visible (should not be hidden)
- Icon-only display in collapsed state
- Used in medium to extra-large window sizes
- Can be used in medium windows with few destinations
- Compact windows should always use a navigation bar instead

**Do**: Use collapsed navigation rail for 3-7 destinations on medium to extra-large screens

**Don't**: Don't use a standard navigation rail for compact layouts due to space constraints

**Alternative**: In medium windows with few destinations, consider using a navigation bar instead.

### Expanded Navigation Rail

The expanded navigation rail can be standard or modal, and should always open from a menu icon. An expanded rail can reveal secondary destinations not visible when collapsed.

**Standard configuration**:

- Placed beside body content
- Best for larger windows with lots of available space
- Does not overlap content
- Content automatically adjusts when rail expands

**Modal configuration**:

- Overlaps the body content
- Should be opened from a menu icon
- Use for:
  - Information dense layouts where space is limited
  - Products with many navigation items

**Guidelines**:

- Always opens from a menu icon
- Can reveal secondary destinations
- Standard configuration for spacious layouts
- Modal configuration for space-constrained layouts
- Content adjusts automatically when expanding

**Do**: Use standard expanded rail for larger windows with available space

**Do**: Use modal expanded rail for information dense layouts or products with many navigation items

### Hidden Expanded Rail

In immersive experiences, the expanded navigation rail can be hidden entirely, appearing only when the menu icon is selected.

**Guidelines**:

- Can be hidden in immersive experiences
- Appears only when menu icon is selected
- The collapsed navigation rail should not be hidden
- Use when maximum content space is needed

**Do**: Hide expanded navigation rail in immersive experiences, showing it only when menu icon is selected

**Don't**: Don't hide the collapsed navigation rail

## Anatomy

The navigation rail consists of the following elements:

1. **Container**: Holds all navigation items and spans vertically along the leading edge
2. **Menu (optional)**: Button to transition between collapsed and expanded states
3. **Floating action button (FAB) (optional)**: Placed at the top of the rail
4. **Icon - active**: Filled icon for the active destination
5. **Label text - active**: Text label for the active destination
6. **Active indicator**: Shows which destination is currently active
7. **Icon - inactive**: Outlined icon for inactive destinations
8. **Label text - inactive**: Text label for inactive destinations
9. **Large badge (optional)**: Shows count information
10. **Small badge (optional)**: Indicates updates or notifications
11. **Divider (optional)**: Separates rail from app content

### Container

The navigation rail should be placed on the leading edge of the window. This is the left side for left-to-right languages, and the right side for right-to-left languages.

**Guidelines**:

- Always placed on the leading edge of the window
- Always runs vertically along the side of a layout
- Container fill can be turned off so the nav rail appears directly on the surface
- When container fill is off, ensure all items have a minimum 3:1 color contrast
- Don't make it horizontal (use a navigation bar for horizontal navigation)

**Do**: Place the navigation rail on the leading edge, running vertically

**Don't**: Don't use the navigation rail horizontally. Use a navigation bar instead.

**Alignment**:

- Navigation rail items can be aligned as a group to the top or center of a layout
- On tablets, use center alignment to make it easier to reach items
- The menu icon and FAB should always be top-aligned

**Do**: Use center alignment on tablets to make items easier to reach

### Menu (Optional)

The menu button can transition between the collapsed and expanded navigation rails. Once expanded, the rail can reveal secondary destinations.

**Guidelines**:

- Menu button transitions between collapsed and expanded states
- When expanded, can reveal secondary destinations
- When the navigation rail is expanded, the menu icon should change to represent that it can be collapsed
- Don't use a logo as a menu button to expand the navigation rail

**Do**: Use menu button to transition between collapsed and expanded navigation rails

### Floating Action Button (FAB) (Optional)

The container of the navigation rail is ideal for anchoring the FAB to the top of a screen, placing the app's key action above navigation destinations.

**Guidelines**:

- Should be top-aligned in the navigation rail
- When nested within the navigation rail, the FAB's resting elevation should be level 0
- Avoid placing the FAB below navigation items
- The top of the rail can also be used for a logo, but avoid using logos that could be mistaken as buttons

**Do**: Place FAB at the top of the navigation rail, above navigation destinations

**Don't**: Don't place the FAB below navigation items

**Caution**: Use caution when placing logos in the rail where they might be confused with an action or destination

### Active Indicator

The active indicator shows which page is being displayed.

**Guidelines**:

- Use the active indicator only for the current open page
- Only one destination should have an active indicator at a time
- The active indicator hugs the label text in the expanded nav rail
- To achieve a similar style to the deprecated navigation drawer, consider modifying the active indicator to fill the container
- The target area should always span the full width

**Do**: Use the active indicator only for the current open page

**Don't**: Don't use the active indicator for more than one navigation item at a time

### Icons

Navigation rail items must use icons that symbolize the content of their page.

**Guidelines**:

- Icons should clearly represent each destination
- When a destination is selected, the icon fills and changes color
- An active indicator appears behind the icon
- Use filled icons for active destinations
- Use outlined icons for inactive destinations
- Browse popular icons on Google Fonts

**Do**: Use icons that symbolize the content of the page they open

**Contrast requirements**:

- When container fill is turned off, ensure all items have a minimum 3:1 color contrast
- Active and inactive icons must have sufficient contrast with the container

### Label Text

The label text should be a short, meaningful description of each navigation destination and another way for users to understand an icon's meaning.

**Guidelines**:

- All navigation items require a one-word label text
- Write clear and concise labels that describe the destination page
- Avoid wrapping long labels when possible
- If necessary, create a line break between words, or hyphenate longer words
- Labels should be short enough to not be truncated
- Don't shrink the type scale to fit longer text labels

**Do**: Write clear and concise labels that describe the destination page

**Don't**: Don't truncate or display an ellipsis in place of label text

**Don't**: Don't reduce the type size to fit more characters into a destination label

**Caution**: Break up longer phrases into two text lines if necessary

### Badges

Navigation rail icons can include badges to communicate dynamic information about the destination, such as counts or status.

**Types**:

- **Small badge**: Indicates an update or notification without showing a specific count
- **Large badge**: Shows the amount of updates with count information (with a maximum character count)

**Guidelines**:

- In collapsed nav rails, the badge is placed in the upper right corner of the icon
- In expanded nav rails, the badge should be placed next to the label text
- Use small badges for updates or notifications
- Use large badges for count information

**Do**: Use badges to communicate dynamic information about destinations

### Divider (Optional)

A vertical divider can help separate the rail from app content. The divider should be positioned on the edge of the rail container that's adjacent to the app's content area.

**Guidelines**:

- Use divider to make the navigation rail container distinct from other on-screen content
- Position on the edge adjacent to app's content area
- Helps distinguish rail from horizontally scrolling content

**Do**: Use a divider to create visual distinction between the rail and content

## Placement

In adaptive layouts, the navigation rail should be placed outside any panes, always along the leading edge of the window. Don't place it within body content.

**Guidelines**:

- Place outside any panes, along the leading edge of the window
- Don't place within body content
- When the navigation rail is hidden, the body content can fill in the remaining space as long as the menu icon is still accessible
- Tabs can be used alongside a navigation rail to create an extra layer of visible navigation

**Do**: Place navigation rail outside panes, along the leading edge

**Don't**: Don't place the navigation rail within body content

## Adaptive Design

Adaptive design allows an interface to respond or change based on context, such as the user, device, and usage.

### Resizing

When moving from a large screen to a small screen, a navigation rail can transform into a navigation bar, providing the same quick access in a configuration that's easier to use on smaller displays. Never use the navigation rail and navigation bar simultaneously.

**Window size classes**:

- **Compact**: Don't use a standard navigation rail for compact layouts due to space constraints. Use a navigation bar instead.
- **Medium**: Use a navigation rail, especially if prioritizing persistent vertical navigation over maximizing vertical content space. If there are more than five destinations, consider using a modal expanded nav rail instead.
- **Expanded to extra-large**: Use a navigation rail, not a navigation bar. Consider available horizontal space and the number of destinations when choosing between standard and modal.

**Guidelines**:

- Only use navigation rails for medium window size classes and larger
- Don't use a navigation bar simultaneously with a navigation rail
- Transform to navigation bar on smaller displays
- For more than five destinations, consider modal expanded nav rail

**Do**: Use navigation rail for medium to extra-large window sizes

**Don't**: Don't use navigation rail for compact window sizes. Use a navigation bar instead.

**Don't**: Never use the navigation rail and navigation bar simultaneously

### Presentation

When the navigation rail transitions from collapsed to expanded, the contents of the page should automatically adjust to fit. The contents of the navigation rail also expand to fill the space.

**Guidelines**:

- Page contents automatically adjust when rail expands/collapses
- Navigation rail contents expand to fill the space
- For example, the FAB should transition into an extended FAB
- Extra destinations can be shown in an expanded nav rail

**Do**: Use a standard expanded rail when there are secondary destinations or actions that have lower priority than the main navigation items

## Behavior

### Scrolling

Destinations in the navigation rail should remain visible and fixed when scrolling vertically.

**Vertical scrolling**:

- Rail destinations remain fixed while on-screen content scrolls vertically
- Rail should always stay visible during vertical scroll

**Horizontal scrolling**:

- If a layout scrolls horizontally, the rail can scroll off-screen or remain fixed
- To distinguish that content is scrolling underneath the rail, use a divider or add elevation to the rail
- Elevating the rail to level 1 creates visual distinction

**Guidelines**:

- Rail stays fixed during vertical scrolling
- Rail can scroll off or stay fixed during horizontal scrolling
- Use divider or elevation to distinguish rail from scrolling content

**Do**: Keep rail destinations fixed while content scrolls vertically

### Selection

When a destination is tapped, the destination screen uses a top-level transition pattern. In addition, the icon becomes filled and the active indicator expands from the center of the icon.

**Guidelines**:

- Use top-level transition pattern when navigating
- Icon becomes filled when selected
- Active indicator expands from the center of the icon
- Only one destination should be active at a time

**Do**: Use top-level transition pattern when selecting a destination

### Back

On Android, a gesture called predictive back allows people to swipe left or right on the screen to go back or dismiss modal components.

**Guidelines**:

- Predictive back only applies to the modal expanded navigation rail
- Previous screen is revealed in a preview to signal the destination
- The nav rail pops off the edge of the window during the predictive back gesture
- A list of compatible components is available on the gestures page

**Do**: Support predictive back gesture for modal expanded navigation rail on Android

## Best Practices

1. **Destination count**: Use navigation rails for 3-7 destinations only
2. **Window sizes**: Use for medium to extra-large window sizes only, not compact
3. **Placement**: Always place on the leading edge of the window, outside panes
4. **Orientation**: Always vertical, never horizontal (use navigation bar for horizontal)
5. **Visibility**: Collapsed rail should always be visible, expanded can be hidden
6. **Menu button**: Use menu button to transition between collapsed and expanded states
7. **FAB placement**: Place FAB at the top of rail, above navigation items
8. **Active indicator**: Only show on one destination at a time
9. **Icons**: Use filled icons for active, outlined for inactive
10. **Label text**: One word per label, no truncation or size reduction
11. **Badges**: Small for updates, large for counts
12. **Alignment**: Center alignment on tablets for easier reach
13. **Scrolling**: Keep rail fixed during vertical scroll
14. **Transitions**: Use top-level transition pattern for navigation
15. **No simultaneous use**: Never use navigation rail and navigation bar together

## Quick Reference

### Destination Count

| Count | Usage | Alternative |
|-------|-------|-------------|
| 1-2 | Don't use navigation rail | Use tabs or other navigation |
| 3-7 | Use navigation rail | Recommended range |
| 8+ | Consider modal expanded rail | Or organize with tabs |

### Window Size Classes

| Window Size | Navigation Component | Configuration |
|-------------|----------------------|--------------|
| Compact | Navigation bar | Don't use rail |
| Medium | Navigation rail | Standard or modal expanded |
| Expanded to extra-large | Navigation rail | Standard or modal expanded |

### Rail Types

| Type | Visibility | Use When |
|------|------------|----------|
| Collapsed | Always visible | 3-7 primary destinations |
| Expanded (standard) | Beside content | Larger windows with space |
| Expanded (modal) | Overlaps content | Space-limited or many items |
| Hidden expanded | Menu icon only | Immersive experiences |

### Icon States

| State | Icon Style | Indicator |
|-------|------------|-----------|
| Active | Filled | Active indicator visible |
| Inactive | Outlined | No indicator |

### Badge Types

| Badge Type | Use For | Placement (Collapsed) | Placement (Expanded) |
|------------|---------|----------------------|----------------------|
| Small badge | Updates, notifications | Upper right of icon | Next to label text |
| Large badge | Count information | Upper right of icon | Next to label text |

### Alignment Options

| Alignment | Use For | Items Affected |
|-----------|---------|----------------|
| Top | Default | Navigation items |
| Center | Tablets | Navigation items (easier reach) |
| Top (fixed) | Always | Menu icon and FAB |

## Common Patterns

### Standard Collapsed Rail

- **Destinations**: 3-7 primary destinations
- **Configuration**: Collapsed (icon-only)
- **Placement**: Leading edge, always visible
- **Use case**: Standard tablet/desktop navigation

### Standard Expanded Rail

- **Destinations**: 3-7 primary + secondary destinations
- **Configuration**: Expanded beside content
- **Placement**: Leading edge, standard configuration
- **Use case**: Larger windows with available space

### Modal Expanded Rail

- **Destinations**: Many navigation items
- **Configuration**: Expanded overlapping content
- **Placement**: Leading edge, modal configuration
- **Use case**: Information dense layouts or products with many items

### Rail with FAB

- **Destinations**: 3-7 destinations
- **FAB**: Top-aligned in rail
- **Use case**: Apps with a primary action alongside navigation

### Hidden Expanded Rail

- **Destinations**: 3-7 destinations
- **Configuration**: Hidden until menu icon selected
- **Use case**: Immersive experiences needing maximum content space

### Rail with Tabs

- **Navigation**: Rail for primary destinations
- **Tabs**: Secondary navigation layer
- **Use case**: Complex apps needing multiple navigation levels
