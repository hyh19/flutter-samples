---
description: Material Design 3 split button component guidelines. Use this rule when implementing split buttons in Material Design 3 applications to ensure proper usage, anatomy, behavior, and menu placement.
alwaysApply: false
---

# Material Design 3 Split Buttons

## When to Use

When implementing split buttons in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, behavior, and menu placement. Split buttons are used to add a menu of actions alongside a main action, reducing visual complexity by hiding extra options.

## Overview

Split buttons open a menu to give people more options related to an action. They combine a primary action button (leading button) with a menu trigger (trailing button) that reveals additional related actions. Split buttons work well alone or alongside common buttons and icon buttons.

## Usage Guidelines

### Primary Use Case

**Use a split button for**: Key actions that have multiple related options, where the primary action is most common but users may need access to alternatives.

**Rationale**: Split buttons reduce visual complexity by hiding extra options in a menu while keeping the primary action immediately accessible. They use the primary color palette and are best used for key actions with multiple options.

**Example actions**:

- Send (with options: Send now, Schedule, Draft)
- Add (with options: Add file, Add folder, Add link)
- Create (with options: Create document, Create folder, Create template)
- Filter (with options: Filter by date, Filter by type, Clear filters)

**Guidelines**:

- Use when the primary action has related secondary options
- The main button performs the default action
- The dropdown provides alternative actions
- Works well alongside other buttons and button groups

### Size Selection

Split buttons have five recommended sizes. These sizes match the sizes offered on buttons and icon buttons.

#### Extra Small

**Use when**: You need a compact split button for dense layouts or when space is limited.

**Guidelines**:

- Smallest available size
- Use in dense interfaces
- Maintains readability and touch targets

#### Small (Default)

**Use when**: You need a split button for most standard use cases.

**Rationale**: The small size is the default and works well for most situations.

**Guidelines**:

- Default size for split buttons
- Recommended for most standard layouts
- Provides good balance between prominence and space usage

#### Medium

**Use when**: You need a split button with moderate emphasis.

**Guidelines**:

- Good for standard layouts
- Provides clear visual presence
- Works well in most contexts

#### Large

**Use when**: You need a split button with increased emphasis, especially in larger window sizes.

**Guidelines**:

- Use in large window sizes
- Provides more emphasis
- Helps draw attention to the action

#### Extra Large

**Use when**: You need maximum emphasis, especially for hero moments or prominent actions.

**Guidelines**:

- Use for hero moments
- Can add extra emphasis on small screens
- Maximum visual prominence

**Size scaling principle**: Scale up the split button in large window sizes, or to create more emphasis in smaller windows. Using large split buttons on small screens can add extra emphasis for hero moments.

### Working with Other Buttons

Split buttons can be used alongside other buttons and button groups. They can be of different sizes from other buttons on the page, especially since they take up more space.

**Do**: Use split buttons harmoniously with regular buttons and icon buttons

**Guidelines**:

- Split buttons work well next to common buttons and icon buttons
- The most prominent controls can be larger while secondary controls in a split button can be smaller
- Maintain visual hierarchy when mixing button types
- Split buttons on their own can grab attention effectively

**Example layouts**:

- Split button (primary action) + Icon buttons (secondary actions)
- Split button (large) + Regular buttons (smaller) for hierarchy
- Split button + Button groups for related actions

### Menu vs Other Components

The split button typically opens a menu, but can be customized to open other components like cards.

**Do**: Open a menu from a split button

**Rationale**: Menus are the standard and expected interaction pattern for split buttons. They provide a consistent user experience.

**Don't**: Avoid modifying the menu in unusual ways

**Guidelines**:

- Use standard menu components
- Avoid irregular menu shapes or unusual modifications
- Keep menu interactions consistent with Material Design patterns
- If customizing, ensure the interaction remains intuitive

## Anatomy

### Components

The split button consists of four main elements:

1. **Leading button**: The primary action button
2. **Icon**: An icon that matches the action
3. **Label text**: Text describing the action
4. **Trailing button**: The menu trigger button

### Leading Button

The leading button should be brief, just one or two words, with an icon that best matches the action.

**Guidelines**:

- Keep labels concise (1-2 words maximum)
- Use an icon that clearly represents the action
- Icon should match the label text semantically
- Maintain clear visual hierarchy

**Do**: Use brief, clear labels with matching icons

**Don't**: Avoid using very long labels

**Example**:

- Good: "Send" with send icon
- Good: "Add" with add icon
- Bad: "32 minutes away" (too long, not an action)

### Icon

The icon in the leading button should clearly represent the primary action.

**Guidelines**:

- Use filled icons for consistency
- Icon should be universally recognizable
- Match icon to the action being performed
- Maintain sufficient size for visibility

### Label Text

The label text should be concise and action-oriented.

**Guidelines**:

- Use 1-2 words maximum
- Be action-oriented (verbs work best)
- Keep text clear and scannable
- Ensure sufficient contrast for readability

### Trailing Button

The trailing button should always have the expand and collapse icon since it rotates when selected. Avoid modifying the icon.

**Guidelines**:

- Always use the standard expand/collapse icon (arrow_drop_down or similar)
- Icon rotates 180° when menu opens/closes
- Do not replace with other icons (like refresh, settings, etc.)
- Maintain consistent visual language

**Do**: Use the standard expand/collapse icon

**Don't**: Avoid changing the trailing icon to something else

**Rationale**: Users expect the trailing button to open a menu. Changing the icon breaks this expectation and reduces usability.

### Right-to-Left (RTL) Support

In right-to-left languages, the component layout is mirrored. The leading button appears on the right, and the trailing button appears on the left.

