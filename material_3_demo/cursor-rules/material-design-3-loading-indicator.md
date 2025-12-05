---
description: Material Design 3 loading indicator component guidelines. Use this rule when implementing loading indicators in Material Design 3 applications to ensure proper usage, anatomy, placement, responsive behavior, and interaction patterns.
alwaysApply: false
---

# Material Design 3 Loading Indicator

## When to Use

When implementing loading indicators in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, placement, responsive behavior, and interaction patterns. Loading indicators show the progress for a short wait time.

## Overview

Loading indicators use animation to grab attention, mitigate perceived latency, and indicate that an activity is in progress. They should be used when progress isn't detectable, or when it's not necessary to indicate how long an activity will take. While similar in function to circular progress indicators, loading indicators are a better alternative for short processes between 200ms and 5s.

Loading indicators are best for indicating a short, indeterminate wait time. They appear as animated shapes that morph to capture attention while a background process is running.

## Usage Guidelines

### Purpose

Loading indicators are used to show that an activity is in progress when the duration is unknown or when progress detection isn't feasible. They help mitigate perceived latency and provide visual feedback during short wait times.

**Key characteristics**:

- Used for short, indeterminate processes (200ms to 5s)
- Animated shapes that morph to capture attention
- Better alternative to circular progress indicators for short processes
- Used when progress isn't detectable or when duration indication isn't necessary

### When to Use Loading Indicators

**Do**: Use a loading indicator when a background process is running and you need to indicate activity without showing specific progress.

**Rationale**: Loading indicators are designed for short, indeterminate processes where showing exact progress isn't feasible or necessary.

**Guidelines**:

- Use for short wait times between 200ms and 5s
- Use when progress isn't detectable
- Use when duration indication isn't necessary
- Use during background processes that take a few seconds

### Wait Time Recommendations

Choose a loading or progress indicator that corresponds to the expected wait time and type of process. If the wait is very long, consider allowing users to navigate away from the page while the process finishes up.

**Wait time guidelines**:

| Expected Wait Time | Recommendation |
|-------------------|----------------|
| Instant (under 200ms) | No indicator |
| Short (between 200ms and 5s) | Loading indicator |
| Long (Over 5s) | Progress indicator |

**Do**: Use loading indicators for short wait times (200ms-5s)

**Don't**: Don't use loading indicators for instant processes (under 200ms) or long processes (over 5s)

**Guidelines**:

- **Instant (under 200ms)**: Display the content immediately without any indicator
- **Short (between 200ms and 5s)**: Use a loading indicator to show activity
- **Long (over 5s)**: Use a progress indicator to show specific progress

**Rationale**: Different wait times require different feedback mechanisms. Loading indicators are optimized for short, indeterminate processes, while progress indicators are better for longer processes where progress can be tracked.

### Transition Guidelines

When a process can transition from indeterminate (unknown progress) to determinate (known remaining progress), transition between the corresponding progress indicators.

**Do**: Transition from an indeterminate progress indicator to a determinate progress indicator

**Don't**: Don't transition a loading indicator into a progress indicator

**Guidelines**:

- Use progress indicators (indeterminate) for processes that may become determinate
- Don't transition loading indicators to progress indicators
- Loading indicators are for processes that remain indeterminate throughout

**Rationale**: Loading indicators and progress indicators serve different purposes. Loading indicators are optimized for short, completely indeterminate processes, while progress indicators can transition from indeterminate to determinate states.

## Anatomy

The loading indicator consists of two main elements:

1. **Active indicator**: An animated shape morph sequence
2. **Container (optional)**: A circular container that provides contrast

### Active Indicator

The active indicator is a looping shape morph sequence composed of seven unique Material 3 shapes. It morphs shape to capture attention during the loading process.

**Characteristics**:

- Looping animation sequence
- Seven unique Material 3 shapes
- Morphs between shapes continuously
- Designed to grab attention
- Provides visual feedback during loading

**Guidelines**:

- The active indicator should continuously loop during loading
- Shape morphing creates visual interest and indicates activity
- Uses Material 3 shape library for consistency
- Animation should be smooth and consistent

**Rationale**: The morphing shape animation is more engaging than static spinners and helps mitigate perceived latency during short wait times.

### Container (Optional)

When the container is visible, the active indicator should change color from primary to on-primary-container. The container should be visible when the loading indicator is placed over other content. This helps it stand out better by giving it a stronger contrast. It's not needed when the loading indicator is placed directly on a surface.

**Characteristics**:

- Circular container shape
- Provides extra contrast from body content
- Changes indicator color when visible
- Optional element

**Guidelines**:

- Use container when indicator is placed over other content
- Container not needed when indicator is on a dedicated surface
- Container should be used with pull-to-refresh behavior
- Indicator color changes from primary to on-primary-container when container is visible

**Do**: Use the container when the loading indicator is placed over content

**Don't**: Don't use the container when the loading indicator is on a dedicated surface

**Rationale**: The container provides necessary contrast when the loading indicator appears over other content, making it more visible and accessible.

## Placement

### Centering on Page or Container

While loading a page or container, the loading indicator should be centered on the element.

