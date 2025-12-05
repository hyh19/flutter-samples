---
description: Material Design 3 button groups guidelines. Use this rule when implementing button groups in Material Design 3 applications to ensure proper grouping, interaction patterns, and adaptive behavior.
alwaysApply: false
---

# Material Design 3 Button Groups

## When to Use

When implementing button groups in Material Design 3 applications, follow these guidelines to choose between standard and connected button groups, and to ensure proper interaction patterns, adaptive behavior, and visual hierarchy.

## Overview

Button groups organize buttons and add interactions between them. There are two types of button groups: **standard** and **connected**. Standard button groups add interaction between adjacent buttons, while connected button groups help people select options, switch views, or sort elements on a page.

## Button Group Types

### Standard Button Groups

**Use when**: You need to show multiple key actions together with interactive feedback between adjacent buttons.

**Rationale**: Standard button groups add interaction between adjacent buttons so they respond to each other. When a button in a standard group is selected:

- The selected button changes shape and width
- A selected toggle button also changes color
- Adjacent buttons move and temporarily change width

**Example use cases**:

- Video call controls: Mute, Camera, Screen share
- Media player: Previous, Play, Next
- Calculator: Number buttons that respond to each other
- Navigation: Back, Pause, Next

**Guidelines**:

- Use for related actions that are all important
- Actions should be logically grouped
- Maintains visual cohesion while showing multiple options
- Mix and match different types of buttons, widths, and colors to emphasize what's important

### Connected Button Groups

**Use when**: You need to show multiple related options for changing the content visible on a page, selecting options, switching views, or sorting elements.

**Rationale**: Connected button groups help people select options, switch views, or sort elements on a page. They behave similarly to standard groups, except they don't affect adjacent buttons. Connected groups should replace the segmented button, which is deprecated.

**Example use cases**:

- View options: List, Grid, Map
- Transportation modes: Walk, Bike, Drive
- Time periods: Day, Week, Month
- File filters: My files, Shared, Computers
- Volume selection: Small, Medium, Large

**Guidelines**:

- Use when button content is related and buttons can be selected
- Use for single or multi-select patterns that use toggle buttons
- Avoid using a connected group when none of the buttons can be toggled
- Options should be related and of equal importance
- Creates a cohesive visual unit

## Usage Guidelines

### Mixing Button Properties

Mix and match different types of buttons, widths, and colors to emphasize what's important and to visually group related buttons.

**Default rules**:

- By default, all buttons in a standard group should be the same size (XS to XL) and shape (round or square)

**Size variations**:

- Only use multiple sizes in a group for hero moments
- Avoid mixing sizes frequently

**Shape variations**:

- Only use a different shape in a group when a button is selected, or to add meaning or contrast
- Reserve shape differences in button groups for key interactions

**Do**: Use the same shapes for buttons in a group, but change other properties like width and color.

**Caution**: Reserve shape differences in button groups for key interactions.

## Anatomy

### Standard Button Group Container

**Container behavior**:

- The standard button group container has padding between buttons so they can animate width and shape without disrupting the product layout
- The standard button group hugs the width of the buttons inside

**Implementation notes**:

- Container padding allows buttons to animate without affecting surrounding layout
- Container width adapts to button content

### Connected Button Group Container

**Container behavior**:

- The connected button group should span the width of the page or surface it's placed on, increasing the button widths inside
- In larger windows, consider adding a maximum width to the connected group to avoid it growing too wide

**Implementation notes**:

- Connected groups expand to fill available width
- Each button inside gets increased width proportionally
- Set maximum width constraints for very large windows

## Adaptive Design

### Resizing

**General principles**:

- Button groups should move through layouts together in a single line
- They shouldn't wrap to a second line
- Multiple button groups can be stacked to keep items close together
- However, button groups don't interact vertically

**Resizing types**:

#### Fixed Resizing

**Use when**: You need precise control over button appearance at each window size.

**Definition**: Manually define the button width (narrow to wide), size (XS to XL), or padding at each window size.

**Guidelines**:

- Set specific widths, sizes, and padding for compact, medium, large, and extra large windows
- If adjusting button width manually, avoid stretching icon buttons beyond the wide setting

#### Flexible Resizing

**Use when**: You want buttons to automatically adapt to available space.

**Definition**: Automatically increase or decrease the width of buttons and the button group. Button groups grow until all flexible buttons are at their largest width.

**Guidelines**:

- Buttons automatically adjust based on available space
- Use when you want responsive behavior without manual breakpoint configuration

### Window Size Considerations

**Compact windows**:

