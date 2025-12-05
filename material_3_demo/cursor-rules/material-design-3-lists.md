---
description: Material Design 3 list component guidelines. Use this rule when implementing lists in Material Design 3 applications to ensure proper usage, anatomy, responsive layout, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Lists

## When to Use

When implementing lists in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, responsive layout, and behavior patterns. Lists are continuous, vertical indexes of text and images optimized for reading comprehension.

## Overview

Lists are vertically organized groups of text and images. Optimized for reading comprehension, a list consists of a single continuous column of rows, with each row representing a list item. List items can contain primary and supplemental actions represented by icons and text.

## Usage Guidelines

### Purpose

Use lists for communicating or selecting discrete items, such as choosing from a set of colors or displaying a collection of related content.

**Guidelines**:

- Lists display vertically organized groups of text and images
- Each row represents a single list item
- List items can contain primary and supplemental actions
- Lists are optimized for reading comprehension and scanning

### Scannability

A list should be easily scannable, and any element of a list can be used to anchor and align list item content. Scannability is improved when elements (such as supporting visual and primary text) are placed in consistent locations across list items.

**Guidelines**:

- Anchor visuals to the leading edge of the list to ensure scannability
- Align supporting visuals consistently across list items
- Align primary text consistently for easy scanning
- Maintain consistent content placement in rows

**Do**: Improve scannability by anchoring supporting visuals, such as thumbnails, aligned to the row's leading edge

**Don't**: Placing supporting visuals in the center of the row can make it difficult to see the relationship between primary content and supporting content

### List Item Sizes

List items come in three sizes:

1. **One-line**: Single-line list items contain a maximum of one line of text
2. **Two-line**: Two-line list items contain a maximum of two lines of text
3. **Three-line**: Three-line list items contain a maximum of three lines of text

**Guidelines**:

- Choose size based on content requirements
- One-line items are most compact
- Three-line items provide more context
- Size can adapt based on window size (e.g., three-line on compact becomes two-line on expanded)

## Anatomy

The list container is the only required element in a list. List items can contain various optional elements to support different content types and actions.

### Container

List containers hold all list items and their elements. List item size is determined by the "tallest" element within the list item.

**Guidelines**:

- The container is the only required element
- Container size is determined by the tallest element in each list item
- All other elements are optional
- See Specs for layout measurements

### Headline and Supporting Text

**Headline**: Headline text often communicates the subject of the list item, such as the name of a photo album or article.

**Supporting text**: Supporting text includes body content, such as an article summary or a restaurant description.

**Guidelines**:

- Use headline for primary subject identification
- Use supporting text for additional context or description
- Maintain clear hierarchy between headline and supporting text
- Ensure text is readable and accessible

### Icons

List items can include leading or trailing icons.

**Leading icon**: List items can include leading icons placed at the start of the item.

**Trailing icon**: List items can include trailing icons (or icon buttons) placed at the end of the item.

**Guidelines**:

- Use leading icons for visual identification or categorization
- Use trailing icons for actions or additional information
- Ensure icons are universally recognizable
- Maintain consistent icon placement across list items

### Leading Media or Avatar

List items can contain an image, video, or avatar. Anchor visuals to the leading edge of the list to ensure scannability.

**Image**: List items can include photos, illustrations, and other graphics.

**Video**: List items can include video content.

**Avatar**: List items can include images in a circular crop to represent a person or entity.

**Guidelines**:

- Anchor visuals to the leading edge for scannability
- Use images to support list item content
- Use avatars to represent people or entities
- Ensure media quality is appropriate for the context

**Do**: Improve scannability by anchoring supporting visuals, such as thumbnails, aligned to the row's leading edge

**Don't**: Placing supporting visuals in the center of the row can make it difficult to see the relationship between primary content and supporting content

### Trailing Supporting Text

Trailing supporting text can be used in addition to inline supporting text to communicate meta-information about the list item, such as price, content count, or other details.

**Guidelines**:

