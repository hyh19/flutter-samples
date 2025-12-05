---
description: Material Design 3 Extended FAB component guidelines. Use this rule when implementing Extended FABs in Material Design 3 applications to ensure proper usage, placement, responsive behavior, and interaction patterns.
alwaysApply: false
---

# Material Design 3 Extended FABs

## When to Use

When implementing Extended FABs (Extended Floating Action Buttons) in Material Design 3 applications, follow these guidelines to ensure proper usage, placement, responsive behavior, and interaction patterns. Extended FABs are more prominent than regular FABs and provide persistent access to primary actions.

## Overview

Extended FABs are floating action buttons that include both an icon and a text label. They are more prominent than regular FABs and are designed for screens with long, scrolling views that require persistent access to a primary action. Extended FABs can transform into regular FABs based on available space and layout constraints.

## Usage Guidelines

### Primary Use Cases

**Use an Extended FAB when**:

- You need persistent access to a primary action on screens with long, scrolling views (e.g., checkout screens, article publishing)
- Label text helps users understand the main action
- You want to add further emphasis to the button beyond what a regular FAB provides
- The action is the page's primary action and needs to be visible at all times

**Example scenarios**:

- Checkout screens: "Check out" action
- Article publishing: "Publish" action
- Task creation: "Create task" action
- Flight search: "Find flights" action

### Additional Emphasis

The Extended FAB can provide more emphasis and clarity to a product's primary action. Since it has room for both a text label and icon, the Extended FAB can be effective where an icon alone is ambiguous. However, the relationship between an Extended FAB's icon and label should be clear.

**Do**: Use Extended FAB when an icon alone would be too vague (e.g., "Find flights" with airplane icon)

**Don't**: Use Extended FAB with an icon that's already clear on its own without a label

### One Per Screen

Like the regular FAB, only one Extended FAB should be used per screen. Multiple FABs compete for attention and disrupt visual hierarchy.

**Do**: Only show one prominent action at a time with the Extended FAB

**Don't**: Use multiple Extended FABs in one screen as it disrupts visual hierarchy

**Alternative**: If additional high-level actions are required, consider adding more buttons elsewhere on the page using appropriate styling (e.g., filled buttons)

### Not for Button Groups

The Extended FAB shouldn't be used as an option in a set of actions. Instead, use filled buttons for a similar level of emphasis when grouping actions.

**Do**: Use a button with appropriate styling to emphasize it in a group of buttons (e.g., filled button next to a "back" button)

**Don't**: Use the Extended FAB to convey an option in a set of actions

### Choosing a Size

There are three types of Extended FABs: small, medium, and large. Choose an appropriately-sized Extended FAB to add the right amount of emphasis for an action.

**Size selection guidelines**:

- **Large**: Appropriate in compact windows with one prominent action
- **Medium or Large**: Use in larger window sizes
- Choose size based on the level of emphasis needed and available screen space

## Anatomy

### Components

The Extended FAB consists of three main elements:

1. **Container**: A rounded rectangle that hugs its contents
2. **Label text**: Descriptive text (1-2 words maximum)
3. **Icon** (optional): Visual representation of the action

### Container

The Extended FAB container is a rounded rectangle that hugs its contents. The Extended FAB grows and shrinks with text length, maintaining a fixed-width appearance that centers and ignores the layout grid.

**Characteristics**:

- Rounded rectangle shape
- Hugs icon and text content
- Width adapts to text length
- Fixed-width appearance when centered

### Icon (Optional)

An Extended FAB's icon should intuitively represent its action. Unlike standard FABs, Extended FABs don't require an icon.

**Do**: Unlike standard FABs, Extended FABs don't require an icon

**Don't**: An Extended FAB can't have an icon without a text label

**Guidelines**:

- Icon should be intuitive and clearly related to the action
- Icon placement: left of label in LTR languages, right of label in RTL languages
- Icon is optional but recommended for clarity

