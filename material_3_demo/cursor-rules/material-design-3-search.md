---
description: Material Design 3 search component guidelines. Use this rule when implementing search functionality in Material Design 3 applications to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Search

## When to Use

When implementing search functionality in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, adaptive design, and behavior patterns. Search is a navigation method that allows people to quickly find information across an app.

## Overview

Search lets people enter a keyword or phrase to get relevant information. People input a query into the search bar or text field of the search view and then see related results. Search view, which can display dynamic suggestions, is the focused state of a search bar.

## Usage Guidelines

### Purpose

Search is a navigation method that allows people to quickly find information across an app. People input a query into the search bar or text field of the search view and then see related results.

**Guidelines**:

- Search provides a quick way to find information across an app
- People can input queries through search bar or search view
- Search view displays dynamic suggestions and results
- Search view is the focused state of a search bar

### Search Bar vs Search View

**Search bar**: A persistent and prominent search field at the top of the screen. Use a search bar when search is the primary focus of the app.

**Search view**: A full-screen modal on mobile, typically opened by selecting a search icon. Use a search view when search is not the primary focus of the app.

**Do**: Use a search bar when search is the primary focus of the app

**Do**: Use a search view when search is not the primary focus of the app

## Anatomy

### Search Bar

The search bar consists of four elements:

1. **Container**: Holds all other component elements, has rounded corners
2. **Leading icon button**: Navigation action (menu or up-arrow) or non-functional search icon
3. **Supporting text**: Short description of searchable information
4. **Trailing icon and avatar (optional)**: Up to two action icons on the right-hand side

**Components**:

- Container with rounded corners
- Leading icon button (navigation or search icon)
- Supporting text (hint text)
- Trailing icons (maximum of two)
- Optional avatar (can combine with one additional trailing icon)

### Search View

The search view consists of seven elements:

1. **Container**: Full screen on mobile, holds all elements
2. **Header**: Top section of the search view
3. **Leading icon button**: Navigation or search icon
4. **Supporting text**: Hinted search text (replaced by input text when typing)
5. **Input text**: User-entered search query
6. **Trailing icon button**: Clear icon or other actions
7. **Divider**: Separates groups of related results or suggestions

**Components**:

- Container (full screen on mobile)
- Header section
- Leading icon button
- Supporting text (hint)
- Input text (user query)
- Trailing icon button (clear or actions)
- Divider for separating result groups

### Container

The container holds all other component elements. The search bar container has rounded corners. The search view container is full screen on mobile.

**Guidelines**:

- Search bar container has rounded corners
- Search view container is full screen on mobile
- Containers hold all component elements
- Containers scale appropriately across window sizes

### Icons and Icon Buttons

#### Leading Icon

The left side of the bar should contain either a navigational action (such as a menu or up-arrow) or a non-functional search icon.

**Guidelines**:

- Use navigation action (menu, up-arrow) or non-functional search icon
- Place on the left side of the search bar
- Provides context or navigation capability

#### Trailing Icon

Up to two action icons can be located on the bar's right-hand side.

**Trailing icon actions can include**:

- Additional modes of searching like voice search
- A separate high-level action such as current location
- An overflow menu

**Do**: Use a maximum of two trailing icons

**Do**: Combine an avatar with one additional trailing icon only

**Guidelines**:

- Maximum of two trailing icons
- Can include voice search, location, or overflow menu
- Avatar can be combined with one additional icon
- Focused search view can show an optional clear icon

### Text

#### Hinted Search Text

Provide a short description of the information people can search.

**Guidelines**:

- Short, descriptive hint text
- Explains what can be searched
- Replaced by input text when user starts typing

#### Input Text

Once a person starts typing, the hinted search text is replaced with the input text.

**Guidelines**:

- Replaces hinted search text when typing begins
- Shows the user's search query
- Can be cleared using trailing clear icon

### Suggestions and Results

Present suggestions and search results in a compact, organized list. Consider including avatars or other high-priority items in the search results. This helps people quickly access what they're looking for.

**Guidelines**:

- Present in a compact, organized list
- Include avatars or high-priority items when relevant
- Show historical search suggestions as user types
- Display results below search bar or in search view

