---
description: Material Design 3 button component guidelines. Use this rule when implementing buttons in Material Design 3 applications to ensure proper emphasis hierarchy, placement, and component selection.
alwaysApply: false
---

# Material Design 3 All Buttons

## When to Use

When implementing buttons in Material Design 3 applications, follow these guidelines to choose the appropriate button type based on emphasis level and use case. This rule covers all 10 button types and their proper usage patterns.

## Overview

Material Design 3 provides 10 types of buttons organized by emphasis level. When choosing the right button for an action, consider the level of emphasis each button type provides. The emphasis hierarchy helps users understand which actions are most important.

## Button Types by Emphasis Level

### High Emphasis Buttons

High emphasis buttons are for the primary, most important, or most common action on a screen.

#### Extended FAB, FAB, and FAB Menu

**Use when**: You need the most prominent button for a page's primary action.

**Rationale**: The FAB and extended FAB are the largest and most visually prominent buttons. They're designed for a page's primary action. The extended FAB is best on large screens. The FAB menu provides multiple options.

**Example actions**:

- Create
- Compose
- New thread
- New file

**Guidelines**:

- Use FAB for mobile screens
- Use Extended FAB for large screens
- Use FAB menu when you need multiple related primary actions

#### Button (Filled)

**Use when**: You need a prominent button for final or unblocking actions in a flow.

**Rationale**: The filled button's primary color palette makes it the most prominent button after the FAB. It's used for final or unblocking actions in a flow.

**Example actions**:

- Save
- Confirm
- Done

**Guidelines**:

- Use for the primary action when FAB is not appropriate
- Best for actions that complete a task or move to the next step
- Should be visually distinct from other buttons on the same screen

#### Split Button

**Use when**: You need a key action with multiple options.

**Rationale**: The split button's primary color palette and menu icon are best used for key actions with multiple options.

**Example actions**:

- Send (with options: Send now, Schedule, Draft)
- Add (with options: Add file, Add folder, Add link)
- Create (with options: Create document, Create folder, Create template)

**Guidelines**:

- Use when the primary action has related secondary options
- The main button performs the default action
- The dropdown provides alternative actions

#### Standard Button Group

**Use when**: You need to show multiple key actions together.

**Rationale**: The standard button group uses color, motion, and shape to capture attention. Use it to show multiple key actions.

**Example actions**:

- Back, Pause, Next
- Previous, Play, Next
- Cancel, Save, Publish

**Guidelines**:

- Use for related actions that are all important
- Actions should be logically grouped
- Maintains visual cohesion while showing multiple options

### Medium Emphasis Buttons

Medium emphasis buttons are for important actions that don't distract users from the main task.

#### Button (Tonal)

**Use when**: You need a button for final or unblocking actions, or for supporting actions that are less prominent than filled buttons.

**Rationale**: The tonal button has a secondary color palette, making it less visually prominent than a regular, filled button. It can be used for final or unblocking actions, or for supporting actions.

**Example actions**:

- Save
- Confirm
- Done

**Guidelines**:

- Use when you need a secondary action that's still important
- Good alternative to filled button when you want less visual weight
- Can be used alongside filled buttons for hierarchy

#### Button (Elevated)

**Use when**: A button requires visual separation from a patterned background.

**Rationale**: The elevated button has a secondary color palette and a shadow. Only use it when a button requires visual separation from a patterned background.

**Example actions**:

- Reply
- View all
- Add to cart
- Take out of trash

**Guidelines**:

- Use sparingly, only when background separation is needed
- The shadow provides elevation and separation
- Not recommended for flat or solid backgrounds

#### Button (Outlined)

**Use when**: You need attention for actions that aren't the primary action, or for giving users the opportunity to change their mind or escape a flow.

**Rationale**: Use an outlined button for actions that need attention but aren't the primary action, such as "See all" or "Add to cart." This is also the button to use for giving someone the opportunity to change their mind or escape a flow.

**Example actions**:

- Reply
- View all
- Add to cart
- Take out of trash

**Guidelines**:

- Use for secondary actions that still need visibility
- Good for cancel or escape actions
- Provides clear visual distinction from filled buttons

### Low Emphasis Buttons

Low emphasis buttons are for optional or supplementary actions with the least amount of prominence.

#### Connected Button Group

**Use when**: You need to show multiple related options for changing the content visible on a page.

**Rationale**: The connected button group shows multiple related options. Use it for changing the content visible on a page.

**Example actions**:

- Walk, Bike, Drive
- List, Grid, Map
- Day, Week, Month

**Guidelines**:

- Use for mutually exclusive options
- Options should be related and of equal importance
- Creates a cohesive visual unit

#### Button (Text)

**Use when**: You need actions that are not essential to the user journey.

**Rationale**: The text button has no outline or fill. It should be used for actions not essential to the user journey.

**Example actions**:

- Learn more
- View all
- Change account
- Turn on

**Guidelines**:

- Use for tertiary actions
- Minimal visual weight
- Good for actions that don't need to stand out

#### Icon Button

**Use when**: You need the most compact and subtle type of button for optional supplementary actions.

**Rationale**: The most compact and subtle type of button, icon buttons are used for optional supplementary actions such as "Bookmark" or "Star."

**Example actions**:

- Add to Favorites
- Print
- Share
- More options

**Guidelines**:

- Use for actions that can be represented by a single icon
- Most space-efficient button type
- Should have clear, recognizable icons

## Hierarchy Guidelines

### One High Emphasis Button

Each screen should contain a single prominent button for the primary action. This high-emphasis button commands the most attention. The arrangement of on-screen elements should clearly communicate that other buttons are less important.

### Multiple Buttons

A product can show more than one button at a time in a layout. Use different color styles to create visual hierarchy and indicate the importance of each button.

**Principles**:

- One primary high-emphasis button per screen
- Use emphasis levels to guide user attention
- Visual hierarchy should match functional hierarchy

## Placement Guidelines

### General Principles

Use a combination of button styles on the same screen to focus attention on a primary action, while offering alternatives.

### Multiple Button Placement

#### Do: Place Buttons Side-by-Side

When using multiple buttons, place them horizontally when space allows:

- **Filled + Text**: For multiple actions, choose a higher-emphasis button for the more important action, such as a filled button next to a text button
- **Filled + Outlined**: When using multiple buttons, you can place an outlined button (medium emphasis) next to a filled button (high emphasis)
- **Outlined + Text**: When using multiple buttons, you can place a text button (low emphasis) next to an outlined button (medium emphasis)

#### Do: Use Single Button for Important Actions

Use a filled button on its own for a single important action. This maximizes focus on the primary action.

#### Don't: Stack Buttons Vertically

Avoid placing a button below another button if there's space to place them side-by-side. Vertical stacking wastes space and makes the interface less efficient.

### Emphasis-Based Ordering

When placing multiple buttons:

1. **Primary action**: Use the highest emphasis button (FAB, Extended FAB, or Filled)
2. **Secondary actions**: Use medium emphasis buttons (Tonal, Elevated, or Outlined)
3. **Tertiary actions**: Use low emphasis buttons (Text or Icon)

**Example layouts**:

- Filled button (right) + Text button (left) = Primary action on right
- Outlined button (right) + Text button (left) = Secondary action on right
- Single Filled button = Maximum focus on primary action

## Quick Reference

### Button Selection Guide

| Emphasis | Button Type | Use For | Example |
|----------|-------------|---------|---------|
| High | Extended FAB | Primary action (large screens) | Create, Compose |
| High | FAB | Primary action (mobile) | New, Add |
| High | FAB Menu | Multiple primary options | Create menu |
| High | Filled | Final/unblocking actions | Save, Confirm, Done |
| High | Split | Key action with options | Send, Add, Create |
| High | Standard Group | Multiple key actions | Back, Pause, Next |
| Medium | Tonal | Supporting important actions | Save, Confirm |
| Medium | Elevated | Actions on patterned backgrounds | Reply, View all |
| Medium | Outlined | Secondary visible actions | Add to cart, Cancel |
| Low | Connected Group | Related options | Walk, Bike, Drive |
| Low | Text | Non-essential actions | Learn more, View all |
| Low | Icon | Compact supplementary actions | Favorite, Print |

### Emphasis Hierarchy

```text
High Emphasis (Most Prominent)
├── Extended FAB / FAB / FAB Menu
├── Button (Filled)
├── Split Button
└── Standard Button Group

Medium Emphasis
├── Button (Tonal)
├── Button (Elevated)
└── Button (Outlined)

Low Emphasis (Least Prominent)
├── Connected Button Group
├── Button (Text)
└── Icon Button
```

## Best Practices

1. **One primary action per screen**: Use only one high-emphasis button per screen
2. **Match emphasis to importance**: Button emphasis should reflect action importance
3. **Place side-by-side**: When using multiple buttons, place them horizontally
4. **Use appropriate spacing**: Maintain consistent spacing between buttons
5. **Consider screen size**: Use Extended FAB on large screens, FAB on mobile
6. **Group related actions**: Use button groups for related actions
7. **Provide clear labels**: All buttons should have clear, actionable labels
8. **Use icons appropriately**: Icon buttons should have universally recognized icons

## Common Patterns

### Form Actions

- **Primary**: Filled button (e.g., "Submit", "Save")
- **Secondary**: Outlined or Text button (e.g., "Cancel", "Reset")

### Navigation Actions

- **Primary**: FAB or Extended FAB (e.g., "New", "Create")
- **Secondary**: Icon buttons (e.g., Search, Filter)

### Content Actions

- **Primary**: Filled or Tonal button (e.g., "Publish", "Share")
- **Secondary**: Outlined button (e.g., "Preview", "Save Draft")
- **Tertiary**: Text button (e.g., "Learn more", "View all")
