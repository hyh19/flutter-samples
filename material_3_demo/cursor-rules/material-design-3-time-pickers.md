---
description: Material Design 3 time pickers component guidelines. Use this rule when implementing time pickers in Material Design 3 applications to ensure proper usage, anatomy, picker types, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Time Pickers

## When to Use

When implementing time pickers in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, picker types, adaptive design, and behavior patterns. Use time pickers when someone needs to enter a specific time value, such as setting alarms or scheduling meetings.

## Overview

Time pickers allow people to enter a specific time value. They're displayed in dialogs and can be used to select hours, minutes, or periods of time. Time pickers provide two primary input methods: dial selector (watch face interface) and keyboard input.

**Key characteristics**:

- Used for time selection in forms and interfaces
- Support both 12-hour and 24-hour time formats
- Provide multiple input methods (dial selector and keyboard input)
- Adapt to different device orientations and viewport constraints
- Two main types: dial selector and time input picker

## Usage Guidelines

### Purpose

Use a time picker when someone needs to enter a specific time value, such as setting alarms or scheduling meetings.

**Common use cases**:

- Setting an alarm
- Scheduling a meeting
- Selecting appointment times
- Setting reminder times
- Time-based event scheduling

**Guidelines**:

- Time pickers provide clear visual interface for time selection
- Support both dial and keyboard input methods
- Adapt presentation based on device orientation and viewport size
- Not ideal for nuanced or granular time selection, such as milliseconds for a stopwatch application

**Do**: Use hour selection in a mobile calendar picker for time-based scheduling.

## Time Picker Types

There are two primary types of time pickers:

1. **Dial selector**: Displays a round watch face interface for selecting hours and minutes by tapping or dragging
2. **Time input picker**: Allows people to specify a time using keyboard numbers

**Guidelines**:

- Choose the type that works best with the app's context and viewport constraints
- Dial selectors provide visual, intuitive time selection
- Input pickers are better for constrained viewports or when keyboard input is preferred
- Both types should be accessible from each other via toggle button

### Time Input Picker

Time input pickers allow people to specify a time using keyboard numbers. This input option should be accessible from any other mobile time picker interface by tapping the keyboard icon.

**Use when**:

- Viewport is constrained vertically
- Keyboard input is preferred
- Faster direct entry is needed
- Dial selector doesn't fit on screen

### 24-Hour Time Selection

The dial view can be changed to reflect time selection across 24 hours. This option is set outside of the time picker component, typically through system settings.

**Guidelines**:

- Support both 12-hour and 24-hour formats
- For 12-hour dials, all numbers appear in the outer ring
- For 24-hour dials, even numbers appear in an inner ring, and odd numbers appear in an outer ring
- AM/PM selector appears for 12-hour clock, but not for 24-hour clock

## Anatomy

### Dial Time Picker

The dial time picker consists of 17 elements:

1. **Label (headline)**: Dialog title
2. **Time selector separator**: Visual separator between time components
3. **Input field**: Text input for hours and minutes
4. **Input text**: Displayed time value
5. **Period selector (selected)**: Active AM/PM selector
6. **Period selector text (selected)**: Selected period text
7. **Container**: Dialog container
8. **Period selector outline**: Border around period selector
9. **Period selector text**: Unselected period text
10. **Dial selector track**: Circular track for dial selection
11. **Dial label (selected)**: Highlighted time value on dial
12. **Text buttons**: Action buttons (OK, Cancel)
13. **Icon button**: Toggle between dial and input pickers
14. **Dial label (unselected)**: Available time values on dial
15. **Clock dial**: Round watch face interface
16. **Input text (selected)**: Highlighted input field
17. **Input field (selected)**: Active input field with highlight

### Time Input Picker

The time input picker consists of 13 elements:

1. **Label (headline)**: Dialog title
2. **Time selector separator**: Visual separator between time components
3. **Input field**: Text input for hours and minutes
4. **Input text**: Displayed time value
5. **Period selector (selected)**: Active AM/PM selector
6. **Period selector text (selected)**: Selected period text
7. **Container**: Dialog container
8. **Period selector outline**: Border around period selector
9. **Period selector text (unselected)**: Unselected period text
10. **Text buttons**: Action buttons (OK, Cancel)
11. **Icon button**: Toggle between dial and input pickers
12. **Input text (selected)**: Highlighted input field
13. **Input field (selected)**: Active input field with highlight

### Container

Like dialogs, the container should appear above other screen elements. To focus attention, surfaces behind the container have a temporary scrim overlay to make them less prominent.

**Guidelines**:

- Container includes all time picker elements
- Appears above other screen elements
- Uses scrim overlay for focus
- Modal window presentation

