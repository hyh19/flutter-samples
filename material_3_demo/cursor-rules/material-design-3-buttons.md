---
description: Material Design 3 buttons guidelines for implementing buttons according to Material Design 3 specifications. Covers button styles, anatomy, usage patterns, and adaptive design principles.
alwaysApply: false
---

# Material Design 3 Buttons

## When to Use

Apply these guidelines when implementing buttons in Material Design 3 applications. Use this rule when:

- Creating or modifying button components
- Choosing appropriate button styles for different contexts
- Implementing toggle button behavior
- Designing button layouts and groups
- Adapting buttons for different screen sizes

## Overview

Buttons communicate actions that people can take. They are typically placed throughout the UI in:

- Dialogs
- Modal windows
- Forms
- Cards
- Toolbars
- Button groups

Buttons are just one option for representing actions and shouldn't be overused. Too many buttons on a screen can disrupt visual hierarchy. Consider placing additional actions in navigation rails, chips, text links, or icon buttons.

## Button Styles

There are five button styles, in order of emphasis (highest to lowest):

1. **Elevated button** - Same as tonal button but with shadow
2. **Filled button** - Highest visual impact
3. **Filled tonal button** - Lower emphasis than filled
4. **Outlined button** - Medium emphasis
5. **Text button** - Lowest priority

Buttons have two behaviors:

- **Default button** - Standard action button
- **Toggle button** - Binary selection (unselected/selected states)

### Do

- Use visually-prominent filled buttons for the most important actions
- Use buttons for discrete actions
- Limit filled buttons to one primary action per page

### Don't

- Don't clutter your UI with too many buttons
- Don't use multiple filled buttons on the same screen
- Don't use buttons when navigation rails, chips, or icon buttons are more appropriate

## Usage Guidelines

### Button Placement

Buttons should be placed strategically to maintain visual hierarchy:

**Do:**

- Place primary action buttons in prominent locations
- Use button groups to organize related actions
- Emphasize primary actions through size, color, or shape in button groups

**Don't:**

- Don't place buttons haphazardly across the screen
- Don't use buttons for every possible action

### Button Width

Button container width should be dynamic and responsive:

**Do:**

- Set button width dynamically to fit label text
- Allow button width to be responsive and stretch horizontally when needed
- Ensure button width accommodates label text without truncation

**Don't:**

- Don't set fixed width smaller than label text
- Don't allow text to overflow the container
- Don't create very long, flat buttons with minimal content in large windows

## Toggle Buttons

Toggle buttons should be used for binary selections, such as "Save" or "Favorite".

### Toggle Behavior

- Toggle buttons change color, shape, and labels when pressed
- Use outlined icon when unselected, filled icon when selected
- If filled version doesn't exist, increase icon weight instead
- By default, toggle buttons change from round to square when selected

### Label Consistency

**Do:**

- Keep label character count similar length for both selected and unselected states
- Maintain consistent button dimensions across states

**Don't:**

- Don't change label length dramatically between states
- Don't use labels that significantly differ in character count (e.g., "Start" vs "Reset back to beginning")

## Anatomy

Buttons consist of three main parts:

1. **Label text** (required)
2. **Container** (required)
3. **Icon** (optional)

### Label Text

Label text is the most important element of a button. It describes the action that will occur.

**Rules:**

- Should be very brief, ideally 1–3 words
- Use sentence case (capitalize first word and proper nouns only)
- Examples: "Book with Flights" (correct), not "BOOK WITH FLIGHTS" (incorrect)
- Must always be fully visible on a single line
- Never truncate or wrap label text

**Do:**

- Use sentence case for button label text
- Keep labels concise (1–3 words)
- Ensure text remains on a single line

**Don't:**

- Don't wrap text to multiple lines
- Don't use all caps or title case
- Don't truncate label text

### Container

Button containers hold the label text and optional icon.

**Rules:**

- Text buttons have visible container only when hovered, focused, or pressed
- Round button types have containers with fully rounded corners
- Square buttons have containers with subtle rounding that changes based on button size
- Width dynamically adjusts to label text

**Do:**

- Allow button width to dynamically adjust to label text
- Use appropriate corner radius based on button type (round vs square)

**Don't:**

- Don't set fixed width smaller than label text
- Don't use inconsistent corner radius within the same button type

### Icon (Optional)

Icons visually communicate the button's action and help draw attention.

**Rules:**

- Place icon on the leading side of the button (left for LTR languages, right for RTL languages)
- Icon should appear before the label text
- Use icons that clearly communicate their meaning
- Use only one icon per button

**Do:**

- Place icon to the left of label in left-to-right languages
- Place icon to the right of label in right-to-right languages
- Use icons that clearly communicate their meaning
- Keep icon and label text grouped and centered horizontally

**Don't:**

- Don't vertically align icon and text in the center of a button
- Don't use two icons in the same button
- Don't ungroup icon and label text or anchor them to opposite sides

## Color Styles

### Elevated Style

The elevated button style is the same as the tonal button, but with a shadow.

**When to Use:**

