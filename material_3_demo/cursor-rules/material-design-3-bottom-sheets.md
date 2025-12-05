---
description: Material Design 3 bottom sheets component guidelines. Use this rule when implementing bottom sheets in Material Design 3 applications to ensure proper usage, anatomy, types, responsive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Bottom Sheets

## When to Use

When implementing bottom sheets in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, types, responsive design, and behavior patterns. Bottom sheets display supplementary content and actions anchored to the bottom of the screen.

## Overview

Bottom sheets show secondary content anchored to the bottom of the screen. They are versatile components that can contain a wide variety of information and layouts, including menu items (in list or grid layouts), actions, and supplemental content.

**Key characteristics**:

- Surfaces containing supplementary content
- Anchored to the bottom of the screen
- Can be standard (non-blocking) or modal (blocking)
- Flexible containers that adapt to content and available space
- Support various content types including lists, media, and actions

## Usage Guidelines

### Purpose

Bottom sheets display supplementary content and actions on a mobile screen. They are a versatile component that can contain a wide variety of information and layouts.

**Use when**:

- Displaying supplementary content that complements primary content
- Presenting actions or menu items on mobile devices
- Showing content that needs to be accessible while viewing main content
- Providing alternative to inline menus or simple dialogs on mobile

**Guidelines**:

- Use for supplementary content and actions
- Can contain menu items, actions, and supplemental content
- Versatile component with various layouts
- Consider as alternative to menus on mobile

### Content Types

Bottom sheets can contain:

- **Menu items**: In list or grid layouts
- **Actions**: Buttons and interactive elements
- **Supplemental content**: Additional information, media, or controls
- **Lists**: Continuous groups of text or images
- **Media**: Thumbnails, images, and video
- **Dividers**: To separate related content

## Anatomy

A container is the only required element of a bottom sheet. Bottom sheet layouts can vary widely to support the types of content they contain.

### Container

Bottom sheet containers hold all bottom sheet elements. Their size is determined by the space those elements occupy.

**Guidelines**:

- Container is the only required element
- All other elements are optional
- Size adapts to content and available space
- Flexible containers that accommodate various layouts

### Drag Handle (Optional)

A drag handle can be used to change the bottom sheet height. Sheets should be able to cycle through preset heights and close completely without dragging.

**Guidelines**:

- Optional element for resizing
- Can be dragged or selected to change height
- Selecting the drag handle toggles through preset heights or closes the sheet
- If multiple preset heights exist without a drag handle, include a single-pointer alternative

**Do**: Use drag handle to allow users to adjust bottom sheet height.

**Don't**: Don't require dragging if there are preset heights without providing an alternative interaction method.

### Scrim (Modal Only)

Modal bottom sheets include a scrim (background overlay) that dims the app content behind them.

**Guidelines**:

- Only present in modal bottom sheets
- Dims background content to focus attention
- Tapping the scrim dismisses the modal bottom sheet
- Helps indicate blocking behavior

### List Items (Optional)

Lists are a continuous group of text or images. List items can include label text, icons, and text buttons, among other elements.

**Guidelines**:

- Can include label text, icons, and buttons
- Support various content types
- Use for menu items and action lists
- Can be in list or grid layouts

### Dividers (Optional)

Dividers can be used to separate related content in bottom sheets.

**Guidelines**:

- Use to separate related content
- Help organize content into groups
- Create visual separation between sections
- Use inset dividers for better visual hierarchy

### Media (Optional)

Bottom sheets can include various media types:

- **Thumbnail**: Bottom sheets can include thumbnails for an avatar or logo
- **Image**: Bottom sheets can include photos, illustrations, and other graphics, such as weather icons
- **Video**: Bottom sheets can include video

**Guidelines**:

- Support thumbnails, images, and video
- Media enhances visual communication
- Use appropriate media for context
- Ensure media doesn't overwhelm content

## Standard Bottom Sheets

Standard bottom sheets co-exist with the screen's main UI region and allow for simultaneously viewing and interacting with both regions, especially when the main UI region is frequently scrolled or panned.

**Characteristics**:

- Co-exist with main UI region
- Non-blocking behavior
- Allow simultaneous interaction with both regions
- Permanently anchored to the bottom
- Elevated above other content

**Use when**:

- Displaying content that complements the screen's primary content
- Content needs to remain accessible while viewing main content
- Main UI region is frequently scrolled or panned
- Example: Audio player in a music app

**Guidelines**:

- Use to display complementary content
- Allow interaction with both bottom sheet and main content
- Suitable for persistent controls and information
- Can expand to full-screen height with collapse icon

**Do**: Use standard bottom sheets for content that complements primary content, like an audio player.

**Don't**: Don't use standard bottom sheets for blocking actions that require immediate attention.

