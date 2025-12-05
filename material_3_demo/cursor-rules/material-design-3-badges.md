---
description: Material Design 3 badge component guidelines. Use this rule when implementing badges in Material Design 3 applications to ensure proper usage, placement, sizing, and integration with navigation components.
alwaysApply: false
---

# Material Design 3 Badges

## When to Use

When implementing badges in Material Design 3 applications, follow these guidelines to ensure proper usage, placement, sizing, and integration with navigation components. Badges are used to indicate notifications, item counts, or other information relating to navigation destinations.

## Overview

Badges show notifications, counts, or status information on navigation items and icons. They are placed on the ending edge of icons, typically within other components such as navigation bars, navigation rails, app bars, and tabs. Badges help users quickly identify new content, unread items, or quantifiable status changes.

## Usage Guidelines

### Purpose

Badges are used to indicate a notification, item count, or other information relating to a navigation destination. They provide visual indicators that help users understand the state of navigation items without requiring interaction.

**Key characteristics**:

- Indicate notifications or unread items
- Display item counts or quantifiable information
- Show status changes related to navigation destinations
- Placed on the ending edge of icons

### Badge Types

There are two types of badges: Small badge and Large badge. Choose the appropriate type based on the information you need to communicate and the available space.

#### Small Badge

**Use when**: You need to indicate an unread notification or status change without showing a specific count.

**Rationale**: A small badge is a simple circle, used to indicate an unread notification. It takes minimal space and provides a clear visual indicator.

**Characteristics**:

- Simple circle shape
- No text or label
- Minimal visual footprint
- Best for tightly constrained spaces

**Example use cases**:

- Unread messages indicator
- New content notification
- Status change indicator
- App bars with limited space

#### Large Badge

**Use when**: You need to communicate item count information or quantifiable status changes.

**Rationale**: A large badge contains label text communicating item count information. It provides specific numeric information while maintaining a compact size.

**Characteristics**:

- Container with label text
- Maximum 4 characters (including "+" for overflow)
- Width expands with content, height remains constant
- Best when space allows and visual collisions aren't an issue

**Example use cases**:

- Message count (e.g., "5", "99+")
- Notification count
- Item quantity indicators
- Navigation rails with adequate space

### Integration with Other Components

Badges are most commonly used within other components, such as:

- **Navigation bar**: Badges on destination icons
- **Navigation rail**: Badges on navigation items
- **App bars**: Badges on icon buttons
- **Tabs**: Badges on tab icons

**Behavior with navigation bars**: In navigation bars, hide the badge once the destination has been selected. This provides clear feedback that the user has viewed the content.

**Guidelines**:

- Badges are typically placed within navigation components
- Hide badges when the destination is selected (navigation bars)
- Badges should not interfere with component functionality
- Maintain proper spacing and visual hierarchy

## Anatomy

### Components

The badge consists of the following elements:

1. **Small badge**: A simple circle with no text
2. **Large badge container**: A container that holds the label text
3. **Large badge label**: The text content (maximum 4 characters)

### Small Badge

The small badge is a simple circle that uses only shape to indicate a status change or new notification.

**Characteristics**:

- Circular shape
- No text content
- Fixed size
- Uses default badge color

**Do**: Use small badges for simple notification indicators

**Guidelines**:

- Simple, circular shape
- No text or numeric content
- Minimal visual weight
- Clear indication of unread or new status

### Large Badge

The large badge displays a number within a container to indicate a quantifiable status change related to a destination.

**Components**:

- **Container**: Holds the label text, expands in width as needed
- **Label**: Text content showing count or status (max 4 characters)

**Characteristics**:

- Container expands in width as number count increases
- Height remains constant
- Label text communicates specific information
- Maximum 4 characters including "+" for overflow

**Do**: Use large badges when you need to show specific count information

**Guidelines**:

- Container width expands with content
- Height remains fixed
- Label text should be clear and readable
- Truncate labels as needed to fit container

