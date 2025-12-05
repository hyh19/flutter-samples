---
description: Material Design 3 progress indicators component guidelines. Use this rule when implementing progress indicators in Material Design 3 applications to ensure proper usage, anatomy, placement, responsive behavior, and interaction patterns.
alwaysApply: false
---

# Material Design 3 Progress Indicators

## When to Use

When implementing progress indicators in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, responsive behavior, and interaction patterns. Progress indicators communicate the status of an ongoing process, such as loading an app, submitting a form, or saving updates.

## Overview

Progress indicators communicate the status of an ongoing process. They show progress that has been made so far and indicate that a process is still running. Progress indicators are best for long processes (over 5s) where progress can be tracked, distinguishing them from loading indicators which are for short, indeterminate processes (200ms to 5s).

There are two types of progress indicators: linear and circular. Linear indicators are best when placed on the edge of a container, while circular indicators are best when centered in an element.

**Key characteristics**:

- Used for long processes (over 5s)
- Can be determinate (known progress) or indeterminate (unknown progress)
- Two types: linear (edge placement) and circular (centered placement)
- Show progress of ongoing processes
- Can transition from indeterminate to determinate states

## Usage Guidelines

### Purpose

Use progress indicators to show the status of ongoing processes, such as loading an app, submitting a form, or saving updates.

**Key characteristics**:

- Used for long processes (over 5s) where progress can be tracked
- Show progress that has been made so far
- Can be determinate (known progress) or indeterminate (unknown progress)
- Provide visual feedback during longer wait times

### When to Use Progress Indicators

When multiple items are loading, use a single progress indicator to show progress for the group. Don't add progress indicators to every activity unless they're activated independently.

**Do**: Indicate overall progress of a group of items with a single progress indicator

**Don't**: Don't show the progress of each activity in a group individually

**Guidelines**:

- Use a single progress indicator at the top of a page to show progress of the whole group
- Use for long processes where progress can be tracked (over 5s)
- Use when multiple items are loading as a group
- Don't add one for every element unless they're activated independently

**Rationale**: A single progress indicator provides clearer feedback about overall progress and reduces visual clutter compared to multiple indicators.

### Wait Time Recommendations

Choose a loading or progress indicator that corresponds to the expected wait time and type of process. If the wait is very long, consider allowing people to navigate away from the page while the process finishes up.

**Wait time guidelines**:

| Expected Wait Time | Recommendation |
|-------------------|----------------|
| Instant (under 200ms) | No indicator |
| Short (between 200ms and 5s) | Loading indicator |
| Long (Over 5s) | Progress indicator |

**Guidelines**:

- **Instant (under 200ms)**: Display the content immediately without any indicator
- **Short (between 200ms and 5s)**: Use a loading indicator to show activity
- **Long (over 5s)**: Use a progress indicator to show specific progress

**Rationale**: Different wait times require different feedback mechanisms. Progress indicators are optimized for longer processes where progress can be tracked, while loading indicators are better for short, indeterminate processes.

### Progress Indicator Types

There are two types of progress indicators:

- **Linear**: Best when placed on the edge of a container
- **Circular**: Best when centered in an element

**Linear indicators**: Best when placed on the edge of a container. Animate from leading to trailing edge along the track. Work well for page-level or container-level progress.

**Circular indicators**: Best when centered in an element. Animate from the top of the track, clockwise by default. Work well for centered loading states and buttons.

**Guidelines**:

- A process should be represented by the same type of progress indicator throughout the product
- If refreshing uses a circular indicator in one place, it should use circular indicators everywhere
- Choose the type based on placement requirements

**Rationale**: Consistency in progress indicator types throughout the product creates a cohesive user experience and reduces confusion.

### Determinate vs Indeterminate

Progress indicators behave differently based on the time of progress being tracked:

- **Determinate**: Known progress and wait time
- **Indeterminate**: Unknown progress and wait time

**Determinate progress indicators**:

- Show known progress and wait time
- Fill from 0% to 100%
- Must accurately represent the progress of what it's measuring
- Provide specific progress information to users

**Indeterminate progress indicators**:

