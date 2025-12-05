---
description: Material Design 3 side sheets component guidelines. Use this rule when implementing side sheets in Material Design 3 applications to ensure proper usage, anatomy, responsive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Side Sheets

## When to Use

When implementing side sheets in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, responsive design, and behavior patterns. Side sheets show secondary content anchored to the side of the screen.

## Overview

Side sheets are surfaces that contain supplementary content or actions to support tasks within a user flow. They are anchored to the left or right edge of the screen and can be either standard (persistent) or modal (temporary).

**Key characteristics**:

- Surfaces containing supplementary content or actions
- Anchored to the left or right edge of the screen
- Can be standard (non-blocking) or modal (blocking)
- Fixed width, typically span the height of the screen
- Support various content types including lists, forms, and actions

## Usage Guidelines

### Purpose

Side sheets display supplementary content and actions anchored to the side of the screen. They provide a consistent and predictable surface for contextual actions and information.

**Use when**:

- Displaying supplementary content that complements primary content
- Presenting actions that affect the screen's primary content (such as filters)
- Showing contextual information or features
- Providing a persistent or temporary surface for secondary content

**Guidelines**:

- Use for supplementary content and actions
- Provide consistent surface for contextual information
- Can contain various content types (lists, forms, actions)
- Choose between standard and modal based on window size and use case

### Standard Side Sheets

Standard side sheets are supplementary surfaces used mostly in medium to expanded window sizes, like tablet and desktop. They display content that complements the screen's primary content and remain visible while people interact with primary content.

**Characteristics**:

- Supplementary surfaces for medium to expanded window sizes
- Display content that complements primary content
- Remain visible while interacting with primary content
- Non-blocking behavior
- Body area adjusts to accommodate the sheet's width

**Use when**:

- Displaying a list of actions that affect the screen's primary content, such as filters
- Displaying supplemental content and features
- Working with medium to expanded window sizes (tablet and desktop)
- Content should remain accessible while viewing primary content

**Common uses include**:

- Displaying filters or action lists
- Showing supplemental information about primary content
- Providing contextual features and controls

**Guidelines**:

- Use for medium to expanded window sizes
- Content remains visible while interacting with primary content
- Body area shrinks to accommodate sheet width
- Maintains margin on body's trailing edge

**Do**: Use standard side sheets for supplementary content that complements primary content on larger screens.

**Don't**: Don't use standard side sheets on compact window sizes; use modal side sheets instead.

### Modal Side Sheets

Modal side sheets are preferred in compact window sizes, like mobile, due to limited screen size. They can display the same types of content as standard side sheets, but must be dismissed in order to interact with the underlying content.

**Characteristics**:

- Preferred for compact window sizes (mobile)
- Must be dismissed to interact with underlying content
- Include scrim (background overlay)
- Blocking behavior
- Can transition to standard side sheets at larger breakpoints

**Use when**:

- Working with compact window sizes (mobile)
- Content requires focus before proceeding
- Need blocking behavior for important actions
- Same content types as standard side sheets but in mobile context

**Guidelines**:

- Use for compact window sizes
- Must be dismissed before interacting with underlying content
- Include scrim to indicate blocking behavior
- Can transition to standard side sheets at larger screen sizes

**Do**: Use modal side sheets on compact window sizes when you need blocking behavior.

**Don't**: Don't use modal side sheets on larger screens when standard side sheets are more appropriate.

### Placement

Side sheets have a fixed width and typically span the height of the screen. Their dimensions depend on how the app's layout is subdivided into UI regions.

**Guidelines**:

- Fixed width, typically span screen height
- Place along the edge of the screen, usually on the right side
- Can be slightly inset by 16dp to avoid interference with navigational components
- Avoid insetting far beyond recommended margin (16dp)

**Do**: Place side sheets along the edge of the screen, usually on the right side to avoid interference with any navigational components on the left edge. They can be slightly inset by 16dp.