### Label Text

The Extended FAB's label should clearly describe its action. Use 1-2 words at most. Keep in mind that localization may increase the amount of characters and width of the Extended FAB.

**Do**: Shorten the text as much as needed. Include an icon for additional context (e.g., "Save")

**Don't**: Avoid wrapping or truncating text (e.g., "Save draft in folder" - too long)

**Guidelines**:

- Maximum 1-2 words
- Clear, actionable description
- Consider localization impact on width
- Keep text concise to prevent wrapping

## Placement

### General Principles

Place the Extended FAB above the rest of the UI, off of elements like app bars. This ensures proper elevation hierarchy and visual separation.

**Do**: Place the Extended FAB above the rest of the UI, off of elements like app bars

**Don't**: Don't place the Extended FAB on top of toolbars. It disrupts the consistency of the elevation and surface layers.

### Mobile Placement

On mobile screens, avoid placing the Extended FAB in the upper half of the screen, as it disrupts the reading of the UI.

**Don't**: Don't place the Extended FAB in the upper half of a mobile screen, as it disrupts the reading of the UI

### Container Restrictions

Extended FABs should not be placed on cards or inside other containers. They are floating elements that should exist at the surface level.

**Don't**: Don't place Extended FABs on cards or inside other containers (e.g., dialogs)

### Floating Components

Avoid putting other floating components, like floating toolbars, on screen with the Extended FAB. Floating toolbars can be paired with FABs, but not Extended FABs.

**Don't**: Floating toolbars can be paired with FABs, but not Extended FABs

## Responsive Layout

### FAB Transformation

The FAB and Extended FAB can transform into each other depending on available space and layout. In a collapsed navigation rail, a FAB would be used. When the rail is expanded, the FAB can transform into an Extended FAB.

**Transformation scenarios**:

- Collapsed navigation: Use FAB
- Expanded navigation: Transform FAB to Extended FAB
- Limited space: Extended FAB can transform into FAB
- More space available: FAB can transform into Extended FAB

### Right-to-Left Languages

Extended FABs should mirror their elements in right-to-left (RTL) languages.

**LTR languages**:

- Icons should be placed to the left of labels
- Extended FAB typically placed at bottom right of screen

**RTL languages**:

- Icons should be placed to the right of labels
- Extended FAB typically placed at bottom left of screen

### Window Sizes

#### Compact and Medium Window Sizes

In compact and medium window sizes, the Extended FAB should be placed at the bottom of the screen, either center-aligned or aligned to the trailing edge of the window.

**Placement options**:

- Center-aligned at bottom of screen
- Aligned to trailing edge (right in LTR, left in RTL)

#### Expanded and Larger Window Sizes

In expanded and larger window sizes, the Extended FAB should appear either:

- At the bottom right edge of the window, in both LTR and RTL languages
- Within the navigation rail (at the top of the expanded navigation rail)

**Placement considerations**:

- Bottom right edge: Consistent placement across languages
- Navigation rail: Integrated with navigation structure
- Choose placement based on layout and navigation pattern

## Behavior

### Appearing

The Extended FAB surface expands when appearing on screen using an enter and exit transition pattern. This creates a smooth, animated appearance that draws attention to the action.

**Transition pattern**: Enter and exit transition

**Visual effect**: Surface expands to reveal the Extended FAB

### Expanding

The Extended FAB can expand and adapt to any shape using a container transform transition pattern. This includes a surface that is part of the app structure, or a surface that spans the entire screen.

**Transition pattern**: Container transform

**Use cases**:

- Expanding to full-screen surfaces
- Adapting to different container shapes
- Transforming into other UI elements

### Transforming

The Extended FAB can transform into a FAB on scroll to temporarily take up less space on screen. This provides a balance between visibility and screen real estate.

**Transformation behavior**:

- Extended FAB → FAB: When scrolling down or space is limited
- FAB → Extended FAB: When scrolling up or more space is available

