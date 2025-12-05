---
description: Material Design 3 dialog component guidelines. Use this rule when implementing dialogs in Material Design 3 applications to ensure proper usage, anatomy, dialog types, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Dialogs

## When to Use

When implementing dialogs in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, dialog types, adaptive design, and behavior patterns. Dialogs are modal windows that appear in front of app content to provide critical information or ask for a decision.

## Overview

A dialog is a modal window that appears in front of app content to provide critical information or ask for a decision. Dialogs disable all app functionality when they appear, and remain on screen until confirmed, dismissed, or a required action has been taken. Dialogs are purposefully interruptive, so they should be used sparingly.

## Usage Guidelines

### Purpose

Dialogs are used for prompts that block an app's normal operation, and for critical information that requires a specific user task, decision, or acknowledgement.

**Key characteristics**:

- Modal windows that appear in front of app content
- Disable all app functionality when they appear
- Require user action before closing
- Should be used sparingly due to their interruptive nature

### When to Use Dialogs

**Do**: Use dialogs for prompts that block an app's normal operation, and for critical information that requires a specific user task, decision, or acknowledgement.

**Don't**: Don't use dialogs for low- or medium-priority information. Instead use a snackbar, which can be dismissed or disappear automatically.

**Guidelines**:

- Use for critical information requiring immediate attention
- Use for blocking prompts that require user decision
- Avoid using for non-critical notifications
- Consider snackbars as a less disruptive alternative

### Dialog Types

There are two types of dialogs: Basic dialog and Full-screen dialog. Choose the appropriate type based on the complexity of the task and the window size.

#### Basic Dialog

**Use when**: You need to interrupt users with urgent information, details, or actions.

**Rationale**: Basic dialogs interrupt users with urgent information, details, or actions. Common use cases include alerts, quick selection, and confirmation.

**Characteristics**:

- Appears as a modal window above app content
- Requires action before closing
- Used for simple decisions or confirmations
- Suitable for all window sizes

**Example use cases**:

- Confirmation dialogs
- Alert messages
- Quick selections
- Date/time pickers

#### Full-screen Dialog

**Use when**: You need to contain actions that require a series of tasks to complete.

**Rationale**: Full-screen dialogs fill the entire screen, containing actions that require a series of tasks to complete. One example is creating a calendar entry with the event title, date, location, and time.

**Characteristics**:

- Fills the entire screen
- Contains multi-step tasks
- Only dialogs over which other dialogs can appear
- For compact window sizes only (mobile)

**Example use cases**:

- Creating calendar entries
- Multi-step forms
- Tasks requiring keyboard input
- Content that opens additional dialogs

**When to use full-screen dialogs**:

- Dialogs that include components requiring keyboard input, such as form fields
- When changes aren't saved instantly
- When components within the dialog open additional dialogs
- For compact window sizes only (mobile). For medium and expanded window sizes, use a basic dialog.

### Comparison with Snackbars

Dialogs and snackbars serve different purposes:

| Component | Importance | Action needed |
|-----------|------------|---------------|
| Snackbar | Low importance | Optional: Snackbars may not have a button, and can disappear automatically |
| Dialog | High importance | Required: Dialogs block the main content until an action is confirmed |

**Guidelines**:

- Use snackbars for low-priority, non-blocking messages
- Use dialogs for high-priority, blocking actions
- Snackbars can disappear automatically
- Dialogs require explicit user action

## Anatomy

### Basic Dialog

The basic dialog consists of the following elements:

1. **Container**: Holds all dialog elements
2. **Icon (optional)**: Visual indicator or illustration
3. **Headline (optional)**: Brief, clear statement or question
4. **Supporting text**: Main content explaining the dialog's purpose
5. **Divider (optional)**: Separates content regions
6. **Buttons label text**: Action buttons (maximum 2)
7. **Scrim**: Background overlay that dims the app content

**Guidelines**:

- Container appears above other screen elements
- Scrim dims background to focus attention on dialog
- All elements except container and scrim are optional
- Buttons are required for user actions

### Full-screen Dialog

The full-screen dialog consists of the following elements:

1. **Container**: Holds all dialog elements, fills entire screen
2. **Header region**: Contains close affordance and optional headline
3. **Icon (close affordance)**: Close button in the header
4. **Headline (optional)**: Brief title (can be in content area for long text)
5. **Button label text**: Action buttons (Save, Cancel, etc.)
6. **Divider (optional)**: Separates header from content

**Guidelines**:

- Container fills entire screen
- Header region contains close affordance
- Headline can be in content area for long or variable-length text
- Close icon is the only navigation option in app bar

### Container and Scrim

Dialog containers appear above other screen elements and hold the dialog's headline, text, buttons, and list items. To focus attention on the dialog, surfaces behind the container are scrimmed with a temporary overlay to make them less prominent.

**Guidelines**:

- Containers appear above all other screen elements
- Scrim dims background content
- Scrim helps focus user attention on dialog
- Basic dialogs appear over a background scrim

## Headline Guidelines

### Content Requirements

A dialog's purpose should be communicated by its headline and buttons or actionable items.

**Headlines should**:

