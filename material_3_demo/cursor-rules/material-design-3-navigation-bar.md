---
description: Material Design 3 navigation bar component guidelines. Use this rule when implementing navigation bars in Material Design 3 applications to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Navigation Bar

## When to Use

When implementing navigation bars in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns. Navigation bars provide access to primary destinations in an app and are positioned at the bottom of windows for convenient access.

## Overview

Navigation bars provide access to three to five destinations. Each destination is represented by an icon and label text, with one navigation destination always active. When a navigation bar icon is tapped or focused, people are taken to the navigation destination associated with that icon. Navigation bars adapt to different window sizes, using vertical items in compact windows and horizontal items in medium windows.

## Usage Guidelines

### Purpose

Navigation bars should be used for three to five main pages in the product, specifically on mobile or tablet devices. They provide quick access to top-level destinations of equal importance.

**Guidelines**:

- Use for three to five main pages in the product
- Mobile or tablet only (not for desktop)
- Each destination should be of equal importance
- Navigation bars shouldn't be used for accessing single tasks, such as viewing one email

**Do**: Use navigation bars for top-level destinations on mobile or tablet

**Don't**: Don't use navigation bars for desktop layouts. Instead, use a navigation rail or tabs.

### Number of Destinations

Navigation bars should contain three to five destinations. This range ensures adequate space for each destination and prevents visual collisions.

**Guidelines**:

- Minimum: 3 destinations
- Maximum: 5 destinations
- All destinations should be of equal importance
- Each destination requires an icon and label text

**Do**: Use navigation bars with three to five destinations

**Don't**: Don't use a navigation bar for fewer than three destinations. Instead, use tabs.

**Don't**: Avoid putting more than five navigation items in a navigation bar. The elements may collide and there likely won't be enough space for translated text.

**Alternative**: For products with more than five navigation items, consider using tabs to organize similar content within a page, or hide the navigation behind a menu icon using a modal expanded navigation rail.

### Vertical vs Horizontal Items

The navigation items can be vertical or horizontal, depending on the window size.

**Vertical items**:

- Use in compact windows, like mobile
- Text appears below the icon and indicator
- Best for narrow screens with limited horizontal space

**Horizontal items**:

- Use in medium windows, like tablets
- Icon and text appear beside each other inside the indicator
- Better use of available horizontal space

**Guidelines**:

- Use vertical items in compact windows
- Use horizontal items in medium windows
- Horizontal items are centered in the nav bar with outer margins
- Items maintain consistent spacing regardless of orientation

**Do**: Use vertical navigation items in compact windows and horizontal items in medium windows

### Navigation vs Tabs

Use navigation bars for distinct pages and tabs for related content within a page.

**Navigation bars**:

- For distinct, top-level pages
- Each destination is a separate screen
- Used for primary navigation

**Tabs**:

- For related content within a page
- Organize similar content sections
- Used for secondary navigation

**Do**: Use navigation for distinct pages and tabs for related content within a page

**Guidelines**:

- Navigation bars navigate between different pages
- Tabs organize content within a single page
- Don't confuse navigation destinations with tab content

### Fixed Positions

Navigation bar destinations have fixed positions. Don't scroll them or modify their positions.

**Don't**: Navigation bar destinations have fixed positions. Don't scroll them or modify their positions.

**Guidelines**:

- Destinations maintain fixed positions
- Don't allow scrolling within the navigation bar
- Don't modify destination positions dynamically
- Ensure all destinations are always visible

## Anatomy

The navigation bar consists of the following elements:

1. **Container**: Holds all navigation items and spans the full width
2. **Navigation items**: Individual destination elements
3. **Icon**: Represents each destination (24x24dp)
4. **Label text**: Describes the destination (1-2 words)
5. **Active indicator**: Shows which destination is currently active
6. **Large badge (optional)**: Shows count information
7. **Small badge (optional)**: Indicates updates or notifications

### Container

The container should always be placed at the bottom of the product and span the full length of the window. Navigation items are centered within the container.

**Guidelines**:

- Always placed at the bottom of the window
- Spans 100% of the window width
- Has a color fill to provide separation from other content
- Navigation items are centered within the container

**Do**: Place the navigation bar container at the bottom with full width

### Navigation Items

Navigation items hold all elements for each destination: the icon, label text, and active indicator.

**Vertical items**:

- Text appears below the icon and indicator
- Best for compact windows
- Icon and indicator are stacked vertically with text

**Horizontal items**:

- Icon and text appear beside each other inside the indicator
- Best for medium windows
- More efficient use of horizontal space

**Guidelines**:

- Navigation bar is divided into equal-width segments
- Items have padding from the window edge
- All items maintain consistent spacing
- Items are centered in the nav bar with outer margins

### Icons

Navigation bar items must use icons that symbolize the content of their page. Icons should be 24x24dp in size.