### Scrolling

The Extended FAB can transform into a FAB when scrolling down, and back to an Extended FAB when scrolling up. This adaptive behavior helps maintain visibility while preserving screen space during scrolling.

**Scrolling behavior**:

- **Scroll down**: Extended FAB collapses to FAB
- **Scroll up**: FAB expands to Extended FAB

**Transformation details**:

When the FAB switches to an Extended FAB, the following transitions occur:

1. The FAB shape changes (from circle to rounded rectangle)
2. FAB icon moves to the left (in LTR languages)
3. FAB text label fades in

**Benefits**:

- Maintains action visibility during scrolling
- Adapts to user's scrolling behavior
- Preserves screen space when needed

## Best Practices

1. **One per screen**: Use only one Extended FAB per screen to maintain visual hierarchy
2. **Persistent access**: Use for actions that need to be accessible during long scrolling
3. **Clear labels**: Keep label text to 1-2 words and make it action-oriented
4. **Icon clarity**: Use icons that are intuitive, or omit if the label is clear enough
5. **Proper placement**: Place above UI elements, not on toolbars or in upper mobile screen areas
6. **Avoid containers**: Don't place Extended FABs on cards or inside dialogs
7. **Responsive transformation**: Allow Extended FAB to transform to FAB based on space and scroll
8. **RTL support**: Ensure proper icon and label placement for RTL languages
9. **Size selection**: Choose appropriate size (small, medium, large) based on emphasis needs
10. **Not for groups**: Use filled buttons instead when grouping multiple actions

## Quick Reference

### Extended FAB vs Regular FAB

| Aspect | Extended FAB | Regular FAB |
|--------|--------------|-------------|
| Label | Required (1-2 words) | Not available |
| Icon | Optional | Required |
| Emphasis | Higher | Lower |
| Use case | Long scrolling views, persistent access | Quick actions, compact spaces |
| Size options | Small, Medium, Large | Small, Medium, Large |

### Size Selection Guide

| Window Size | Recommended Size | Placement |
|-------------|------------------|-----------|
| Compact | Large (if one prominent action) | Bottom center or trailing edge |
| Medium | Medium or Large | Bottom center or trailing edge |
| Expanded | Medium or Large | Bottom right or navigation rail |
| Large | Medium or Large | Bottom right or navigation rail |

### Placement Guide

| Screen Type | Placement | Notes |
|-------------|-----------|-------|
| Mobile (compact/medium) | Bottom center or trailing edge | Avoid upper half of screen |
| Desktop (expanded/large) | Bottom right or navigation rail | Consistent in LTR and RTL |
| Navigation rail | Top of expanded rail | When integrated with navigation |

### Transformation Triggers

| Trigger | Transformation | Use Case |
|---------|---------------|----------|
| Scroll down | Extended FAB → FAB | Save space during scrolling |
| Scroll up | FAB → Extended FAB | Restore full visibility |
| Collapsed navigation | Extended FAB → FAB | Limited space |
| Expanded navigation | FAB → Extended FAB | More space available |

## Common Patterns

### Checkout Flow

- **Extended FAB**: "Check out" action
- **Placement**: Bottom center on checkout screen
- **Behavior**: Persistent during cart scrolling
- **Size**: Large for emphasis

### Content Publishing

- **Extended FAB**: "Publish" action
- **Placement**: Bottom right on article screen
- **Behavior**: Transforms to FAB on scroll
- **Size**: Medium or Large

### Task Management

- **Extended FAB**: "Create task" action
- **Placement**: Bottom right on task list
- **Behavior**: Persistent access during list scrolling
- **Size**: Medium

### Search Actions

- **Extended FAB**: "Find flights" with airplane icon
- **Placement**: Bottom right on search screen
- **Behavior**: Icon provides context for ambiguous action
- **Size**: Medium or Large
