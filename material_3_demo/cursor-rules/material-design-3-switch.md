---
description: Material Design 3 switch component guidelines. Use this rule when implementing switches in Material Design 3 applications to ensure proper usage, binary selection patterns, anatomy, placement, and behavior.
alwaysApply: false
---

# Material Design 3 Switch

## When to Use

When implementing switches in Material Design 3 applications, follow these guidelines to ensure proper usage, binary selection patterns, anatomy, placement, and behavior. Switches toggle the selection of an item on or off and are best used to adjust settings and other standalone options.

## Overview

Switches are selection controls that allow users to toggle a binary option on or off. They make a binary selection, like on and off or true and false. Switches are ideal for adjusting settings and other standalone options where the effect should start immediately without needing to save. The effects of a switch should start immediately, without needing to save.

## Usage Guidelines

### Purpose

Use switches to enable users to toggle a single item on or off or immediately activate or deactivate something.

**Key use cases**:

- Toggle a single item on or off
- Immediately activate or deactivate something
- Adjust settings and standalone options
- Turn features on or off (like dark mode, notifications)

**Guidelines**:

- Switches are best used to adjust settings and other standalone options
- They make a binary selection, like on and off or true and false
- The effects of a switch should start immediately, without needing to save
- Use switches for standalone or more verbose options in a list, like settings

### Binary vs Opposing Options

Switches control binary options, not opposing ones. A binary option represents a single selection that is either on or off. Opposing options are when only one option in a set can be selected at a time, like a list or map view.

**Binary options**:

- Represent a single selection that is either on or off
- Examples: Dark mode on/off, notifications enabled/disabled
- Use switches for binary options

**Opposing options**:

- When only one option in a set can be selected at a time
- Examples: List view vs map view, sort by name vs sort by date
- Use segmented buttons for opposing options, not switches

**Do**: Use segmented buttons to choose between opposing options

**Don't**: Avoid using switches to toggle between opposing options

**Guidelines**:

- Use switches for binary on/off selections
- Use segmented buttons for opposing options where only one can be selected
- Switches are not suitable for mutually exclusive choices
- If options are mutually exclusive, use radio buttons or segmented buttons instead

### When to Use Switches vs Checkboxes

Switches and checkboxes serve different purposes. Understanding when to use each is crucial for proper UI design.

**Switches**: Use for standalone or more verbose options in a list, like settings. Switches should take effect immediately.

**Checkboxes**: Use to select multiple related options in a list. Checkboxes can be used when selections require saving.

**Do**: Use checkboxes (not switches) to let people select one or more options from a list

**Don't**: Avoid using a switch to select multiple options that require people to save. Switches should be immediate. Use checkboxes instead.

**Guidelines**:

- Use switches for standalone settings that take effect immediately
- Use checkboxes for multiple selections from a list
- Switches are not suitable for multiple selections requiring save actions
- If multiple options need to be selected, use checkboxes instead

### When to Use Switches vs Radio Buttons

Switches and radio buttons serve different selection patterns.

**Switches**: Use for standalone or more verbose options in a list, like settings. Switches toggle a single binary option.

**Radio buttons**: Use to select a single option in a list. Radio buttons are for mutually exclusive choices.

**Do**: Use radio buttons (not switches) when only one item can be selected from a list

**Don't**: Don't use switches when only one option from a list can be selected

**Guidelines**:

- Use switches for binary on/off toggles
- Use radio buttons for single selection from a list of options
- Switches are not suitable for mutually exclusive list selections
- If only one option can be selected from a list, use radio buttons

### Don't Replace Buttons with Switches

A switch can't replace a button. People expect a call to action to be a button, not a switch.

**Don't**: A switch can't replace a button. People expect a call to action to be a button, not a switch.

**Guidelines**:

- Use buttons for call-to-action elements
- Switches are for toggling settings, not for actions
- Maintain user expectations by using appropriate controls
- If an action requires a button, use a button, not a switch

### Alternate Selection Controls

Switches, checkboxes, and radio buttons are the three main types of selection controls. They all help people make choices, like selecting options or switching settings on and off.

**Selection control comparison**:

- **Switches**: Use to select standalone or more verbose options in a list, like settings
- **Checkboxes**: Use to select multiple related options in a list
- **Radio buttons**: Use to select a single option in a list

**Guidelines**:

- Choose the appropriate control based on selection pattern
- Use switches for standalone binary toggles
- Use checkboxes for multiple selections
- Use radio buttons for single selection from a list

## Anatomy

### Components

The switch consists of three main components:

1. **Track**: The background track that the handle slides along
2. **Handle**: The control that moves along the track to indicate on/off state
3. **Icon (optional)**: An optional icon within the handle that communicates the switch's selection

### Track

The track provides the background for the switch and shows the path along which the handle moves.

**Characteristics**:

- Provides visual background for the switch
- Shows the path for handle movement
- Indicates the range of the switch (on/off positions)

**Guidelines**:

- Track should provide clear visual contrast
- Track should clearly show the two states (on/off)
- Maintain consistent track styling across switches

### Handle

The handle is the control that moves along the track to indicate the switch's state. When a person toggles a switch, its handle size changes and the corresponding action takes effect immediately.

**Characteristics**:

- Moves along the track to indicate state
- Changes size when toggled (larger when on)
- Can contain an optional icon
- Provides the interactive element for toggling

**Guidelines**:

- Handle must be clearly visible and interactive
- Handle size increases when switch is in the "on" state
- Ensure adequate touch target size for handles
- Handle should slide smoothly along the track

**Do**: The "on" state of the switch is indicated by a larger handle size

### Icon (Optional)

The switch handle can contain an optional icon. Icons can be used to visually emphasize the switch's selection. The icon's meaning should be clear and unambiguous to help people understand whether the switch is on or off.

**Characteristics**:

- Optional element within the handle
- Should always communicate the switch's selection
- Helps clarify the on/off state
- Moves with the handle

**Guidelines**:

- Icons should clearly communicate whether the switch is on or off
- Use icons that are unambiguous (e.g., checkmark for on, X for off)
- Avoid ambiguous or non-binary icons
- Icon should always communicate the switch's selection state

**Do**: Use icons that clearly communicate whether the switch is on or off, such as an X and a checkmark

**Don't**: Avoid using more ambiguous or non-binary icons, such as a moon or edit icon

**Example icons**:

- Checkmark (on state) and X (off state)
- Checkmark (on state) and dash (off state)
- Clear, binary indicators that communicate state

### Label Text

Switches should always be paired with an inline label describing what the switch controls when selected.

**Characteristics**:

- Required for all switches
- Positioned inline with the switch
- Describes what happens when the switch is on
- Should be short and direct

**Guidelines**:

- Switches must always have label text
- Labels should be short and direct
- A label should describe what the control does when the switch is on
- Keep labels concise and clear
- Don't add label text into the switch itself (font size would be too small)

**Do**: Keep labels short and direct. A label should describe what the control does when the switch is on.

**Don't**: Don't add label text into the switch; the font size would be too small to be accessible. Use an appropriate icon instead.

**Example labels**:

- "Dark mode" (describes what happens when on)
- "Camera access" (describes what the switch controls)
- "Show password" (describes the action when on)

## Placement

### Stacked Layouts

Switches are often arranged in stacked layouts, with options listed vertically.

**Characteristics**:

- Vertical arrangement of switches
- Clear visual separation between options
- Common in settings screens
- Easy to scan and interact with

**Guidelines**:

- Arrange switches in vertical stacks
- Maintain consistent spacing between switches
- Use stacked layouts for better readability
- Settings screens are common places to use switches

**Do**: Use stacked layouts for multiple switches in settings screens

**Example use cases**:

- Settings screens with multiple toggle options
- Privacy settings with various permission toggles
- Notification preferences
- Feature enable/disable screens

## Behavior

### Toggle Behavior

A switch is successfully toggled when the handle slides to the other side of the track after an interaction.

**Characteristics**:

- Handle slides smoothly to the opposite end
- Visual feedback is immediate
- State change is clear and obvious
- Animation should be smooth and natural

**Guidelines**:

- Handle should slide smoothly along the track
- Provide immediate visual feedback when toggled
- Ensure smooth animation during state transition
- State change should be clearly visible

