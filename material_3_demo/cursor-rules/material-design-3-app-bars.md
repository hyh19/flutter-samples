---
description: Material Design 3 app bar component guidelines. Use this rule when implementing app bars in Material Design 3 applications to ensure proper usage, anatomy, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 App Bars

## When to Use

When implementing app bars in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, adaptive design, and behavior patterns. App bars are placed at the top of the screen to help people navigate through a product.

## Overview

App bars show information about the page, key actions, and navigation actions like Back or Menu. They provide content and actions related to the current page, such as page navigation actions, headlines, images, and 1–2 essential actions. The information and actions in the app bar should be contextual and specific to a page, but can also include global product controls, such as search or notifications.

## Usage Guidelines

### Purpose

Use an app bar to provide content and actions related to the current page, such as page navigation actions, headlines, images, and 1–2 essential actions.

**Guidelines**:

- App bars should only have one action, two if necessary
- The primary action should alter or exit the entire page, like Send, Save, or Edit
- If the product has many actions, place those in a toolbar
- Avoid placing an overflow menu in the app bar when possible

### Primary Action Emphasis

To boost visibility of a primary action, change the style of the icon button to filled or tonal, and consider using a wide icon button.

**Do**: Use a filled or tonal button for important actions

**Don't**: Don't put multiple filled or tonal buttons in the app bar

**Guidelines**:

- Use filled or tonal style for the primary action
- Only use one filled or tonal button in the app bar
- Consider using a wide icon button for additional emphasis

### App Bar Types

The four types of app bars are:

#### Search App Bar

**Use when**: You need an emphasized entry-point to open the search view on home pages when search is key to the product.

**Rationale**: Search app bars have a search field instead of heading text, providing an emphasized entry-point to open the search view.

#### Small App Bar

**Use when**: You need an app bar in dense layouts or when a page is scrolled.

**Rationale**: The small app bar is compact and suitable for dense layouts or when the page content is scrolled.

#### Medium Flexible App Bar

**Use when**: You need to display a larger headline. It can collapse into a small app bar on scroll.

**Rationale**: Medium flexible app bars provide more space for headlines while maintaining the ability to collapse on scroll.

#### Large Flexible App Bar

**Use when**: You need to emphasize the headline of the page.

**Rationale**: Large flexible app bars provide maximum space for headlines and can collapse into small app bars when scrolled.

### Deprecated App Bars

There are two deprecated app bars that are no longer recommended:

- **Medium**: Replace with medium flexible
- **Large**: Replace with large flexible

## Search App Bar

### Usage

Use a search app bar to provide an emphasized entry-point to open the search view.

**Guidelines**:

- Search app bars have a search field instead of heading text
- Selecting the search bar should open the search view component
- Use on home pages when search is key to the product

### Search Text Capitalization

Search bars should always include the word "Search". They can use various capitalization styles depending on the product.

**Options**:

- **Search**: General search
- **Search [area]**: Searching a specific area (Example: "Search inbox")
- **Search [Product]**: Search [Product] (Example: "Search Photos")

**Guidelines**:

- Always include the word "Search"
- Use proper capitalization depending on what's being searched
- Match the capitalization style to your product's voice

### Buttons in Search App Bar

In addition to a trailing avatar, search app bars can have up to two trailing icons on mobile.

**Guidelines**:

- Trailing icons can be placed inside or outside the search bar
- Put the most used actions on the left and least used on the right
- On large screens, there should be up to four trailing icons
- Don't use more than two trailing icon buttons with an avatar
- If more actions are needed, place them in a toolbar instead

**Do**: Put the most used actions on the left and least used on the right

**Don't**: Don't use three icons and an avatar in a search app bar

### Leading Element (Logo)

The leading element of a search app bar can be used for a product's logo to brand the app's overall experience.

**Guidelines**:

- This logo can be purely cosmetic, or can trigger an action like returning to the home screen or refreshing it
- Avoid using a logo to open an expanded navigation rail

### Large Screens

The search app bar dynamically adapts to available width. There should be up to four trailing icons on larger screens.

**Guidelines**:

- Increased horizontal space on larger screens allows for up to four trailing icons
- The search container should fill 100% of the space between leading and trailing app bar elements until it reaches 312dp
- Then, it should only grow further to fill 50% of that space