**Do**: Center the loading indicator in the middle of the page or container

**Guidelines**:

- Center the indicator on the loading element
- Use consistent centering for all loading states
- Maintain visual balance within the container
- Ensure the indicator is clearly visible

**Rationale**: Centered placement provides clear visual focus and indicates that the entire element is loading.

### Empty Space Placement

When loading more items on a page with existing content, place the loading indicator in the empty space where the new content will appear. Avoid overlapping existing content.

**Do**: Center the loading indicator in the empty space where content will appear

**Don't**: Don't overlap the loading indicator with existing content

**Guidelines**:

- Place indicator where new content will appear
- Use empty space that will be filled by new content
- Avoid covering existing content
- Maintain clear visual separation

**Rationale**: Placing the indicator in the target location helps users understand what content is loading and where it will appear.

### Within Other Components

Loading indicators can be placed within other components, such as buttons, to indicate that the action is ongoing, such as validating a form or checking for updates.

**Use cases**:

- Within buttons that take a few seconds to take effect
- As icons in tabs to show progress without taking up much space
- Within form fields during validation
- In components that trigger background processes

**Guidelines**:

- Use loading indicators to show progress without taking up much space
- Replace or supplement component icons during loading states
- Provide clear feedback that an action is in progress
- Ensure the indicator is visible and accessible within the component

**Do**: Use loading indicators within components to show progress without excessive space usage

**Rationale**: Integrating loading indicators within components provides context-specific feedback without disrupting the layout or requiring additional screen space.

## Responsive Layout

### Default Size

Loading indicators default to 48dp, but the size is flexible. It should be between 24dp to 240dp, depending on the placement and the window size. Avoid exceeding the minimum and maximum sizes.

**Size specifications**:

- Default size: 48dp
- Minimum size: 24dp
- Maximum size: 240dp
- Flexible sizing based on context

**Guidelines**:

- Default to 48dp for standard use cases
- Adjust size based on placement and window size
- Respect minimum (24dp) and maximum (240dp) boundaries
- The ratio between the container and the active indicator stays the same when resizing

**Rationale**: Flexible sizing allows loading indicators to adapt to different contexts while maintaining visual consistency and readability.

### Size Range

Loading indicators can range in size from 24dp to 240dp. The ratio between the container and the active indicator stays the same when resizing the loading indicator.

**Do**: Scale the loading indicator appropriately for its context

**Don't**: Don't exceed the 24dp minimum or 240dp maximum sizes

**Guidelines**:

- Use smaller sizes (24dp-48dp) for compact spaces or inline use
- Use medium sizes (48dp-96dp) for standard page loading
- Reserve very large indicators (96dp-240dp) for large and extra-large windows, like desktop

**Rationale**: Appropriate sizing ensures the loading indicator is visible without overwhelming the interface or being too small to notice.

### Larger Windows

As the pane or window size grows, consider scaling the loading indicator as well, so it remains proportional in size to the empty space around it. The loading indicator shouldn't exceed 240dp.

**Guidelines**:

- Scale the loading indicator proportionally with window size
- The loading indicator's default size is ideal for mobile and other compact windows
- The loading indicator should scale up in larger windows
- Maintain proportional appearance to empty space
- Maximum size of 240dp should not be exceeded

**Do**: Scale the loading indicator for larger windows to maintain proportional appearance

**Rationale**: Scaling ensures the loading indicator remains appropriately sized relative to the content area, maintaining visual balance and prominence across different screen sizes.

## Behavior

### Pull-to-Refresh

The loading indicator is used in pull-to-refresh on Jetpack Compose only. Pull-to-refresh is an Android system feature that manually refreshes screen content with an action or gesture. It's used at the beginning of lists, grid lists, and card collections where the most recent content appears.

**Characteristics**:

- Android/Jetpack Compose specific feature
- Manual refresh gesture
- Used at the beginning of scrollable content
- Loading indicator appears during refresh

**Guidelines**:

- Use pull-to-refresh with dynamic content that can have frequent updates
- Best when people have a high chance of seeing new content after refreshing
- The loading indicator for pull-to-refresh can appear on top of the content or adjacent to it
- Container should be used with pull-to-refresh behavior

**Use cases**:

- Refreshing lists with new items
- Updating grid collections
- Reloading card collections
- Dynamic content that changes frequently

**Rationale**: Pull-to-refresh provides an intuitive way for users to manually refresh content, and the loading indicator provides clear feedback during the refresh process.

### Threshold Requirements

To ensure intentional usage of the pull-to-refresh gesture, the loading indicator must pass a threshold before the app will refresh.

**Guidelines**:

- The loading indicator must pass a threshold before refresh initiates
- Prevents accidental refresh triggers
- Provides visual feedback about refresh progress
- After passing the threshold, completing the gesture initiates a refresh
- Reversing the gesture past the threshold will cancel the refresh action

**Do**: Require threshold passage before initiating refresh

**Rationale**: The threshold requirement prevents accidental refreshes and ensures users intentionally trigger the refresh action.

### Visibility Duration

The loading indicator remains visible until the refresh activity completes and any new content is visible, or someone navigates away from the refreshing content.

