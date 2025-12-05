---
description: Material Design 3 date pickers component guidelines. Use this rule when implementing date pickers in Material Design 3 applications to ensure proper usage, anatomy, picker types, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Date Pickers

## When to Use

When implementing date pickers in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, picker types, adaptive design, and behavior patterns. Use date pickers when someone needs to select a date or range of dates.

## Overview

Date pickers let people select a date or range of dates. They should be suitable for the context in which they appear. Date pickers can be embedded into dialogs on compact window sizes like mobile, or text field drop-downs on medium and expanded window sizes like tablet and desktop.

**Key characteristics**:

- Used for date selection in forms and interfaces
- Support single date and date range selection
- Provide multiple input methods (keyboard and calendar UI)
- Adapt to different window sizes
- Three main types: docked, modal, and modal date input

## Usage Guidelines

### Purpose

Use a date picker when someone needs to select a date or range of dates, such as booking flights, reserving hotels, or scheduling appointments.

**Common use cases**:

- Booking flights or hotels
- Scheduling appointments
- Selecting birth dates
- Choosing event dates
- Date range selection for reports

**Guidelines**:

- Date pickers provide clear visual calendar interface for date selection
- Support both keyboard input and calendar navigation
- Adapt presentation based on window size
- Provide appropriate picker type for the use case

## Date Picker Types

There are three types of date pickers:

1. **Docked date picker**: Displays a date input field by default, with a dropdown calendar appearing when the user taps on the input field
2. **Modal date picker**: Opens in a dialog, ideal for navigating dates in the near future or past
3. **Modal date input**: Allows manual entry of dates using keyboard input

**Guidelines**:

- Choose the type that works best with the app's context and window size
- Use docked pickers for medium and expanded window sizes
- Use modal pickers for compact window sizes
- Use modal date input for dates in the distant past or future

## Anatomy

### Docked Date Picker

The docked date picker consists of 7 elements:

1. **Text field**: Input field for date entry
2. **Menu button**: Opens calendar dropdown
3. **Icon button**: Calendar icon trigger
4. **Label text**: Field label
5. **Menu**: Calendar dropdown menu
6. **Text buttons**: Action buttons (OK, Cancel)
7. **Container**: Wrapper container

### Modal Date Picker

The modal date picker consists of 12 elements (calendar view):

1. **Headline**: Dialog title
2. **Supporting text**: Additional context
3. **Container**: Dialog container
4. **Icon button**: Close button
5. **Previous/next month buttons**: Navigation controls
6. **Day of week labels**: Column headers (S, M, T, W, T, F, S)
7. **Today's date**: Highlighted current date
8. **Unselected date**: Available dates
9. **Text buttons**: Action buttons
10. **Selected date**: Chosen date
11. **Menu button**: Year/month selector
12. **Divider**: Visual separator

The modal date picker year view consists of 9 elements:

1. **Headline**: Dialog title
2. **Supporting text**: Additional context
3. **Container**: Dialog container
4. **Icon button**: Close button
5. **Unselected year**: Available years
6. **Selected year**: Chosen year
7. **Text buttons**: Action buttons
8. **Divider**: Visual separator
9. **Menu button**: Navigation control

### Modal Date Input

The modal date input consists of 7 elements:

1. **Headline**: Dialog title
2. **Supporting text**: Additional context
3. **Container**: Dialog container
4. **Icon button**: Calendar/edit toggle
5. **Date input**: Text input fields for date entry
6. **Text buttons**: Action buttons (OK, Cancel)
7. **Divider**: Visual separator

### Full-Screen Date Picker

The full-screen date picker consists of 14 elements:

1. **Headline**: Screen title
2. **Supporting text**: Additional context
3. **Icon button**: Close button
4. **Container**: Main container
5. **Text button**: Navigation button
6. **Icon button**: Additional action
7. **Divider**: Visual separator
8. **Day of week labels**: Column headers
9. **Today's date**: Highlighted current date
10. **Selected date range**: Range highlight
11. **Unselected date**: Available dates
12. **Text buttons**: Action buttons
13. **Selected date range start date**: Range start indicator
14. **Month label**: Current month display

