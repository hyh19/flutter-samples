---
description: Material Design 3 snackbar component guidelines. Use this rule when implementing snackbars in Material Design 3 applications to ensure proper usage, anatomy, placement, behavior patterns, and content guidelines.
alwaysApply: false
---

# Material Design 3 Snackbar

## When to Use

When implementing snackbars in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, behavior patterns, and content guidelines. Snackbars provide brief messages about app processes at the bottom of the screen.

## Overview

Snackbars provide brief messages about app processes at the bottom of the screen. They contain a single line of text directly related to the operation performed. Snackbars may contain a single text action, but no icons. They appear without warning and don't require user interaction, automatically disappearing after a minimum of four seconds and a maximum of ten seconds.

## Usage Guidelines

### Purpose

Snackbars are used to provide brief, non-critical feedback about app processes. They inform users about the outcome of an action without blocking the interface or requiring immediate attention.

**Key characteristics**:

- Brief messages about app processes
- Appear at the bottom of the screen
- Non-blocking and non-intrusive
- Automatically dismiss after 4-10 seconds
- Optional single text action button
- No icons allowed

### When to Use Snackbars

**Do**: Use snackbars for low- or medium-priority information that doesn't require immediate user action. Snackbars are ideal for confirming actions, showing status updates, or providing brief feedback.

**Don't**: Don't use snackbars for critical information that requires user decision or acknowledgement. Use dialogs instead for high-priority, blocking prompts.

**Guidelines**:

- Use for non-critical notifications and feedback
- Use to confirm actions that have been completed
- Use for brief status updates
- Avoid using for information that requires user decision
- Don't use for critical errors or warnings that need immediate attention

**Example use cases**:

- "Item added to cart"
- "Message sent"
- "File saved"
- "Connection restored"
- "Changes discarded"

### Comparison with Dialogs

Snackbars and dialogs serve different purposes and should be used in different scenarios:

| Component | Importance | Action Needed | Use When |
|-----------|------------|---------------|----------|
| Snackbar | Low to medium | Optional: May not have a button, auto-dismisses | Non-critical feedback, confirmations |
| Dialog | High | Required: Blocks content until action taken | Critical decisions, errors requiring attention |

**Guidelines**:

- Use snackbars for low-priority, non-blocking messages
- Use dialogs for high-priority, blocking actions
- Snackbars can disappear automatically without user interaction
- Dialogs require explicit user action to dismiss
- Snackbars don't block app functionality
- Dialogs disable all app functionality when they appear

## Anatomy

The snackbar consists of the following elements:

1. **Container**: Holds the snackbar content, appears at the bottom of the screen
2. **Supporting text**: Single line of text describing the app process or outcome
3. **Action button (optional)**: Single text button for an optional action

**Guidelines**:

- Container appears above most screen elements
- Supporting text is required and must be a single line
- Action button is optional and must be text only
- No icons are allowed in snackbars
- Container has rounded corners and elevation

### Container

The snackbar container holds the supporting text and optional action button. It appears at the bottom of the screen with elevation equal to the floating action button (FAB).

**Characteristics**:

- Positioned at the bottom of the screen
- Elevation equal to FAB
- Rounded corners
- Appears above most screen elements
- Width adapts to content

**Guidelines**:

- Container should be wide enough to accommodate text and action button
- Maintain consistent padding and spacing
- Ensure proper contrast with background
- Container should not overlap critical UI elements

### Supporting Text

The supporting text is a single line of text that directly relates to the operation performed. It should be concise and clearly communicate the message.

**Characteristics**:

- Single line of text
- Directly related to the operation
- Concise and clear
- Required element

**Guidelines**:

- Keep text brief and to the point
- Use clear, action-oriented language
- Avoid ambiguous messages
- Text should directly relate to the user's action
- Maximum one line (may truncate if too long)

**Examples**:

- "Item added to cart"
- "Message sent successfully"
- "Changes saved"
- "Connection restored"

### Action Button (Optional)

The action button is an optional text button that allows users to take an action related to the snackbar message. It must be text only, with no icons.