**Don't**: Don't inset a side sheet from the screen edges far beyond the recommended margin. This makes the sheet's position and scroll behavior unclear, while obscuring primary content.

## Anatomy

A container is the only required element of a side sheet. Side sheet layouts can vary widely to support the types of content they contain.

### Standard Side Sheet Elements

Standard side sheets consist of the following optional elements:

1. **Container**: Holds all side sheet elements (required)
2. **Divider (optional)**: Separates different types of content
3. **Headline (optional)**: Title or heading for the side sheet
4. **Close icon button (optional)**: Dismissal affordance

**Guidelines**:

- Container is the only required element
- All other elements are optional
- Size adapts to content and available space
- Flexible containers that accommodate various layouts

### Modal Side Sheet Elements

Modal side sheets consist of the following elements:

1. **Container**: Holds all side sheet elements (required)
2. **Back affordance (optional)**: Icon button to navigate back
3. **Headline (optional)**: Title or heading
4. **Close icon button (optional)**: Dismissal affordance
5. **Divider (optional)**: Separates different types of content
6. **Actions (optional)**: Buttons for actions like save, edit, or download
7. **Scrim**: Background overlay that dims app content (modal only)

**Guidelines**:

- Container is the only required element
- Scrim is required for modal side sheets
- All other elements are optional
- Close affordance is highly suggested for accessibility

### Container

Side sheet containers hold all side sheet elements. Their size is determined by the space those elements occupy. The container is the only required element of a side sheet. All other elements are optional.

**Guidelines**:

- Container is the only required element
- Size adapts to content and available space
- Fixed width, typically spans screen height
- Flexible containers that accommodate various layouts

### Icon Buttons (Optional)

Icon buttons can provide ways to exit a side sheet or move to a different experience. Because the primary content behind or beside a side sheet is always visible, it's important to provide affordances for leaving a side sheet and returning to the primary content.

**Back affordance**:

- Optional icon button in modal side sheets
- Typically placed in the upper left
- Allows navigation back to previous state
- Useful for multi-step flows within side sheets

**Guidelines**:

- Provide clear exit affordances
- Back button useful for navigation within side sheet flows
- Icon buttons should be easily accessible
- Consider user's need to return to primary content

### Close (Optional)

A close affordance provides a consistent method for dismissing a side sheet. It is optional, although highly suggested, and increases accessibility by making focused side sheets easier to close.

**Guidelines**:

- Highly suggested for better accessibility
- Provides consistent dismissal method
- Makes focused side sheets easier to close
- Typically placed in upper right corner
- Use close icon button component

**Do**: Include a close affordance to improve accessibility and user experience.

**Don't**: Don't rely solely on gestures or background taps for dismissal; provide a visible close button.

### Buttons (Optional)

Buttons represent actions available from a side sheet, and might include save, edit, or download. Use elevation, fill, and tone to call attention to specific actions.

**Guidelines**:

- Use buttons for primary actions (save, edit, download)
- Apply elevation, fill, and tone to emphasize important actions
- Place action buttons at bottom of side sheet when appropriate
- Use filled buttons for primary actions
- Consider button placement for easy access

**Do**: Use buttons with appropriate styling to highlight important actions.

**Don't**: Don't use too many buttons; prioritize the most important actions.

### Divider (Optional)

Dividers can separate different types of content and create distinct regions in a side sheet. Actions might be separated from content using a divider, or user-generated content might be separated from system-generated content.

**Guidelines**:

- Use to separate different types of content
- Create distinct regions within side sheet
- Separate actions from content when needed
- Use horizontal dividers for clear visual separation

**Do**: Use dividers to organize content into clear regions.

**Don't**: Don't overuse dividers; use them only when they improve content organization.

### Content (Optional)

Side sheets can display a wide variety of content and layouts, ranging from a list of actions to supplemental content in a tabular layout.

**Content types**:

- Lists of actions or menu items
- Form controls and inputs
- Supplemental information
- Media and images
- Tabular data
- Various custom layouts