**Do**: Keep the loading indicator in view until the activity is completed to provide status of the refresh activity

**Don't**: Don't scroll the loading indicator off-screen, as it hides the status of the refresh activity. It could imply that the refresh activity is associated with a specific component, such as a card, instead of the entire screen.

**Guidelines**:

- Keep indicator visible during entire refresh process
- Don't allow scrolling to hide the indicator
- Indicator should disappear when new content is visible
- Indicator should disappear if user navigates away

**Rationale**: Maintaining visibility provides clear feedback about the refresh status and prevents confusion about what content is being refreshed.

## Best Practices

1. **Use for short processes**: Use loading indicators for processes between 200ms and 5s
2. **Indeterminate only**: Use for processes where progress isn't detectable or duration isn't necessary to show
3. **Center placement**: Center the loading indicator on the element being loaded
4. **Empty space placement**: Place indicator in the space where new content will appear
5. **Flexible sizing**: Use sizes between 24dp and 240dp based on context
6. **Container for contrast**: Use container when indicator is over other content
7. **Scale proportionally**: Scale indicator for larger windows while maintaining proportions
8. **Within components**: Integrate loading indicators within buttons, tabs, etc., to save space
9. **Avoid transitions**: Don't transition loading indicators to progress indicators
10. **Maintain visibility**: Keep indicator visible until activity completes
11. **Threshold for pull-to-refresh**: Require threshold passage before initiating refresh
12. **No instant processes**: Don't use indicators for processes under 200ms

## Quick Reference

### Wait Time Recommendations

| Expected Wait Time | Recommendation | Use When |
|-------------------|----------------|----------|
| Instant (under 200ms) | No indicator | Content appears immediately |
| Short (between 200ms and 5s) | Loading indicator | Indeterminate, short processes |
| Long (Over 5s) | Progress indicator | Processes with trackable progress |

### Size Guidelines

| Context | Size Range | Default | Guidelines |
|---------|-----------|---------|------------|
| Inline/Compact | 24dp-48dp | 24dp | Small spaces, buttons, tabs |
| Standard | 48dp-96dp | 48dp | Page loading, containers |
| Large Windows | 96dp-240dp | 96dp+ | Desktop, large screens |

### Container Usage

| Placement | Container Needed? | Rationale |
|-----------|------------------|-----------|
| Over content | Yes | Provides contrast and visibility |
| On dedicated surface | No | Not needed for contrast |
| Pull-to-refresh | Yes | Required for pull-to-refresh behavior |

### Placement Guidelines

| Scenario | Placement | Guidelines |
|----------|-----------|------------|
| Loading page/container | Center of element | Clear visual focus |
| Loading additional content | Empty space where content will appear | Avoid overlapping existing content |
| Within components | Replace/supplement component icon | Save space, provide context |

### Component Comparison

| Component | Use For | Duration | Progress Trackable? |
|-----------|---------|----------|-------------------|
| Loading Indicator | Short, indeterminate | 200ms-5s | No |
| Progress Indicator | Long processes | Over 5s | Yes (can be indeterminate or determinate) |
| No Indicator | Instant processes | Under 200ms | N/A |

### Transition Guidelines

| From | To | Allowed? | Notes |
|------|-----|----------|-------|
| Indeterminate Progress Indicator | Determinate Progress Indicator | Yes | Same component type |
| Loading Indicator | Progress Indicator | No | Different component types |
| Loading Indicator | Content | Yes | Normal completion |

## Common Patterns

### Page Loading

**Pattern**: Loading an entire page or screen.

**Implementation**:

- Center the loading indicator in the middle of the page
- Use default size (48dp) for mobile, scale up for larger screens
- Remove indicator when content is fully loaded
- Use container if indicator appears over background content

**Example**: Loading a new screen, initial page load

### Container Loading

**Pattern**: Loading content within a specific container or section.

**Implementation**:

- Center the loading indicator within the container
- Size appropriately for the container size
- Remove indicator when container content is loaded
- Consider container background when deciding on indicator container

**Example**: Loading a card's content, loading a list section

### Additional Content Loading

**Pattern**: Loading more items in a list or grid with existing content visible.

**Implementation**:

- Place loading indicator in the empty space where new content will appear
- Avoid overlapping existing content
- Size appropriately for the space
- Remove indicator when new content appears

**Example**: "Load more" in lists, infinite scroll, pagination

### Component-Loaded Actions

**Pattern**: Showing loading state within a component (button, tab, etc.).

**Implementation**:

- Replace or supplement the component's icon with loading indicator
- Use smaller size (24dp-48dp) to fit within component
- Remove indicator when action completes
- Maintain component's interactive state appropriately

**Example**: Button loading state, tab loading indicator, form validation feedback

### Pull-to-Refresh

**Pattern**: Manual refresh gesture for scrollable content (Android/Jetpack Compose).

**Implementation**:

- Use loading indicator with container
- Require threshold passage before refresh
- Keep indicator visible until refresh completes
- Place at top of scrollable content
- Allow gesture reversal to cancel refresh

**Example**: Refreshing a list, updating a feed, reloading a grid