- Only when absolutely necessary for visual separation
- When button requires separation from a visually prominent background
- Use sparingly to avoid overusing shadows

**Caution:**

- Higher elevation increases emphasis
- For high emphasis, consider filled style instead
- Buttons at higher elevations should be used sparingly

### Filled Style

The filled button style has the most visual impact after the FAB.

**When to Use:**

- Important, final actions that complete a flow
- Examples: "Save", "Join now", "Confirm"
- Use for the primary action on a page
- Can be responsive to layout grid

**Rules:**

- Should be used sparingly, ideally for only one action on a page
- Can use tertiary colors in some cases
- Helps emphasize main actions

**Do:**

- Use filled buttons for high-priority actions
- Limit to one filled button per screen when possible

**Don't:**

- Don't use multiple filled buttons on the same screen
- Don't use filled buttons for secondary actions

### Tonal Style

The tonal button style is useful where a lower-priority button requires slightly more emphasis than an outline would give.

**When to Use:**

- Lower-priority actions that need more emphasis than outlined buttons
- Examples: "Next" in an onboarding flow
- Uses secondary color mapping

**Rules:**

- Has less emphasis than filled buttons
- Provides more emphasis than outlined buttons

### Outlined Style

The outlined style is ideal for medium-emphasis buttons containing important actions that aren't the primary action.

**When to Use:**

- Medium-emphasis actions
- Secondary actions that pair with filled buttons
- Alternative actions in a flow

**Rules:**

- Display a stroke around the button container
- Have no fill by default
- Should be placed on simple backgrounds, not visually prominent backgrounds (images/videos)
- Can be used on backgrounds with color gradients

**Caution:**

- Outlined button style is very similar to chips - consider using filled or tonal button instead
- Use caution when placing on top of images - customize with contrasting container fill or use filled button instead

**Do:**

- Use outlined buttons for secondary actions
- Pair with filled buttons to indicate alternative actions
- Use on simple backgrounds or color gradients

**Don't:**

- Don't place on visually prominent backgrounds without customization
- Don't use when it's too similar to nearby chips

### Text Style

The text button style should be used for the lowest priority actions, especially when presenting multiple options.

**When to Use:**

- Lowest priority actions
- Multiple options in components like cards, dialogs, and snackbars
- When container visibility would distract from content

**Rules:**

- Container isn't visible until someone interacts with the button
- Should be placed on simple backgrounds, not visually prominent backgrounds
- Don't underline text buttons (use hyperlinked body text instead for links)
- Label text color must always be recognizable from non-button text

**Common Locations:**

- Cards - helps maintain emphasis on card content
- Dialogs - absence of container unifies action with dialog text
- Snackbars - minimal visual impact
- Align to trailing edge in dialogs (right for LTR, left for RTL)

**Do:**

- Use text buttons for low-priority actions
- Place in cards, dialogs, and snackbars
- Ensure label text color is distinguishable from regular text

**Don't:**

- Don't underline text buttons
- Don't place on visually prominent backgrounds
- Don't use when button needs high visibility

## Adaptive Design

### Resizing

When scaling layouts for large screen devices, buttons can adapt their visual presentation, size, alignment, and arrangement.

**Rules:**

- Choose best button position based on screen size
- Icon and label text stay centered and grouped as button width changes
- Buttons can be customized to change size and scaling behavior across window sizes
- To avoid very long buttons in large windows, constrain button width or place buttons beside other elements

**Do:**

- Keep icon and label text grouped and centered
- Adapt button position based on screen size
- Constrain button width in large windows to avoid overly long buttons

**Don't:**

- Don't ungroup icon and label text or anchor them to opposite sides
- Don't allow button to stretch in a way that creates long, flat buttons with very little content

### Presentation

The size and placement of buttons can change as parent containers (such as cards) adapt for larger screens.

**Rules:**

- Keep items, including buttons, in the same order between large and small screens
- This provides consistent experience for screen readers and keyboard navigation
- Buttons can move in layout, but elements should remain in the same order

**Examples:**

- Large screens: Filled buttons start-aligned beside content
- Compact screens: Filled buttons end-aligned below content

## Button Groups

A button group is a collection of buttons that relate to each other and can respond to one another.

**Rules:**

- Both buttons and icon buttons can be used inside a button group
- Primary and secondary actions within a button group should have different visual emphasis
- Buttons with primary actions should have higher visual emphasis through size, color, or shape

**Do:**

- Use different sizes in button groups to emphasize main action from secondary actions
- Maintain visual hierarchy within button groups

## Implementation Checklist

When implementing buttons, verify:

- [ ] Button style matches action priority (filled for primary, outlined/text for secondary)
- [ ] Label text is 1–3 words, sentence case, no truncation
- [ ] Icon (if used) is on leading side, single icon only
- [ ] Container width is dynamic, fits label text
- [ ] Toggle buttons maintain consistent label length
- [ ] Buttons adapt appropriately for different screen sizes
- [ ] Visual hierarchy is maintained (not too many buttons)
- [ ] Text buttons are not underlined
- [ ] Outlined buttons are not placed on visually prominent backgrounds without customization