## Docked Date Picker

### Usage

Docked date pickers allow the selection of a specific date and year. The docked date picker displays a date input field by default, and a dropdown calendar appears when the user taps on the input field. Either form of date entry can be interacted with.

Docked date pickers are ideal for navigating dates in both the near future or past and the distant future or past, as they provide multiple ways to select dates.

**Use when**:

- Medium and expanded window sizes
- Multiple date selection methods are needed
- Both keyboard and calendar input are required
- Dates in distant past or future need to be selected

### Behavior

Dates can be added by using a keyboard or by navigating the calendar UI; both options are immediately available when the docked date picker is accessed.

Docked date pickers adjust size dynamically based on the selected month. The year selection menu replaces the calendar view when year selection is activated.

### Month Selection

Month selection can be navigated with the corresponding back and next arrows or by tapping the dropdown menu.

### Year Selection

Year selection can be navigated with the corresponding back and next arrows or by tapping the dropdown menu.

## Modal Date Picker

### Behavior

Modal date pickers navigate across dates in several ways:

- To navigate across months, swipe horizontally
- To navigate across years, scroll vertically
- To access the year picker, tap the year

Don't use a modal date picker to prompt for dates in the distant past or future, such as a date of birth. In these cases, use a modal input picker or a docked date picker instead.

### Date Range Selection

Date range selection provides a start and end date. Common use cases include:

- Booking a flight
- Reserving a hotel

Modal date pickers navigate across date ranges in several ways:

- To select a range of dates, tap the start and end dates on the calendar
- To navigate across months, scroll vertically

## Modal Date Input

### Usage

Modal date inputs allow the manual entry of dates using the numbers on a keyboard. People can input a date or a range of dates in a dialog.

**Use when**:

- Dates in the distant past or future need to be selected
- Calendar view is not practical
- Keyboard input is preferred
- Birth dates or historical dates are required

**Do**: For dates that don't require a calendar view, the modal date input can be the default view.

**Do**: Alternatively, a text field with appropriate hint text can prompt for dates, such as in a form.

### Behavior

You can swap between the modal date picker and modal date input using the edit or calendar icon.

## Adaptive Design

### Window Size Classes

**Compact window sizes**:

- On compact window sizes, such as mobile, a full-screen modal date picker is recommended to increase readability and touch target size
- It can cover the entire screen
- Use modal date pickers in dialogs

**Medium and expanded window sizes**:

- The docked date picker works best for medium and expanded window sizes
- It displays a date input field by default, and a dropdown calendar appears when a person taps on the input field
- A person can interact with either form of date entry
- Docked date pickers are ideal for navigating dates in both the near future or past, and in the distant future or past, as they provide multiple ways to select dates

**Do**: For medium and expanded window sizes, use docked date pickers with full calendar view.

**Don't**: Don't use modal date pickers on large screens when docked pickers are more appropriate.

## Selection

Selection is indicated through color, drawing visual attention. In date ranges, start and end dates are selected, while dates in-between appear connected with a subtle highlight.

**Guidelines**:

- Selected dates use distinct color and fill
- Today's date is highlighted differently from selected dates
- Date ranges show connection between start and end dates
- Visual indicators should be clear and accessible

## Appearing and Disappearing

Like other kinds of dialogs, modal date pickers use an enter and exit transition pattern to appear on the screen.

To exit a date picker, the input can either be confirmed (OK) or dismissed (Cancel). Interacting outside of the dialog will also dismiss the date picker. Unless one of these actions is taken, a date picker will continue to retain focus.

Mobile full-screen pickers also have an additional close affordance (x) icon button and Save confirmation.

Docked date pickers appear just below the input field.

**Guidelines**:

- Use smooth enter and exit transitions
- Provide clear confirmation and dismissal options
- Support interaction outside dialog for dismissal
- Mobile full-screen pickers include close button and Save action

## Responsive Layout

The sizing of the docked and modal date picker components don't scale responsively to different window sizes.