- Use for meta-information (price, count, date, etc.)
- Place at the trailing edge of the list item
- Ensure it doesn't interfere with primary content readability
- Maintain consistent placement across list items

### Selection Controls

Controls display information and actions for list items. They can be aligned to the leading or trailing edge of the list item.

**Checkbox**: Checkboxes can be used to select one or more list items.

**Switch**: Switches can be used to toggle a control on or off.

**Handle**: Usually appearing in edit mode, handles allow you to drag list items, moving them to other locations within the list. This reorder icon is the list item's secondary action.

**Guidelines**:

- Use checkboxes for multi-selection
- Use switches for toggle actions
- Use handles for reordering in edit mode
- Place controls at leading or trailing edge based on context

### Dividers

Dividers can be used to separate larger list items.

**Guidelines**:

- Place dividers between rows with lots of content, such as those with two- or three-line lists
- Use dividers to visually separate complex list items
- Avoid using dividers for one-line items when spacing is sufficient

**Do**: Place a divider between rows with lots of content, such as those with two- or three-line lists

**Don't**: Distinguish rows by maintaining sufficient space between list items (dividers not needed for simple one-line items)

## Responsive Layout

### Spacing

Use spacing to draw attention to the most important aspect of the list item, usually the primary action area or key content.

**Guidelines**:

- The primary action takes up the majority of space
- Clear hierarchy is created by aligning the most distinguishing content on the left, with the least distinguishing on the right
- Maintain consistent spacing between list items
- Adjust spacing for different window sizes

### Line Length

Avoid excessively long lines of text when expanding containers and text-heavy components within fluid layouts. This often means changing margins and typography properties as the container scales.

**Guidelines**:

- Ideal line length for text is typically between 40-60 characters
- Large screen devices can accommodate up to 120 characters per line
- Consider increasing line height to improve readability if a line of text becomes close to 120 characters in length
- Adjust margins to create a more comfortable line length for reading

**Do**: Adjust margins to create a more comfortable line length for reading

**Don't**: Don't scale components without adjusting other affected areas of the screen, such as text length. This can result in line lengths that make reading difficult.

### Multi-Column Layouts

Adapt the width of the list container based on a line's length, or by switching to a multi-column layout.

**Guidelines**:

- Use multi-column layouts to help break up content when needed
- Consider column layout for large screens
- Maintain readability across columns
- Ensure proper spacing between columns

**Do**: A multi-column layout can help break up content when needed

### Component Adaptation

Visual presentation is the most common method of adaptation, affecting the scale and placement of content and objects on a screen, as well as their relationships to each other. For example, a text list on mobile can adjust its margins, vertical spacing, or density to better fit large screens like tablets.

**Guidelines**:

- On larger screens, lists can show more content, like supporting text and larger imagery
- Adjust margins, vertical spacing, or density for different screen sizes
- Maintain content hierarchy across breakpoints
- Optimize visual presentation for each window size

### Component Swapping

Given the flexibility needed for lists and cards to support multiple types of content, use caution if swapping between the two on large screens. As window sizes increase, there are new opportunities for text and image compositions; in medium and expanded window sizes, you can use more space for images and text.

**Guidelines**:

- Information displayed in list items on mobile can be displayed in cards on tablet and desktop
- Consider component swapping for better use of space on larger screens
- Maintain functionality when swapping components
- Ensure content remains accessible and scannable

### Compact Window Size

On compact window sizes like mobile, lists extend edge-to-edge. Users navigate between full-screen views, as seen in a photo app's transition from a thumbnail list to full image view.

**Guidelines**:

- Lists extend edge-to-edge on compact screens
- Users navigate between full-screen views
- Optimize for single-column layout
- Consider three-line lists becoming two-line on larger screens

### Medium and Expanded Window Sizes

Medium and expanded window sizes, like tablet and desktop screens, can display primary and secondary content in the same view. For example, having a list adjacent to a detail view.

**Guidelines**:

- Display primary and secondary content in the same view
- Use list/detail view patterns on larger screens
- Lists can transform into image lists on larger window sizes
- List items can reveal more content when the component expands

