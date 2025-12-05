---
description: Material Design 3 rule files usage guide. Use this rule to understand how to navigate and use all Material Design 3 component rule files effectively.
alwaysApply: true
---

# Material Design 3

## Overview

Material Design 3 rule files cover various components and design system elements. These rule files provide comprehensive guidelines for implementing Material Design 3 components, including:

- Usage patterns and best practices
- Component anatomy and structure
- Adaptive design considerations
- Accessibility requirements
- Implementation checklists

### Rule File Structure

Each rule file follows a consistent structure:

1. **When to Use**: Describes when to apply the rule
2. **Overview**: Provides context about the component
3. **Usage Guidelines**: Detailed implementation guidance
4. **Implementation Checklist**: Verification steps

### How to Use These Rules

1. **Identify your component**: Determine which Material Design 3 component you're implementing
2. **Find the rule file**: Use the categories below or the quick reference table
3. **Read "When to Use"**: Check if the rule applies to your scenario
4. **Follow guidelines**: Implement according to the detailed specifications
5. **Combine as needed**: Use multiple rule files together when components interact

## Rule Files by Component Type

### Foundation Components

These rules cover fundamental design system elements that are used across all components:

- **color-roles.mdc**: Color role mapping, accessibility, and pairing guidelines
- **typography.mdc**: Type styles, roles, typesetting methods, and readability
- **applying-icons.mdc**: Icon usage, sizing, and placement guidelines

### Button Components

Button-related components, organized by emphasis level and use case:

- **all-buttons.mdc**: Overview of all 10 button types and emphasis hierarchy
- **buttons.mdc**: Standard button styles, anatomy, and usage patterns
- **button-groups.mdc**: Organizing related buttons together
- **icon-buttons.mdc**: Icon-only button implementations
- **fabs.mdc**: Floating Action Buttons for primary actions
- **extended-fabs.mdc**: Extended FABs with labels for large screens
- **fab-menu.mdc**: FAB menus with multiple action options
- **split-buttons.mdc**: Buttons with primary action and dropdown menu

### Form Components

Input and selection components for user data entry:

- **text-fields.mdc**: Text input fields with labels and validation
- **checkbox.mdc**: Checkbox selection controls
- **radio-button.mdc**: Radio button groups for single selection
- **switch.mdc**: Toggle switches for binary settings
- **sliders.mdc**: Range and value selection sliders
- **date-pickers.mdc**: Date selection interfaces
- **time-pickers.mdc**: Time selection interfaces
- **search.mdc**: Search input components and patterns

### Navigation Components

Components for moving through and organizing content:

- **navigation-bar.mdc**: Bottom navigation bars for primary destinations
- **navigation-rail.mdc**: Side navigation rails for large screens
- **tabs.mdc**: Tab navigation for organizing content
- **app-bars.mdc**: Top app bars with page information and actions
- **toolbars.mdc**: Toolbars for contextual actions

### Container Components

Components that contain and organize other content:

- **cards.mdc**: Card containers for displaying content
- **dialogs.mdc**: Modal dialogs for critical information and decisions
- **bottom-sheets.mdc**: Bottom sheets for additional actions and information
- **side-sheets.mdc**: Side sheets for supplementary content
- **menus.mdc**: Dropdown and context menus

### Feedback Components

Components that provide user feedback and status information:

- **snackbar.mdc**: Temporary messages at the bottom of the screen
- **tooltips.mdc**: Hover tooltips for additional information
- **badges.mdc**: Badge indicators for counts and status
- **loading-indicator.mdc**: Loading states and progress feedback
- **progress-indicators.mdc**: Progress bars and circular indicators

### Content Components

Components for displaying and organizing content:

- **lists.mdc**: List components for displaying data
- **divider.mdc**: Dividers for separating content sections
- **chips.mdc**: Chips for tags, filters, and selections
- **carousel.mdc**: Carousel components for browsing collections

## Usage Guide

### Quick Lookup

#### By Component Name

If you know the component name, find it in the categories above or use the quick reference table below.

#### By Scenario

- **Need a button?** → Start with `all-buttons.mdc` or `buttons.mdc`
- **Building a form?** → Use form component rules: `text-fields.mdc`, `checkbox.mdc`, `radio-button.mdc`, etc.
- **Creating navigation?** → Use navigation component rules: `navigation-bar.mdc`, `tabs.mdc`, `app-bars.mdc`
- **Showing feedback?** → Use feedback component rules: `snackbar.mdc`, `tooltips.mdc`, `badges.mdc`
- **Styling colors?** → Use `color-roles.mdc`
- **Setting typography?** → Use `typography.mdc`

### Usage Workflow

1. **Identify the component type**: Determine which Material Design 3 component you're implementing
2. **Find the rule file**: Locate the corresponding rule file in the categories above or quick reference table
3. **Read "When to Use"**: Check the rule file's "When to Use" section to confirm it applies
4. **Review the overview**: Understand the component's purpose and key characteristics
5. **Follow guidelines**: Implement according to the detailed specifications in the rule file
6. **Check implementation**: Use the implementation checklist at the end of each rule file

### Combining Rules

Many implementations require multiple rule files. Here are common combinations:

#### Form with Validation

- `text-fields.mdc` for input fields
- `snackbar.mdc` for error messages
- `buttons.mdc` for submit actions
- `color-roles.mdc` for error state colors