**Characteristics**:

- Optional element
- Text only (no icons)
- Single action button per snackbar
- Aligned to the trailing edge

**Guidelines**:

- Use action button for undo or related actions
- Keep button text short and clear
- Button should relate directly to the snackbar message
- Common actions: "Undo", "Retry", "View"
- Never use icons in action buttons

**Examples**:

- "Undo" for reversible actions
- "Retry" for failed operations
- "View" to see related content
- "Dismiss" to close immediately

## Behavior

### Appearance

Snackbars appear without warning at the bottom of the screen. They don't require user interaction to appear and provide non-intrusive feedback.

**Guidelines**:

- Appear without warning or user trigger
- Slide up from the bottom of the screen
- Use smooth enter and exit animations
- Don't block user interaction with other content
- Appear above most screen elements

### Duration

Snackbars automatically disappear from the screen after a minimum of four seconds and a maximum of ten seconds. The exact duration depends on the length of the message and whether an action button is present.

**Guidelines**:

- Minimum duration: 4 seconds
- Maximum duration: 10 seconds
- Duration may vary based on message length
- Action button presence may affect duration
- Users can dismiss manually by tapping the action button or swiping away

**Do**: Allow snackbars to auto-dismiss after appropriate duration

**Don't**: Don't make snackbars persist indefinitely without user action

### Multiple Snackbars

When multiple snackbar updates are necessary, they should appear one at a time. Each snackbar should complete its display cycle before the next one appears.

**Guidelines**:

- Display one snackbar at a time
- Queue multiple snackbars if needed
- Show next snackbar after previous one dismisses
- Avoid stacking or overlapping snackbars
- Maintain consistent timing between consecutive snackbars

**Do**: Queue snackbars and display them sequentially

**Don't**: Don't display multiple snackbars simultaneously

### Dismissal

Snackbars can be dismissed in several ways:

1. **Automatic dismissal**: After 4-10 seconds
2. **Action button**: Tapping the action button dismisses the snackbar
3. **Swipe gesture**: Users can swipe the snackbar away (platform dependent)

**Guidelines**:

- Support automatic dismissal
- Action button tap should dismiss the snackbar
- Consider swipe-to-dismiss on supported platforms
- Ensure dismissal is smooth and predictable

## Placement

### Position

Snackbars appear at the bottom of the screen, above most UI elements. They maintain consistent positioning regardless of screen size or orientation.

**Guidelines**:

- Position at the bottom of the screen
- Appear above most screen elements
- Maintain consistent bottom margin
- Don't overlap with critical navigation elements
- Consider safe area insets on mobile devices

### Elevation

Snackbars have elevation equal to the floating action button (FAB). This ensures they appear above most content while maintaining visual hierarchy.

**Guidelines**:

- Elevation equal to FAB
- Appear above most screen elements
- Maintain proper shadow and depth
- Ensure visibility against background content

### Responsive Behavior

Snackbars should adapt to different screen sizes and orientations while maintaining their bottom placement.

**Guidelines**:

- Maintain bottom placement on all screen sizes
- Adapt width to content on larger screens
- Consider landscape orientation adjustments
- Ensure readability on all devices

## Content Guidelines

### Text Requirements

The supporting text must be a single line that directly relates to the operation performed. Keep messages concise and action-oriented.

**Do**: Use clear, concise text that directly relates to the user's action

**Don't**: Don't use ambiguous or vague messages

**Guidelines**:

- Single line of text only
- Directly relate to the operation
- Use action-oriented language
- Keep messages brief and clear
- Avoid apologies or unnecessary explanations

**Good examples**:

- "Item added to cart"
- "Message sent"
- "Changes saved"

**Bad examples**:

- "The operation you just performed was successful" (too verbose)
- "Something happened" (too vague)
- "Sorry, but your action completed" (unnecessary apology)

### Action Button Guidelines

If an action button is included, it must be text only with no icons. The button text should be short and directly related to the snackbar message.

**Do**: Use short, clear action button text