### Full-Screen Expansion

At full-screen height, standard bottom sheets contain a collapse icon in an app bar to return to their initial position. Standard bottom sheets can contain supplementary content that continues below the screen, such as location information over a map.

**Guidelines**:

- Can expand to full-screen height
- Include collapse icon in app bar when expanded
- Can contain content that extends below screen
- Preset positions from full-screen to preview

## Modal Bottom Sheets

Like dialogs, modal bottom sheets appear in front of app content, disabling all other app functionality when they appear, and remaining on screen until confirmed, dismissed, or a required action has been taken.

**Characteristics**:

- Appear in front of app content
- Blocking behavior (disable other app functionality)
- Remain on screen until action taken or dismissed
- Include scrim (background overlay)
- Mobile apps only

**Use when**:

- Alternative to inline menus on mobile
- Alternative to simple dialogs on mobile
- Offering a long list of action items
- Items require longer descriptions and icons
- Need to help people focus on available choices

**Guidelines**:

- Use as alternative to menus or dialogs on mobile
- Best for long lists of actions
- Suitable when items need longer descriptions
- Mobile apps only (not for desktop)
- Must be interacted with or dismissed

**Do**: Use modal bottom sheets as an alternative to menus on mobile, especially for long lists of actions.

**Don't**: Don't use modal bottom sheets on desktop; use side sheets or other patterns instead.

### Visibility

To provide access to its top actions, the initial vertical position of modal bottom sheets is capped at 50% of the screen height.

**Guidelines**:

- Initial position capped at 50% of screen height
- Can be pulled to full screen if content exceeds 50%
- Can be scrolled internally to access remaining items
- Ensures top actions are accessible

**Do**: Cap initial modal bottom sheet position at 50% to ensure top actions are accessible.

**Don't**: Don't start modal bottom sheets above 50% of screen height.

### Dismissal

Modal bottom sheets appear when triggered by a user action, such as tapping a button or an overflow icon. They can be dismissed by:

1. Tapping a menu item or action within the bottom sheet
2. Tapping the scrim
3. Swiping the sheet down
4. Using a close affordance within the bottom sheet's app bar, if available

**Guidelines**:

- Provide multiple dismissal methods
- Tapping scrim always dismisses
- Swiping down dismisses
- Close affordance in full-screen modal bottom sheets
- Selecting an action dismisses the sheet

**Do**: Display a close affordance in a full-screen modal bottom sheet.

**Don't**: Don't require a specific action to dismiss; provide multiple dismissal methods.

## Responsive Layout

### Compact Window Size

In compact window sizes, like mobile devices, bottom sheets extend across the width of a screen and are elevated above the primary content.

**Guidelines**:

- Extend across full width of screen
- Elevated above primary content
- Full-width presentation on mobile
- Optimized for touch interactions

**Do**: Extend bottom sheets to full width on mobile devices.

**Don't**: Don't constrain width unnecessarily on mobile.

### Medium and Expanded Window Sizes

For larger screens with medium and expanded window sizes, bottom sheets have a default max-width to prevent undesired layouts and awkward spacing. However, this can be overridden if needed. For more complex tasks and flows, consider using a non-transient surface such as a floating sheet.

**Guidelines**:

- Default max-width on larger screens
- Can be overridden if needed
- Consider floating sheets for complex tasks
- Prevents awkward spacing on large screens

**Do**: Use max-width constraint on larger screens to prevent awkward layouts.

**Don't**: Don't force full-width on large screens when max-width is more appropriate.

### Side Sheets on Desktop

On larger expanded window sizes, like desktop, a bottom sheet can be swapped for a side sheet that shows similar content.

**Guidelines**:

- Consider side sheets on desktop
- Side sheets may be more suitable for desktop
- Can contain the same content as bottom sheets
- Better ergonomics for larger screens

**Do**: Consider swapping bottom sheets for side sheets on desktop.

**Don't**: Don't force bottom sheets on desktop when side sheets are more appropriate.

## Behavior

### Expansion

Bottom sheets can offer an expansion option where the sheet is fully raised and toggled between a collapsed and expanded state. This provides a more predictable footprint of the sheet, and can be set by the system or toggled by the user.

**Guidelines**:

- Support collapsed and expanded states
- Can be system-set or user-toggled
- Provides predictable footprint
- Allows focused or full view

**Do**: Provide expansion option for bottom sheets that need to show more or less content.

**Don't**: Don't force full expansion if collapsed state is more appropriate.

### Custom Positioning

The drag handle can be dragged or selected to change the bottom sheet height. Sheets should be able to cycle through preset heights and close completely without dragging. Selecting the drag handle should toggle through preset heights or close the sheet, while selecting the scrim should always close the bottom sheet.