**Guidelines**:

- Use icons that clearly represent each destination
- Icons must be 24x24dp
- Use filled icons for the active destination
- Use outlined icons for inactive destinations
- If an icon doesn't have a filled version, apply semibold weight instead

**Do**: Use filled icons when the navigation item is active

**Caution**: If a filled version of an icon is unavailable, the icon's weight must increase

**Contrast requirements**:

- Active and inactive icons must have a minimum 3:1 contrast ratio with the container
- Don't use multiple or low-contrast colors in a navigation bar
- This makes it harder for people to distinguish the active item and navigate to other destinations

**Don't**: Don't use multiple or low-contrast colors in a navigation bar, as they make it harder for people to distinguish the active item and navigate to other destinations

### Active Indicator

The active indicator shows which page from the nav bar is currently being displayed.

**Guidelines**:

- Use the active indicator only for the active destination
- Only one destination should have an active indicator at a time
- The indicator expands from the center of the icon when switching between destinations
- The active indicator animation should only apply on one axis to better represent a flat, shared plane

**Do**: Use the active indicator only for the active destination

**Don't**: Don't use the active indicator for more than one destination at a time

### Label Text

The label text should be a short, meaningful description of each navigation destination and another way for people to understand an icon's meaning.

**Guidelines**:

- All navigation items require label text
- Label text should be 1-2 words
- Must be brief and clear
- Don't wrap or truncate text as it can make the label hard to understand
- Don't shrink longer text to fit on a single line

**Do**: Use brief text labels to identify the purpose of a destination

**Don't**: Don't remove the labels from navigation items

**Don't**: Don't wrap or truncate text as it can make the label hard to understand

**Don't**: Don't shrink longer text to fit on a single line

### Badges (Optional)

Navigation bars can display badges in the upper right corners of the destination icon. Badges can contain dynamic information, such as the number of new messages.

**Types**:

- **Small badge**: Indicates an update or notification without showing a specific count
- **Large badge**: Shows the amount of updates with count information

**Guidelines**:

- Badges overlap the icon in both vertical and horizontal navigation items
- Use a small badge to indicate an update
- Use a large badge to show the amount of updates
- Badges appear in the same position regardless of item orientation

**Do**: Use a small badge to indicate an update, and a large badge to show the amount of updates

## Placement

### FAB Placement

The floating action button (FAB) is placed above the navigation bar. Nav bars are always placed at the bottom of the window.

**Guidelines**:

- The FAB should be right-aligned above the navigation bar
- FAB should not cover the navigation bar
- Maintain proper spacing between FAB and navigation bar

**Do**: The FAB should be right-aligned above the navigation bar

**Don't**: Don't cover the navigation bar with a FAB

### Temporary Coverage

Navigation bars can be temporarily covered by dialogs, bottom sheets, navigation drawers, the on-screen keyboard, or other elements needed to complete a flow. They should not be permanently obstructed on any screen.

**Guidelines**:

- Temporary coverage is acceptable during specific flows (e.g., search with keyboard)
- Navigation bar should return to visibility when the flow is completed
- Don't permanently obstruct the navigation bar on any screen
- Ensure navigation remains accessible after temporary elements are dismissed

## Adaptive Design

Adaptive design allows an interface to respond or change based on context, such as the user, device, and usage.

### Resizing

Only use navigation bars for compact and medium window size classes.

**Window size classes**:

- **Compact**: For narrow windows, use a navigation bar or modal navigation rail
- **Medium**: Use a navigation bar or navigation rail. Decide based on whether horizontal or vertical space is more important
- **Expanded and extra-large**: Use a navigation rail instead. Decide based on available window space and the number of navigation destinations

**Guidelines**:

- Navigation bars are best suited for compact and medium window sizes
- Don't use navigation bars for desktop layouts
- For expanded and extra-large windows, use a navigation rail instead
- The navigation bar container spans 100% of the window width

**Do**: Use navigation bars for compact and medium window sizes

**Don't**: Don't use navigation bars for desktop layouts. Instead, use a navigation rail or tabs.

### Presentation

In medium window sizes, use horizontal nav items to better use available space. Horizontal nav items should remain centered with the same padding at each window size.

**Guidelines**:

- Use horizontal nav items in medium windows
- Horizontal items should remain centered with the same padding at each window size
- The spacing between destinations remains consistent
- Only the outer padding changes with window size

**Do**: A navigation bar in horizontal orientation keeps the same spacing between destinations

## Behavior

### Navigation

When selecting a navigation bar item not currently selected, the product navigates to that destination's screen using a top-level transition pattern. It can either remember where you left off, or reset to the default view.

**State management**:

- **Preserve state**: If someone has interacted with this destination, it returns to their scroll position, current tab, and in-line search status
- **Reset state**: Any prior user interactions are reset, including scroll position, tab selection, and in-line search