**Don't**: Don't use icons in action buttons or snackbars

**Guidelines**:

- Text only, no icons
- Keep button text short (1-2 words)
- Use common actions like "Undo", "Retry", "View"
- Button should relate directly to the message
- Maximum one action button per snackbar

**Examples**:

- "Undo" for reversible actions
- "Retry" for failed operations
- "View" to see related content

### No Icons Rule

Snackbars must not contain icons. This includes icons in the container, supporting text, or action button.

**Don't**: Don't include icons in snackbars

**Guidelines**:

- No icons in snackbar container
- No icons in supporting text
- No icons in action button
- Use text-only content
- Maintain text-only design

**Rationale**: Icons add visual complexity and can distract from the brief message. Snackbars are designed to be minimal and text-focused.

## Best Practices

1. **Use for non-critical feedback**: Use snackbars for low- to medium-priority information that doesn't require immediate attention
2. **Keep messages brief**: Use single-line text that directly relates to the operation
3. **Auto-dismiss appropriately**: Allow snackbars to dismiss after 4-10 seconds
4. **One at a time**: Display snackbars sequentially, not simultaneously
5. **Text only**: Never include icons in snackbars or action buttons
6. **Optional actions**: Use action buttons only when they provide clear value (e.g., "Undo")
7. **Bottom placement**: Always position snackbars at the bottom of the screen
8. **Equal elevation**: Maintain elevation equal to FAB
9. **Clear messaging**: Use action-oriented, clear language
10. **Don't block content**: Ensure snackbars don't interfere with critical UI elements

## Quick Reference

### Snackbar vs Dialog

| Aspect | Snackbar | Dialog |
|--------|----------|--------|
| Importance | Low to medium | High |
| Action Required | Optional | Required |
| Dismissal | Auto (4-10s) or manual | Manual only |
| Blocks Content | No | Yes |
| Use For | Confirmations, status updates | Critical decisions, errors |

### Content Guidelines

| Element | Requirement | Guidelines |
|---------|-------------|------------|
| Supporting Text | Required | Single line, action-oriented, concise |
| Action Button | Optional | Text only, no icons, 1-2 words |
| Icons | Not allowed | No icons anywhere in snackbar |
| Duration | 4-10 seconds | Auto-dismiss, varies by content |

### Placement Guidelines

| Aspect | Specification | Notes |
|--------|--------------|-------|
| Position | Bottom of screen | Above most elements |
| Elevation | Equal to FAB | Maintains visual hierarchy |
| Width | Content-based | Adapts to text and button |
| Multiple | One at a time | Queue if needed |

### Behavior Guidelines

| Behavior | Specification | Guidelines |
|----------|--------------|------------|
| Appearance | Without warning | Slide up from bottom |
| Duration | 4-10 seconds | Auto-dismiss |
| Dismissal | Auto or manual | Action button or swipe |
| Multiple | Sequential | One at a time |

## Common Patterns

### Action Confirmation

**Pattern**: Confirm that a user action has been completed successfully.

**Example**: "Item added to cart"

**Implementation**:

- Show snackbar after action completes
- Use clear, action-oriented text
- Optional "Undo" button for reversible actions
- Auto-dismiss after appropriate duration

### Status Updates

**Pattern**: Inform users about system status or connection changes.

**Example**: "Connection restored"

**Implementation**:

- Show snackbar when status changes
- Use brief, informative text
- No action button needed for informational messages
- Auto-dismiss after 4-6 seconds

### Error Recovery

**Pattern**: Provide feedback about failed operations with retry option.

**Example**: "Message failed to send" with "Retry" button

**Implementation**:

- Show snackbar for non-critical errors
- Include "Retry" action button
- Allow manual dismissal
- Consider longer duration (8-10 seconds) for errors

### Undo Actions

**Pattern**: Allow users to undo recent actions.

**Example**: "Item deleted" with "Undo" button

**Implementation**:

- Show snackbar immediately after action
- Include "Undo" action button
- Longer duration (8-10 seconds) to allow undo
- Dismiss when undo is used or time expires