### Input Selector

The input selector is a unique type of text field input. It differs from typical text field inputs in that it has:

- An added highlight to call attention to the selected field
- A larger shape, size, and font
- A label below the field

Hours and minutes should have separate inputs. For people using a 12-hour clock, an AM/PM selector appears to the right of minutes. For people using a 24-hour clock, the AM/PM selector shouldn't appear.

**Guidelines**:

- Separate inputs for hours and minutes
- Highlighted selected field for visual focus
- Larger size and font for better visibility
- Label below the field for context
- AM/PM selector for 12-hour format only

### Dial Selector

Dial selectors always mimic a round watch face. Hours and minutes can be selected by tapping a number or dragging the dial selector track.

When representing a 12-hour dial, all numbers appear in the outer ring. When representing a 24-hour dial, even numbers appear in an inner ring, and odd numbers appear in an outer ring.

**Guidelines**:

- Round watch face interface
- Tap or drag to select time
- 12-hour dial: all numbers in outer ring
- 24-hour dial: even numbers in inner ring, odd numbers in outer ring
- Visual feedback for selected time

### Text & Icon Buttons

Icon buttons are used to switch between the input selector, represented by a keyboard, and the dial selector, represented by a clock.

Text buttons are used to exit the dialog (Cancel) and save the selector input (OK).

**Guidelines**:

- Icon button toggles between dial and input pickers
- Keyboard icon represents input picker
- Clock icon represents dial picker
- Cancel button dismisses without saving
- OK button confirms and saves selection

### Landscape Orientation

The clock dial interface adapts to a device's orientation. In landscape mode, the stacked input and selection options are positioned side-by-side.

**Guidelines**:

- Adapts to device orientation
- Landscape: side-by-side layout
- Portrait: stacked layout
- Maintains usability in both orientations

## Placement

Time pickers shouldn't be obscured by other elements.

Time pickers should change orientation or type to ensure they aren't cropped by the edge of the screen. Time pickers are modal windows above a scrim. This puts the time pickers at the forefront of a person's view, calling attention to make a selection of time.

**Guidelines**:

- Ensure time picker is always fully visible
- Change orientation or type to fit screen size
- Modal window presentation above scrim
- Don't allow time picker to be cropped by screen edges

**Do**: The time picker should change to fit the size of the screen so the time picker is always fully visible.

## Adaptive Design

Time pickers can swap between orientation or type depending on device orientation and viewport constraints.

For example, the time picker can change to landscape orientation on larger breakpoints or when viewport height is limited, to avoid scrolling the dial presentation.

Time pickers can fallback to the input time picker when there isn't enough vertical real estate to present the landscape orientation without scrolling.

### Window Size Classes

**Compact window sizes**:

- On compact window sizes, such as mobile, time pickers adapt to available space
- Can switch to input picker when viewport is constrained
- Landscape orientation may be used to fit content

**Medium and expanded window sizes**:

- Dial selector works well on larger screens
- More space for visual dial interface
- Can maintain portrait or landscape orientation

**Do**: For medium and expanded window sizes, use dial selectors when space allows.

**Don't**: Don't apply density to the time picker dial when the viewport is constrained. Instead, use an input picker.

### Density

Don't apply density to the time picker dial when the viewport is constrained. Instead, use an input picker.

**Guidelines**:

- Don't compress dial selector to fit constrained viewports
- Use input picker as fallback when vertical space is limited
- Maintain optimal touch targets and readability
- Prioritize usability over visual consistency

**Don't**: Don't apply density to the time picker dial when the viewport is constrained. Instead, use an input picker.

## Behavior

There are two primary methods for selecting time with the mobile time picker. People can:

1. Type in a specific value in the hour and minute fields
2. Select the hour or minute field from the text input and adjust the clock dial to simultaneously change the corresponding time field above

**Guidelines**:

- Both input methods work simultaneously
- Dial selector adjusts to match manual input
- Manual input updates dial selector position
- Seamless integration between input methods

### Appearing & Disappearing

Like other kinds of dialogs, time pickers use an enter and exit transition pattern to appear on the screen.

To exit a time picker, the input can either be confirmed (OK) or dismissed (Cancel). Interacting outside of the dialog will also dismiss the time picker. Unless one of these actions is taken, a time picker will continue to retain focus.

**Guidelines**:

- Use smooth enter and exit transitions
- Provide clear confirmation and dismissal options
- Support interaction outside dialog for dismissal
- OK confirms the entry and closes the dialog
- Cancel dismisses without saving

### Toggle Between Dial & Input

Tapping the keyboard icon on a mobile time picker switches the view to the input picker. Tapping the clock icon switches back to the dial picker.

