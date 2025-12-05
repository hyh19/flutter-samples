---
description: Material Design 3 FAB component guidelines. Use this rule when implementing Floating Action Buttons in Material Design 3 applications to ensure proper usage, placement, responsive behavior, and interaction patterns.
alwaysApply: false
---

# Material Design 3 FABs

## When to Use

When implementing Floating Action Buttons (FABs) in Material Design 3 applications, follow these guidelines to ensure proper usage, placement, responsive behavior, and interaction patterns. FABs are the most prominent buttons designed for a page's primary action.

## Overview

Floating Action Buttons (FABs) help people take primary actions. They appear in front of all other content and are used for the most important action on a screen. FABs can be aligned left, center, or right, and can be positioned above the navigation bar or nested within it. FABs can use dynamic color and can transform into extended FABs or FAB menus based on context and screen size.

## Usage Guidelines

### Primary Use Case

**Use a FAB for**: The most important action on a screen. It appears in front of all other content.

**Rationale**: FABs are designed to be the most visually prominent button type, drawing immediate attention to the primary action.

**Key characteristics**:

- Appears in front of all other content
- Can be aligned left, center, or right
- Can be positioned above the navigation bar or nested within it
- Supports dynamic color

### Size Selection

There are three FAB sizes: FAB (small), Medium FAB, and Large FAB. Choose the FAB size based on the visual hierarchy of your layout.

**Note**: The small FAB is being deprecated and is no longer recommended.

#### FAB (Small - Deprecated)

**Use when**: Not recommended. Use Medium FAB instead.

**Rationale**: The small FAB is being deprecated in favor of the medium FAB.

#### Medium FAB (Most Recommended)

**Use when**: You need a FAB for most situations, especially in compact and medium windows.

**Rationale**: The medium FAB is recommended for most situations and works best in compact and medium windows. Use it for important actions without taking up too much space.

**Guidelines**:

- Recommended for most situations
- Works best in compact and medium window sizes
- Provides good balance between prominence and space usage

#### Large FAB

**Use when**: The layout calls for a clear and prominent primary action, especially in expanded and larger window sizes.

**Rationale**: A large FAB is useful in any window size when the layout calls for a clear and prominent primary action, but is best suited for expanded and larger window sizes, where its size helps draw attention.

**Guidelines**:

- Best for expanded and larger window sizes
- Use when maximum prominence is needed
- Helps draw attention to the primary action

### One Per Screen

Only one FAB should be used per screen. Multiple FABs compete for attention and make it hard to tell what the primary action should be.

**Do**: Use only one FAB per screen to maintain clear visual hierarchy

**Don't**: Don't display multiple FABs on a single screen

**Alternative**: FABs are not needed on every screen, such as when images represent primary actions

### Transformations

A FAB can transform into an extended FAB on larger screens, or it can transition into a FAB menu when selected.

#### Extended FAB Transformation

**Use when**: Label text is necessary to clarify the action, especially on larger screens.

**Rationale**: Use the extended FAB when label text is necessary. The extended FAB provides both icon and text label for better clarity.

**Guidelines**:

- Transform to extended FAB on larger screens
- Use when label text helps clarify the action
- Provides more context than icon-only FAB

#### FAB Menu Transformation

**Use when**: There are many types of actions relevant to the FAB.

**Rationale**: Use a FAB menu when there are many types of actions relevant to the FAB. The FAB menu opens from the FAB to display multiple related actions.

**Guidelines**:

- Use when multiple related actions are needed
- FAB menu opens from the FAB
- Provides access to 2-6 related actions

### Appropriate Actions

A FAB can trigger an action on the current screen, or it can perform an action that creates a new screen. A FAB promotes an important, constructive action.

**Use FABs for primary, positive actions such as**:

- Create
- Favorite
- Share
- Start a process
- Edit
- Navigate

**Do**: Use FABs for primary, positive actions

**Guidelines**:

- Actions should be constructive and important
- Should represent the primary action on the screen
- Should be positive, forward-moving actions

### Actions to Avoid

Avoid using a FAB for minor or destructive actions.

**Don't use FABs for**:

- Archive or trash
- Alerts or errors
- Limited tasks like cutting text
- Controls better suited to a toolbar (like controls to adjust volume or font color)