**Guidelines**:

- Support various content types and layouts
- Content should be scannable and organized
- Use appropriate layouts for different content types
- Ensure content is accessible and readable

### Scrim (Modal Only)

Modal side sheets include a scrim (background overlay) that dims the app content behind them. The scrim indicates blocking behavior and helps focus attention on the side sheet.

**Guidelines**:

- Only present in modal side sheets
- Dims background content to focus attention
- Tapping the scrim dismisses the modal side sheet
- Helps indicate blocking behavior
- Required for modal side sheets

**Do**: Include scrim in modal side sheets to indicate blocking behavior.

**Don't**: Don't use scrim in standard side sheets; they are non-blocking.

## Responsive Layout

Side sheets adapt to different window sizes and can transition between modal and standard variants based on screen size.

### Width and Sizing

Side sheets have a default width, but can be resized depending on the needs of the layout. Note that when a standard side sheet opens, the body area shrinks to accommodate the sheet's width while maintaining a margin on the body's trailing edge.

**Guidelines**:

- Default width can be customized based on layout needs
- Standard side sheets cause body area to adjust and accommodate
- Body area shrinks to accommodate sheet width
- Maintains margin on body's trailing edge
- Fixed width, typically spans screen height

**Do**: Adjust side sheet width based on layout needs while maintaining proper margins.

**Don't**: Don't make side sheets too narrow or too wide; ensure they accommodate content appropriately.

### Adaptive Behavior

Modal side sheets on smaller screens can transition to standard side sheets at larger screen sizes. This provides a responsive experience that adapts to available screen space.

**Guidelines**:

- Modal side sheets transition to standard at larger breakpoints
- Adapts based on window size class
- Provides consistent experience across screen sizes
- Consider user's context when transitioning

**Do**: Transition modal side sheets to standard side sheets at larger screen sizes for better user experience.

**Don't**: Don't force modal behavior on larger screens when standard side sheets are more appropriate.

### RTL Language Support

In right-to-left (RTL) languages, side sheets should appear on the left edge of the window with all elements reversed.

**Guidelines**:

- Side sheets appear on left edge in RTL languages
- All elements are reversed (buttons, icons, layout)
- Maintains same functionality and behavior
- Ensures proper alignment with RTL navigation

**Do**: Reverse side sheet placement and elements for RTL languages.

**Don't**: Don't keep side sheets on the right edge in RTL languages; this conflicts with RTL navigation patterns.

## Behavior

Side sheets support independent scrolling and back gestures for navigation.

### Scrolling

Side sheets can vertically scroll independent of the rest of the UI. This allows their scroll position and content to persist while the page is scrolled, and vice versa. Side sheets cannot scroll horizontally.

**Guidelines**:

- Support independent vertical scrolling
- Scroll position persists while page is scrolled
- Content can persist independently of page scroll
- No horizontal scrolling supported
- Narrow width limits horizontal scrolling effectiveness

**Do**: Side sheets can vertically scroll internally when their content exceeds the screen height.

**Don't**: Don't allow horizontal scrolling in a side sheet or layout in a way that suggests horizontal scrolling. A side sheet's narrow width leaves limited space to fully view items.

### Back Gesture

On Android, a gesture called predictive back allows a user to swipe left or right on the side sheet.

**Behavior**:

- Side sheet detaches from the top and bottom edges of the screen to signal it will close
- Previous screen is revealed in a preview
- The side sheet and its content always scales in the direction of the user's gesture
- Supports predictive back gesture on Android

**Guidelines**:

- Support predictive back gesture on Android
- Provide visual feedback during gesture
- Preview previous screen during gesture
- Scale side sheet in direction of gesture
- Allow user to commit or cancel gesture

**Do**: Support predictive back gesture on Android for better navigation experience.

**Note**: A list of compatible components is available in the gestures article.

## Best Practices