**Do**: On larger screens, a list/detail view can be more appropriate

## Behavior

### Expanding and Collapsing

Tapping a list item expands it vertically across the entire screen using a container transform transition pattern.

**Guidelines**:

- Use container transform transition pattern for expansion
- Expand to reveal additional content or details
- Reserve for hero moments that are meant to be expressive
- Expand vertically across the entire screen

### Swiping

Swiping a list item (either left or right) can perform an action, such as archiving or deleting.

**Guidelines**:

- Swipe gestures can dismiss or change list item state
- Use swipe for secondary actions like archive or delete
- Provide clear visual feedback during swipe
- Ensure swipe actions don't conflict with scrolling

### Dragging

Items can be dragged to reorder a list.

**Guidelines**:

- Use drag handles for reordering in edit mode
- Provide visual feedback during dragging
- Maintain list structure during reordering
- Use handles as the list item's secondary action

## Best Practices

1. **Optimize for scannability**: Anchor visuals to the leading edge and align content consistently
2. **Choose appropriate size**: Use one-line, two-line, or three-line based on content needs
3. **Maintain hierarchy**: Align most distinguishing content on the left, least distinguishing on the right
4. **Control line length**: Keep text between 40-60 characters ideal, up to 120 on large screens
5. **Use dividers appropriately**: Place dividers between complex multi-line items, not simple one-line items
6. **Adapt for screen size**: Adjust spacing, density, and content for different window sizes
7. **Consider component swapping**: Use cards on larger screens when appropriate
8. **Provide clear actions**: Use icons, buttons, and controls consistently
9. **Support gestures**: Implement swipe and drag interactions appropriately
10. **Maintain accessibility**: Ensure all content is readable and interactive elements are accessible

## Quick Reference

### List Item Size Reference

| Size | Lines | Use For |
|------|-------|---------|
| One-line | 1 | Compact content, simple items |
| Two-line | 2 | Standard content with context |
| Three-line | 3 | Rich content with detailed context |

### Anatomy Elements

| Element | Required | Placement | Description |
|---------|-----------|-----------|-------------|
| Container | Yes | - | Holds all list items |
| Headline | No | Leading | Primary subject text |
| Supporting text | No | Leading | Body content or description |
| Leading icon | No | Leading edge | Visual identification |
| Trailing icon | No | Trailing edge | Actions or info |
| Leading media | No | Leading edge | Image, video, or avatar |
| Trailing supporting text | No | Trailing edge | Meta-information |
| Selection control | No | Leading/Trailing | Checkbox, switch, handle |
| Divider | No | Between items | Visual separation |

### Responsive Guidelines

| Window Size | Layout | Characteristics |
|-------------|--------|-----------------|
| Compact | Edge-to-edge, single column | Full-screen navigation |
| Medium | Multi-column, list/detail | Primary and secondary content together |
| Expanded | Multi-column, image lists | More content, larger imagery |

### Behavior Patterns

| Pattern | Gesture | Use For |
|---------|---------|---------|
| Expand | Tap | Reveal additional content |
| Swipe | Left/Right swipe | Archive, delete, secondary actions |
| Drag | Long press + drag | Reorder list items |

## Common Patterns

### Content List

- **Elements**: Headline, supporting text, leading media
- **Size**: Two-line or three-line
- **Use case**: Display articles, products, or content previews
- **Action**: Tap to expand or navigate to detail

### Selection List

- **Elements**: Headline, checkbox or switch, leading icon
- **Size**: One-line or two-line
- **Use case**: Multi-select items, settings, preferences
- **Action**: Toggle selection, configure settings

### Navigation List

- **Elements**: Headline, trailing icon, leading icon
- **Size**: One-line
- **Use case**: Menu items, navigation destinations
- **Action**: Navigate to destination

### Reorderable List

- **Elements**: Headline, handle, supporting text
- **Size**: One-line or two-line
- **Use case**: Customizable lists, favorites, playlists
- **Action**: Drag to reorder, tap for primary action
