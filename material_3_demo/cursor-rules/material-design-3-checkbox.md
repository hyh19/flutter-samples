---
description: Material Design 3 checkbox component guidelines. Use this rule when implementing checkboxes in Material Design 3 applications to ensure proper usage, selection patterns, parent-child relationships, and behavior.
alwaysApply: false
---

# Material Design 3 Checkbox

## When to Use

When implementing checkboxes in Material Design 3 applications, follow these guidelines to ensure proper usage, selection patterns, parent-child relationships, and behavior. Checkboxes let users select one or more items from a list, or turn an item on or off.

## Overview

Checkboxes are selection controls that allow users to select multiple options from a set. They are ideal when users need to make multiple selections, toggle individual items on or off, or work with hierarchical selections using parent-child relationships. Checkboxes visually group similar items effectively and take up less space than switches.

## Usage Guidelines

### Purpose

Use checkboxes to enable users to select one or more items from a list or turn an item on or off.

**Key use cases**:

- Select one or more options from a list
- Present a list containing sub-selections
- Turn an item on or off in a desktop environment
- Visually group similar options together

**Guidelines**:

- Use checkboxes for multiple, related selections
- Checkboxes visually group similar items effectively
- Checkboxes take up less space than switches
- Best for lists of related options

### When to Use Checkboxes vs Switches

Checkboxes should be used instead of switches if multiple, related options can be selected from a list. Checkboxes visually group similar items effectively and take up less space than switches.

**Do**: Use checkboxes when you need to let users select one or more options from a list. A parent checkbox allows for easy selection or deselection of all items.

**Don't**: If a list consists of multiple options, don't use switches. Instead, use checkboxes. Checkboxes imply the items are related, and take up less visual space.

**Guidelines**:

- Use checkboxes for multiple related options in a list
- Use switches for standalone or more verbose options, like settings
- Checkboxes create visual grouping of related items
- Switches take up more space and work better for single, independent toggles

### Alternate Selection Controls

Checkboxes, radio buttons, and switches are the three main types of selection controls. They all help people make choices, like selecting options or switching settings on or off.

**Selection control comparison**:

- **Checkboxes**: Use to select multiple related options in a list
- **Radio buttons**: Use to select a single option in a list
- **Switches**: Use to select standalone or more verbose options in a list, like settings

**Guidelines**:

- Choose the appropriate control based on selection pattern
- Use checkboxes for multiple selections
- Use radio buttons for single selection
- Use switches for standalone toggles or settings

## Anatomy

### Components

The checkbox consists of two main components:

1. **Container**: The outer container that holds the checkbox icon
2. **Icon**: The visual indicator showing the checked, unchecked, or indeterminate state

### Container

The container provides the clickable area and visual boundary for the checkbox.

**Characteristics**:

- Provides touch target for interaction
- Contains the checkbox icon
- Maintains consistent sizing across states

**Guidelines**:

- Container must provide adequate touch target size
- Maintain consistent container dimensions
- Container responds to user interaction

### Icon

The icon visually communicates the checkbox state: checked, unchecked, or indeterminate.

**States**:

- **Unchecked**: Empty container, indicating option is not selected
- **Checked**: Checkmark icon inside container, indicating option is selected
- **Indeterminate**: Dash icon inside container, indicating mixed state (used in parent-child relationships)

**Guidelines**:

- Icon should clearly indicate current state
- Use checkmark for checked state
- Use dash for indeterminate state
- Ensure sufficient contrast for accessibility

## Responsive Layout

### Side Sheet Grouping

In expanded window sizes, placing checkboxes within a contained region such as a side sheet can help group related controls and available actions.

**Rationale**: Side sheets provide a dedicated space for filtering and selection controls on larger screens, keeping the main content area clean while organizing related options.

**Use when**: You have multiple related checkboxes that need grouping on larger screens

**Guidelines**:

- Use side sheets to group related checkbox controls on larger screens
- Side sheets help organize filtering and selection options
- Maintains visual separation from main content
- Best for expanded window sizes (desktop, tablet landscape)

**Do**: Group related checkboxes in a side sheet on larger screens to organize controls effectively

**Example use cases**:

- Music genre filtering with checkboxes in a side sheet
- Product filter options in e-commerce interfaces
- Settings categories with multiple checkbox options

## Behavior

### Multiple Selection

Multiple checkboxes in a list can be selected independently. Each checkbox functions independently, allowing users to select any combination of options.

**Characteristics**:

- Each checkbox can be toggled independently
- Multiple selections are allowed simultaneously
- No limit on number of selections (unless constrained by business logic)

**Guidelines**:

- Allow independent selection of each checkbox
- Support selecting all, none, or any combination
- Provide clear visual feedback for selected items