**Do**: Show suggestions and search results in a compact, organized list

### Dividers

Use dividers to separate groups of related results or suggested queries.

**Guidelines**:

- Separate groups of related results
- Organize suggested queries into distinct groups
- Improve visual hierarchy and scanning

**Do**: Use dividers to separate list items into distinct groups

## Placement Guidelines

### Search Bar

The search bar is a persistent and prominent search field at the top of the screen. Use a search bar when search is the primary focus of the app.

**Placement**:

- Persistent and prominent at the top of the screen
- Centered and usually at the top
- Can scroll away with content or remain fixed
- Should stay close to the content a person can search

**Do**: Place search bar at the top of the screen when search is the primary focus

**Guidelines**:

- Use when search is the primary focus of the app
- Place prominently at the top of the screen
- Can be fixed or scroll with content
- Maintains proximity to searchable content

### Search View

The search view is a full-screen modal on mobile, typically opened by selecting a search icon. Use a search view when search is not the primary focus of the app.

**Placement**:

- Full-screen modal on mobile
- Typically opened by selecting a search icon in app bar
- Can serve as a standalone destination in navigation bar

**Do**: Use search view when search is not the primary focus of the app

**Guidelines**:

- Use when search is secondary to other app functions
- Opens as full-screen modal on mobile
- Can be triggered from app bar search icon
- Can be a standalone navigation destination

## Adaptive Design

### Search Bar

When scaling layouts, consider how the search bar position and alignment should scale. In most cases, the search bar should stay in its layout region and scale in width accordingly. Internal elements anchor to the left and right as the parent container scales.

**Guidelines**:

- Stay in its layout region when scaling
- Scale in width accordingly
- Internal elements anchor to left and right
- Maintain proximity to searchable content

**Do**: Keep the search bar close to the content a person can search

### Search View

In medium and expanded windows, the search view can be a modal connected to the search bar. In compact window sizes, it's a full-screen modal.

**Responsive behavior**:

- **Compact windows**: Full-screen modal (default for mobile)
- **Medium and expanded windows**: Modal connected to the search bar

**Guidelines**:

- Full-screen modal on compact window sizes (mobile)
- Modal connected to search bar on medium and expanded windows
- Scales appropriately with window size changes
- Maintains layout region when scaling

**Do**: Switch search view from full-screen modal on mobile to a modal connected to the search bar on large screens

## Behavior

### Search Bar

#### Focus

On focus, the search bar expands into a search view, which can display historical search suggestions. Tap the back icon to release focus from the search box and dismiss search suggestions.

**Guidelines**:

- Expands into search view on focus
- Displays historical search suggestions
- Back icon releases focus and dismisses suggestions
- Returns to search bar state when focus is released

**Do**: Expand search bar to search view when focused

#### Search

A person can type a query or select from a suggestion, if available. When Return is pressed, the search is submitted. Search results are displayed below the search bar.

**Guidelines**:

- Users can type queries or select suggestions
- Press Return to submit search
- Results display below the search bar
- Search field needs an indicator (search icon or "Results" heading)

**Do**: Allow typing queries or selecting suggestions to trigger search

#### Scroll

Depending on needs, the search bar can scroll away with content or remain fixed at the top of the screen.

**Guidelines**:

- Can scroll away with content
- Can remain fixed at the top
- Reappears when scrolling down (if scrolled away)
- Choose based on app needs

**Do**: Allow search bar to scroll with content or remain fixed based on app needs

### Search View

#### Appearing

When the search icon in an app bar is tapped, the search view modal should open.

**Guidelines**:

- Opens when app bar search icon is tapped
- Appears as a modal overlay
- Provides full-screen search experience on mobile

**Do**: Open search view modal when search icon is tapped

#### Focus

Search view is typically displayed after a person taps the search bar. If search is the primary action, search view can serve as the primary focus state.

**Guidelines**:

- Displayed after tapping search bar
- Can serve as primary focus state
- Can be a standalone destination in navigation bar
- Provides focused search experience

**Do**: Display search view as primary focus when search is the primary action