- Consider using smaller, narrower buttons so all buttons in the button group can fit
- Prioritize essential actions
- May need to use overflow menu for less critical actions

**Large and extra large windows**:

- Consider using larger, wider buttons to better fill in the available space
- Flexible buttons or button groups will automatically adjust width
- Maintain visual hierarchy across all window sizes

**Hierarchy preservation**:

- When scaling to larger window sizes, make sure that the visual hierarchy of each button is preserved using qualities like color and size
- The primary action should remain the largest, widest, or most visually prominent button at all window sizes

### Presentation

**Overflow menu**:

- Buttons at the trailing edge of the button group can be customized to collapse into an overflow menu at smaller window sizes
- Buttons become visible again at larger sizes
- Place the overflow menu at the trailing end of the group

**External buttons**:

- Buttons outside the group aren't affected by button group behavior
- Only buttons within the group container interact with each other

## Behavior

### Pressed State

**Standard button groups**:

- When a button is pressed, it changes width and shape
- Pressing a button also affects the width of adjacent buttons
- Adjacent buttons move and temporarily change width to accommodate the pressed button

**Connected button groups**:

- When a button is pressed, it changes width and shape
- Only the shape of the pressed button changes
- Adjacent buttons are not affected

**Implementation**:

- Animate width and shape changes smoothly
- Ensure adjacent buttons respond immediately to provide clear feedback

### Selected State

**Shape change**:

- A selected button should change shape from round to square, or square to round
- This provides clear visual feedback about the selected state

**Color change**:

- A selected toggle button also changes color
- Use color to reinforce the selected state

**Standard group behavior**:

- Selected buttons in standard groups affect adjacent buttons' width
- The shape change creates visual distinction while maintaining group cohesion

**Connected group behavior**:

- Selected buttons in connected groups only change their own appearance
- No impact on adjacent buttons

## Best Practices

1. **Choose the right type**: Use standard groups for interactive adjacent button feedback, connected groups for selection/option patterns
2. **Maintain consistency**: Keep button sizes and shapes consistent within a group unless there's a specific reason to vary
3. **Preserve hierarchy**: Use color, size, and width to maintain visual hierarchy across all window sizes
4. **Single line layout**: Keep button groups on a single line; don't wrap to multiple lines
5. **Use overflow menus**: Collapse trailing buttons into overflow menus on smaller screens
6. **Smooth animations**: Ensure width and shape changes animate smoothly for better user experience
7. **Toggle patterns**: Use connected groups for single or multi-select toggle patterns
8. **Avoid mixing**: Don't use connected groups when buttons can't be toggled
9. **Container constraints**: Set maximum width for connected groups on very large windows
10. **Visual grouping**: Mix colors and widths to visually group related buttons while maintaining hierarchy

## Quick Reference

### Button Group Selection Guide

| Type | Use For | Adjacent Interaction | Width Behavior |
|------|---------|---------------------|----------------|
| Standard | Multiple key actions together | Yes - buttons respond to each other | Hugs button width |
| Connected | Selection, view switching, sorting | No - only affects pressed button | Spans container width |

### When to Use Each Type

**Standard Button Groups**:

- Video call controls (Mute, Camera, Share)
- Media player controls (Previous, Play, Next)
- Calculator number pads
- Navigation controls
- Any group where adjacent button feedback enhances UX

**Connected Button Groups**:

- View toggles (List, Grid, Map)
- Filter options (My files, Shared, Computers)
- Time period selection (Day, Week, Month)
- Size/volume selection (Small, Medium, Large)
- Any single or multi-select pattern

### Resizing Strategy

| Window Size | Strategy | Considerations |
|-------------|----------|----------------|
| Compact | Smaller, narrower buttons | May need overflow menu |
| Medium | Standard sizing | Flexible or fixed resizing |
| Large | Larger, wider buttons | Maintain hierarchy |
| Extra Large | Maximum width constraints | Prevent over-stretching |

## Common Patterns

### Media Controls

- **Type**: Standard button group
- **Buttons**: Previous, Play/Pause, Next
- **Behavior**: Selected play button changes shape; adjacent buttons adjust width

### View Toggle

- **Type**: Connected button group
- **Buttons**: List, Grid, Map
- **Behavior**: Selected view changes shape; no adjacent button impact

### Filter Selection

- **Type**: Connected button group
- **Buttons**: My files, Shared, Computers
- **Behavior**: Multi-select pattern with toggle buttons

### Video Call Controls

- **Type**: Standard button group
- **Buttons**: Mute, Camera, Screen share
- **Behavior**: Toggle buttons change color and shape; adjacent buttons respond
