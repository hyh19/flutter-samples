---
description: Material Design 3 carousel component guidelines. Use this rule when implementing carousels in Material Design 3 applications to ensure proper layout selection, anatomy, responsive behavior, scrolling patterns, and accessibility requirements.
alwaysApply: false
---

# Material Design 3 Carousel

## When to Use

When implementing carousels in Material Design 3 applications, follow these guidelines to ensure proper layout selection, anatomy, responsive behavior, scrolling patterns, and accessibility requirements. Carousels display a scrollable collection of items that emphasize visuals, with optional brief text that adapts to item size.

## Overview

Carousels show a collection of items that can be scrolled on and off the screen. Carousel items emphasize visuals, but can also contain brief text that adapts to the item size. Items automatically change size and snap into place to maintain the same layout when scrolled. Carousels can scroll in two ways: default scrolling (standard scrolling) and snap-scrolling (items snap to the carousel's layout).

## Usage Guidelines

### Purpose

Carousels display a scrollable list of items. Carousel items emphasize visuals, but can also contain brief text that adapts to the item size.

**Key characteristics**:

- Display scrollable collections of items
- Emphasize visual content
- Support optional brief text
- Adapt dynamically to window size
- Items change size based on position in layout

### Layout Types

There are four carousel layouts, each optimized for different use cases:

#### Multi-browse

**Use when**: Browsing many visual items at once (like photos), dynamic designs.

**Rationale**: The multi-browse layout is best for browsing many items at once, like photos or event feeds. Snap-scrolling is recommended to ensure items are recognizable and consistently sized.

**Characteristics**:

- Different sized items within the carousel (large, medium, small)
- More large and medium items visible on larger screens
- Snap-scrolling recommended
- Best for simple imagery

**Do**: Use multi-browse for browsing many visual items at once

**Don't**: Avoid using this layout if the carousel items need lots of text or have complicated imagery

**Guidelines**:

- Use snap-scrolling for consistent item sizing
- On larger screens, more large and medium items are visible
- Avoid complex imagery or text-heavy content
- In compact windows, only show up to three carousel items if they have text
- If showing more than three items, ensure images and content are easy to understand and recognize

#### Uncontained

**Use when**: Highly-customized or text-heavy carousels, stacked images and text, traditional carousel behavior.

**Rationale**: The uncontained layout is most similar to a traditional carousel, where items are a single size and flow past the edge of the screen. Since items don't change size, this layout can be customized to show more text or other UI above or below each item without the text being masked or cropped.

**Characteristics**:

- Items are all the same size
- Items can flow past the edge of the screen
- Both default scrolling and snap-scrolling work well
- Can show more text without masking or cropping

**Do**: Use uncontained layout for text-heavy or highly-customized carousels

**Guidelines**:

- Items maintain consistent size
- Supports both default and snap-scrolling
- Ideal for content requiring more text
- Can include UI elements above or below items
- Text won't be masked or cropped

#### Uncontained Multi-aspect Ratio

**Use when**: Carousel items have various widths (aspect ratios ranging from 9:16 to 16:9).

**Rationale**: The uncontained multi-aspect ratio carousel has the same layout as the uncontained carousel but contains items of various sizes. Item widths can range anywhere between 9:16 for min width size to 16:9 for max width.

**Characteristics**:

- Items of various sizes
- Width range: 9:16 (min) to 16:9 (max)
- Same behavior as uncontained layout
- Default scrolling works well

**Do**: Only use this carousel variant if the items have various widths

**Guidelines**:

- Use when items have different aspect ratios
- Supports default scrolling
- Maintains uncontained layout behavior
- Items can vary in width within the specified range

#### Hero

**Use when**: Spotlighting very large visual items (like a movie or featured app).

**Rationale**: The hero layout is best for spotlighting content that needs more attention, like movies, shows, or other media thumbnails. It highlights one large image to focus on, while providing a sneak peek of what's next.

**Characteristics**:

- One large item with preview of next item
- More large items visible on larger screens
- Snap-scrolling recommended
- Best for media thumbnails

**Do**: Use hero layout for spotlighting large visual items

**Guidelines**:

- Use snap-scrolling for easy cycling through items
- In compact windows, show one large item and one small item
- On larger screens, more large items are visible
- Best for media content requiring focus

#### Center-aligned Hero

**Use when**: Centered, large visual items.

**Rationale**: When the hero layout is center-aligned, it adds an additional previewed item on the leading edge, making the large carousel item centered.

**Characteristics**:

- Large item centered in layout
- Two small items visible (leading and trailing)
- Snap-scrolling recommended
- Balanced visual presentation

**Do**: Use center-aligned hero for centered, large visual items

**Guidelines**:

- Large item is centered
- Two small preview items visible
- Use snap-scrolling
- Provides balanced, focused presentation

#### Full-screen

**Use when**: Vertically-scrolling video or image feeds, immersive experiences.

**Rationale**: The full-screen layout is best used for immersive experiences like video articles, featured headlines, or items that are visually rich. It can contain text and other UI elements on top of the image.

**Characteristics**:

- Fills entire content area of screen
- Works best with content taller than wide
- Scrolls vertically
- Only works in portrait orientation in compact and medium windows
- Must use snap-scrolling

**Do**: Use full-screen layout for immersive, vertically-scrolling experiences

**Don't**: Don't use this layout in landscape orientation. Don't use default scrolling.

**Guidelines**:

- Use snap-scrolling (required)
- Only portrait orientation in compact and medium windows
- Content should be taller than wide
- Can contain text and UI elements on top of images
- Items must snap to edges of container
- Avoid letting items scroll freely or stop halfway

### Scrolling Behavior

Carousels can scroll in two ways:

#### Default Scrolling

**Use when**: Standard scrolling behavior, recommended for uncontained layouts.

**Rationale**: The default scrolling behavior doesn't snap items to a layout grid. They can stop anywhere in the container.

**Characteristics**:

- Items can stop anywhere in container
- No snapping to grid
- Smooth, continuous scrolling
- Best for uncontained layouts

**Do**: Use default scrolling for uncontained layouts

**Guidelines**:

- Items don't snap to grid
- Can stop at any position
- Smooth scrolling experience
- Only use for uncontained layout

#### Snap-scrolling

**Use when**: Multi-browse, hero, and full-screen layouts.

**Rationale**: The snap-scrolling behavior aligns carousel items to the layout grid after they're scrolled. Items snap to the grid when released.

**Characteristics**:

- Items snap to layout grid
- Maintains consistent layout
- Items align when scroll is released
- Recommended for most layouts

**Do**: Use snap-scrolling for multi-browse, hero, and full-screen layouts

**Guidelines**:

- Items snap to grid after scrolling
- Maintains consistent layout
- Required for full-screen layouts
- Recommended for multi-browse and hero layouts
- In full-screen layouts, items must snap to edges of container

## Anatomy

### Container

The carousel container holds all carousel items. The number of carousel items visible in the container can change based on the carousel layout and the window size class.

**Guidelines**:

- Container holds all carousel items
- Number of visible items changes based on layout and window size
- Can be used in many ways and stretched to any size
- Rectangle shape that adapts to content

### Carousel Items

Carousel items hold content. A carousel item has no fixed width; it changes width depending on the window size or its position in the carousel's layout. There are three dynamic widths an item can be: **large**, **medium**, and **small**.

#### Large Items

Large items have a max width that can be adjusted. This changes how all other large, medium, and small carousel items fit on screen. Large items must remain big enough to be easy to understand and recognize.

**Guidelines**:

- Max width can be adjusted
- Affects sizing of all other items
- Must remain recognizable
- In hero layouts, large items are the primary focus

**Do**: Set the large carousel item size to ensure the images and text are easy to read and recognize

**Don't**: Avoid setting carousel items so small that the image isn't recognizable

#### Medium Items

Medium items adjust width dynamically to the carousel size and available space.

**Guidelines**:

- Width adjusts dynamically
- Based on carousel size and available space
- Used in multi-browse layouts
- More visible on larger screens

#### Small Items

Small items have a width range of 40–56dp.

**Guidelines**:

- Fixed width range: 40–56dp
- Used for preview items
- Provide sneak peek of upcoming content
- Visible in hero and multi-browse layouts

#### Item Sizing Behavior

When the large item's max width is narrow enough, more items can be shown on screen at once. In compact windows, this is only recommended for carousels with simple imagery.

**Guidelines**:

- Item size affects number of visible items
- Narrower large items allow more items on screen
- In compact windows, only use with simple imagery
- Items automatically resize based on position

### Item Text (Optional)

Carousel items are primarily visual. Item text is optional and should be brief.

**Guidelines**:

- Text is optional
- Should be brief
- Adapts to item size
- Consider using uncontained layout if items require lots of text
- Consider using cards instead for text-heavy content

**Do**: Keep text brief and adaptable

**Don't**: Avoid exceeding two lines of text in carousel items in compact windows unless the background is simple, like a single color

**Text Adaptation**:

Content within a carousel item can adapt dynamically based on the container and window size. Text should always be understandable at each size. Consider adapting the text to use brief labels on smaller carousel items.

**Examples**:

- Large carousel item: Full title and label text
- Medium carousel item: Hide the title text
- Small carousel item: Abbreviate the label text

## Responsive Layout

As the carousel container size increases, so do the number of carousel items visible at a time.

**Guidelines**:

- Carousel items adapt dynamically based on window size
- In compact window sizes, carousels can comfortably show up to three carousel items at once
- As the window size grows, more carousel items are added and scale in size
- Full-screen carousels only ever show one item at once
- Items automatically change size and snap into place to maintain the same layout

**Do**: Ensure carousel items adapt dynamically to window size

**Responsive behavior**:

- Compact windows: Up to three items comfortably
- Larger screens: More items visible, scaled appropriately
- Full-screen: Always one item at a time
- Items maintain layout consistency across sizes

## Behavior

### Scrolling

Carousel items have a parallax effect when they're scrolled.

**Guidelines**:

- Items have parallax effect during scroll
- Default scrolling: Items can stop anywhere (uncontained only)
- Snap-scrolling: Items align to grid when released (multi-browse, hero, full-screen)
- Full-screen layouts must use snap-scrolling
- Items must snap to edges in full-screen layouts

**Do**: Use snap-scrolling for multi-browse, hero, and full-screen layouts

**Don't**: Avoid scrolling freely on full-screen carousels. Don't let items stop halfway off screen in full-screen layouts.

### Item Visibility

Carousel items must be fully visible on-screen (except for the uncontained layout). When scrolled, items automatically change size and snap into place to maintain the same layout.

**Guidelines**:

- Items must be fully visible (except uncontained)
- Items automatically resize when scrolled
- Layout consistency maintained
- Uncontained layout allows items to flow past edge

## Accessibility

### Accessibility Requirements on Scrolling Pages

On vertically-scrolling pages, carousels require an accessible way to view all the items without horizontally scrolling. (This requirement doesn't apply to full-screen carousels.)

**Guidelines**:

- Provide accessible way to view all items on vertically-scrolling pages
- Requirement doesn't apply to full-screen carousels
- Material recommends adding a "Show all" button below the carousel
- "Show all" button opens a dedicated vertically-scrolling page of all carousel items
- If the carousel has a header, you can use an arrow icon button instead

**Do**: Make sure users can scroll vertically through all carousel items

**Implementation**:

- Add "Show all" button below carousel
- Opens dedicated page with all items in vertical list
- Alternative: Arrow icon button in carousel header
- Ensures all content is accessible without horizontal scrolling

## Best Practices

1. **Choose the right layout**: Select layout based on content type and use case (multi-browse for photos, hero for media, uncontained for text-heavy)
2. **Use appropriate scrolling**: Default scrolling for uncontained, snap-scrolling for multi-browse, hero, and full-screen
3. **Ensure item visibility**: Items must be fully visible (except uncontained layout)
4. **Maintain item size**: Large items must remain recognizable and easy to understand
5. **Keep text brief**: Text should be optional and brief, adapting to item size
6. **Adapt to window size**: Items should adapt dynamically based on container and window size
7. **Limit items in compact windows**: Only show up to three items with text in compact windows
8. **Use snap-scrolling for full-screen**: Full-screen layouts must use snap-scrolling
9. **Provide accessibility**: Add "Show all" button for vertically-scrolling pages
10. **Test responsive behavior**: Ensure items adapt properly across window size classes

## Quick Reference

### Layout Selection Guide

| Layout | Best Used For | Scrolling | Item Sizes |
|--------|---------------|-----------|------------|
| Multi-browse | Browsing many visual items, photos, dynamic designs | Snap-scrolling | Large, medium, small |
| Uncontained | Text-heavy, highly-customized, traditional carousel | Default or snap | Single size |
| Uncontained multi-aspect | Items with various widths (9:16 to 16:9) | Default | Various sizes |
| Hero | Spotlighting large visual items, media thumbnails | Snap-scrolling | Large, small |
| Center-aligned hero | Centered, large visual items | Snap-scrolling | Large (centered), small (2) |
| Full-screen | Vertically-scrolling feeds, immersive experiences | Snap-scrolling (required) | Full screen |

### Item Sizing

| Item Size | Width Range | Use In | Characteristics |
|-----------|-------------|--------|-----------------|
| Large | Adjustable max width | All layouts | Primary focus, must be recognizable |
| Medium | Dynamic | Multi-browse | Adjusts to available space |
| Small | 40–56dp | Hero, multi-browse | Preview items, sneak peek |

### Scrolling Behavior

| Scrolling Type | Use For | Behavior |
|----------------|---------|----------|
| Default | Uncontained layout | Items can stop anywhere |
| Snap-scrolling | Multi-browse, hero, full-screen | Items snap to grid |

### Responsive Guidelines

| Window Size | Items Visible | Guidelines |
|-------------|--------------|------------|
| Compact | Up to 3 (with text) | More items only if easy to recognize |
| Medium | More items | Items scale appropriately |
| Expanded | Most items | More large and medium items visible |
| Full-screen | 1 item | Always one item at a time |

## Common Patterns

### Photo Gallery Carousel

- **Layout**: Multi-browse
- **Scrolling**: Snap-scrolling
- **Items**: Large, medium, small photos
- **Text**: Optional brief labels
- **Use case**: Browsing photo collections, event feeds

### Media Spotlight Carousel

- **Layout**: Hero or center-aligned hero
- **Scrolling**: Snap-scrolling
- **Items**: Large media thumbnails with small preview
- **Text**: Optional titles
- **Use case**: Movies, shows, featured apps

### Text-Heavy Content Carousel

- **Layout**: Uncontained
- **Scrolling**: Default or snap-scrolling
- **Items**: Single size, consistent
- **Text**: Can include more text, UI elements
- **Use case**: Articles, product descriptions, detailed content

### Immersive Feed Carousel

- **Layout**: Full-screen
- **Scrolling**: Snap-scrolling (required)
- **Items**: Full-screen content
- **Text**: Can overlay on images
- **Use case**: Video articles, featured headlines, immersive experiences
