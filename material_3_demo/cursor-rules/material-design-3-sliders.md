---
description: Material Design 3 slider component guidelines. Use this rule when implementing sliders in Material Design 3 applications to ensure proper usage, anatomy, configurations, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Sliders

## When to Use

When implementing sliders in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, configurations, and behavior patterns. Sliders let users make selections from a range of values and are ideal for adjusting settings such as volume, brightness, or changing the intensity of image filters.

## Overview

Sliders are used to select values along a track. They're ideal for adjusting settings such as volume and brightness, or changing the intensity of image filters. Sliders can use icons or labels to represent a numeric or relative scale. Changes made with sliders must take effect immediately, so people can understand the effects of their selection as they're moving the slider.

## Usage Guidelines

### Purpose

Use sliders to allow users to select a value (or range) along a track. Sliders are ideal for adjusting settings such as volume and brightness, or changing the intensity of image filters.

**Key use cases**:

- Adjusting volume, brightness, or other continuous settings
- Changing the intensity of image filters or effects
- Selecting values from a numeric or relative scale
- Setting minimum and maximum values in a range

**Guidelines**:

- Use sliders when users need to select values from a continuous or discrete range
- Changes must take effect immediately for real-time feedback
- Sliders can use icons or labels to represent the scale
- Ideal for settings that benefit from visual adjustment

### Immediate Effect

Changes made with sliders must take effect immediately, so people can understand the effects of their selection as they're moving the slider.

**Guidelines**:

- Provide real-time feedback as the slider moves
- Update the interface immediately when values change
- Ensure users can see the effect of their selection in real time
- Avoid delays or loading states during slider interaction

**Do**: Changes take effect immediately as the slider moves

**Don't**: Don't require users to confirm or apply changes after moving the slider

### Slider Types

There are three different types of sliders: **standard**, **centered**, and **range**.

#### Standard Sliders

Standard sliders select one value from a range of values. Use this when the slider should start from zero or the beginning of a sequence.

**Use when**:

- Selecting a single value from a range
- The slider should start from zero or minimum value
- Adjusting settings like volume, brightness, or filter intensity

**Characteristics**:

- Single handle that selects one value
- Starts from zero or minimum value
- Can be horizontal or vertical orientation

**Guidelines**:

- Use standard sliders for single value selection
- Start from zero or the beginning of the sequence
- Support both horizontal and vertical orientations

#### Centered Sliders

Centered sliders select a value from a positive and negative value range. Use this when zero, or the default value, is in the middle of the range.

**Use when**:

- Selecting values that can be positive or negative
- Zero or default value is in the middle of the range
- Adjusting settings like balance, pan, or offset

**Characteristics**:

- Single handle that can move in both directions
- Zero or default value is at the center
- Visible middle stop indicator at zero

**Guidelines**:

- Use centered sliders when zero is the default or middle value
- Ensure the middle stop indicator is clearly visible
- Support both horizontal and vertical orientations

**Do**: Use centered sliders when zero is in the middle of the range

**Don't**: Don't use centered sliders when the range starts from zero

#### Range Sliders

Range sliders select two values on one slider to create a range. Use this when defining a minimum and maximum value.

**Use when**:

- Selecting both minimum and maximum values
- Defining a range of acceptable values
- Filtering or setting boundaries

**Characteristics**:

- Two handles for minimum and maximum values
- Active track is between the two handles
- Inactive track is outside the handles

**Guidelines**:

- Use range sliders when both min and max values are needed
- Avoid using range sliders vertically, as this can add too much cognitive load
- People are used to most sliders being horizontal

**Do**: Use horizontal range sliders for selecting min and max values

**Don't**: Don't use range sliders in vertical orientation due to additional cognitive load

## Anatomy

The slider consists of several components, some required and some optional.

### Components

The slider consists of the following elements:

1. **Track**: The full range of values (required)
2. **Handle**: The control that selects values (required)
3. **Value indicator**: Shows the current value (optional)
4. **Stop indicators**: Show predetermined values (optional)
5. **Inset icon**: Icon within the track (optional)

### Track

The track shows the full range of values that can be selected on the slider. It has two sections: active and inactive.

**Active track**:

- The active section of the track is from the minimum value to the handle
- For range sliders, the active track is between the two handles
- Indicates the selected portion of the range