**Don't**: Don't use FABs for minor, overflow, unclear, or destructive actions

**Rationale**: FABs should be reserved for primary, positive actions. Minor or destructive actions should use other button types with appropriate emphasis levels.

## Anatomy

### Components

The FAB consists of two main elements:

1. **Container**: A square container that holds the icon
2. **Icon**: A clear and understandable icon representing the action

### Container

The FAB is typically displayed in a square container. The container shouldn't be covered by other elements, such as badges.

**Characteristics**:

- Square container shape
- Must have sufficient color contrast with the surface it's placed on
- Shouldn't be covered by other elements
- Needs to stand out from its background

**Do**: Ensure the FAB container color stands out from its background with sufficient contrast

**Guidelines**:

- Container must have sufficient color contrast
- Should not be covered by badges or other elements
- Color should be distinct from background surface

### Icon

An icon in a FAB should be clear and understandable. When hovering over a FAB on web products, FABs should display a tooltip with an accompanying icon text label. Use a filled icon instead of an outlined icon.

**Do**: Use clear and simple icons such as add, message, or edit

**Don't**: Don't use confusing or open-ended icons to symbolize less common actions

**Guidelines**:

- Icon should be clear and understandable
- Use filled icons instead of outlined icons
- On web, display tooltip with icon text label on hover
- A FAB shouldn't contain notifications or actions found elsewhere on a screen
- Icon should be simple and universally recognizable

## Responsive Layout

### General Principles

Place the FAB based on window size and layout context. Adjust the size of the FAB based on the context.

**Size guidelines**:

- Use a medium FAB for mobile layouts
- Use a large FAB for tablets and large screens

### Compact and Medium Window Sizes

In compact and medium window sizes, the best place for the FAB is typically the lower right corner of a screen, since it's easy to reach and is less likely to cover important content.

**Placement**:

- Lower right corner (LTR languages)
- Lower left corner (RTL languages)
- Easy to reach with thumb
- Less likely to cover important content

**Guidelines**:

- Place in lower right corner for LTR languages
- Place in lower left corner for RTL languages
- Consider thumb reach zone on mobile devices
- Avoid covering important content

### Expanded Window Sizes

In expanded window sizes, consider placing the FAB in the upper left corner, like in the navigation rail. This positions it as one of the first interactive elements people see when they land on the page.

**Placement options**:

- Upper left corner (navigation rail)
- One of the first interactive elements users see
- Integrated with navigation structure

**Do**: For large screens, place the FAB in the upper left corner

**Guidelines**:

- Consider navigation rail placement
- Position as early interactive element
- Integrate with navigation structure when appropriate

### Navigation Components

A FAB can be used within a navigation component, such as a navigation rail or navigation drawer.

**Do**: A FAB can be used within a navigation component, such as a navigation rail or navigation drawer

**Don't**: Individual components, such as cards, shouldn't have their own FAB

**Guidelines**:

- Can be integrated into navigation rail or drawer
- Should not be placed on individual cards
- Maintains proper elevation hierarchy
- Avoids cluttering individual content components

## Behavior

### Appearing

When a FAB animates on screen, it expands outward from a central point. The icon within it can be animated as well.

**Animation pattern**:

- Expands outward from a central point
- Icon can be animated separately
- Smooth enter transition

**Screen transitions**:

FABs can morph to launch related actions. When a screen changes its layout, the FAB should disappear and reappear during the transition.

**Reappearance**:

The FAB should only reappear if it's relevant to the new screen. It should reappear in the same position, if possible.

**Guidelines**:

- FABs should be relevant to screen content
- Not attached to the surface on which content appears
- Move separately from other UI elements
- Should disappear and reappear during screen transitions
- Reappear in same position when relevant to new screen

### Expanding

The FAB can expand and adapt to any shape using a container transform transition pattern. This includes a surface that is part of the app structure, or a surface that spans the entire screen.

**Transition pattern**: Container transform

**Use cases**:

- Expanding to full-screen surfaces
- Adapting to different container shapes
- Transforming into other UI elements
- Transitioning into a FAB menu

**Guidelines**:

- Use container transform transition pattern
- Can expand to any shape or surface
- Supports full-screen expansion
- Can transition into FAB menu