**Guidelines**:

- Icon button toggles between picker types
- Keyboard icon switches to input picker
- Clock icon switches to dial picker
- Smooth transition between views
- Maintains current time selection during toggle

### Scrolling

Time pickers should avoid scrolling, and swap component orientation or type based on device orientation or viewport size.

Time pickers don't scroll with elements outside of the modal window, such as the background.

**Guidelines**:

- Avoid scrolling within time picker
- Adapt orientation or type instead of scrolling
- Don't scroll with background content
- Ensure all controls are accessible without scrolling

**Do**: Time pickers should change orientation or type to fit the viewport without requiring scrolling.

## Best Practices

1. **Choose appropriate type**: Select dial selector or input picker based on viewport constraints and user preference
2. **Support both input methods**: Provide both dial and keyboard input when possible
3. **Adapt to viewport**: Use input picker when viewport is constrained, dial selector when space allows
4. **Handle orientation changes**: Support both portrait and landscape orientations
5. **Avoid scrolling**: Adapt component type or orientation instead of allowing scrolling
6. **Support time formats**: Handle both 12-hour and 24-hour formats based on system settings
7. **Provide clear actions**: Include OK and Cancel buttons for confirmation and dismissal
8. **Use smooth transitions**: Implement enter and exit animations
9. **Maintain selection**: Keep time selection when toggling between picker types
10. **Ensure visibility**: Never allow time picker to be cropped by screen edges

## Quick Reference

### Time Picker Type Comparison

| Type | Visual Style | Use When | Input Method |
|------|--------------|----------|--------------|
| Dial selector | Round watch face | Space allows, visual selection preferred | Tap, drag, or keyboard |
| Time input picker | Text input fields | Constrained viewport, keyboard preferred | Keyboard only |

### Dial Time Picker Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Label (headline) | Yes | Dialog title |
| Container | Yes | Dialog container with scrim |
| Input field | Yes | Text input for hours/minutes |
| Input text | Yes | Displayed time value |
| Dial selector | Yes | Round watch face interface |
| Dial label (selected) | Yes | Highlighted time on dial |
| Dial label (unselected) | Yes | Available time values |
| Dial selector track | Yes | Circular selection track |
| Period selector | Yes (12-hour) | AM/PM selector |
| Period selector text | Yes (12-hour) | AM/PM text |
| Text buttons | Yes | OK and Cancel buttons |
| Icon button | Yes | Toggle between picker types |
| Time selector separator | Yes | Visual separator |

### Time Input Picker Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Label (headline) | Yes | Dialog title |
| Container | Yes | Dialog container with scrim |
| Input field | Yes | Text input for hours/minutes |
| Input text | Yes | Displayed time value |
| Period selector | Yes (12-hour) | AM/PM selector |
| Period selector text | Yes (12-hour) | AM/PM text |
| Text buttons | Yes | OK and Cancel buttons |
| Icon button | Yes | Toggle between picker types |
| Time selector separator | Yes | Visual separator |

### Selection Methods

| Method | Description | Picker Type |
|--------|-------------|-------------|
| Keyboard input | Type time directly | Both |
| Dial tap | Tap number on dial | Dial selector |
| Dial drag | Drag selector track | Dial selector |
| Field selection | Select input field | Both |

### Orientation Guidelines

| Orientation | Layout | Use When |
|-------------|--------|----------|
| Portrait | Stacked | Standard mobile view |
| Landscape | Side-by-side | Limited height, wider screen |

### Adaptive Design Guidelines

| Viewport Constraint | Solution | Guidelines |
|---------------------|----------|------------|
| Vertical space limited | Use input picker | Don't apply density to dial |
| Horizontal space limited | Landscape orientation | Side-by-side layout |
| Very constrained | Input picker fallback | Prioritize usability |

## Common Patterns

### Alarm Setting

- **Type**: Dial selector or input picker
- **Components**: Hour, minute, and period selection
- **Use case**: Setting alarm times
- **Guidelines**: Use dial selector when space allows, input picker for constrained viewports

### Meeting Scheduling

- **Type**: Dial selector
- **Components**: Time selection with hour and minute
- **Use case**: Scheduling meetings and appointments
- **Guidelines**: Support both 12-hour and 24-hour formats based on system settings

### Reminder Time

- **Type**: Input picker or dial selector
- **Components**: Time selection
- **Use case**: Setting reminder times
- **Guidelines**: Choose based on viewport constraints and user preference

### Time-Based Events

- **Type**: Dial selector
- **Components**: Full time picker with period selector
- **Use case**: Event scheduling and time-based actions
- **Guidelines**: Use dial selector for visual selection, adapt to orientation