- Show unknown progress and wait time
- Move along a fixed track, growing and shrinking in size
- Used when progress cannot be measured or tracked
- Indicate that a process is happening without specific progress details

**Guidelines**:

- When using a determinate indicator, the indicator must accurately represent the progress of what it's measuring
- Use indeterminate indicators to show that a process is happening, but the wait time is unknown
- Start with indeterminate when progress is unknown, then transition to determinate when progress becomes available

**Rationale**: Determinate indicators provide more specific feedback when progress can be measured, while indeterminate indicators are appropriate when progress cannot be tracked.

### Transition from Indeterminate to Determinate

As more information about a process becomes available, a progress indicator should change from indeterminate to determinate.

**Do**: Transition from an indeterminate progress indicator to a determinate progress indicator when progress becomes available

**Guidelines**:

- Start with an indeterminate indicator when progress is unknown
- Transition to a determinate indicator when progress can be tracked
- Maintain the same indicator type (linear or circular) throughout the transition
- Smoothly animate between states

**Rationale**: This approach provides the most accurate feedback possible, starting with general activity indication and moving to specific progress when available.

## Anatomy

The progress indicator consists of three main elements:

1. **Active indicator**: Shows the progress that has been made
2. **Track**: The background path along which the active indicator moves
3. **Stop indicator** (linear determinate only): Marks the end of determinate progress

### Active Indicator

The active indicator shows the progress that has been made so far. In indeterminate processes, it grows and shrinks along the track repeatedly.

**Characteristics**:

- Shows progress that has been made
- Fills from 0% to 100% in determinate mode
- Grows and shrinks along track in indeterminate mode
- Appears as soon as progress begins
- Uses primary color

**Guidelines**:

- The active indicator appears as soon as progress begins
- At low percentages where space is limited, it should appear as a dot to help people understand that there's progress underway
- Linear indicators animate from the leading to the trailing edge along the track
- Circular indicators animate from the top of the track, clockwise by default

**Rationale**: The active indicator provides clear visual feedback about progress and helps users understand that a process is occurring.

### Active Indicator Shape Options

The active indicator has two shape options: flat and wavy. Use the shape that best fits the product's tone.

**Flat shape**:

- Standard rectangular shape
- Consistent height along the track
- More neutral and professional appearance
- Works well in most contexts

**Wavy shape**:

- Undulating waveform shape
- Can make longer processes feel less static
- More expressive and dynamic appearance
- Best used when a more expressive style is appropriate

**Guidelines**:

- Choose the shape based on product tone and context
- The wavy shape can make longer processes feel less static
- When using the wavy shape, the overall height of the component changes
- At very small sizes, the wavy shape may not be as visible

**Rationale**: Shape options allow designers to match the indicator style to the product's overall design language while maintaining functionality.

### Track

The track is the background path along which the active indicator moves. It provides visual context for the progress indicator.

**Characteristics**:

- Background path for the active indicator
- Provides visual contrast with the active indicator
- Continuous path for linear indicators
- Circular path for circular indicators

**Guidelines**:

- The track should provide sufficient contrast with the active indicator
- For circular indicators in buttons, remove the track to ensure a minimum 3:1 contrast ratio
- The track helps users understand the full scope of the progress

**Rationale**: The track provides visual context and helps users understand the relationship between current progress and total completion.

### Stop Indicator

The stop indicator is a 4dp circle that marks the end of a linear determinate progress indicator to meet Material's accessibility standards. It's not used for indeterminate or circular progress indicators.

**Characteristics**:

- 4dp circle
- Marks the end of determinate progress
- Used only for linear determinate indicators
- Required for accessibility compliance

**Guidelines**:

- The stop indicator is required if the track has a contrast below 3:1 with its container or the surface behind the container
- Only remove the end stop indicator if there's a visual contrast of at least 3:1 with surrounding surfaces
- Not used for indeterminate or circular progress indicators

**Do**: Use a stop indicator when placing the progress indicator inside a container with low contrast

**Don't**: Don't remove the stop indicator unless there's sufficient contrast (at least 3:1)

**Rationale**: The stop indicator ensures accessibility compliance by providing clear visual indication of the progress endpoint, especially in low-contrast situations.

## Placement