**Do**: When selected, the switch handle slides to the opposite end of the track

### Immediate Effect

When a person toggles a switch, its handle size changes and the corresponding action takes effect immediately. The effects of a switch should start immediately, without needing to save.

**Characteristics**:

- Action takes effect immediately upon toggle
- No save button or confirmation required
- Changes are applied right away
- Users see the effect of their action immediately

**Guidelines**:

- Switches should take effect immediately
- No save action should be required
- Changes should be applied as soon as the switch is toggled
- If an action requires saving, use checkboxes or other controls instead

**Do**: The effects of a switch should start immediately, without needing to save

**Don't**: Don't use switches for actions that require saving or confirmation

### Handle Size Changes

When a person toggles a switch, its handle size changes. The "on" state of the switch is indicated by a larger handle size.

**Characteristics**:

- Handle size increases when switch is turned on
- Visual indicator of the active state
- Provides clear feedback about current state
- Helps distinguish on from off state

**Guidelines**:

- Handle should be larger when switch is in the "on" state
- Size change should be noticeable but not excessive
- Maintain visual consistency across all switches
- Size change provides additional visual feedback

**Do**: The "on" state of the switch is indicated by a larger handle size

## Best Practices

1. **Binary options only**: Switches are for binary on/off selections, not opposing or multiple options
2. **Immediate effect**: Switches should take effect immediately without requiring save
3. **Clear labels**: Always pair switches with inline labels describing what happens when on
4. **Appropriate icons**: Use clear, unambiguous icons (checkmark/X) if including icons
5. **Stacked layouts**: Arrange switches vertically in stacked layouts for better usability
6. **Handle size feedback**: Larger handle indicates "on" state
7. **Don't replace buttons**: Switches are for toggles, not call-to-action buttons
8. **Use for standalone options**: Switches work best for standalone settings, not list selections
9. **Avoid ambiguous icons**: Don't use icons that don't clearly communicate on/off state
10. **No text in switch**: Don't add label text inside the switch handle

## Quick Reference

### Selection Control Comparison

| Control Type | Selection Pattern | Use For | Example |
|--------------|------------------|---------|---------|
| Switch | Binary on/off | Standalone settings | Dark mode, notifications |
| Checkbox | Multiple selections | Related options in a list | Multiple toppings, genre filters |
| Radio Button | Single selection | One option from a list | Choose one shipping method |

### Switch vs Checkbox vs Radio Button

| Aspect | Switch | Checkbox | Radio Button |
|--------|--------|----------|--------------|
| Selection | Binary on/off | Multiple | Single |
| Use for | Standalone settings | Related options in a list | One option from a list |
| Effect | Immediate | Can require save | Can require save |
| Best for | Settings, standalone toggles | Multiple selections | Single selection from list |

### When to Use Each Control

| Scenario | Control Type | Rationale |
|----------|--------------|-----------|
| Toggle a setting | Switch | Binary on/off, immediate effect |
| Select multiple options | Checkbox | Multiple selections needed |
| Select one option | Radio Button | Single selection required |
| Opposing options | Segmented Button | Mutually exclusive choices |
| Call to action | Button | Action, not toggle |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Track | Yes | Background track for handle movement |
| Handle | Yes | Control that moves to indicate state |
| Icon | No | Optional icon within handle |
| Label text | Yes | Inline label describing what switch controls |

## Common Patterns

### Settings Toggles

- **Pattern**: Switches in settings screens for enabling/disabling features
- **Use case**: Dark mode, notifications, privacy settings, feature flags
- **Implementation**: Stacked layout, immediate effect, clear labels

### Standalone Options

- **Pattern**: Individual switches for binary options
- **Use case**: Enable/disable features, turn services on/off
- **Implementation**: Single switch with inline label, immediate effect

### Permission Controls

- **Pattern**: Switches for app permissions and access controls
- **Use case**: Camera access, location services, data sharing
- **Implementation**: Clear labels describing permission, immediate application

### Feature Flags

- **Pattern**: Switches to enable/disable application features
- **Use case**: Experimental features, optional functionality
- **Implementation**: Immediate toggle, clear feature description
