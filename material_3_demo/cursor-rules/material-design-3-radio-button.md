---
description: Material Design 3 radio button component guidelines. Use this rule when implementing radio buttons in Material Design 3 applications to ensure proper usage, selection patterns, anatomy, placement, and behavior.
alwaysApply: false
---

# Material Design 3 Radio Button

## When to Use

When implementing radio buttons in Material Design 3 applications, follow these guidelines to ensure proper usage, selection patterns, anatomy, placement, and behavior. Radio buttons let people select one option from a set of options.

## Overview

Radio buttons are selection controls that allow users to make a single selection from a list of options. Only one radio button can be selected at a time. Radio buttons are the recommended way to allow users to make a single selection from a list of options and expose all available options simultaneously.

## Usage Guidelines

### Purpose

Use radio buttons to enable users to select a single option from a set of options.

**Key use cases**:

- Select a single option from a set
- Expose all available options simultaneously
- Make choices where only one option is valid

**Guidelines**:

- Radio buttons are single-select controls
- Only one radio button can be selected at a time
- Radio buttons should always be accompanied by clear inline labels
- Use radio buttons when there are five or fewer options

### When to Use Radio Buttons vs Checkboxes

Radio buttons and checkboxes serve different selection patterns. Understanding when to use each is crucial for proper UI design.

**Radio buttons**: Use for single selection from a list of options. Only one option can be selected at a time.

**Checkboxes**: Use for multiple selections from a list of options. Multiple options can be selected simultaneously.

**Do**: Use radio buttons when only one option can be selected from a list.

**Do**: Use checkboxes when multiple options can be selected from a list.

**Guidelines**:

- Use radio buttons for single selection patterns
- Use checkboxes for multiple selection patterns
- Radio buttons visually indicate mutually exclusive options
- Checkboxes visually indicate independent, combinable options

### When to Use Radio Buttons vs Dropdown Menus

Radio buttons and dropdown menus both allow single selection, but they have different use cases based on space constraints and user experience considerations.

**Radio buttons**: Use when there are five or fewer options and space allows. Radio buttons expose all options immediately, reducing cognitive effort.

**Dropdown menus**: Consider using when space is constrained. However, dropdown menus require additional steps (clicks) and more cognitive effort from users.

**Do**: Use radio buttons when there are five or fewer options.

**Do**: Consider using a drop-down menu instead of radio buttons when space is constrained.

**Guidelines**:

- Use radio buttons for 5 or fewer options when space allows
- Consider dropdown menus when space is limited
- Radio buttons provide immediate visibility of all options
- Dropdown menus require additional interaction steps
- Balance space constraints with user experience

### Don't Nest Radio Buttons

Radio buttons should not be nested within other radio buttons. This creates confusion about selection behavior and violates the single-selection pattern.

**Don't**: Don't nest radio buttons.

**Guidelines**:

- Radio buttons should exist at a single level
- Avoid creating hierarchical radio button structures
- Use other patterns (like checkboxes with parent-child relationships) if hierarchical selection is needed

### Don't Allow Multiple Selections

Radio buttons are designed for single selection only. Allowing multiple selections violates the fundamental behavior of radio buttons and confuses users.

**Don't**: Don't allow radio buttons to select multiple options.

**Guidelines**:

- Only one radio button can be selected at a time
- Selecting a new radio button automatically deselects the previously selected one
- If multiple selections are needed, use checkboxes instead

### Alternate Selection Controls

Radio buttons are one of several selection controls, which allow people to make choices such as selecting options or switching settings on or off.

**Selection control comparison**:

- **Radio buttons**: Use to select a single option in a list
- **Checkboxes**: Use to select multiple related options in a list
- **Switches**: Use to select standalone or more verbose options, like settings

**Guidelines**:

- Choose the appropriate control based on selection pattern
- Use radio buttons for single selections
- Use checkboxes for multiple selections
- Use switches for standalone toggles or settings

## Anatomy

### Components

The radio button consists of three main components:

1. **Selected icon**: The visual indicator showing the selected state
2. **Adjacent label text**: Required text describing what the radio button selects
3. **Unselected icon**: The visual indicator showing the unselected state

### Selected Icon

The selected icon visually communicates that the radio button option is currently selected.

**Characteristics**:

- Filled circle indicator
- Clearly distinguishes selected from unselected state
- Provides immediate visual feedback

**Guidelines**:

- Selected icon should be clearly visible
- Ensure sufficient contrast for accessibility
- Icon should be consistent across all radio buttons in a group

### Adjacent Label Text

Always pair radio buttons with an adjacent label describing what the radio button selects. Because only one radio button can be selected at a time, each choice must have its own label.

**Characteristics**:

- Required for all radio buttons
- Positioned adjacent to the radio button icon
- Describes the option being selected

**Guidelines**:

- Radio buttons must always have label text
- Labels should be clear and descriptive
- Each radio button in a group needs its own unique label
- Labels should be positioned adjacent to the radio button icon

**Do**: Radio buttons should always be accompanied by clear inline labels.

### Unselected Icon

The unselected icon visually communicates that the radio button option is not currently selected.

**Characteristics**:

- Empty circle indicator
- Clearly distinguishes unselected from selected state
- Maintains consistent sizing with selected state

**Guidelines**:

- Unselected icon should be clearly visible
- Ensure sufficient contrast for accessibility
- Icon should be consistent across all radio buttons in a group