**Example use cases**:

- Selecting multiple toppings for a meal
- Choosing multiple songs from a playlist
- Filtering content by multiple categories

### Parent-Child Relationships

Checkboxes can have a parent-child relationship with other checkboxes. This pattern allows for efficient bulk selection and deselection.

**State rules**:

1. **When the parent checkbox is checked**: All child checkboxes are automatically checked
2. **If a parent checkbox is unchecked**: All child checkboxes are automatically unchecked
3. **If some, but not all, child checkboxes are checked**: The parent checkbox becomes an indeterminate checkbox. Checking an indeterminate checkbox checks all child items.

**Indeterminate state**: When a parent checkbox has a mixed state (some children checked, some unchecked), it displays an indeterminate state with a dash icon.

**Guidelines**:

- Use parent-child relationships to make bulk selection more efficient
- Parent checkbox controls all child checkboxes when checked or unchecked
- Indeterminate state indicates partial selection
- Checking an indeterminate parent selects all children

**Do**: Use a parent checkbox to make it more efficient to select many items

**Example use cases**:

- Selecting all emails in a folder
- Choosing all items in a category
- Bulk operations on related items

### Immediate Execution

When selected, a checkbox clearly and instantly communicates its selected state. If used to turn something on or off, the action should be immediately executed.

**Characteristics**:

- State change is immediate and visible
- No confirmation required for toggle actions
- Clear visual feedback on state change

**Guidelines**:

- Provide immediate visual feedback when checkbox is toggled
- Execute actions immediately when checkbox controls a setting
- Ensure state changes are clearly visible
- Avoid delays or loading states for simple toggle actions

**Example use cases**:

- Turning dark mode on or off
- Enabling or disabling notifications
- Toggling settings that affect the UI immediately

## Best Practices

1. **Use for multiple selections**: Checkboxes are designed for selecting multiple options from a list
2. **Group related options**: Visually group related checkboxes together for better usability
3. **Use parent-child patterns**: Implement parent checkboxes for efficient bulk selection when appropriate
4. **Provide immediate feedback**: Ensure checkbox state changes are immediately visible and actions execute right away
5. **Consider responsive layout**: Use side sheets to group checkboxes on larger screens
6. **Choose the right control**: Use checkboxes for multiple selections, radio buttons for single selections, switches for standalone toggles
7. **Maintain consistency**: Use consistent checkbox styling and behavior throughout the application
8. **Ensure accessibility**: Provide clear labels and ensure proper contrast for all checkbox states
9. **Use indeterminate state**: Implement indeterminate state for parent checkboxes with partial child selections
10. **Visual grouping**: Group related checkboxes visually to indicate they belong together

## Quick Reference

### Selection Control Comparison

| Control Type | Selection Pattern | Use For | Example |
|--------------|------------------|---------|---------|
| Checkbox | Multiple selections | Related options in a list | Multiple toppings, genre filters |
| Radio Button | Single selection | One option from a list | Choose one shipping method |
| Switch | Standalone toggle | Independent settings | Dark mode, notifications |

### Parent-Child State Rules

| Parent State | Child States | Result |
|--------------|--------------|--------|
| Checked | All checked | Parent shows checked |
| Unchecked | All unchecked | Parent shows unchecked |
| Partial | Some checked, some unchecked | Parent shows indeterminate |
| Indeterminate clicked | Mixed → All checked | All children become checked |

### Use Case Scenarios

| Scenario | Control Type | Rationale |
|----------|--------------|-----------|
| Select multiple filters | Checkbox | Multiple selections needed |
| Choose one option | Radio Button | Single selection required |
| Toggle a setting | Switch | Standalone on/off control |
| Select all items | Checkbox with parent | Bulk selection pattern |
| Filter by category | Checkbox in side sheet | Group related options |

## Common Patterns

### Filter Lists

- **Pattern**: Multiple checkboxes in a side sheet or panel for filtering content
- **Use case**: E-commerce filters, music genre selection, content categories
- **Implementation**: Group related checkboxes, use parent checkbox for "Select all" option

### Settings Toggles

- **Pattern**: Individual checkboxes for enabling/disabling features
- **Use case**: Desktop settings, preferences, feature flags
- **Implementation**: Immediate execution, clear visual feedback

### Bulk Selection

- **Pattern**: Parent checkbox with child checkboxes for efficient selection
- **Use case**: Email selection, file management, bulk operations
- **Implementation**: Parent controls all children, shows indeterminate state when partial

### Form Selections

- **Pattern**: Checkboxes in forms for multiple choice questions
- **Use case**: Surveys, preferences, multi-select form fields
- **Implementation**: Clear labels, grouped layout, validation support