### Container Anchoring

Badge containers are anchored inside the icon bounding box. As the number count increases for large badges, their width expands, but keeps the same placement.

**Placement rules**:

- Anchored inside the icon bounding box
- Positioned on the ending edge of icons
- Maintains consistent placement regardless of content
- Width expansion doesn't affect anchor position

**Do**: Keep badge placement consistent and anchored to icon

**Guidelines**:

- Badges are anchored within icon bounding box
- Placement remains fixed even as content changes
- Width expansion maintains anchor point
- Consistent positioning across all badge instances

## Placement Guidelines

### General Principles

Badges are placed on the ending edge of icons, typically within navigation components. The placement should be consistent and not interfere with other UI elements.

**Key principles**:

- Fixed position on ending edge of icons
- Anchored inside icon bounding box
- Consistent placement across all instances
- No overlap with icon or other elements

### Right-to-Left (RTL) Languages

Change the position of the badge for right-to-left languages. Badges should appear on the appropriate edge based on the reading direction.

**Do**: Change the position of the badge for right-to-left languages

**Guidelines**:

- Adjust badge position for RTL layouts
- Maintain visual consistency with reading direction
- Ensure badges appear on the correct edge
- Test with RTL language content

### Space Considerations

Choose badge size based on available space and potential visual collisions.

#### Large Badge Placement

**Use when**: Visual collisions aren't an issue, such as in a navigation rail.

**Rationale**: Large badges provide more information but require more space. Use them when there's adequate room and no risk of collision with screen edges or other elements.

**Do**: Use a large badge to show count information when visual collisions aren't an issue, such as in a navigation rail

**Guidelines**:

- Use in navigation rails with adequate space
- Ensure no collision with screen edges
- Provides clear count information
- Best for desktop and tablet layouts

#### Small Badge Placement

**Use when**: Spaces are tightly constrained, such as app bars. Small badges won't run into the edge of the screen.

**Rationale**: Small badges take minimal space and are ideal for constrained layouts where a large badge might cause visual collisions.

**Caution**: Use a small badge when spaces are tightly constrained, such as app bars. Small badges won't run into the edge of the screen.

**Guidelines**:

- Use in app bars with limited space
- Prevents collision with screen edges
- Minimal visual footprint
- Best for mobile and compact layouts

### Trailing Element Placement

When an icon with a badge is followed by text or another element, place a large badge at the trailing edge.

**Do**: When an icon with a badge is followed by text or another element, place a large badge at the trailing edge

**Don't**: Avoid using a large badge when it might overlap with a trailing element. Either place it at the trailing edge or use a small badge instead.

**Guidelines**:

- Place large badge at trailing edge when followed by text
- Ensure no overlap with trailing elements
- Use small badge if large badge would overlap
- Maintain clear visual separation

### Fixed Position Rules

Badges have fixed positions. Don't change the position of the badge arbitrarily or place the badge over the icon.

**Don't**: Badges have fixed positions. Don't change the position of the badge arbitrarily or place the badge over the icon.

**Guidelines**:

- Maintain fixed badge position
- Don't place badge over the icon
- Don't arbitrarily change badge position
- Follow standard placement rules

## Color Guidelines

### Default Badge Color

Badges use a color intended to stand out against labels, icons, and navigation elements. Use the default color mapping to avoid color conflict issues.

**Do**: Use the default badge color

**Guidelines**:

- Use default badge color for consistency
- Ensures proper contrast with navigation elements
- Avoids color conflict issues
- Maintains visual hierarchy

### Custom Colors

Avoid using custom color roles for the badge container and label text. If custom roles are necessary, make sure they have contrast of at least 3:1.

**Don't**: Avoid using custom color roles for the badge container and label text. If custom roles are necessary, make sure they have contrast of at least 3:1.

**Guidelines**:

- Prefer default badge color
- If custom colors are necessary, ensure 3:1 contrast minimum
- Test color contrast with navigation elements
- Maintain readability and accessibility