**Guidelines**:

- Choose the behavior that best suits the product and user needs
- An app that requires frequent switching between sections should preserve each section's state
- When a destination is tapped, the destination screens use a top-level transition pattern
- The icon becomes filled and the active indicator expands from the center of the icon

**Do**: After selecting an item on the bottom navigation bar, the app navigates to that destination's screen

### Re-selecting Active Destination

Re-selecting the currently active destination should reset the scroll position to the top of the page.

**Guidelines**:

- Tapping the already-selected destination scrolls to the top
- This provides a quick way to return to the beginning of the current page
- Don't swipe between destinations

**Don't**: Don't swipe between destinations. Swiping across the screen does not navigate between destinations, and is not supported by the navigation bar. Swipe behavior should be reserved for related items, such as cards in a carousel, or actions such as archiving a list item.

**Do**: Selecting the already selected navigation item scrolls to the top of the screen

### Scrolling

Upon scroll, the navigation bar can appear or disappear.

**Guidelines**:

- Scrolling downward can hide the navigation bar
- Scrolling upward reveals it
- Don't hide the navigation bar on scroll when a screen reader is active
- This behavior helps maximize content visibility while maintaining navigation access

**Do**: Scrolling downward can hide the navigation bar; scrolling upward reveals it

**Don't**: Don't hide the navigation bar on scroll when a screen reader is active

### Selection

The icon becomes filled and the active indicator expands from the center of the icon when switching between destinations.

**Guidelines**:

- The active indicator animation should only apply on one axis to better represent a flat, shared plane
- Icon changes from outlined to filled when selected
- Active indicator provides clear visual feedback
- Animation should be smooth and clear

**Do**: An active indicator appears when the item is selected

## Best Practices

1. **Destination count**: Use navigation bars for three to five destinations only
2. **Device targeting**: Use on mobile or tablet only, not for desktop
3. **Label text**: Always include label text (1-2 words) for each destination
4. **Icon style**: Use filled icons for active destinations, outlined for inactive
5. **Fixed positions**: Don't scroll or modify destination positions
6. **Active indicator**: Only show active indicator on one destination at a time
7. **Contrast**: Ensure minimum 3:1 contrast ratio for icons with container
8. **FAB placement**: Right-align FAB above navigation bar, don't cover it
9. **State management**: Choose preserve or reset state based on product needs
10. **Re-selection**: Re-selecting active destination scrolls to top
11. **Scrolling behavior**: Can hide on scroll down, reveal on scroll up (except with screen reader)
12. **Window sizes**: Use for compact and medium windows only
13. **Orientation**: Use vertical items in compact windows, horizontal in medium windows
14. **Badges**: Use small badges for updates, large badges for counts
15. **No swiping**: Don't support swipe gestures for navigation

## Quick Reference

### Destination Count

| Count | Usage | Alternative |
|-------|-------|-------------|
| 1-2 | Don't use navigation bar | Use tabs |
| 3-5 | Use navigation bar | Recommended range |
| 6+ | Don't use navigation bar | Use navigation rail or tabs |

### Window Size Classes

| Window Size | Navigation Component | Item Orientation |
|-------------|----------------------|------------------|
| Compact | Navigation bar | Vertical |
| Medium | Navigation bar | Horizontal |
| Expanded | Navigation rail | N/A |
| Extra-large | Navigation rail | N/A |

### Icon States

| State | Icon Style | Indicator |
|-------|------------|-----------|
| Active | Filled (or semibold) | Active indicator visible |
| Inactive | Outlined | No indicator |

### Badge Types

| Badge Type | Use For | Placement |
|------------|---------|-----------|
| Small badge | Updates, notifications | Upper right of icon |
| Large badge | Count information | Upper right of icon |

### State Management

| Behavior | When to Use |
|----------|------------|
| Preserve state | Frequent switching between sections |
| Reset state | Each visit should start fresh |

## Common Patterns

### Standard Navigation Bar

- **Destinations**: 3-5 top-level pages
- **Orientation**: Vertical (compact) or horizontal (medium)
- **Icons**: Filled for active, outlined for inactive
- **Labels**: 1-2 words per destination
- **Use case**: Primary navigation on mobile/tablet apps

### Navigation with Badges

- **Destinations**: 3-5 with optional badges
- **Badges**: Small for notifications, large for counts
- **Placement**: Upper right of destination icons
- **Use case**: Apps with notifications or unread counts (messages, emails)

### Navigation with State Preservation

- **Destinations**: 3-5 sections with rich content
- **Behavior**: Preserves scroll position and tab state
- **Use case**: Apps where users frequently switch between sections

### Navigation with State Reset

- **Destinations**: 3-5 sections
- **Behavior**: Resets to default view on each navigation
- **Use case**: Apps where each visit should start fresh