### Linear Indicator Placement

Place a linear progress indicator along the edge of a container that's loading. If the container changes shape, place it on the edge that animates. It can also be placed in the middle of a container.

**Placement guidelines**:

- Place along the edge of a container that's loading
- If the container changes shape, place it on the edge that animates
- Can be placed in the middle of a container
- Use a single progress indicator at the top of a page to show progress of the whole group

**At the top of a screen**:

- Shows that all of the page content is loading
- Provides clear indication of overall page progress
- Visible immediately when loading begins

**Attached to a card**:

- Shows that just the card content is loading
- Provides context-specific progress indication
- Can be placed on the expanding edge of a card

**Do**: Use a single progress indicator at the top of a page to show progress of the whole group

**Don't**: Don't add one for every element unless they're activated independently

**Rationale**: Appropriate placement ensures users understand what content is loading and provides clear progress feedback without visual clutter.

### Circular Indicator Placement

Circular progress indicators should be centered directly on the container or page that's loading, such as a button or card.

**Placement guidelines**:

- Center directly on the container or page that's loading
- Can be used for page-level loading
- Can be placed in empty space where new content will appear
- Avoid overlapping existing content

**For page loading**:

- Center the circular indicator on the page
- Use when loading the entire page content
- Provides clear visual focus

**For additional content**:

- Place in the empty space where new content will appear
- Don't overlap existing content
- However, if the content does not take long to load, consider using a loading indicator instead

**Do**: Center the circular indicator on the container or page that's loading

**Don't**: Don't overlap the circular indicator with existing content

**Rationale**: Centered placement provides clear visual focus and indicates that the entire element is loading, while placement in empty space helps users understand where new content will appear.

### Progress Indicators in Buttons

A circular indicator can be placed in a button to show that the button's action is currently in progress.

**Guidelines**:

- Use circular indicators for short, indeterminate activities under 5 seconds
- In very small buttons, use the flat shape since the wavy shape is not as visible at that size
- To ensure a minimum 3:1 contrast ratio, change the active indicator color to be the same color as the button's icon or label text, and remove the track
- Avoid applying progress indicators to every button in a list

**Do**: Use circular indicators for short, indeterminate activities under 5 seconds in buttons

**Don't**: Don't apply progress indicators to every button in a list

**Rationale**: Progress indicators in buttons provide context-specific feedback without taking additional space, while limiting their use prevents visual clutter.

## Responsive Layout

### Right-to-Left Languages

Linear progress indicators should be mirrored horizontally for products using right-to-left (RTL) languages. Circular progress indicators don't need to be mirrored.

**Guidelines**:

- Mirror linear progress indicators horizontally for RTL languages
- Circular progress indicators don't need to be mirrored
- Ensure proper visual flow in RTL layouts

**Rationale**: Mirroring linear indicators maintains natural reading flow and visual consistency in RTL languages.

### Large Screens

Circular progress indicators have flexible sizes. They can range from 24dp to 240dp, depending on the placement and the window size. Avoid exceeding the minimum and maximum sizes.

**Size specifications**:

- Minimum size: 24dp
- Maximum size: 240dp
- Flexible sizing based on context
- Reserve very large progress indicators for large and extra-large windows, such as desktop

**Guidelines**:

- Circular progress indicators can range from 24dp to 240dp
- Reserve very large progress indicators (96dp-240dp) for large and extra-large windows
- The waveform should scale with the size so the proportions look the same across sizes
- Adjust size based on placement and window size

**Rationale**: Flexible sizing allows progress indicators to adapt to different contexts while maintaining visual consistency and readability.

### Dynamic Width for Linear Indicators

Linear progress indicators dynamically adjust to fit the width of the window or element they're placed within, such as a card. They shouldn't be used in any elements smaller than 40dp.

**Guidelines**:

- Linear progress indicators dynamically adjust to fit the width of their container
- The linear progress indicator should always span the width of the UI element it's placed within
- The padding on each end should be 4dp minimum, but can be modified
- Don't use linear indicators in elements smaller than 40dp

**Rationale**: Dynamic width ensures progress indicators scale appropriately with their containers while maintaining proper spacing and visibility.

## Best Practices