**Guidelines**:

- Automatically mirror the layout for RTL languages
- Leading button moves to the right side
- Trailing button moves to the left side
- Menu alignment should also respect RTL direction

## Behavior

### Motion Scheme

The split button uses the standard motion scheme (not the expressive motion scheme) when rotating the menu button.

**Guidelines**:

- Use standard motion for menu button rotation
- Maintain consistent timing and easing
- Follow Material Design motion principles
- Avoid expressive motion variations

### Menu Button Rotation

The menu button rotates inwards 180° when opened and closed.

**Animation details**:

- Rotation: 180° inwards
- Direction: Clockwise when opening, counter-clockwise when closing
- Timing: Follows standard motion scheme
- State layer: Applies 10% state layer when selected

**Guidelines**:

- Smooth rotation animation
- Icon should clearly indicate open/closed state
- Rotation should feel responsive and immediate
- Maintain visual feedback during interaction

### Menu Placement

When using the split button with a menu, align the menu with the trailing button when possible.

#### Preferred Alignment

**Do**: Align the menu with the trailing button

**Guidelines**:

- Align the leading edge of the menu with the leading edge of the menu button
- This creates a clear visual connection
- Provides the most intuitive placement
- Works best when there's sufficient space

#### Alternative Alignments

If there's not enough room, align the menu to one of the sides of the button.

**Alignment options**:

1. **Top aligned to trailing button**: Menu appears above, aligned with trailing button
2. **Bottom aligned to trailing button**: Menu appears below, aligned with trailing button
3. **Top right-aligned**: Menu appears above, right edge aligned
4. **Top left-aligned**: Menu appears above, left edge aligned
5. **Bottom right-aligned**: Menu appears below, right edge aligned
6. **Bottom left-aligned**: Menu appears below, left edge aligned

**Guidelines**:

- Always try to align menu with one of the edges of the button
- Consider window size, scroll position, and available space
- Ensure menu doesn't go off-screen
- Maintain clear visual connection between button and menu
- Menu should be 4dp from the split button

#### Distance from Button

The menu should be 4dp from the split button.

**Guidelines**:

- Maintain 4dp spacing between button and menu
- This spacing applies to all alignment options
- Ensures clear visual separation
- Prevents accidental clicks between button and menu

## Best Practices

1. **Brief labels**: Keep leading button labels to 1-2 words maximum
2. **Matching icons**: Use icons that clearly match the action
3. **Standard trailing icon**: Always use expand/collapse icon for trailing button
4. **Menu alignment**: Align menu with trailing button when possible
5. **4dp spacing**: Maintain 4dp distance between button and menu
6. **Size selection**: Choose size based on emphasis needs and window size
7. **Standard motion**: Use standard motion scheme for menu rotation
8. **RTL support**: Ensure proper mirroring for right-to-left languages
9. **Consistent menus**: Use standard menu components, avoid unusual modifications
10. **Visual hierarchy**: Can use different sizes from other buttons when appropriate
11. **Harmonious placement**: Works well alongside other buttons and button groups

## Quick Reference

### Size Guide

| Size | Use For | Window Sizes | Emphasis |
|------|---------|--------------|----------|
| Extra Small | Dense layouts, limited space | All | Low |
| Small (Default) | Most standard use cases | All | Standard |
| Medium | Moderate emphasis | All | Medium |
| Large | Increased emphasis | Large windows | High |
| Extra Large | Hero moments, maximum emphasis | All (especially small screens) | Maximum |

### Menu Alignment Options

| Alignment | Use When | Visual Connection |
|-----------|----------|-------------------|
| Leading edge aligned | Preferred, sufficient space | Strong |
| Top aligned to trailing | Space above available | Strong |
| Bottom aligned to trailing | Space below available | Strong |
| Top right-aligned | Limited space, right side preferred | Moderate |
| Top left-aligned | Limited space, left side preferred | Moderate |
| Bottom right-aligned | Limited space, right side preferred | Moderate |
| Bottom left-aligned | Limited space, left side preferred | Moderate |

### Component Elements

| Element | Requirements | Guidelines |
|---------|--------------|------------|
| Leading button | 1-2 words, matching icon | Brief, action-oriented |
| Icon | Filled, recognizable | Matches action |
| Label text | Concise, clear | 1-2 words maximum |
| Trailing button | Expand/collapse icon | Standard icon, rotates 180° |

### Behavior Specifications

| Aspect | Specification | Notes |
|--------|---------------|-------|
| Motion scheme | Standard (not expressive) | Consistent with Material Design |
| Rotation | 180° inwards | Clockwise open, counter-clockwise close |
| Menu distance | 4dp from button | All alignment options |
| State layer | 10% when selected | Visual feedback |

## Common Patterns

### Email Composition

- **Split button**: "Send" with options (Send now, Schedule, Draft)
- **Size**: Medium or Large
- **Placement**: Bottom action bar or toolbar
- **Menu options**: Send now, Schedule send, Save as draft

### File Management

- **Split button**: "Add" with options (Add file, Add folder, Add link)
- **Size**: Medium
- **Placement**: Toolbar or action area
- **Menu options**: Add file, Add folder, Add link, Import

### Content Creation

- **Split button**: "Create" with options (Create document, Create folder, Create template)
- **Size**: Large (for emphasis)
- **Placement**: Primary action area
- **Menu options**: Various creation types

### Filtering

- **Split button**: "Filter" with options (Filter by date, Filter by type, Clear filters)
- **Size**: Small or Medium
- **Placement**: Toolbar or filter area
- **Menu options**: Various filter criteria
