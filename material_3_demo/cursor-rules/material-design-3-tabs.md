---
description: Material Design 3 tabs component guidelines. Use this rule when implementing tabs in Material Design 3 applications to ensure proper usage, anatomy, tab types, placement, responsive layout, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Tabs

## When to Use

When implementing tabs in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, tab types, placement, responsive layout, and behavior patterns. Tabs organize groups of related content that are at the same level of hierarchy.

## Overview

Tabs organize groups of related content that are at the same level of hierarchy. Tab labels can include icons and text. Text labels should be short. There are two types of tabs: Primary tabs and Secondary tabs.

**Primary tabs** are placed at the top of the content under an app bar. They display the main content destinations.

**Secondary tabs** are used within a content area to further separate related content and establish hierarchy.

## Usage Guidelines

### Purpose

Tabs organize groups of related content that are at the same level of hierarchy.

**Key characteristics**:

- Organize related content at the same hierarchy level
- Display main content destinations (primary tabs)
- Separate related content within a content area (secondary tabs)
- Tab labels can include icons and text

### When to Use Tabs

**Do**: Utilize tabs to categorize related groups of content into clearly defined sets.

**Don't**: Don't use tabs to move through sequential content that needs to be read in a particular order. Instead, create hierarchy within the content using techniques like typography style and open space.

**Guidelines**:

- Use tabs to group related content at the same hierarchy level
- Avoid using tabs for sequential content that must be read in order
- Use primary tabs for main content destinations
- Use secondary tabs for additional hierarchy within content areas

### Tab Types

There are two types of tabs:

1. **Primary tabs**: Placed at the top of the content under an app bar. They display the main content destinations.
2. **Secondary tabs**: Used within a content area to further separate related content and establish hierarchy.

**Guidelines**:

- Primary tabs should be used when just one set of tabs is needed
- Secondary tabs are necessary when a screen requires more than one level of tabs
- Secondary tabs use a simpler style of indicator, but their function is identical to primary tabs
- Secondary tabs should always be placed below primary tabs

## Anatomy

The tab component consists of the following elements:

1. **Container**: Holds multiple tabs
2. **Icon (optional)**: Visual indicator for tab content
3. **Badge (optional)**: Shows notifications or updates
4. **Label**: Text description of tab content
5. **Divider**: Separates container from content below
6. **Active indicator**: Underline and color change for active tab

### Container

The container holds multiple tabs. Its contents can be fixed or scrollable. The container should always extend the full width of the window and be divided into equal sections, one for each tab.

**Guidelines**:

- Container extends the full width of the window
- Divided into equal sections, one for each tab
- Defined by a divider on the bottom edge to separate it from content below
- Content may scroll under the container
- Can be fixed (all tabs visible) or scrollable (tabs scroll horizontally)

### Icon (optional)

Icons communicate the type of content within a tab. Icons should be simple and recognizable.

**Guidelines**:

- Icons should be simple and recognizable
- Tabs can use a combination of labels and icons
- Icons alone aren't as effective as text labels at communicating complex content
- Use caution when representing tab content with icons alone, as an icon's meaning may not be clear

**Do**: Use icons that are globally recognized when using icons alone.

**Don't**: Don't use tabs with both icons and text labels on only some tabs, but not others.

### Label

Text labels should clearly and succinctly describe the content within the tab. Tab labels appear in a single row. Labels can use a second line if needed, with truncated text. Alternatively, scrollable tabs can allow room for longer titles.

**Guidelines**:

- Text labels should be short and succinct
- There should be a clear relationship to the title above
- Labels appear in a single row
- Can wrap to a second line if needed
- Can be truncated if necessary
- Scrollable tabs allow room for longer titles

**Scrollable tab offset**: When using scrollable tabs, the first visible tab should be offset by 52dp from the left side of the device for both web and mobile. The width of each tab is defined by the length of its text label.

**Do**: Offset the first scrollable tab 52dp from the leading edge so it's clear that more content is available.

**Don't**: Don't truncate labels unless required, as truncated text can impede comprehension. Avoid using inconsistent padding on each tab.

### Badges (optional)

Badges can be used on primary or secondary tabs to show notifications or updates related to a specific tab. Limit badge content to four characters, including a "+".

**Guidelines**:

- Badges show notifications or updates related to tab-specific content
- Limit badge content to four characters, including a "+"
- Small and large badges can both be used with tabs
- Once the user views the relevant content in the tab, the badge value should update or the badge should disappear entirely