### Alternate Color Options

By default, search containers in app bars use the surface container color to distinguish it from the app background.

**Guidelines**:

- If the background is darker, use a lighter container color on the search bar, like surface bright
- When choosing alternate colors, make sure the search text and container have at least 3:1 contrast for readability

## Anatomy

The app bar consists of the following elements:

1. **Container**: Holds all information and actions
2. **Leading button**: Navigation element (menu or back)
3. **Headline**: Describes the current page, section, or product
4. **Subtitle**: Adds additional context (optional)
5. **Trailing icon buttons**: Up to two icon buttons for actions

### Container

The app bar container holds all information and actions at the top of a screen, including navigation icons, headlines, and buttons.

**Guidelines**:

- Avoid changing the position or shape of the container
- Always use the default height of the app bar
- Make it span the full width of the window
- Use straight corners for app bars
- Default heights were chosen to ensure readability of on-screen elements

**Do**: Use straight corners for app bars

**Don't**: Don't use curved shapes. This implies that the container can expand upon interaction

**Don't**: Don't make an app bar shorter than its default height

### Adding Logos

Image logos can be used in app bars to bolster brand identity or visual appeal.

**Guidelines**:

- The image should be high quality and pertinent
- Shouldn't disrupt the app bar's functionality
- Image logos can replace all text in small app bars
- Appear above the text in other app bars

### Leading Button

The leading button should be used for navigating the product.

**Types**:

- **Menu icon**: Opens a modal expanded navigation rail
- **Back arrow**: Returns to the previous screen

**Guidelines**:

- Use for primary navigation actions
- Typically placed on the left (leading edge)
- Should be clear and recognizable

### Headline

The headline can describe the current page, the current section, or the product.

**Guidelines**:

- Headline text should be brief enough to easily fit in the app bar
- In medium flexible and large flexible app bars, the headline can wrap to a second line
- Don't truncate the headline text
- Headlines can be aligned to the leading edge or centered
- The headline's typography size and style change depending on the type of app bar

**Typography styles**:

- **Search**: Body large
- **Small**: Title large
- **Medium flexible**: Headline medium
- **Large flexible**: Display small

**Do**: If headline text is long, use a medium flexible or large flexible app bar and wrap the headline to two lines maximum

**Don't**: Don't wrap text in a small app bar

### Subtitle

Subtitles can add additional context to a page.

**Guidelines**:

- These can be leading-aligned or center-aligned with the headline text
- Optional element
- Provides additional context without cluttering the headline

**Typography styles**:

- **Small**: Label medium
- **Medium flexible**: Label large
- **Large flexible**: Title medium

### Trailing Icon Buttons

Up to two icon buttons can be placed after the headline, aligned to the trailing edge of the app bar.

**Guidelines**:

- Place most-used actions closest to the leading edge
- Put the most used actions on the left and least used on the right
- Avoid using these buttons to open a menu with more actions
- If more actions are needed, place them in a toolbar instead
- If changing the icon button color style to filled or tonal, only use one icon button
- Use filled icons when possible for the best visibility
- Outlined icons can also be used, particularly for unselected toggle buttons

**Do**: Use filled icons for clear, visible actions

**Caution**: Outlined icons can be used as needed, or when using toggle buttons

## Adaptive Design

Adaptive design allows an interface to respond or change based on context, such as the user, device, and usage.

### Resizing

The width of the app bar container responds to the view or device width.

**Guidelines**:

- It should always span 100% of the window width
- Resizing may cause actions at the trailing edge of the app bar to collapse into an overflow menu at smaller window sizes
- These actions become visible again at larger sizes
- The search container of the search app bar should fill 100% of the space between leading and trailing app bar elements until it reaches 312dp
- Then, it should only grow further to fill 50% of that space

### Presentation

The app bar automatically supports right-to-left (RTL) languages by aligning the layout of elements to the leading and trailing edges of the container.

**Guidelines**:

- In RTL languages, the layout of the app bar is mirrored
- Elements align to leading and trailing edges, not left and right
- This ensures proper layout for all languages

## Behavior

### Scrolling