**Inactive track**:

- The inactive section of the track is from the handle to the maximum value
- For range sliders, the inactive track is outside the two handles
- Indicates the unselected portion of the range

**Guidelines**:

- Both active and inactive tracks should always be the same size
- For left-to-right (LTR) languages, values increase from left to right
- For right-to-left (RTL) languages, this is reversed
- The track provides visual feedback for the selected range

### Handle

The handle can be moved along the track to choose a value. When sliders have two handles, the handles choose the minimum and maximum values in a range.

**Characteristics**:

- Moves along the track to select values
- Changes shape to indicate when it's pressed
- For range sliders, two handles select min and max values

**Guidelines**:

- Handle must be clearly visible and interactive
- Handle changes shape when pressed or dragged
- Ensure adequate touch target size for handles
- For range sliders, handles should be clearly distinguishable

**Do**: Handle changes shape when pressed or dragged

**Don't**: Don't use handles that are too small to interact with easily

### Value Indicator (Optional)

The value indicator displays the specific value that corresponds with the handle's placement.

**Characteristics**:

- Appears when interacting with the corresponding handle
- Shows the current numeric value
- For range sliders, only one value should be shown at a time

**Guidelines**:

- Value appears when interacting with the handle
- For range sliders, show value only on the active handle
- If the value is shown elsewhere (like a text input), the indicator is not required
- Ensure value is clearly readable

**Do**: Show value indicator when interacting with the handle

**Don't**: Don't show multiple value indicators for range sliders simultaneously

### Stop Indicators (Optional)

Stop indicators show which predetermined values can be chosen on the slider. The slider handle snaps to the closest stop.

**Characteristics**:

- Mark specific values that can be selected
- Handle snaps to the closest stop indicator
- All sliders have stops at the end of the inactive track for contrast

**Guidelines**:

- Use stop indicators for discrete sliders with predetermined values
- Avoid having too many stop indicators, as it can become visually crowded
- End stops ensure at least a 3:1 contrast with the background
- If the inactive track already has sufficient contrast, end stops can be removed

**Do**: Use stop indicators to show available discrete values

**Don't**: Don't use too many stop indicators that crowd the slider

### Inset Icon (Optional)

Standard sliders that are M, L, or XL can include an icon within the track. This icon should illustrate what the slider controls.

**Characteristics**:

- Icon appears within the track
- Only available for M, L, or XL size sliders
- Icon moves between active and inactive track based on handle position

**Guidelines**:

- Use inset icons only for M, L, or XL sliders (40dp, 56dp, 96dp)
- Avoid adding inset icons to XS or S sliders
- When there's not enough space on the active track, the icon moves to the inactive track
- Consider swapping which icon is displayed at zero (e.g., volume icon becoming mute icon)
- Don't use inset icons on centered or range sliders

**Do**: Use inset icons for M, L, or XL standard sliders to illustrate what they control

**Don't**: Don't use inset icons with sliders that have track thicknesses under 40dp (XS and S sizes)

**Don't**: Don't use inset icons on centered or range sliders

## Configurations

### Value Display

The value displays the specific value that corresponds with the handle's placement. A value appears when interacting with the corresponding handle.

**Built-in value indicator**:

- Appears when interacting with the handle
- For range sliders, only one value should be shown at a time
- Shows the current numeric value

**External text input**:

Instead of showing the built-in value label, a separate text input field can be added outside of the slider. If this is added, the slider and value in this text field should automatically update to match each other.

**Guidelines**:

- Value appears when interacting with the handle
- For range sliders, show value only on the active handle
- If using external text input, ensure it's tabbable after the slider
- Slider and text input should stay synchronized
- Make sure people can tab to the text field directly after the slider

**Do**: Use external text input for settings requiring exact values

**Don't**: Don't show multiple value indicators for range sliders at the same time

### Stop Indicators

Stop indicators show which predetermined values can be chosen on the slider. The slider handle snaps to the closest stop.

**Guidelines**:

- Use stop indicators for discrete sliders with predetermined values
- Show each available value clearly
- Avoid too many stop indicators that crowd the slider
- All sliders have stops at the end of the inactive track for contrast (unless contrast is already sufficient)
- Handle snaps to the closest stop indicator