### Active Indicator

To differentiate an active tab from an inactive tab, apply an underline and color change to the active tab's text and icon.

**Guidelines**:

- Active tab has an underline below the icon and text
- Active tab's text and icon change color to show it's active
- Inactive tabs maintain default styling

### Divider

The container is defined by a divider on the bottom edge to separate it from the content below.

**Guidelines**:

- Divider separates the tab container from content below
- Content may scroll under the container
- Provides visual separation between tabs and content

## Choosing the Tab Type

### Primary Tabs

Primary tabs should be used when just one set of tabs is needed. They are placed at the top of the content under an app bar and display the main content destinations.

**Use when**:

- Only one set of tabs is needed
- Displaying main content destinations
- Tabs are the primary navigation method

**Characteristics**:

- Placed at the top of content under an app bar
- Display main content destinations
- More prominent visual style

### Secondary Tabs

Secondary tabs are necessary when a screen requires more than one level of tabs. These tabs use a simpler style of indicator, but their function is identical to primary tabs.

**Use when**:

- Screen requires more than one level of tabs
- Need to further separate related content within a content area
- Establishing additional hierarchy

**Characteristics**:

- Placed within a content area
- Simpler style of indicator
- Always placed below primary tabs
- Function is identical to primary tabs

## Placement

Tabs are displayed in a single row, with each tab connected to the content it represents. As a set, all tabs are unified by a shared topic.

**Guidelines**:

- Tabs displayed in a single row
- Each tab connected to the content it represents
- All tabs unified by a shared topic
- Secondary tabs should always be placed below primary tabs
- Tabs can be joined with components like app bars, embedded in a specific UI region, or nested within components like cards and sheets
- Tabs control the UI region displayed below them

## Responsive Layout

### Fixed Tabs

For fixed tabs, the maximum width for each tab should be determined by the width of the widest tab. The group of tabs should use a fluid margin and align to the center or leading edge of the body region.

**Guidelines**:

- Maximum width determined by the widest tab
- Use fluid margin
- Align to center or leading edge of body region
- Avoid using more than four tabs at once
- At five or more tabs, the container becomes cramped

**Do**: Tabs can grow in width in relation to the number of items contained within.

**Don't**: Don't use more than four fixed tabs, as the container becomes cramped at five or more.

### Scrollable Tabs

When a set of tabs cannot fit on screen, use scrollable tabs. Scrollable tabs can use longer text labels and a larger number of tabs. They are best used for browsing on touch interfaces.

**Guidelines**:

- Use when tabs cannot fit on screen
- Can use longer text labels
- Can accommodate a larger number of tabs
- Best used for browsing on touch interfaces
- First visible tab offset by 52dp from leading edge
- Padding should remain the same when using scrollable tabs and long labels

## Behavior

### States

By default, tabs inherit enabled states with one active state. The inactive and active states of a tab can inherit hover, focus, and pressed states.

**States**:

- **Enabled**: Default state for all tabs
- **Active**: Currently selected tab (underline and color change)
- **Hover**: Mouse hover state
- **Focus**: Keyboard focus state
- **Pressed**: Touch or click pressed state

**Guidelines**:

- All tabs have enabled state by default
- One tab is active at a time
- Inactive tabs can show hover, focus, and pressed states
- Active tab shows underline and color change

### Fixed Tab Navigation

Fixed tabs display all tabs in a set simultaneously. They are best for switching between related content quickly, such as between transportation methods in a map.

**Navigation methods**:

1. **Tap a tab**: Navigate to a tab by tapping on it directly.
2. **Swipe within the content area**: To navigate between tabs, users can swipe left or right within the content area.

**Guidelines**:

- Display all tabs simultaneously
- Best for switching between related content quickly
- Tap individual tab to navigate
- Swipe left or right in content area to navigate
- Use caution when placing other swipeable content (such as interactive maps or list items) in the content area

**Do**: Use different gesture directions when using tabs (scroll up/down for content, swipe left/right for tabs).

**Don't**: Avoid placing swipeable items in the content area of a UI that has tabs, as the user may mistakenly swipe the wrong component.

### Scrollable Tab Navigation

Scrollable tabs are used when a set of tabs cannot fit on screen. They can use longer text labels and accommodate a larger number of tabs.

**Guidelines**:

- Use when tabs cannot fit on screen
- Can use longer text labels
- Can accommodate more tabs than fixed tabs
- Best used for browsing on touch interfaces
- First visible tab offset by 52dp from leading edge
- Padding should remain consistent

### Scrolling Content

When a screen scrolls up and down through content, tabs can either be fixed to the top of the screen, or scroll off the screen. If they scroll off the screen, they will return when the user scrolls upward.

**Guidelines**:

- Tabs can be fixed to the top of the screen during scroll
- Tabs can scroll off screen and reappear when scrolling upward
- Tabs can be used to create elevation
- Don't scroll tabs behind an app bar
- When tabs are attached to a component, they should appear and move as a single unit

**Do**: Tabs can scroll offscreen on scroll, and reappear when the page is scrolled up.

**Don't**: Don't scroll tabs behind an app bar. When tabs are attached to a component, they should appear and move as a single unit.

## Best Practices

1. **Group related content**: Use tabs to organize related content at the same hierarchy level
2. **Avoid sequential content**: Don't use tabs for sequential content that must be read in order
3. **Primary for main destinations**: Use primary tabs for main content destinations
4. **Secondary for hierarchy**: Use secondary tabs for additional hierarchy within content areas
5. **Short labels**: Keep tab labels short and succinct
6. **Icon consistency**: Use icons consistently across all tabs or none at all
7. **Globally recognized icons**: When using icons alone, use globally recognized icons
8. **Limit fixed tabs**: Avoid using more than four fixed tabs
9. **Scrollable offset**: Offset first scrollable tab 52dp from leading edge
10. **Gesture directions**: Use different gesture directions to avoid conflicts (scroll up/down for content, swipe left/right for tabs)
11. **Badge updates**: Update or remove badges once user views relevant content
12. **Active indicator**: Use underline and color change for active tab
13. **Consistent padding**: Maintain consistent padding across tabs
14. **Full width container**: Container should extend full width of window

## Quick Reference

### Tab Type Comparison

| Type | Use When | Placement | Characteristics |
|------|----------|-----------|----------------|
| Primary tabs | Only one set of tabs needed | Top of content under app bar | Main content destinations, more prominent |
| Secondary tabs | Multiple levels of tabs needed | Within content area, below primary | Additional hierarchy, simpler indicator style |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Holds multiple tabs, extends full width |
| Icon | No | Visual indicator, simple and recognizable |
| Label | Yes | Text description, short and succinct |
| Badge | No | Notifications (max 4 characters) |
| Divider | Yes | Separates container from content |
| Active indicator | Yes | Underline and color change for active tab |

### Behavior Patterns

| Pattern | Use When | Navigation | Guidelines |
|---------|----------|------------|------------|
| Fixed tabs | 4 or fewer tabs | Tap or swipe in content area | All tabs visible simultaneously |
| Scrollable tabs | More than 4 tabs or long labels | Scroll horizontally | Offset first tab 52dp from edge |

### Placement Guidelines

| Rule | Description |
|------|-------------|
| Single row | Tabs displayed in a single row |
| Shared topic | All tabs unified by shared topic |
| Hierarchy | Secondary tabs always below primary tabs |
| Full width | Container extends full width of window |

### State Guidelines

| State | Visual | Behavior |
|-------|--------|----------|
| Enabled | Default styling | All tabs enabled by default |
| Active | Underline and color change | One tab active at a time |
| Hover | Hover styling | Mouse hover state |
| Focus | Focus styling | Keyboard focus state |
| Pressed | Pressed styling | Touch or click pressed state |

## Common Patterns

### Primary Tab Navigation

- **Type**: Primary tabs
- **Placement**: Top of content under app bar
- **Use case**: Main content destinations
- **Navigation**: Tap tab or swipe in content area

### Secondary Tab Organization

- **Type**: Secondary tabs
- **Placement**: Within content area, below primary tabs
- **Use case**: Additional hierarchy within content
- **Navigation**: Same as primary tabs

### Fixed Tab Set

- **Type**: Fixed tabs
- **Count**: 4 or fewer tabs
- **Use case**: Quick switching between related content
- **Navigation**: All tabs visible, tap or swipe

### Scrollable Tab Set

- **Type**: Scrollable tabs
- **Count**: More than 4 tabs or long labels
- **Use case**: Many tabs or longer text labels
- **Navigation**: Scroll horizontally, offset 52dp from edge