1. **Choose appropriate type**: Use standard side sheets for medium to expanded window sizes, modal for compact sizes
2. **Placement**: Place side sheets on the right edge (or left for RTL), with optional 16dp inset
3. **Container required**: Container is the only required element; all others are optional
4. **Close affordance**: Highly suggested close button for better accessibility
5. **Scrim for modal**: Always include scrim in modal side sheets to indicate blocking behavior
6. **Vertical scrolling only**: Support vertical scrolling, avoid horizontal scrolling
7. **Responsive design**: Transition modal to standard side sheets at larger breakpoints
8. **RTL support**: Reverse placement and elements for RTL languages
9. **Content organization**: Use dividers to separate different content types
10. **Action buttons**: Use appropriate styling (elevation, fill, tone) to emphasize important actions
11. **Back gesture**: Support predictive back gesture on Android
12. **Independent scrolling**: Ensure side sheet scrolling is independent of page scroll

## Quick Reference

### Side Sheet Type Comparison

| Type | Window Size | Behavior | Use When |
|------|-------------|----------|----------|
| Standard | Medium to expanded | Non-blocking, remains visible | Supplementary content on tablet/desktop |
| Modal | Compact | Blocking, must be dismissed | Mobile screens, requires focus |

### Anatomy Elements

| Element | Required | Type | Description |
|---------|----------|------|-------------|
| Container | Yes | Both | Holds all side sheet elements |
| Scrim | Yes (modal only) | Modal | Background overlay for modal sheets |
| Close button | No (highly suggested) | Both | Dismissal affordance |
| Back affordance | No | Modal | Navigation back button |
| Headline | No | Both | Title or heading |
| Divider | No | Both | Separates content regions |
| Buttons/Actions | No | Both | Action buttons (save, edit, etc.) |
| Content | No | Both | Various content types |

### Responsive Layout Guidelines

| Window Size | Side Sheet Type | Placement | Guidelines |
|-------------|----------------|-----------|------------|
| Compact (mobile) | Modal | Right edge (or left for RTL) | Must be dismissed, includes scrim |
| Medium (tablet) | Standard | Right edge (or left for RTL) | Remains visible, body adjusts |
| Expanded (desktop) | Standard | Right edge (or left for RTL) | Remains visible, body adjusts |

### Behavior Patterns

| Pattern | Description | Guidelines |
|---------|-------------|------------|
| Scrolling | Vertical scrolling only | Independent of page scroll, no horizontal |
| Back gesture | Predictive back on Android | Detaches from edges, previews previous screen |
| Dismissal | Close methods | Close button, scrim tap (modal), back gesture |

### Placement Guidelines

| Aspect | Guidelines | Do | Don't |
|--------|------------|-----|-------|
| Position | Right edge (left for RTL) | Place on right to avoid navigation interference | Don't place on left in LTR |
| Inset | Optional 16dp | Slight inset to avoid interference | Don't inset far beyond 16dp |
| Width | Fixed width | Adjust based on layout needs | Don't make too narrow or wide |

## Common Patterns

### Filter Side Sheet

- **Type**: Standard side sheet (tablet/desktop) or Modal (mobile)
- **Use case**: Displaying filter options for content
- **Content**: Filter controls, checkboxes, categories
- **Behavior**: Remains visible on larger screens, dismissible on mobile

### Settings Side Sheet

- **Type**: Standard side sheet
- **Use case**: App settings and preferences
- **Content**: Form controls, toggles, inputs
- **Behavior**: Persistent on larger screens, accessible while viewing main content

### Action Menu Side Sheet

- **Type**: Standard or Modal
- **Use case**: List of actions affecting primary content
- **Content**: Action buttons, menu items, icons
- **Behavior**: Contextual actions for primary content

### Information Panel

- **Type**: Standard side sheet
- **Use case**: Supplemental information about primary content
- **Content**: Details, metadata, related information
- **Behavior**: Complements primary content, remains visible
