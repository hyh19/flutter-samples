---
description: Material Design 3 card component guidelines. Use this rule when implementing cards in Material Design 3 applications to ensure proper usage, anatomy, layout, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Cards

## When to Use

When implementing cards in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, layout, adaptive design, and behavior patterns. Cards display content and actions about a single subject and should be easy to scan for relevant and actionable information.

## Overview

Cards display content and actions about a single topic. They should be easy to scan for relevant and actionable information. Elements like text and images should be placed on cards in a way that clearly indicates hierarchy. Cards can serve as entry points into deeper levels of detail or navigation, such as a music album or details on an upcoming vacation.

## Usage Guidelines

### Purpose

Use a card to display content and actions on a single topic. Cards should be easy to scan for relevant and actionable information.

**Guidelines**:

- Cards display content and actions about a single subject
- Elements should indicate clear hierarchy
- Cards can serve as entry points to deeper navigation
- Use cards to display related information on a single subject

### When to Use Cards

Cards can be displayed together in a grid, vertical list, or carousel.

**Do**: Cards can be shown together in collections

**Don't**: Don't force content into cards when spacing, headlines, or dividers would create a simpler visual hierarchy

**Guidelines**:

- Use cards when you need to group related content about a single topic
- Avoid using cards when simpler visual hierarchy would suffice
- Cards work well for collections of related items

## Card Types

There are three types of cards: Elevated, Filled, and Outlined. Each provides the same legibility and functionality, so the type you use depends on style alone.

### Elevated Cards

**Use when**: You need more visual separation from the background than filled cards provide.

**Rationale**: Elevated cards have a drop shadow, providing more separation from the background than filled cards, but less than outlined cards.

**Visual characteristics**:

- Drop shadow for elevation
- More separation than filled cards
- Less emphasis than outlined cards

### Filled Cards

**Use when**: You need subtle separation from the background with less emphasis.

**Rationale**: Filled cards provide subtle separation from the background. This has less emphasis than elevated or outlined cards.

**Visual characteristics**:

- Subtle background fill
- Minimal visual separation
- Least emphasis among card types

### Outlined Cards

**Use when**: You need greater emphasis and a clear visual boundary.

**Rationale**: Outlined cards have a visual boundary around the container. This can provide greater emphasis than the other types.

**Visual characteristics**:

- Visual boundary (outline)
- Clear container definition
- Greatest emphasis among card types

## Anatomy

The card container is the only required element in a card. Card layouts can vary to support the types of content they contain.

### Container

Card containers hold all card elements. Their size is determined by the space those elements occupy. Card elevation is expressed by the container.

**Guidelines**:

- The card container is the only required element of a card
- All other elements are optional
- Card size is determined by the elements it contains

### Content Blocks

Card contents are grouped into blocks. Content can have different levels of visual emphasis depending on importance. Card layouts vary to support the types of content they contain.

**Common elements**:

- Headline
- Subhead
- Supporting text
- Media (images, thumbnails, video)
- Actions (buttons, icon buttons, selection controls)

### Dividers

Dividers can separate regions in cards or indicate areas of a card that can expand.

**Types**:

- **Full-width dividers**: Use for content that can be expanded
- **Inset dividers**: Use to separate related content (don't run the full width of a card)

**Guidelines**:

- Use full-width dividers for expandable content
- Use inset dividers to separate related content within a card

### Media

Cards can include various types of media:

- **Thumbnail**: Cards can include thumbnails for an avatar or logo
- **Image**: Cards can include photos, illustrations, and other graphics, such as weather icons
- **Video**: Cards can include video content

**Guidelines**:

- Media should support the card's content and purpose
- Ensure media quality is appropriate for the context
- Consider aspect ratios and sizing

### Text

Text elements in cards serve different purposes:

- **Headline**: Headline text often communicates the subject of the card, such as the name of a photo album or article
- **Subhead**: Subheads are smaller text elements, such as an article byline or a tagged location
- **Supporting text**: Supporting text includes body content, such as an article summary or a restaurant description

**Guidelines**:

- Use clear hierarchy between headline, subhead, and supporting text
- Ensure text is readable and accessible
- Keep text concise and relevant

### Layering Text, Icons, and Images

It isn't recommended to place text or icons on images. If it's necessary, ensure the background image provides sufficient contrast for the text to meet accessibility standards.

**Guidelines**:

- Avoid placing text or icons directly on images when possible
- If necessary, add a translucent scrim or bounding shape beneath the text or icon to help ensure proper contrast
- Ensure text on images meets accessible contrast standards

**Do**: Use a bounding shape or scrim when placing text or icons on images

**Don't**: Don't place text or icons on images without ensuring proper contrast

### Actions

Cards can include various types of actions:

#### Primary Action Area

Cards can be one large touch target triggering an expanded detail screen.

**Guidelines**:

- The entire card can serve as a primary action area
- Primary action should expand into a full-screen view
- Use container transform transition pattern for hero moments

#### Buttons

Cards can include buttons for actions such as "Learn more" or "Add to cart".

**Guidelines**:

- Use buttons for clear, actionable items
- Place buttons in logical positions within the card
- Consider button emphasis based on action importance

#### Icon Buttons

Cards can include icon buttons for actions such as "Save", "Heart", or "Leave a 4-star review".

**Guidelines**:

- Use icon buttons for compact actions
- Ensure icons are universally recognizable
- Place icon buttons in consistent locations

#### Selection Controls

Cards can also include chips, sliders, checkboxes, and other selection controls.

**Guidelines**:

- Use selection controls when users need to make choices
- Place controls in appropriate locations within the card
- Ensure controls are clearly associated with card content

#### Overflow Menu

Overflow menus contain related actions. They are typically placed in the upper-right or lower-right corner of a card.

**Guidelines**:

- Use overflow menus for secondary or tertiary actions
- Place in upper-right or lower-right corner
- Keep menu actions related to the card content

## Cards in a Collection

Multiple cards can be grouped together into collections displayed in a grid, list, or carousel. By default, cards in a collection are coplanar. They share the same resting elevation unless they're picked up or dragged.

### Filtering and Sorting

Card collections can be filtered in a variety of ways, including by date or alphabetical order. If a collection can be filtered, the filter must apply to each card in the collection.

**Guidelines**:

- Filter or sorting options should be placed outside of the card collection
- Filters must apply consistently to all cards in the collection
- Make filtering options clear and accessible

### Grid

Cards can be displayed together in a grid. The default grid can be customized in code to show cards in staggered or mosaic grids.

**Types**:

- **Standard grid**: Regular grid layout with consistent spacing
- **Mosaic grid**: Cards of varying sizes in a grid pattern
- **Staggered grid**: Cards offset in a staggered pattern

**Guidelines**:

- Use grids for collections of similar items
- Maintain consistent spacing between cards
- Consider responsive breakpoints for grid columns

### Vertical List

Cards can be displayed together in a vertical list.

**Guidelines**:

- Use vertical lists for sequential or ordered content
- Maintain consistent spacing between cards
- Consider scrolling behavior for long lists

### Carousel

Cards can be displayed together in a horizontal row or carousel.

**Guidelines**:

- Use carousels for related items that can be browsed horizontally
- Provide clear navigation controls
- Consider auto-scrolling behavior carefully

## Adaptive Design

As cards scale to adapt to different window size classes, their position and alignment can also change. Cards and their elements can align left, right, or center as the layout scales.

### Ergonomics

Adjust the layout of cards to meet the ergonomic needs of large screens. For example, a horizontally-oriented card in a compact window size may become a larger, vertically-oriented card in an expanded window size, with more space for images and text on the larger screen.

**Guidelines**:

- Adjust card orientation based on screen size
- Optimize content layout for different screen sizes
- Maintain content hierarchy across breakpoints

### Visual Presentation

To adjust the presentation of content-focused components, begin with spacing. Allow components like lists, cards, and images to optimize space while filling the region of a screen that suits a device breakpoint's ergonomic needs.

**Guidelines**:

- Adjust spacing for different screen sizes
- Optimize component sizing for breakpoints
- Maintain visual balance across screen sizes

### Column-Based Layouts

In mobile layouts, components such as lists or cards are stretched to fit the full width of the screen without compromising visual quality or user experience. When designing for large screens with an expanded window size, use multiple columns to display content.

**Guidelines**:

- Use full-width cards on mobile screens
- Use multiple columns on large screens
- Avoid extending UI elements across the entire screen when possible
- Rearrange groups of related cards into horizontal rows or carousels on larger screens

### Small Screens

On smaller screens with the compact window size, consider swapping cards for lists, which can display images and text in a more compact form. Make sure that controls, actions, and other component-specific elements are maintained.

**Guidelines**:

- Consider using lists instead of cards on very small screens
- Maintain all functionality when switching components
- Ensure actions and controls remain accessible

## Behavior

### Expanding

Cards can use a container transform transition pattern to reveal additional content. Reserve this pattern for hero moments that are meant to be expressive.

**Guidelines**:

- Use container transform for expanding cards
- Reserve for hero moments and expressive interactions
- Expand a card to reveal information all at once

**Do**: Expand a card to reveal information

**Don't**: Don't scroll within a card to reveal information

### Navigation

Cards can use a forward and backward transition pattern to navigate between screens at consecutive levels of hierarchy. This pattern has a simpler motion style compared to container transform, which makes it suitable for common navigation transitions.

**Guidelines**:

- Use forward and backward transitions for navigation
- Suitable for common navigation patterns
- Simpler motion style than container transform

### Gestures

#### Swipe

A swipe gesture can be performed on a single card at a time, anywhere on that card. It can be used to dismiss a card or change the state of a card, such as flagging or archiving it.

**Guidelines**:

- A card should only have one swipe action assigned to it
- Swipe can dismiss or change card state
- Perform swipe anywhere on the card

**Do**: A card should only have one swipe action assigned to it

**Don't**: Cards shouldn't contain content that can be swiped, such as an image carousel or pagination. Also, swipe gestures shouldn't cause portions of cards to detach upon swiping.

#### Pick Up & Move

The pick-up-and-move gesture allows users to move and reorder cards in a collection.

**Guidelines**:

- When moving a card, increase its elevation
- Card appears in front of all elements, except app bars and navigation
- Use for reordering cards in collections

**Do**: When moving a card, increase its elevation

**Don't**: Don't let cards bump other elements out of the way. When a card is picked up, it appears in front of all elements, except app bars and navigation.

### Scrolling

Card content that's taller than the maximum card height is truncated and doesn't scroll, but can be displayed by expanding the height of a card. A card can expand beyond the maximum height of the screen, in which case the card scrolls within the screen.

**Mobile guidelines**:

- Cards can expand to reveal more content, scrolling within the screen
- Content within cards doesn't scroll on mobile
- Avoid internal scrolling to prevent multiple scroll bars

**Desktop guidelines**:

- On desktop, card content can expand and scroll within a card
- Internal scrolling is acceptable on desktop devices

**Do**: On a mobile device, cards can expand to reveal more content, scrolling within the screen. Content within cards doesn't scroll.

**Don't**: On a mobile device, cards can't internally scroll, as it could cause two scroll bars to be displayed

## Best Practices

1. **Clear hierarchy**: Elements like text and images should indicate clear hierarchy
2. **Single subject**: Cards should display content and actions about a single topic
3. **Easy scanning**: Cards should be easy to scan for relevant and actionable information
4. **Appropriate use**: Don't force content into cards when simpler visual hierarchy would suffice
5. **Consistent elevation**: Cards in a collection share the same resting elevation
6. **Accessible contrast**: Ensure text on images meets accessible contrast standards
7. **One swipe action**: A card should only have one swipe action assigned to it
8. **Proper scrolling**: Content within cards doesn't scroll on mobile; can scroll on desktop
9. **Responsive design**: Adjust card layout for different screen sizes
10. **Clear actions**: Place actions in logical positions within cards

## Quick Reference

### Card Types

| Type | Visual Style | Use When |
|------|--------------|----------|
| Elevated | Drop shadow | Need more separation than filled |
| Filled | Subtle background fill | Need minimal emphasis |
| Outlined | Visual boundary | Need greatest emphasis |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Holds all card elements |
| Headline | No | Subject of the card |
| Subhead | No | Additional context |
| Supporting text | No | Body content |
| Media | No | Images, thumbnails, video |
| Actions | No | Buttons, icon buttons, controls |
| Dividers | No | Separate regions or indicate expansion |

### Collection Layouts

| Layout | Use When | Characteristics |
|--------|----------|-----------------|
| Grid | Similar items | Standard, mosaic, or staggered |
| Vertical list | Sequential content | Consistent spacing |
| Carousel | Related items | Horizontal browsing |

### Gestures

| Gesture | Action | Guidelines |
|---------|--------|------------|
| Swipe | Dismiss or change state | One action per card |
| Pick up & move | Reorder cards | Increase elevation when moving |
| Tap | Primary action | Expand or navigate |

### Scrolling Behavior

| Device | Behavior | Guidelines |
|--------|----------|------------|
| Mobile | Expand card, scroll screen | Content within cards doesn't scroll |
| Desktop | Expand card, scroll within card | Internal scrolling acceptable |

## Common Patterns

### Content Card

- **Type**: Elevated or Filled
- **Elements**: Headline, supporting text, image, button
- **Use case**: Display article, product, or content preview
- **Action**: Tap to expand or navigate to detail

### Action Card

- **Type**: Outlined or Elevated
- **Elements**: Headline, icon buttons, overflow menu
- **Use case**: Quick actions or settings
- **Action**: Multiple action areas within card

### Media Card

- **Type**: Elevated
- **Elements**: Large image/video, headline, supporting text
- **Use case**: Photo albums, videos, media galleries
- **Action**: Tap to view full media

### Collection Card

- **Type**: Filled or Outlined
- **Elements**: Grid/list of related items
- **Use case**: Related products, similar content
- **Action**: Browse collection or navigate to item