- Contain a brief, clear statement or question
- Avoid apologies ("Sorry for the interruption")
- Avoid alarm ("Warning!")
- Avoid ambiguity ("Are you sure?")

**Do**: Use dialog titles that pose a specific question, concisely explain what's involved in the request, and provide clear actions.

**Don't**: Don't use dialog titles that pose an ambiguous question.

**Example**:

- **Good**: "Use location service?"
- **Bad**: "Are you sure?"

### Length and Wrapping

Headlines should be succinct. They can wrap to a second line if necessary, and be truncated. For full-screen dialogs, long headlines or variable-length headlines (such as translations) should be placed in the content area instead of the app bar to avoid truncation issues.

**Guidelines**:

- Keep headlines brief and clear
- Allow wrapping to second line, truncate if needed
- For full-screen dialogs, place long headlines in content area

## Button Guidelines

### Button Alignment

Dialog actions are most often represented as buttons and allow users to confirm, dismiss, or acknowledge something. Buttons are aligned to the trailing edge of the dialog for easier interaction. The confirmation button is always closest to the edge.

**Guidelines**:

- Buttons aligned to trailing edge
- Confirmation button closest to edge
- Button alignment responds automatically for right-to-left languages
- In RTL, confirmation button aligned to left edge

### Button Actions

Dialogs should contain a maximum of two actions:

- If a single action is provided, it must be an acknowledgement action
- If two actions are provided, one must be a confirming action, and the other a dismissing action

**Do**: A single action may be provided only if it's an acknowledgement.

**Don't**: Avoid presenting people with unclear choices. Cancel doesn't make sense when no clear action is proposed.

**Guidelines**:

- Maximum 2 actions per dialog
- Single action only for acknowledgement
- Two actions: one confirming, one dismissing
- Dismissive actions never disabled

### Action Placement

Dismissive actions should be placed to the left of confirming actions. Buttons can be side-by-side or stacked (stacked buttons accommodate longer text but take more room; confirming actions appear above dismissive when stacked).

**Do**: Display two text buttons next to one another, with dismissive action on left.

**Don't**: Don't place dismissive actions to the right of confirming actions.

**Guidelines**:

- Dismissive on left, confirming on right
- Confirmation button closest to trailing edge
- Stacked: confirming above dismissive

### Disabling Actions

Disable confirming actions until a choice is made. Dismissive actions are never disabled.

**Guidelines**:

- Disable confirmation button when required choice is missing
- Never disable dismissive actions

### Third Actions

Providing a third action, such as "Learn more", is not recommended as it navigates away from the dialog, leaving the task unfinished. Use inline expansion for more information, or provide extensive information before entering the dialog.

## Basic Dialog

Basic dialogs interrupt users with urgent information, details, or actions. Common use cases include alerts, quick selection, and confirmation.

**Characteristics**:

- Require action before closing
- Used for simple decisions or confirmations
- Can contain alerts, lists, date/time pickers, or various layouts
- Suitable for all window sizes

**Guidelines**:

- Use for urgent interruptions requiring explicit user action
- Date/time pickers require OK confirmation
- Maintain consistent button patterns across content types

## Full-screen Dialog

### Purpose

Full-screen dialogs fill the entire screen, containing actions that require a series of tasks to complete. Because they take up the entire screen, full-screen dialogs are the only dialogs over which other dialogs can appear.

**Characteristics**:

- Fill entire screen
- Contain multi-step tasks
- Require series of tasks to complete
- Use container transform pattern to transition from FAB

**Guidelines**:

- Use for multi-step tasks
- Fill entire screen on mobile
- Can have other dialogs appear above them
- Use container transform for FAB transitions

### Saving Selections

Use "Save" to save selections. The close icon or dismissive action ("Cancel" or "Back") should close the dialog. Don't use the confirming action to dismiss.

### Confirmation

The confirmation action should be clear about what happens next, like "Send" or "Create". Avoid using vague terms like "Done", "OK", or "Close". Only trigger an additional basic dialog if the action fails. Don't disable the confirmation button.

**Do**: Use clear confirmation actions like "Create" that clearly indicate what will happen.

**Don't**: Don't trigger a basic dialog when the confirming action is selected (unless action fails).

**Guidelines**:

- Use specific action labels ("Send", "Create")
- Avoid vague terms ("Done", "OK", "Close")
- Only show additional dialog if action fails
- Never disable confirmation button

### Dismissing

When dismissing a full-screen dialog with unsaved changes, show a basic dialog to confirm discarding changes. Provide clear options (keep editing or discard).

**Do**: Use a basic dialog to confirm discarding unsaved changes.

**Don't**: Don't use the confirming action to dismiss the full-screen dialog.

### Error Messages

Field errors should appear inline where they occur (some components like text fields have built-in error messaging). General errors such as network issues should appear in a basic dialog when the confirming action fails. Show all errors at once with clear, brief messages.

**Do**: Display field errors inline.

**Caution**: Display general errors in a basic dialog.

### Navigation and Windows

Full-screen dialogs temporarily reset the app's perceived elevation, allowing simple menus or dialogs to appear above them. The close "X" icon button should be the only navigation option in the app bar.

**Guidelines**:

- Close icon is only navigation option in app bar
- Can have other dialogs appear above them
- Dialog can only be completed, dismissed, or closed

## Adaptive Design

Dialogs can swap types as the window size class changes. For example, a full-screen dialog can change into a basic dialog at larger breakpoints.

### Window Size Guidelines

- **Compact (mobile)**: Use full-screen dialogs for multi-step tasks
- **Medium (tablet)**: Basic dialogs centered by default, can be custom positioned for ergonomic placement
- **Expanded (desktop)**: Basic dialogs as modal windows above scrim, custom-positioned anywhere respecting 56dp margin from edges

## Behavior

### Appearing

Dialogs appear without warning, requiring users to stop their current task. They should be used sparingly, as not every choice or setting warrants interruption.

Dialogs use an enter and exit transition pattern to appear on screen.

**Guidelines**:

- Appear without warning
- Use enter/exit transitions
- Require user to stop current task
- Use sparingly

### Position

Dialogs retain focus until dismissed or an action has been taken, such as choosing a setting. They shouldn't be obscured by other elements or appear partially on screen, with the exception of full-screen dialogs.

**Guidelines**:

- Retain focus until dismissed
- Shouldn't be obscured (except full-screen dialogs)
- Shouldn't appear partially on screen
- Maintain modal behavior

### Scrolling

Most dialog content should avoid scrolling. Even when scrolling is required, the dialog title is pinned at the top, with buttons pinned at the bottom. This ensures selected content remains visible alongside the title and buttons, even upon scroll.

Dialogs don't scroll with elements outside of the dialog, such as the background.

**Guidelines**:

- Avoid scrolling when possible
- Title pinned at top when scrolling
- Buttons pinned at bottom when scrolling
- Dialog doesn't scroll with background
- Selected content remains visible

## Best Practices

1. **Use sparingly**: Dialogs are interruptive, so use only for critical information
2. **Clear headlines**: Use brief, clear statements; avoid apologies, alarm, or ambiguity
3. **Maximum 2 actions**: Limit to 2 actions (or 1 acknowledgement)
4. **Button placement**: Dismissive on left, confirming on right
5. **Disable appropriately**: Disable confirmation until choice is made; never disable dismissive
6. **Full-screen for mobile**: Use full-screen dialogs for compact window sizes only
7. **Save vs. dismiss**: Use "Save" for saving, close icon/Cancel/Back for dismissing
8. **Error handling**: Inline errors for fields, basic dialog for general errors
9. **Fixed elements**: Pin title and buttons during scroll
10. **Clear actions**: Use specific labels ("Send", "Create") not vague terms ("OK", "Done")

## Quick Reference

### Dialog Type Comparison

| Type | Use For | Window Size | Characteristics |
|------|---------|-------------|----------------|
| Basic Dialog | Urgent info, alerts, confirmations | All sizes | Modal window, requires action |
| Full-screen Dialog | Multi-step tasks, forms | Compact only (mobile) | Fills screen, can have nested dialogs |

### Component Comparison

| Component | Importance | Action Needed | Use When |
|-----------|------------|---------------|----------|
| Snackbar | Low | Optional, auto-dismiss | Non-critical notifications |
| Dialog | High | Required, blocking | Critical decisions, confirmations |

### Button Guidelines

| Scenario | Actions | Placement | Guidelines |
|----------|---------|-----------|------------|
| Single action | 1 acknowledgement | Trailing edge | Only for acknowledgement |
| Two actions | 1 confirming, 1 dismissing | Dismissive left, confirming right | Standard pattern |
| Three actions | Not recommended | N/A | Avoid navigation away from dialog |

### Headline Guidelines

| Requirement | Guidelines | Examples |
|-------------|------------|----------|
| Content | Brief, clear statement or question | "Use location service?" |
| Avoid | Apologies, alarm, ambiguity | "Sorry", "Warning!", "Are you sure?" |
| Length | Succinct, can wrap, can truncate | Keep under 2 lines when possible |
| Full-screen | Place long headlines in content area | Avoid truncation in app bar |

### Error Handling

| Error Type | Display Location | Guidelines |
|------------|------------------|------------|
| Field errors | Inline | Next to the field, use component built-in if available |
| General errors | Basic dialog | Network issues, save failures |
| Display timing | All at once | Show all errors simultaneously |

### Adaptive Design

| Window Size | Dialog Type | Position | Guidelines |
|-------------|------------|----------|------------|
| Compact (mobile) | Full-screen | Entire screen | For multi-step tasks |
| Medium (tablet) | Basic | Center (default) or custom | Can override position |
| Expanded (desktop) | Basic | Custom (respect 56dp margin) | Modal window above scrim |

## Common Patterns

| Pattern | Type | Actions | Use Case |
|---------|------|---------|----------|
| Confirmation | Basic | Cancel, Confirm | Destructive actions, important decisions |
| Alert | Basic | OK (acknowledgement) | Critical information requiring acknowledgement |
| Form | Full-screen (mobile) / Basic (desktop) | Cancel, Save | Multi-step forms, data entry |
| Selection | Basic | Cancel, Select | Date/time pickers, list selection |