App bars should initially be the same color as the background, then fill with a contrasting color on scroll to provide visual separation from the background.

**Guidelines**:

- The app bar can remain on a page at all times, or can hide and reappear when scrolling
- Upon scrolling, an app bar container fills with contrasting color to create a visual separation
- To focus more on body content, consider setting the app bar container to be transparent on scroll
- This allows the buttons to float above the content
- Make sure icon buttons have a container fill
- Consider using narrow-width icon buttons for actions, like Back, to reduce the amount of space they take up

**Transparent on scroll**:

- Upon scrolling, an app bar container remains transparent and actions inside become filled icon buttons
- Medium flexible app bar compresses to transform into transparent small app bar

### Search Bar Interaction

Selecting the search bar should open the search view component.

**Guidelines**:

- The search app bar provides an entry point to the search view
- Interaction should be immediate and clear
- The search view should provide full search functionality

### Flexible App Bar Transformation

When scrolled, medium flexible and large flexible app bars can transform into small app bars.

**Guidelines**:

- They should remain small until the page is scrolled back to the top
- Don't transform app bars into a search app bar
- The app bar can hide when scrolling up and reveal when scrolling down
- Medium and large flexible app bars can use the compress effect to transform into small app bars when scrolled

## Best Practices

1. **Limit actions**: App bars should only have one action, two if necessary
2. **Primary actions**: Primary actions should alter or exit the entire page (Send, Save, Edit)
3. **Use toolbars**: If the product has many actions, place those in a toolbar
4. **Avoid overflow menus**: Avoid placing an overflow menu in the app bar when possible
5. **Emphasize primary action**: Use filled or tonal button for important actions, but only one
6. **Container design**: Use straight corners, default height, and full width
7. **Headline wrapping**: Use medium flexible or large flexible app bars for long headlines (wrap to 2 lines max)
8. **Icon visibility**: Use filled icons when possible for the best visibility
9. **Action placement**: Put the most used actions on the left and least used on the right
10. **Responsive design**: Ensure app bars adapt to different screen sizes
11. **RTL support**: App bars automatically support RTL languages
12. **Scroll behavior**: Consider transparent containers on scroll for better content focus

## Quick Reference

### App Bar Types

| Type | Use When | Key Features |
|------|----------|-------------|
| Search | Home pages when search is key | Search field instead of headline |
| Small | Dense layouts or when scrolled | Compact, minimal space |
| Medium flexible | Display larger headline | Can collapse to small on scroll |
| Large flexible | Emphasize page headline | Maximum space, collapses on scroll |

### Headline Typography

| App Bar Type | Typography Style |
|--------------|------------------|
| Search | Body large |
| Small | Title large |
| Medium flexible | Headline medium |
| Large flexible | Display small |

### Subtitle Typography

| App Bar Type | Typography Style |
|--------------|------------------|
| Small | Label medium |
| Medium flexible | Label large |
| Large flexible | Title medium |

### Trailing Icons

| Screen Size | Maximum Icons |
|-------------|---------------|
| Mobile | 2 icons (plus avatar) |
| Large screens | 4 icons (plus avatar) |

### Container Guidelines

- **Corners**: Straight (not curved)
- **Height**: Default (don't make shorter)
- **Width**: 100% of window width
- **Shape**: Don't change position or shape

## Common Patterns

### Standard App Bar

- **Type**: Small or Medium flexible
- **Leading**: Menu or Back button
- **Headline**: Page title
- **Trailing**: 1-2 icon buttons
- **Use case**: Standard page navigation

### Search-Focused App Bar

- **Type**: Search app bar
- **Leading**: Logo or menu
- **Content**: Search field
- **Trailing**: 1-2 icons, avatar
- **Use case**: Home page with search emphasis

### Content-Heavy App Bar

- **Type**: Large flexible
- **Leading**: Back button
- **Headline**: Long, wraps to 2 lines
- **Subtitle**: Additional context
- **Trailing**: 1-2 icon buttons
- **Use case**: Content detail pages

### Scrolling App Bar

- **Type**: Medium or Large flexible
- **Behavior**: Transforms to small on scroll
- **Container**: Transparent on scroll
- **Actions**: Become filled icon buttons
- **Use case**: Long content pages