### Scrolling

FABs remain in place on scroll. Extended FABs can collapse into a FAB on scroll and expand on reaching the bottom of the view.

**Scrolling behavior**:

- FAB stays fixed in position during scroll
- Extended FAB can collapse to FAB when scrolling down
- Extended FAB can expand when reaching bottom or scrolling up
- Maintains visibility during content scrolling

**Guidelines**:

- FAB remains in place above scrolling background
- Extended FAB can adaptively collapse/expand based on scroll
- Maintains persistent access to primary action
- Doesn't interfere with scrolling content

### Moving Across Tabs

When tabs are present, the FAB should briefly disappear, then reappear when the new content moves into place. This shows that the FAB is not connected to any particular tab.

**Do**: The FAB should disappear and reappear when switching pages

**Don't**: Don't keep the FAB on screen when switching pages. Don't animate the FAB with body content.

**Guidelines**:

- FAB should disappear during tab/page transitions
- Reappear when new content is in place
- Shows FAB is not tied to specific tab
- Don't animate FAB horizontally with tab content

## Best Practices

1. **One per screen**: Use only one FAB per screen to maintain clear visual hierarchy
2. **Primary action**: Use FAB for the most important action on the screen
3. **Size selection**: Use medium FAB for most situations, large FAB for expanded screens
4. **Clear icons**: Use clear, simple, filled icons that are universally recognizable
5. **Proper placement**: Lower right on mobile, upper left on large screens
6. **Color contrast**: Ensure sufficient contrast between FAB and background
7. **Tooltips on web**: Display tooltips with icon text labels on hover for web products
8. **Positive actions**: Use for constructive actions, avoid destructive or minor actions
9. **Transformations**: Allow FAB to transform to extended FAB or FAB menu when appropriate
10. **Screen transitions**: FAB should disappear and reappear during screen transitions
11. **Navigation integration**: Can be used within navigation rail or drawer
12. **Avoid cards**: Don't place FABs on individual cards or components

## Quick Reference

### FAB Sizes

| Size | Status | Use For | Window Sizes |
|------|--------|---------|--------------|
| Small FAB | Deprecated | Not recommended | N/A |
| Medium FAB | Recommended | Most situations | Compact, Medium |
| Large FAB | Available | Prominent actions | Expanded, Large |

### Placement Guide

| Window Size | Placement | Rationale |
|-------------|-----------|-----------|
| Compact | Lower right corner | Easy to reach, less likely to cover content |
| Medium | Lower right corner | Easy to reach, less likely to cover content |
| Expanded | Upper left corner (navigation rail) | Early interactive element, integrated with navigation |
| Large | Upper left corner (navigation rail) | Early interactive element, integrated with navigation |

### Appropriate Actions

| Action Type | Use FAB? | Example |
|-------------|----------|---------|
| Create | Yes | Create new document |
| Favorite | Yes | Add to favorites |
| Share | Yes | Share content |
| Start process | Yes | Start workflow |
| Archive | No | Use other button type |
| Trash | No | Use other button type |
| Alerts | No | Use other button type |
| Toolbar controls | No | Use toolbar buttons |

### Transformation Options

| Transformation | Use When | Result |
|----------------|----------|--------|
| Extended FAB | Label text needed, larger screens | FAB with text label |
| FAB Menu | Multiple related actions | Menu with 2-6 actions |

## Common Patterns

### Content Creation

- **FAB**: "Create" or "Compose" action
- **Placement**: Lower right on mobile, upper left on desktop
- **Size**: Medium for mobile, Large for desktop
- **Icon**: Add or compose icon
- **Behavior**: Expands to create screen

### Sharing Content

- **FAB**: "Share" action
- **Placement**: Lower right corner
- **Size**: Medium
- **Icon**: Share icon
- **Transformation**: Can open FAB menu with share options

### Navigation Actions

- **FAB**: Primary navigation action
- **Placement**: Within navigation rail on large screens
- **Size**: Large
- **Icon**: Navigation-related icon
- **Behavior**: Integrated with navigation structure

### Task Management

- **FAB**: "Add task" or "Create task"
- **Placement**: Lower right on mobile
- **Size**: Medium
- **Icon**: Add icon
- **Behavior**: Expands to task creation form
