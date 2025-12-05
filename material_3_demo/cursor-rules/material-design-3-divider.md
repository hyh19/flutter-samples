---
description: Material Design 3 divider component guidelines. Use this rule when implementing dividers in Material Design 3 applications to ensure proper usage, placement, and hierarchy for organizing content.
alwaysApply: false
---

# Material Design 3 Divider

## When to Use

When implementing dividers in Material Design 3 applications, follow these guidelines to ensure proper usage, placement, and hierarchy for organizing content. Dividers are thin lines that group content in lists or other containers and help create visual hierarchy.

## Overview

Dividers are thin lines that group content in lists or other containers. They are one way to visually group components and create hierarchy. Dividers can also be used to imply nested parent/child relationships. There are two types of dividers: full width and inset.

## Usage Guidelines

### Purpose

Dividers visually group components and create hierarchy. They can also be used to imply nested parent/child relationships.

**Key characteristics**:

- Thin lines that separate content
- Create visual grouping and hierarchy
- Indicate relationships between content sections
- Help organize information in lists and containers

### Divider Types

There are two types of dividers: full width and inset. Choose the appropriate type based on the content relationship and hierarchy you need to establish.

#### Full Width Dividers

**Use when**: You need to separate larger sections of unrelated content.

**Rationale**: Full width dividers span the entire width of a container and provide clear separation between distinct content sections.

**Characteristics**:

- Span the full width of the container
- Separate unrelated content sections
- Can separate interactive from non-interactive areas
- Used directly on surfaces or inside components like cards or lists

**Example use cases**:

- Separating messages in an inbox
- Dividing sections in a card
- Separating interactive and non-interactive areas

#### Inset Dividers

**Use when**: You need to separate related content within a section.

**Rationale**: Inset dividers are indented from both sides and are used to separate related content items while maintaining visual connection to the parent section.

**Characteristics**:

- Equally indented from both sides by default
- Separate related content within a section
- Should be used with anchoring elements like icons or avatars
- Align with the leading edge of the screen

**Example use cases**:

- Separating songs in a playlist
- Dividing emails in a list
- Separating body text from selection chips

## Anatomy

### Components

A divider is a simple line.

**Characteristics**:

- Thin line element
- Minimal visual weight
- Provides clear separation
- No additional decorative elements

**Guidelines**:

- Keep dividers simple and unobtrusive
- Use appropriate thickness (typically 1dp)
- Ensure proper contrast for visibility
- Maintain consistent styling across the application

## Full Width Dividers

### When to Use

Use full width dividers to separate larger sections of unrelated content. They can be used directly on a surface or inside other components like cards or lists.

**Guidelines**:

- Use for separating distinct content sections
- Can separate interactive areas from non-interactive areas
- Help group visual elements together
- Indicate when elements are related from an interaction perspective

### Use Cases

#### Separating Unrelated Content

Full width dividers are ideal for separating distinct sections of content that are not closely related.

**Do**: Use full-width dividers to separate larger sections of unrelated content

**Guidelines**:

- Separate distinct content types
- Use in lists, cards, and other containers
- Provide clear visual separation
- Maintain consistent spacing

#### Separating Interactive and Non-Interactive Areas

Full width dividers can separate interactive areas from non-interactive areas within a container such as a card.

**Do**: Use full-width divider lines to separate interactive and non-interactive areas of a container such as a card

**Guidelines**:

- Clearly distinguish clickable from non-clickable content
- Use in cards and other interactive containers
- Help users understand interaction boundaries
- Maintain visual clarity

### Caution: Avoid Overuse

Use full-width dividers sparingly. Too many divider lines will make an interface look cluttered.

**Caution**: Use full-width dividers sparingly. Too many divider lines will make an interface look cluttered.

**Guidelines**:

- Don't use dividers after every piece of content
- Consider using white space or other visual separation methods
- Use dividers only when necessary for clarity
- Maintain visual balance and avoid clutter

## Inset Dividers

### When to Use

Use inset dividers to separate related content within a section. Inset dividers are equally indented from both sides of the screen by default.

**Guidelines**:

- Use for separating related content items
- Should be used with anchoring elements such as icons or avatars
- Align with the leading edge of the screen
- Maintain visual connection to parent section

### Alignment and Anchoring

Inset dividers should be used with anchoring elements and align properly with the content structure.

**Guidelines**:

- Use with anchoring elements like icons or avatars
- Align with the leading edge of the screen
- Maintain consistent indentation
- Ensure proper alignment with list items

### Use Cases

#### Lists with Related Items

Inset dividers are commonly used in lists to separate related items while maintaining visual connection.

**Example use cases**:

- Email lists with avatars or icons
- Music playlists with album art
- Related content items in a section

**Guidelines**:

- Use inset dividers in lists with anchoring elements
- Maintain consistent spacing and alignment
- Ensure dividers align with content structure
- Keep related items visually connected