**Don't**: Don't scale the date picker responsively to a larger size. Date pickers should maintain their optimal size regardless of screen size.

## Best Practices

1. **Choose appropriate type**: Select docked, modal, or modal date input based on window size and use case
2. **Support multiple input methods**: Provide both keyboard and calendar navigation when possible
3. **Adapt to window sizes**: Use full-screen modals on compact sizes, docked pickers on larger sizes
4. **Handle date ranges**: Support date range selection for booking and reservation use cases
5. **Provide clear navigation**: Include month and year selection controls
6. **Use visual indicators**: Clearly show selected dates, today's date, and date ranges
7. **Support transitions**: Implement smooth enter and exit animations
8. **Maintain optimal size**: Don't scale date pickers responsively
9. **Handle distant dates**: Use modal date input for dates in distant past or future
10. **Provide clear actions**: Include OK, Cancel, and Save buttons as appropriate

## Quick Reference

### Date Picker Type Comparison

| Type | Visual Style | Use When | Window Size |
|------|--------------|----------|-------------|
| Docked | Input field with dropdown | Multiple input methods needed | Medium/Expanded |
| Modal | Dialog with calendar | Near future/past dates | Compact |
| Modal Date Input | Dialog with text inputs | Distant past/future dates | All sizes |

### Docked Date Picker Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Text field | Yes | Input field for date entry |
| Menu button | Yes | Opens calendar dropdown |
| Icon button | No | Calendar icon trigger |
| Label text | Yes | Field label |
| Menu | Yes | Calendar dropdown menu |
| Text buttons | Yes | Action buttons |
| Container | Yes | Wrapper container |

### Modal Date Picker Anatomy (Calendar View)

| Element | Required | Description |
|---------|----------|-------------|
| Headline | Yes | Dialog title |
| Supporting text | No | Additional context |
| Container | Yes | Dialog container |
| Icon button | Yes | Close button |
| Previous/next buttons | Yes | Month navigation |
| Day labels | Yes | Day of week headers |
| Today's date | Yes | Highlighted current date |
| Unselected date | Yes | Available dates |
| Selected date | Yes | Chosen date |
| Text buttons | Yes | Action buttons |
| Menu button | Yes | Year/month selector |
| Divider | No | Visual separator |

### Modal Date Input Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Headline | Yes | Dialog title |
| Supporting text | No | Additional context |
| Container | Yes | Dialog container |
| Icon button | Yes | Calendar/edit toggle |
| Date input | Yes | Text input fields |
| Text buttons | Yes | Action buttons |
| Divider | No | Visual separator |

### Navigation Methods

| Action | Method | Picker Type |
|--------|--------|-------------|
| Navigate months | Swipe horizontally | Modal |
| Navigate years | Scroll vertically | Modal |
| Access year picker | Tap year | Modal |
| Select month | Dropdown menu | Docked |
| Select year | Dropdown menu | Docked |
| Switch views | Edit/calendar icon | Modal date input |

### Window Size Guidelines

| Window Size | Recommended Picker | Presentation |
|-------------|-------------------|---------------|
| Compact | Modal date picker | Full-screen dialog |
| Medium/Expanded | Docked date picker | Input field with dropdown |

## Common Patterns

### Flight Booking

- **Type**: Modal date picker with date range
- **Components**: Start and end date selection
- **Use case**: Selecting departure and return dates
- **Guidelines**: Use date range selection, support month navigation

### Hotel Reservation

- **Type**: Modal date picker with date range
- **Components**: Check-in and check-out dates
- **Use case**: Booking hotel stays
- **Guidelines**: Show date range with visual connection

### Birth Date Selection

- **Type**: Modal date input or docked date picker
- **Components**: Text input fields or calendar
- **Use case**: Selecting dates in distant past
- **Guidelines**: Use modal date input as default for distant dates

### Event Scheduling

- **Type**: Docked date picker
- **Components**: Single date selection
- **Use case**: Choosing event dates
- **Guidelines**: Use on medium/expanded window sizes