## Placement

### Stacked Layouts

Radio buttons are often arranged in stacked layouts, with options listed vertically.

**Characteristics**:

- Vertical arrangement of options
- Clear visual separation between options
- Easy to scan and compare options

**Guidelines**:

- Arrange radio buttons in vertical stacks
- Maintain consistent spacing between options
- Use stacked layouts for better readability

### Vertical Listing

Radio buttons should be vertically listed and have one option always selected.

**Characteristics**:

- Options displayed in a vertical list
- One option is always pre-selected
- Clear visual hierarchy

**Guidelines**:

- Radio buttons should be vertically listed
- Always have one option pre-selected
- Maintain consistent vertical spacing
- Avoid horizontal arrangements

**Do**: Radio buttons should always have one option pre-selected.

### Avoid Horizontal Lists

Horizontal radio button lists should be avoided as they can be difficult to scan and compare, especially with longer labels.

**Caution**: Avoid using horizontal radio button lists.

**Guidelines**:

- Prefer vertical stacking over horizontal arrangements
- Horizontal layouts can be difficult to scan
- Vertical layouts provide better readability and comparison
- If space is extremely limited, consider using a dropdown menu instead

## Behavior

### Immediate Effect

A radio button is successfully selected when a person clicks or taps either the radio button icon or the label. Radio buttons should take effect immediately, unless they're in a dialog or page that needs to be saved.

**Characteristics**:

- Selection happens immediately upon interaction
- Both icon and label are clickable
- Visual feedback is instant
- State change is clear and obvious

**Guidelines**:

- Radio buttons should take effect immediately
- Provide instant visual feedback when selected
- Both the icon and label should be clickable
- Exception: In dialogs or pages that require saving, selection may be deferred until save action

**Do**: Radio buttons should take effect immediately, unless they're in a dialog or page that needs to be saved.

### Clickable Areas

Both the radio button icon and its adjacent label text are clickable, providing a larger target area for better usability.

**Characteristics**:

- Icon is clickable
- Label text is clickable
- Larger target area improves accessibility
- Consistent interaction across both areas

**Guidelines**:

- Make both icon and label clickable
- Ensure adequate touch target size (minimum 48x48dp)
- Provide visual feedback on hover/focus states
- Maintain consistent interaction behavior

## Best Practices

1. **Single selection only**: Radio buttons allow one option from a set - never allow multiple selections
2. **Always have labels**: Each radio button must have adjacent label text describing the option
3. **Pre-select one option**: Always have one option pre-selected when radio buttons are displayed
4. **Use for 5 or fewer options**: Use radio buttons when there are five or fewer options
5. **Consider dropdowns for space constraints**: Use dropdown menus when space is limited
6. **Vertical layout**: Stack radio buttons vertically - avoid horizontal lists
7. **No nesting**: Don't nest radio buttons within other radio buttons
8. **Immediate effect**: Radio buttons should take effect immediately (unless in a dialog/page that needs saving)
9. **Clickable areas**: Make both icon and label clickable for better usability
10. **Clear labels**: Use clear, descriptive labels for each radio button option

## Quick Reference

### Selection Control Comparison

| Control Type | Selection Pattern | Use For | Example |
|--------------|------------------|---------|---------|
| Radio Button | Single selection | One option from a list | Choose one shipping method |
| Checkbox | Multiple selections | Related options in a list | Multiple toppings, genre filters |
| Switch | Standalone toggle | Independent settings | Dark mode, notifications |

### Radio Button vs Checkbox vs Switch

| Aspect | Radio Button | Checkbox | Switch |
|--------|-------------|---------|--------|
| Selection | Single | Multiple | Single (on/off) |
| Use for | One option from a set | Multiple options from a set | Standalone setting |
| Options visible | All options visible | All options visible | Single option visible |
| Best for | 5 or fewer options | Related options | Independent toggles |

### When to Use Each Control

| Scenario | Control Type | Rationale |
|----------|--------------|-----------|
| Select one option | Radio Button | Single selection required |
| Select multiple options | Checkbox | Multiple selections needed |
| Toggle a setting | Switch | Standalone on/off control |
| 5 or fewer options | Radio Button | All options visible, easy to compare |
| More than 5 options | Dropdown Menu | Space-efficient, reduces clutter |
| Space constrained | Dropdown Menu | Saves vertical space |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Selected icon | Yes | Filled circle indicator for selected state |
| Adjacent label text | Yes | Required text describing the option |
| Unselected icon | Yes | Empty circle indicator for unselected state |

## Common Patterns

### Form Selections

- **Pattern**: Radio buttons in forms for single-choice questions
- **Use case**: Shipping method selection, payment method, language preference
- **Implementation**: Vertical stack, one pre-selected, clear labels, immediate effect

### Settings Options

- **Pattern**: Radio buttons for mutually exclusive settings
- **Use case**: Theme selection (light/dark), notification frequency, display preferences
- **Implementation**: Vertical layout, always one selected, immediate application of changes

### Filter Options

- **Pattern**: Radio buttons for single-select filters
- **Use case**: Sort by options, view mode selection, content type filters
- **Implementation**: Stacked layout, clear labels, immediate filter application

### Preference Selection

- **Pattern**: Radio buttons for user preferences where only one option is valid
- **Use case**: Language selection, region selection, currency preference
- **Implementation**: Vertical list, pre-selected default, clear option descriptions
