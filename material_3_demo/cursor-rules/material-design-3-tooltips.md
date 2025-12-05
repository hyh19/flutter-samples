---
description: Material Design 3 tooltips component guidelines. Use this rule when implementing tooltips in Material Design 3 applications to ensure proper usage, anatomy, placement, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Tooltips

## When to Use

When implementing tooltips in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, and behavior patterns. Use tooltips to provide additional context for UI elements, especially when labeling icon-only buttons or explaining features.

## Overview

Tooltips display brief labels or messages that provide additional context for a UI element. There are two types of tooltips: plain tooltips and rich tooltips. Plain tooltips briefly describe a UI element, while rich tooltips provide additional context and can include subheads, buttons, and hyperlinks.

**Key characteristics**:

- Provide contextual information without cluttering the interface
- Appear on hover (desktop) or tap and hold (mobile)
- Transient by default, disappearing after leaving the target
- Only one tooltip visible at a time
- Rich tooltips can be persistent for important announcements

## Usage Guidelines

### Purpose

A tooltip provides additional context for a UI element. Choose between plain and rich tooltips based on the amount of information needed and the use case.

### Plain Tooltips

Plain tooltips briefly describe a UI element. They're best used for labelling UI elements with no text, like icon-only buttons and fields.

**Use when**:

- Labeling icon-only buttons
- Providing brief descriptions for unlabeled elements
- Explaining the purpose of visual-only UI elements

**Guidelines**:

- Keep text brief and to one line when possible
- Use for elements that lack visible labels
- Avoid wrapping to multiple lines
- Don't include multiple pieces of information

**Do**: Use plain tooltips to label icon-only buttons.

**Don't**: Plain tooltips aren't needed when the UI element already has label text.

### Rich Tooltips

Rich tooltips provide additional context about a UI element. They can optionally contain a subhead, buttons, and hyperlinks. Rich tooltips are best used for longer text like definitions or explanations.

**Use when**:

- Providing extra information about a UI element
- Explaining new features
- Offering definitions or detailed explanations
- Including actionable elements (buttons, links)

**Guidelines**:

- Use for longer, more detailed information
- Can include subheads, buttons, and links
- Best for feature announcements and explanations
- Don't hide critical information (use dialogs instead)

**Do**: Use rich tooltips to provide extra information and actions about a UI element or new feature.

**Don't**: Don't hide critical information within tooltips as it's easy to miss. Use an interruptive dialog instead.

## Anatomy

### Plain Tooltip

The plain tooltip consists of 2 elements:

1. **Container**: Visual container for the tooltip content
2. **Supporting text**: Brief description of the UI element

### Supporting Text

Supporting text briefly describes the UI element. It should be concise and ideally fit on a single line.

**Guidelines**:

- Briefly describe the UI element
- Keep text short and clear
- Avoid wrapping to multiple lines
- Don't include many pieces of information

**Do**: Briefly describe a UI element.

**Caution**: Avoid wrapping text to multiple lines or including many pieces of information.

### Rich Tooltip

The rich tooltip consists of 4 elements:

1. **Subhead (optional)**: Brief summary of the message
2. **Supporting text**: Detailed explanation or context
3. **Text button (optional)**: Up to two action buttons
4. **Container**: Visual container for all tooltip content

### Subhead (Optional)

Keep subheads brief, ideally to one line. They should summarize or describe the message of the rich tooltip. Subheads are important to include when the rich tooltip appears automatically, like when the page loads.

**Guidelines**:

- Summarize the message in a few words
- Keep to one line when possible
- Important for automatically appearing tooltips
- Provides quick context before reading supporting text

**Do**: Summarize the message in a few words.

**Don't**: Avoid wrapping to more than one line.

### Text Buttons (Optional)

Rich tooltips can have up to two text buttons. These should be brief and relevant to the message in the supporting text. Keep buttons short so they can be side by side. Avoid stacking them when possible.

**Guidelines**:

- Maximum of two buttons per tooltip
- Keep button text brief
- Place buttons side by side
- Ensure buttons are relevant to the tooltip message

**Caution**: Avoid stacking buttons.

## Placement

### Plain Tooltips

By default, plain tooltips are positioned directly above the parent element.

**Distance rules**:

- If there's a visual boundary, like a button, the distance is 4dp
- If there's no visual boundary, like with text baselines, the distance is 8dp
- If the element is in an app bar, the plain tooltip appears below the element at the same distance

**Guidelines**:

- Position above the element by default
- Adjust distance based on visual boundary presence
- Use 4dp for elements with clear boundaries
- Use 8dp for text baselines or elements without boundaries
- Position below in app bars

### Rich Tooltips

By default, rich tooltips are positioned to the bottom right of the parent element. They adjust position to avoid going off screen. Tooltips shouldn't cover the parent element.

**Dynamic positioning**:

- The position of the tooltip adjusts in increments of 8dp to avoid going off-screen
- Tooltips reposition automatically to remain fully visible
- Multiple positions possible: top-left, top-right, bottom-left, bottom-right

**Desktop placement**:

- On desktop, tooltips may appear centered below the parent element
- Tooltips remain visible while moving within the target region

**Guidelines**:

- Default position is bottom-right
- Adjust dynamically to avoid off-screen placement
- Never cover the parent element
- Use 8dp increments for positioning adjustments

## Behavior

### Trigger Mechanisms

To show a tooltip, hover on the parent element on desktop, or tap and hold the element on mobile. Persistent rich tooltips only appear when clicked or tapped.

**Desktop**: Hover over the element

**Mobile**: Tap and hold the element

**Persistent rich tooltips**: Click or tap the element, or appear automatically on page load

### Transient by Default

Both plain and rich tooltips disappear 1.5 seconds after navigating away from the target region. Triggering a new tooltip immediately closes any other open tooltip.

**Guidelines**:

- Tooltips are transient by default
- 1.5 second delay after leaving target region
- Only one tooltip visible at a time
- New tooltip closes any existing tooltip

**Don't**: Only display one tooltip at a time.

### Persistent Rich Tooltips

Persistent rich tooltips appear when either:

- The parent element is clicked
- The page loads and a new feature is being explained

Persistent rich tooltips remain active even when leaving the target region. They only disappear once a person interacts with another UI element. Hovering doesn't trigger the tooltip.

When appearing on page load, the tooltip can introduce and explain new features on various parent elements.

**Guidelines**:

- Use for important feature announcements
- Remain visible until user interaction
- Appear on click/tap or page load
- Don't use on icon buttons

**Don't**: Don't use a persistent rich tooltip on icon buttons.

## Best Practices

1. **Use plain tooltips for icon-only elements**: Label buttons and fields that lack visible text
2. **Keep plain tooltips brief**: Single line preferred, avoid multiple pieces of information
3. **Use rich tooltips for detailed context**: When explanations or definitions are needed
4. **Include subheads in rich tooltips**: Especially when appearing automatically
5. **Limit rich tooltip buttons**: Maximum of two, keep them side by side
6. **Position appropriately**: Follow distance rules for plain tooltips, use dynamic positioning for rich tooltips
7. **Only one tooltip at a time**: Ensure proper tooltip management
8. **Don't hide critical information**: Use dialogs for important warnings or confirmations
9. **Avoid persistent tooltips on icon buttons**: Use other UI patterns instead
10. **Consider mobile interactions**: Use tap and hold for mobile devices
11. **Use persistent tooltips sparingly**: Only for important feature announcements

## Quick Reference

### Tooltip Type Comparison

| Type | Use When | Content | Duration |
|------|----------|---------|----------|
| Plain | Label icon-only elements | Brief description | Transient (1.5s delay) |
| Rich | Provide detailed context | Subhead, text, buttons | Transient or persistent |

### Plain Tooltip Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Visual container for content |
| Supporting text | Yes | Brief description of element |

### Rich Tooltip Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Visual container for content |
| Subhead | No | Brief summary (one line) |
| Supporting text | Yes | Detailed explanation |
| Text buttons | No | Up to 2 action buttons |

### Placement Guidelines

| Tooltip Type | Default Position | Distance | Special Cases |
|--------------|------------------|----------|---------------|
| Plain | Above element | 4dp (with boundary) / 8dp (no boundary) | Below in app bars |
| Rich | Bottom-right | Dynamic 8dp adjustments | Centered below on desktop |

### Behavior Summary

| Behavior | Plain Tooltips | Rich Tooltips |
|----------|----------------|---------------|
| Trigger | Hover (desktop) / Tap and hold (mobile) | Hover (desktop) / Tap and hold (mobile) |
| Duration | Transient (1.5s delay) | Transient or persistent |
| Visibility | One at a time | One at a time |
| Persistent | No | Yes (on click/tap or page load) |

## Common Patterns

### Icon-Only Button Labeling

- **Type**: Plain tooltip
- **Use case**: Labeling icon buttons without text
- **Content**: Brief action name (e.g., "Settings", "Share", "Print")
- **Guidelines**: Keep to one word or short phrase

### Feature Announcement

- **Type**: Rich tooltip (persistent)
- **Use case**: Introducing new features on page load
- **Content**: Subhead, description, "Learn more" button
- **Guidelines**: Include clear subhead, provide actionable button

### Contextual Help

- **Type**: Rich tooltip
- **Use case**: Explaining complex UI elements or features
- **Content**: Subhead, detailed explanation, optional links
- **Guidelines**: Use for definitions and explanations

### Form Field Assistance

- **Type**: Plain tooltip
- **Use case**: Brief hints for form fields
- **Content**: Short description of expected input
- **Guidelines**: Keep very brief, single line