**Guidelines**:

- Drag handle allows height adjustment
- Cycle through preset heights
- Can close completely without dragging
- Selecting scrim always closes
- Provide single-pointer alternative if no drag handle

**Do**: Allow users to cycle through preset heights using the drag handle.

**Don't**: Don't require dragging if preset heights exist; provide toggle option.

### Scrolling

Bottom sheets can be horizontally scrolled, independent of the rest of the screen's content.

**Guidelines**:

- Support independent scrolling
- Scrollable when content exceeds initial viewable height
- Scrolling is independent of screen content
- Can scroll horizontally or vertically as needed

**Do**: Make bottom sheets scrollable when content exceeds initial viewable height.

**Don't**: Don't prevent scrolling when content is too long.

### Back Gesture

On Android, a gesture called predictive back allows a user to swipe left or right on the bottom sheet.

**Guidelines**:

- Bottom sheet detaches from left and right edges to signal it will close
- Previous screen is revealed in a preview
- Supports predictive back gesture on Android
- Provides visual feedback during gesture

**Do**: Support predictive back gesture on Android for better navigation.

**Note**: A list of compatible components is available in the gestures article.

## Best Practices

1. **Choose appropriate type**: Use standard for complementary content, modal for blocking actions
2. **Mobile-first**: Modal bottom sheets are for mobile apps only
3. **Visibility rules**: Cap modal sheets at 50% initially to ensure top actions are accessible
4. **Multiple dismissal methods**: Provide several ways to dismiss modal sheets
5. **Responsive design**: Use full-width on mobile, max-width on larger screens
6. **Consider side sheets**: Swap to side sheets on desktop when appropriate
7. **Support expansion**: Provide collapsed/expanded states when needed
8. **Drag handle**: Include drag handle or alternative for height adjustment
9. **Independent scrolling**: Ensure bottom sheets scroll independently
10. **Content organization**: Use dividers to separate related content
11. **Media support**: Include appropriate media types when needed
12. **Accessibility**: Ensure touch targets are at least 48dp

## Quick Reference

### Bottom Sheet Type Comparison

| Type | Behavior | Use When | Platform |
|------|----------|----------|----------|
| Standard | Non-blocking, co-exists with main UI | Complementary content, persistent controls | All platforms |
| Modal | Blocking, disables other functionality | Actions, menus, decisions | Mobile only |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Holds all bottom sheet elements |
| Drag handle | No | For resizing and height adjustment |
| Scrim | Modal only | Background overlay for modal sheets |
| List items | No | Text, icons, buttons in list/grid |
| Dividers | No | Separate related content |
| Media | No | Thumbnails, images, video |

### Responsive Layout Guidelines

| Window Size | Width | Max-Width | Alternative |
|-------------|-------|-----------|-------------|
| Compact (mobile) | Full width | N/A | N/A |
| Medium (tablet) | Flexible | Default max-width | Can override |
| Expanded (desktop) | Flexible | Default max-width | Consider side sheets |

### Modal Bottom Sheet Dismissal

| Method | Action | Use When |
|--------|--------|----------|
| Tap menu item | Selects action and dismisses | User chooses an option |
| Tap scrim | Dismisses immediately | User wants to cancel |
| Swipe down | Dismisses with gesture | Natural mobile interaction |
| Close affordance | Dismisses from app bar | Full-screen modal sheets |

### Behavior Patterns

| Pattern | Description | Use When |
|---------|-------------|----------|
| Expansion | Collapsed/expanded states | Content varies in size |
| Custom positioning | Drag handle for height | Multiple preset heights |
| Scrolling | Independent scrolling | Content exceeds viewport |
| Back gesture | Predictive back on Android | Android platform |

## Common Patterns

### Audio Player

- **Type**: Standard bottom sheet
- **Use case**: Music player controls while browsing
- **Content**: Play controls, track info, album art
- **Behavior**: Co-exists with main content, can expand

### Action Menu

- **Type**: Modal bottom sheet
- **Use case**: List of actions for an item
- **Content**: Menu items with icons and labels
- **Behavior**: Blocks interaction, dismissible multiple ways

### Sharing Sheet

- **Type**: Modal bottom sheet
- **Use case**: Share content with contacts or apps
- **Content**: Contact list, app icons, action buttons
- **Behavior**: Can appear fully raised or collapsed

### Filter Options

- **Type**: Modal bottom sheet
- **Use case**: Filter or categorize content
- **Content**: Filter options, checkboxes, categories
- **Behavior**: Blocks until filter applied or dismissed

### Location Information

- **Type**: Standard bottom sheet
- **Use case**: Location details over a map
- **Content**: Location name, details, actions
- **Behavior**: Can expand to show more information