1. **Use for long processes**: Use progress indicators for processes over 5s
2. **Single indicator for groups**: Use a single progress indicator to show progress for a group of items
3. **Consistent type**: Use the same type (linear or circular) throughout the product for similar processes
4. **Appropriate placement**: Place linear indicators on edges, circular indicators centered
5. **Transition states**: Transition from indeterminate to determinate when progress becomes available
6. **Accurate progress**: When using determinate indicators, accurately represent the progress being measured
7. **Stop indicator**: Use stop indicator for linear determinate indicators with low contrast
8. **Button usage**: Use circular indicators in buttons for short activities under 5 seconds
9. **Avoid clutter**: Don't add progress indicators to every activity in a group
10. **Shape selection**: Choose flat or wavy shape based on product tone
11. **Size appropriately**: Use sizes between 24dp and 240dp based on context
12. **RTL support**: Mirror linear indicators for RTL languages

## Quick Reference

### Wait Time Recommendations

| Expected Wait Time | Recommendation | Use When |
|-------------------|----------------|----------|
| Instant (under 200ms) | No indicator | Content appears immediately |
| Short (between 200ms and 5s) | Loading indicator | Indeterminate, short processes |
| Long (Over 5s) | Progress indicator | Processes with trackable progress |

### Progress Indicator Types

| Type | Best Placement | Use When |
|------|----------------|----------|
| Linear | Edge of container | Page-level or container-level progress |
| Circular | Centered in element | Centered loading states, buttons |

### Progress Indicator States

| State | Progress Known? | Appearance | Use When |
|-------|----------------|------------|----------|
| Determinate | Yes | Fills 0% to 100% | Progress can be tracked |
| Indeterminate | No | Grows and shrinks along track | Progress cannot be measured |

### Size Guidelines

| Context | Size Range | Guidelines |
|---------|-----------|------------|
| Circular (minimum) | 24dp | Small spaces, buttons |
| Circular (standard) | 24dp-96dp | Standard page loading |
| Circular (maximum) | 96dp-240dp | Large screens, desktop |
| Linear width | Dynamic | Fit container width (minimum 40dp) |

### Placement Guidelines

| Scenario | Indicator Type | Placement | Guidelines |
|----------|----------------|-----------|------------|
| Page loading | Linear | Top of page | Single indicator for whole group |
| Card loading | Linear | Edge of card | Shows card-specific progress |
| Page loading | Circular | Center of page | Full page loading |
| Additional content | Circular | Empty space | Where new content will appear |
| Button action | Circular | Within button | Short activities under 5s |

### Stop Indicator & Shape Options

| Aspect | Options | Guidelines |
|--------|---------|------------|
| Stop Indicator | Required if contrast < 3:1 | Only for linear determinate indicators |
| Shape | Flat or Wavy | Flat for most contexts; wavy for expressive style |

## Common Patterns

### Page-Level Loading

**Pattern**: Loading an entire page with a linear progress indicator at the top.

**Implementation**: Place linear indicator at top of page; use single indicator for whole group; transition from indeterminate to determinate; remove when loaded.

**Examples**: Loading an app, initial page load, form submission

### Container-Level Loading

**Pattern**: Loading content within a container with a linear progress indicator.

**Implementation**: Place linear indicator along container edge (or animating edge); show container-specific progress; remove when loaded.

**Examples**: Loading card content, loading a list section

### Centered Page Loading

**Pattern**: Loading an entire page with a centered circular progress indicator.

**Implementation**: Center circular indicator on page; size appropriately for screen; remove when loaded.

**Examples**: Loading a new screen, initial app load, data fetching

### Additional Content Loading

**Pattern**: Loading more items with a circular progress indicator in empty space.

**Implementation**: Place in empty space where new content will appear; don't overlap existing content; consider loading indicator if content loads quickly.

**Examples**: "Load more" in lists, infinite scroll, pagination

### Button Loading State

**Pattern**: Showing loading state within a button using a circular progress indicator.

**Implementation**: Place circular indicator within button; use flat shape for very small buttons; match button text/icon color and remove track for contrast; use for activities under 5 seconds.

**Examples**: Download button, form submission button