**Do**: Use stop indicators to show available discrete values

**Don't**: Don't use too many stop indicators that make the slider visually crowded

### Icons and Text Outside Slider

Icons or text can be added outside the slider to indicate the range of values and make the slider range more accessible. This can be used instead of a stop indicator.

**Guidelines**:

- Place icons or text at the ends of the slider
- Use to indicate the range of values (e.g., plus/minus icons, min/max labels)
- Smallest value on the left, largest value on the right (for LTR)
- Helps make the slider range more accessible

**Do**: Use icons or text outside the slider to indicate value range

**Example**: Plus and minus icons on each end of the slider

### Orientation

Sliders can be oriented either horizontally or vertically, depending on what is best for your use case.

**Horizontal orientation**:

- Most common orientation
- Values increase from left to right (LTR) or right to left (RTL)
- Standard for most use cases

**Vertical orientation**:

- Useful for specific contexts (e.g., volume controls)
- Values increase from bottom to top
- Zero is typically at the bottom

**Guidelines**:

- Choose orientation based on your use case and available space
- Horizontal is the default and most familiar
- Vertical works well for specific contexts like volume controls
- Avoid vertical orientation for range sliders

**Do**: Use horizontal orientation for most sliders

**Don't**: Don't use vertical orientation for range sliders

### Size

Sliders come in different sizes: XS, S, M, L, and XL. Use larger sizes to increase the targets and provide a larger visual emphasis.

**Size specifications**:

- **XS**: 16dp track thickness
- **S**: 24dp track thickness
- **M**: 40dp track thickness
- **L**: 56dp track thickness
- **XL**: 96dp track thickness

**Guidelines**:

- Both active and inactive tracks should always be the same size
- Use larger sizes to increase touch targets and visual emphasis
- XL sliders should be reserved for hero moments, where the slider itself is the most important element on the page
- Consider the context and importance when choosing size

**Do**: Use XL sliders for hero moments where the slider is the focus

**Don't**: Don't use XL sliders for secondary or tertiary controls

## Behavior

### Select and Drag

Select a value by dragging the handle along the track.

**Standard slider**:

- The handle drags smoothly along the track
- Value increases or decreases continuously as the handle moves
- Provides real-time feedback

**Slider with stop indicators**:

- The handle snaps to the closest stop indicator while being dragged
- Moves in discrete steps rather than continuously
- Provides clear feedback at each stop

**Guidelines**:

- Allow smooth dragging for continuous sliders
- Snap to stops for discrete sliders with stop indicators
- Provide immediate visual feedback during dragging
- Ensure handle movement feels responsive

**Do**: Handle drags smoothly for continuous sliders, snaps to stops for discrete sliders

**Don't**: Don't make dragging feel laggy or unresponsive

### Select Jump

Select a value by selecting (clicking) part of the track. The handle moves to the selected location.

**Standard slider**:

- The handle moves smoothly to the selected location on the track
- Value updates to match the clicked position
- Provides quick way to jump to a value

**Slider with stop indicators**:

- The handle moves to the closest stop indicator
- Snaps to the nearest predetermined value
- Useful for quickly selecting specific values

**Guidelines**:

- Allow clicking anywhere on the track to jump to that value
- For discrete sliders, snap to the closest stop indicator
- Provide immediate feedback when track is clicked
- Ensure the jump feels natural and responsive

**Do**: Handle moves to the selected location when track is clicked

**Don't**: Don't require multiple clicks or complex gestures to jump to a value

### Keyboard Navigation

Select a value using the keyboard for accessible interaction.

**Keyboard controls**:

- **Tab**: Focus lands on the handle
- **Arrow keys**: Selected value increases or decreases by one value or stop indicator
- **Space + arrows**: Selected value increases or decreases by a larger interval or stop indicator

**Standard slider**:

- Arrow keys move the handle one value at a time
- Provides precise control for keyboard users
- Value updates incrementally

**Slider with stop indicators**:

- Arrow keys move the handle to the next stop indicator
- Jumps between predetermined values
- Provides efficient navigation between stops

**Guidelines**:

- Ensure keyboard navigation is fully supported
- Arrow keys should move in logical increments
- Space + arrows should provide larger jumps
- Provide clear focus indicators for keyboard users