#### Search

As a person types, historical search suggestions can show beneath the search bar. Tapping a suggestion or pressing Enter triggers a search. Results appear below the search bar, and they scroll beneath it. Search fields need an indicator that they're searching content. This indicator can be a search icon or a heading like "Results".

**Guidelines**:

- Show historical suggestions as user types
- Tapping suggestion or pressing Enter triggers search
- Results appear below search bar
- Results scroll beneath search bar
- Include search indicator (icon or "Results" heading)
- Search text field remains visible but not in focus when results display

**Do**: Show suggestions and search results in a compact, organized list

#### Back

The Back icon releases the focus from search, dismisses suggestions and the on-screen keyboard, and returns the search bar to its original state.

On Android, a gesture called predictive back allows a person to swipe left or right on the search bar:

- The search bar detaches from the screen edge to signal the full-screen view will minimize
- The previous screen is revealed in a preview

**Guidelines**:

- Back icon releases focus and dismisses suggestions
- Returns search bar to original state
- On Android, supports predictive back gesture
- Gesture reveals previous screen in preview

**Do**: Use Back icon to return to previous state

## Best Practices

1. **Choose appropriate component**: Use search bar when search is primary focus, search view when it's secondary
2. **Provide clear hints**: Use descriptive supporting text to explain what can be searched
3. **Show suggestions**: Display historical search suggestions to help users
4. **Organize results**: Present suggestions and results in compact, organized lists
5. **Use dividers**: Separate groups of related results or suggestions
6. **Limit trailing icons**: Use maximum of two trailing icons, or one icon with avatar
7. **Maintain focus behavior**: Expand search bar to search view on focus
8. **Handle scrolling**: Allow search bar to scroll with content or remain fixed based on needs
9. **Adapt to screen size**: Use full-screen modal on mobile, connected modal on large screens
10. **Provide clear feedback**: Include search indicators and result headings

## Quick Reference

### Component Comparison

| Component | Use When | Placement | Behavior |
|----------|----------|-----------|----------|
| Search bar | Search is primary focus | Top of screen, persistent | Expands to search view on focus |
| Search view | Search is secondary | Full-screen modal (mobile), modal (large screens) | Opens from search icon or search bar focus |

### Search Bar Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Holds all elements, rounded corners |
| Leading icon button | Yes | Navigation or search icon |
| Supporting text | Yes | Hint text describing searchable content |
| Trailing icon | No | Up to two action icons |
| Avatar | No | Can combine with one trailing icon |

### Search View Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Full screen on mobile |
| Header | Yes | Top section |
| Leading icon button | Yes | Navigation or search icon |
| Supporting text | Yes | Hint text (replaced by input) |
| Input text | Yes | User-entered query |
| Trailing icon button | No | Clear or action icon |
| Divider | No | Separates result groups |

### Placement Guide

| Context | Component | Rationale |
|---------|-----------|-----------|
| Primary search focus | Search bar | Persistent, prominent placement |
| Secondary search | Search view | Full-screen modal, opened on demand |
| Mobile | Search view | Full-screen modal |
| Large screens | Search view | Modal connected to search bar |

### Behavior Patterns

| Action | Search Bar | Search View |
|--------|------------|-------------|
| Focus | Expands to search view | Displays suggestions |
| Search | Submit with Return key | Submit with Enter or tap suggestion |
| Scroll | Can scroll with content or remain fixed | Results scroll beneath search bar |
| Back | Returns to unfocused state | Dismisses view, returns to previous screen |

## Common Patterns

### Primary Search App

- **Component**: Search bar
- **Placement**: Top of screen, persistent
- **Behavior**: Expands to search view on focus
- **Use case**: Search-focused apps, directories, content discovery

### Secondary Search Feature

- **Component**: Search view
- **Placement**: Opened from app bar icon
- **Behavior**: Full-screen modal on mobile
- **Use case**: Apps where search is available but not primary function

### Search with Suggestions

- **Component**: Search view
- **Features**: Historical suggestions, organized results
- **Behavior**: Shows suggestions as user types
- **Use case**: Apps with search history, autocomplete functionality