#### Navigation with Actions

- `app-bars.mdc` for top navigation
- `icon-buttons.mdc` for action buttons
- `menus.mdc` for overflow menus
- `badges.mdc` for notification indicators

#### Card with Interactions

- `cards.mdc` for card structure
- `buttons.mdc` or `icon-buttons.mdc` for card actions
- `chips.mdc` for tags or categories
- `typography.mdc` for text hierarchy

#### Dialog with Form

- `dialogs.mdc` for dialog structure
- `text-fields.mdc` for form inputs
- `buttons.mdc` for dialog actions
- `color-roles.mdc` for proper color mapping

## Quick Reference Table

| Rule File | Component | Primary Purpose |
|-----------|-----------|-----------------|
| all-buttons.mdc | All Buttons | Overview of all button types and emphasis hierarchy |
| buttons.mdc | Buttons | Standard button styles, anatomy, and usage |
| button-groups.mdc | Button Groups | Organizing related buttons together |
| icon-buttons.mdc | Icon Buttons | Icon-only button implementations |
| fabs.mdc | FABs | Floating Action Buttons for primary actions |
| extended-fabs.mdc | Extended FABs | Extended FABs with labels for large screens |
| fab-menu.mdc | FAB Menu | FAB menus with multiple action options |
| split-buttons.mdc | Split Buttons | Buttons with primary action and dropdown |
| text-fields.mdc | Text Fields | Text input fields with labels and validation |
| checkbox.mdc | Checkbox | Checkbox selection controls |
| radio-button.mdc | Radio Button | Radio button groups for single selection |
| switch.mdc | Switch | Toggle switches for binary settings |
| sliders.mdc | Sliders | Range and value selection sliders |
| date-pickers.mdc | Date Pickers | Date selection interfaces |
| time-pickers.mdc | Time Pickers | Time selection interfaces |
| search.mdc | Search | Search input components and patterns |
| navigation-bar.mdc | Navigation Bar | Bottom navigation bars for primary destinations |
| navigation-rail.mdc | Navigation Rail | Side navigation rails for large screens |
| tabs.mdc | Tabs | Tab navigation for organizing content |
| app-bars.mdc | App Bars | Top app bars with page information and actions |
| toolbars.mdc | Toolbars | Toolbars for contextual actions |
| cards.mdc | Cards | Card containers for displaying content |
| dialogs.mdc | Dialogs | Modal dialogs for critical information |
| bottom-sheets.mdc | Bottom Sheets | Bottom sheets for additional actions |
| side-sheets.mdc | Side Sheets | Side sheets for supplementary content |
| menus.mdc | Menus | Dropdown and context menus |
| snackbar.mdc | Snackbar | Temporary messages at bottom of screen |
| tooltips.mdc | Tooltips | Hover tooltips for additional information |
| badges.mdc | Badges | Badge indicators for counts and status |
| loading-indicator.mdc | Loading Indicator | Loading states and progress feedback |
| progress-indicators.mdc | Progress Indicators | Progress bars and circular indicators |
| lists.mdc | Lists | List components for displaying data |
| divider.mdc | Divider | Dividers for separating content sections |
| chips.mdc | Chips | Chips for tags, filters, and selections |
| carousel.mdc | Carousel | Carousel components for browsing collections |
| color-roles.mdc | Color Roles | Color role mapping and accessibility |
| typography.mdc | Typography | Type styles, roles, and typesetting |
| applying-icons.mdc | Applying Icons | Icon usage, sizing, and placement |

## Best Practices

### Effective Rule File Usage

1. **Start with foundation rules**: When beginning a new project, review `color-roles.mdc` and `typography.mdc` first
2. **Read "When to Use" sections**: Always check if a rule applies to your specific scenario
3. **Use implementation checklists**: Each rule file includes a checklist - use it to verify your implementation
4. **Combine related rules**: Don't hesitate to reference multiple rule files for complex components
5. **Follow the hierarchy**: For buttons, start with `all-buttons.mdc` to understand emphasis levels before choosing a specific button type

### Common Mistakes to Avoid

1. **Skipping foundation rules**: Don't implement components without understanding color roles and typography
2. **Ignoring "When to Use"**: Don't apply a rule without checking if it's appropriate for your scenario
3. **Mixing incompatible patterns**: Ensure components work together (e.g., proper color role pairing)
4. **Overlooking accessibility**: All rule files include accessibility requirements - don't skip them
5. **Not checking adaptive design**: Material Design 3 emphasizes responsive design - review adaptive guidelines

### Workflow Recommendations

1. **Plan first**: Identify all components you'll need before starting implementation
2. **Read related rules**: Review all rule files for components that will interact
3. **Implement systematically**: Follow the structure in each rule file (anatomy → usage → implementation)
4. **Verify with checklists**: Use implementation checklists to ensure completeness
5. **Test combinations**: When using multiple components together, test their interactions

## Getting Started

If you're new to Material Design 3:

1. **Read foundation rules first**: Start with `color-roles.mdc` and `typography.mdc`
2. **Understand button hierarchy**: Review `all-buttons.mdc` to understand emphasis levels
3. **Choose your components**: Identify which components you need from the categories above
4. **Follow the workflow**: Use the usage workflow section for step-by-step guidance
5. **Reference as needed**: Keep this overview file handy for quick lookups