**Do**: Support full keyboard navigation with Tab, arrows, and Space + arrows

**Don't**: Don't skip keyboard navigation support

## Best Practices

1. **Immediate effect**: Changes must take effect immediately as the slider moves
2. **Choose the right type**: Use standard for single values, centered for zero-based ranges, range for min/max
3. **Avoid vertical range sliders**: Range sliders should be horizontal to reduce cognitive load
4. **Appropriate sizing**: Use XL sliders only for hero moments, choose size based on importance
5. **Stop indicators**: Use for discrete values, but avoid too many that crowd the slider
6. **Inset icons**: Only use for M, L, or XL standard sliders, not for centered or range sliders
7. **Value display**: Show value when interacting, only one at a time for range sliders
8. **Keyboard support**: Ensure full keyboard navigation with Tab, arrows, and Space + arrows
9. **Track consistency**: Both active and inactive tracks should always be the same size
10. **External inputs**: If using external text input, ensure it's tabbable and stays synchronized

## Quick Reference

### Slider Types

| Type | Use When | Characteristics | Orientation |
|------|----------|-----------------|-------------|
| Standard | Single value from zero | One handle, starts from zero | Horizontal or vertical |
| Centered | Positive/negative range | One handle, zero in middle | Horizontal or vertical |
| Range | Min and max values | Two handles, defines range | Horizontal only |

### Size Specifications

| Size | Track Thickness | Use When |
|------|----------------|----------|
| XS | 16dp | Compact spaces, secondary controls |
| S | 24dp | Standard secondary controls |
| M | 40dp | Standard primary controls |
| L | 56dp | Important controls, more emphasis |
| XL | 96dp | Hero moments, primary focus |

### Anatomy Elements

| Element | Required | Description |
|---------|----------|-------------|
| Track | Yes | Full range of values (active and inactive sections) |
| Handle | Yes | Control that selects values |
| Value indicator | No | Shows current numeric value |
| Stop indicators | No | Show predetermined discrete values |
| Inset icon | No | Icon within track (M, L, XL only) |

### Interaction Methods

| Method | Action | Use Case |
|--------|--------|----------|
| Select and drag | Drag handle along track | Continuous adjustment |
| Select jump | Click track to jump to value | Quick value selection |
| Keyboard (Tab) | Focus on handle | Accessibility |
| Keyboard (arrows) | Move one value or stop | Precise adjustment |
| Keyboard (Space + arrows) | Move larger interval | Quick navigation |

### Configuration Guidelines

| Configuration | Guidelines |
|---------------|------------|
| Value display | Show when interacting, one at a time for range sliders |
| External text input | Must be tabbable, stay synchronized with slider |
| Stop indicators | Use for discrete values, avoid too many |
| Icons/text outside | Place at ends to indicate range |
| Orientation | Horizontal for most cases, avoid vertical for range |
| Inset icon | Only M, L, XL standard sliders, not centered/range |
| Size | Choose based on importance, XL for hero moments |

## Common Patterns

### Volume Control

- **Type**: Standard slider
- **Size**: M or L
- **Orientation**: Vertical or horizontal
- **Features**: Icons at ends (mute/volume), immediate effect
- **Use case**: Audio volume adjustment

### Brightness Control

- **Type**: Standard slider
- **Size**: M or L
- **Orientation**: Horizontal
- **Features**: Icons at ends (dim/bright), immediate effect
- **Use case**: Screen brightness adjustment

### Image Filter Intensity

- **Type**: Standard slider
- **Size**: M or L
- **Orientation**: Horizontal
- **Features**: Multiple sliders for different filters, immediate preview
- **Use case**: Photo editing applications

### Price Range Filter

- **Type**: Range slider
- **Size**: M or L
- **Orientation**: Horizontal
- **Features**: Two handles, value indicators, stop indicators optional
- **Use case**: E-commerce filtering

### Balance Control

- **Type**: Centered slider
- **Size**: M or L
- **Orientation**: Horizontal
- **Features**: Zero in middle, positive/negative values
- **Use case**: Audio balance adjustment

### Temperature Control

- **Type**: Standard slider
- **Size**: XL (hero moment)
- **Orientation**: Horizontal
- **Features**: Large size, primary focus, immediate effect
- **Use case**: Smart home temperature control