#### Separating Content Elements

Inset dividers can be placed in the middle of a layout to separate elements such as body text from selection chips.

**Guidelines**:

- Use for separating different content types within a section
- Place in the middle of layouts when needed
- Maintain visual hierarchy
- Ensure proper alignment with surrounding content

## Using Both Types of Dividers

If both types of dividers are used in a UI, they must reinforce the hierarchy of information within different sections.

**Guidelines**:

- To separate a different type of content, use a full-width divider
- To separate nested content items, use inset dividers
- Ensure dividers reinforce content hierarchy
- Maintain clear visual distinction between divider types

**Do**: Use a combination of inset and full width dividers to reflect the hierarchy of information

**Guidelines**:

- Full-width dividers for major section breaks
- Inset dividers for related items within sections
- Maintain consistent hierarchy throughout
- Ensure visual clarity and organization

## Optional Dividers

List items with repetitive formats may not require an inset divider, in which using only the margin between items is acceptable.

**Do**: Content may not require a divider line

**Guidelines**:

- Consider whether dividers are necessary
- Use margins for separation when appropriate
- Avoid unnecessary visual elements
- Maintain clean, uncluttered interfaces

**When dividers may not be needed**:

- Repetitive list item formats
- Sufficient spacing between items
- Clear visual separation through other means
- Simple, clean layouts

## Vertical Dividers

A vertical divider can be used to arrange content on a larger screen, such as separating paragraph text from video or imagery media.

**Guidelines**:

- Use on larger screens for horizontal content arrangement
- Separate different content types side-by-side
- Help organize content in multi-column layouts
- Maintain proper spacing and alignment

**Use cases**:

- Separating text and media on large screens
- Organizing content in multi-column layouts
- Creating visual separation in horizontal arrangements
- Enhancing readability in wide layouts

## Best Practices

1. **Choose the right type**: Use full-width dividers for unrelated content, inset dividers for related content
2. **Use sparingly**: Avoid overusing dividers to prevent visual clutter
3. **Maintain hierarchy**: When using both types, ensure they reinforce content hierarchy
4. **Consider alternatives**: Use margins or white space when dividers aren't necessary
5. **Align properly**: Ensure inset dividers align with anchoring elements and leading edges
6. **Separate clearly**: Use full-width dividers to clearly separate interactive and non-interactive areas
7. **Keep it simple**: Dividers should be simple lines without decorative elements
8. **Maintain consistency**: Use consistent divider styling throughout the application
9. **Consider context**: Use vertical dividers on larger screens for horizontal content arrangement
10. **Test visibility**: Ensure dividers have proper contrast and are clearly visible

## Quick Reference

### Divider Type Comparison

| Divider Type | Width | Use For | Best In |
|--------------|-------|---------|---------|
| Full Width | Full container width | Unrelated content sections | Lists, cards, major sections |
| Inset | Indented from sides | Related content within sections | Lists with icons/avatars, nested items |
| Vertical | Vertical line | Horizontal content arrangement | Large screens, multi-column layouts |

### Usage Guide

| Context | Divider Type | Rationale |
|---------|--------------|-----------|
| Separating distinct sections | Full width | Clear separation of unrelated content |
| Separating related items | Inset | Maintains visual connection |
| Interactive vs non-interactive | Full width | Clear boundary definition |
| Lists with icons/avatars | Inset | Aligns with anchoring elements |
| Large screen layouts | Vertical | Horizontal content organization |
| Repetitive list items | Optional | Margins may be sufficient |

### When to Use Each Type

| Scenario | Recommended Type | Notes |
|----------|------------------|-------|
| Email inbox messages | Full width | Distinct, unrelated items |
| Playlist songs | Inset | Related items with icons |
| Card sections | Full width | Interactive/non-interactive separation |
| Nested list items | Inset | Related content hierarchy |
| Large screen text/media | Vertical | Horizontal arrangement |
| Simple list items | Optional | Consider margins instead |

## Common Patterns

### List with Full Width Dividers

- **Type**: Full width dividers
- **Use case**: Separating distinct items in a list
- **Example**: Email inbox with separate messages
- **Guidelines**: Use for unrelated content items

### List with Inset Dividers

- **Type**: Inset dividers
- **Use case**: Separating related items in a list
- **Example**: Music playlist with album art
- **Guidelines**: Use with anchoring elements, align with leading edge

### Card with Dividers

- **Type**: Full width dividers
- **Use case**: Separating sections within a card
- **Example**: Card with content and action areas
- **Guidelines**: Separate interactive from non-interactive areas

### Mixed Hierarchy

- **Type**: Both full width and inset
- **Use case**: Complex content hierarchy
- **Example**: Section with subsections
- **Guidelines**: Full width for major breaks, inset for nested items