## Label Text Guidelines

### Character Limit

Label large badges with counts or a status. The maximum number of characters within large badge label text is four, including a "+" to indicate more.

**Maximum characters**: 4 (including "+" for overflow)

**Examples**:

- "1" to "999" (1-3 characters)
- "99+" (3 characters with "+")
- "999+" (4 characters)

**Guidelines**:

- Maximum 4 characters total
- Use "+" to indicate values over 999
- Keep labels concise and readable
- Ensure labels fit within container

### Truncation

Use the recommended maximum character count to ensure labels don't extend beyond the badge container.

**Do**: Truncate badge labels as needed

**Don't**: Don't let the badge get cut off or collide with another element

**Truncation rules**:

- Truncate to fit within 4-character limit
- Use "+" to indicate overflow (e.g., "99+", "999+")
- Ensure labels don't extend beyond container
- Prevent cutoff or collision with other elements

**Guidelines**:

- Always truncate to maximum 4 characters
- Use "+" symbol for values exceeding display limit
- Test with various count values
- Ensure no visual cutoff or collision

## Best Practices

1. **Choose appropriate badge type**: Use small badges for simple notifications, large badges for count information
2. **Consider available space**: Use small badges in tightly constrained spaces (app bars), large badges when space allows (navigation rails)
3. **Hide when selected**: In navigation bars, hide badges once the destination is selected
4. **Use default color**: Prefer default badge color to avoid contrast issues
5. **Maintain fixed position**: Don't arbitrarily change badge position or place over icon
6. **Handle RTL languages**: Adjust badge position for right-to-left languages
7. **Truncate labels properly**: Keep large badge labels to maximum 4 characters, use "+" for overflow
8. **Avoid collisions**: Ensure badges don't overlap with trailing elements or screen edges
9. **Test with various counts**: Verify badge behavior with different count values
10. **Maintain consistency**: Use consistent badge placement and styling across the application

## Quick Reference

### Badge Type Comparison

| Badge Type | Shape | Text | Use For | Best In |
|------------|-------|------|---------|---------|
| Small Badge | Circle | No | Unread notifications | App bars, tight spaces |
| Large Badge | Container | Yes (max 4 chars) | Item counts | Navigation rails, spacious layouts |

### Placement Guide

| Context | Badge Type | Rationale |
|---------|------------|-----------|
| Navigation rail | Large badge | Adequate space, no collision risk |
| App bar | Small badge | Tightly constrained, prevents edge collision |
| Icon with trailing text | Large badge at trailing edge | Prevents overlap with text |
| Icon only | Small or large badge | Based on space and information needs |

### Component Integration

| Component | Badge Behavior | Notes |
|-----------|----------------|-------|
| Navigation bar | Hide when destination selected | Provides clear feedback |
| Navigation rail | Show on navigation items | Adequate space for large badges |
| App bar | Use small badges | Constrained space |
| Tabs | Show on tab icons | Indicate tab-specific information |

### Label Text Examples

| Count Value | Display | Characters |
|-------------|---------|------------|
| 1-9 | "1" to "9" | 1 |
| 10-99 | "10" to "99" | 2 |
| 100-999 | "100" to "999" | 3 |
| 1000+ | "999+" | 4 (with "+") |

## Common Patterns

### Notification Indicators

- **Small badge**: Simple unread indicator on navigation items
- **Placement**: Ending edge of icon
- **Behavior**: Hide when destination is selected
- **Use case**: Message apps, notification centers

### Count Displays

- **Large badge**: Show specific item counts
- **Placement**: Navigation rail or spacious layouts
- **Format**: Numbers up to 999, then "999+"
- **Use case**: Email unread count, cart item count

### Status Indicators

- **Small badge**: Indicate status changes
- **Placement**: App bar icons
- **Behavior**: Appear/disappear based on status
- **Use case**: New content available, system status
