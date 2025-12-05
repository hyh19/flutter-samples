---
description: Material Design 3 text fields component guidelines. Use this rule when implementing text fields in Material Design 3 applications to ensure proper usage, anatomy, field types, adaptive design, and behavior patterns.
alwaysApply: false
---

# Material Design 3 Text Fields

## When to Use

When implementing text fields in Material Design 3 applications, follow these guidelines to ensure proper usage, anatomy, field types, adaptive design, and behavior patterns. Use text fields when someone needs to enter text into a UI, such as filling in contact or payment information.

## Overview

Text fields let users enter text into a UI. They provide a visual cue for interaction and help organize information in forms. There are two types of text fields: filled text fields and outlined text fields. Both types use a container to provide a visual cue for interaction and provide the same functionality.

**Key characteristics**:

- Used for text input in forms and interfaces
- Provide visual cue for interaction through containers
- Support labels, icons, and validation states
- Can be single-line, multi-line, or text areas
- Both filled and outlined variants provide the same functionality

## Usage Guidelines

### Purpose

Use a text field when someone needs to enter text into a UI, such as filling in contact or payment information.

**Common use cases**:

- Contact forms
- Payment information forms
- Login and registration forms
- Search queries
- User profile information
- Settings and preferences

**Guidelines**:

- Text fields provide a clear entry point for text input
- Containers improve discoverability through visual contrast
- Labels help users understand what information is requested
- Supporting text provides additional context or validation feedback

## Choosing Text Fields

### Text Field Types

There are two types of text fields:

1. **Filled text fields**: Have a filled container with rounded top corners and square bottom corners
2. **Outlined text fields**: Have an outline border around the container with rounded corners

Both types of text fields use a container to provide a visual cue for interaction and provide the same functionality. The type of text field used can depend on style alone.

**Guidelines**:

- Choose the type that works best with an app's visual style
- Choose the type that best accommodates the UI's goals
- Choose the type that is most distinct from other components (like buttons) and surrounding content

### Outlined Text Fields

Outlined text fields have less visual emphasis than filled text fields. When they appear in places like forms (where many text fields are placed together), their reduced emphasis helps simplify the layout.

**Use when**:

- Multiple text fields appear together in forms
- Reduced visual emphasis is needed
- Simplified layout is desired

### Using Both Types on the Same Screen

If both types of text field are used in a UI, they should be used consistently within different sections, and not intermixed within the same region.

**Do**: When using both types of text fields in a UI, separate them by region. For example, use outlined text fields in one section and filled text fields in another.

**Don't**: Don't use both types next to each other or within the same form. This creates visual inconsistency and confusion.

## Anatomy

### Filled Text Field

The filled text field consists of 10 elements:

1. **Container**: Provides visual cue for interaction
2. **Leading icon (optional)**: Visual indicator or action trigger
3. **Label text (empty)**: Placeholder label when field is empty
4. **Label text (populated)**: Label that moves to top when field has content
5. **Trailing icon (optional)**: Action icon or error indicator
6. **Active Indicator (focused)**: Visual indicator when field is focused
7. **Caret**: Text cursor
8. **Input text**: User-entered text
9. **Supporting text (optional)**: Help text or character counter
10. **Active Indicator (enabled)**: Bottom edge indicator

### Outlined Text Field

The outlined text field consists of 9 elements:

1. **Container outline (enabled)**: Border around container
2. **Label text (unpopulated)**: Label when field is empty
3. **Leading icon (optional)**: Visual indicator or action trigger
4. **Label text (populated)**: Label that moves inside border when field has content
5. **Trailing icon (optional)**: Action icon or error indicator
6. **Container outline (focused)**: Border that changes on focus
7. **Caret**: Text cursor
8. **Input text**: User-entered text
9. **Supporting text (optional)**: Help text or character counter

### Containers

Containers improve the discoverability of text fields by creating contrast between the text field and surrounding content.

**Fill and stroke**:

- A text field container has a fill and a stroke either around the entire container, or just the bottom edge
- The color and thickness of a stroke can change to indicate when the text field is active

**Rounded corners**:

- The container of an outlined text field has rounded corners
- The container of a filled text field has rounded top corners and square bottom corners

### Label Text

Label text tells people what information is requested. Every text field should have a label.

**Guidelines**:

- Label text should be aligned with the input text, and always visible
- It can be placed in the middle of a text field, or rest near the top of the container
- Label text shouldn't be truncated or take up multiple lines
- Keep it short, clear, and fully visible
- When the field is selected, the label text moves from the middle of the text field to the top

**Do**: Label text should always be visible. When the field is selected, the label text moves from the middle of the text field to the top.

**Don't**: Don't truncate label text. Keep it short, clear, and fully visible.

**Don't**: Label text shouldn't take up multiple lines.

### Adjacent Label

A text field doesn't require a label if the field's purpose is indicated by a separate, adjacent label. Adjacent labels should be aligned to the leading edge of the text field container.

**Guidelines**:

- Use when field purpose is clear from context
- Align to the leading edge of the container
- Provide clear visual association between label and field

### Required Text Indicator

To show a field is required, display an asterisk (*) next to the label text, and explain that asterisks indicate required fields in one of two ways:

- Supporting text
- A single note at the beginning of the form

**Additional best practices**:

- Indicate all required fields consistently
- If required text has a particular color, use the same color for the asterisk

### Input Text

Input text is text a person has entered into a text field. Text fields can display input text in the following ways:

**Single-line text fields**:

- Display only one line of text
- As the cursor reaches the right field edge, text longer than the input line automatically scrolls left
- Single-line fields are not suitable for collecting long responses
- Use a multi-line text field or text area instead

**Multi-line text fields**:

- Grow to accommodate multiple lines of text
- Overflow text causes the text field to expand, shifting screen elements downward
- Text wraps onto a new line
- Initially appear as single-line fields, which is useful for compact layouts that need to accommodate large amounts of text

**Text areas**:

- Taller than text fields and wrap overflow text onto a new line
- Fixed height and scroll vertically when the cursor reaches the bottom of the field
- The large initial size indicates that longer responses are possible and encouraged
- Should be used instead of multi-line fields on the web
- Ensure the height of a text area fits within mobile screen sizes

### Prefix Text

Text fields can contain prefix text such as currency symbol.

**Guidelines**:

- Use for common prefixes like currency symbols
- Provides context for the type of input expected
- Aligns with input text

### Suffix Text

Text fields can contain suffix text such as unit of measurement or email domain.

**Guidelines**:

- Use for units of measurement (e.g., "kg", "px")
- Use for domain suffixes (e.g., "@example.com")
- Use for scale indicators (e.g., "/100")
- Aligns with input text

### Supporting Text & Character Counter

Supporting text conveys additional information about the input field, such as how it will be used. It should ideally be one line, though may wrap to multiple lines if required. It can be either persistently visible or visible only on focus.

If there is a character or word limit, include a character or word counter. They display the ratio of characters used and the total character limit.

**Guidelines**:

- Provide helpful context about the input field
- Can be visible always or only on focus
- Character counter shows current usage vs. limit
- Align with the trailing side of the text field

### Error Text

For text fields that validate their content such as passwords, replace supporting text with error text. Swapping supporting text with error text prevents new lines of text from bumping content and changing the layout.

**Guidelines**:

- Replace supporting text with error text (don't add error text in addition)
- If only one error is possible, error text should describe how to avoid the error
- If multiple errors are possible, error text should describe how to avoid the most likely error
- Error text can wrap to multiple lines if needed, but ensure sufficient padding between text fields

**Do**: Swap supporting text with error text to prevent layout shifts.

**Don't**: Don't add error text in addition to supporting text, as their appearance will shift content.

**Caution**: Long errors can wrap to multiple lines if there isn't enough space to clearly describe the error. In this case, ensure padding between text fields is sufficient to prevent multi-lined errors from bumping layout content.

### Error Icon

It's strongly recommended to show an error icon when the text field is in the error state. This highlights the error for people with visual impairments, and provides an additional sensory indicator.

**Guidelines**:

- Use error icon as a second visual indicator
- Provides accessibility benefit for colorblind users
- Place as trailing icon when error state is active

### Icons & Images

Icons in text fields are optional. Text field icons can:

- Describe valid input methods such as a microphone icon
- Provide affordances to access additional functionality such as clearing the content of a field
- Express an error

Leading and trailing icons change their position based on LTR or RTL contexts. Images that are 24dp in height can be placed inside of text fields. This image height allows for optimal top and bottom padding within the field and is consistent with icon size recommendations.

**Icon types**:

- **Icon signifier**: Can describe the type of input a text field requires, and be touch targets for nested components. For example, a calendar icon may be tapped to reveal a date picker.
- **Valid or error icon**: Iconography can indicate both valid and invalid inputs, making error states clear for colorblind users.
- **Clear icon**: Clear icons let a person clear an entire input field. They appear only when input text is present.
- **Voice input icon**: A microphone icon signifies that people can input characters using voice.
- **Dropdown icon**: A dropdown arrow indicates that a text field has a nested selection component.
- **Image**: An image can help contextualize the required input text such as a credit card number.

### Read-Only Fields

Read-only text fields display pre-filled text that people cannot edit. A read-only text field is styled the same as a regular text field and is clearly labeled as read-only.

**Guidelines**:

- Display pre-filled, non-editable content
- Styled same as regular text fields
- Clearly labeled as read-only
- Available in both filled and outlined variants

## Adaptive Design

As layouts adapt to larger screens and different window size classes, apply flexible container dimensions to text fields. Set minimum and maximum values for margins, padding, and container dimensions as layouts scale so that typography adjusts for better reading experiences.

### Window Size Classes

**Compact window sizes**:

- Text fields can span the full width of the display
- Use full-width layouts when appropriate

**Medium and expanded window sizes**:

- Text fields should be bound by flexible margins or other containers
- Avoid maintaining fixed margins and typography properties
- Don't use fixed text field margins on large devices
- Text fields shouldn't span the full width of a large screen

**Do**: For medium and expanded window sizes, text fields should be bound by flexible margins or other containers.

**Don't**: Don't use fixed text field margins on large devices. Text fields shouldn't span the full width of a large screen.

### Density

Dense text fields enable people to scan and take action on large amounts of information.

**Guidelines**:

- Use dense text fields for information-dense interfaces
- Don't apply density by default, as this lowers targets below the recommended 48x48 CSS pixels
- Give people a way to choose a higher density, like selecting a denser layout or changing the theme
- To ensure this density setting can be easily reverted when it's active, keep all the targets to change it at a minimum of 48x48 CSS pixels each

**Avoid applying density by default**: Don't apply density to text fields by default. This lowers their targets below the recommended 48x48 CSS pixels. Instead, give people a way to choose a higher density, like selecting a denser layout or changing the theme.

## Best Practices

1. **Always include labels**: Every text field should have a label that tells people what information is requested
2. **Keep labels visible**: Label text should always be visible and never truncated or multi-line
3. **Choose appropriate type**: Select filled or outlined based on visual style and UI goals
4. **Use consistently**: Don't mix text field types within the same form or region
5. **Provide supporting text**: Use supporting text to convey additional information about the input field
6. **Handle errors properly**: Replace supporting text with error text, don't add it in addition
7. **Show error icons**: Include error icons for better accessibility and visual clarity
8. **Use appropriate input types**: Choose single-line, multi-line, or text area based on expected input length
9. **Implement character counters**: Include character counters when there are input limits
10. **Adapt to screen sizes**: Use flexible layouts that scale appropriately across window sizes
11. **Consider density options**: Provide density as an option, not a default
12. **Maintain accessibility**: Ensure proper contrast, labels, and error indicators for all users
13. **Use icons thoughtfully**: Icons should provide clear value and functionality
14. **Handle prefixes/suffixes**: Use prefix and suffix text when they clarify input requirements

## Quick Reference

### Text Field Type Comparison

| Type | Visual Style | Use When | Container Shape |
|------|--------------|----------|----------------|
| Filled | Filled container | More visual emphasis needed | Rounded top corners, square bottom |
| Outlined | Outlined border | Less emphasis, forms with many fields | Fully rounded corners |

### Filled Text Field Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container | Yes | Filled container with visual cue |
| Leading icon | No | Visual indicator or action trigger |
| Label text | Yes | Always visible label |
| Trailing icon | No | Action icon or error indicator |
| Active indicator | Yes | Visual indicator when focused |
| Caret | Yes | Text cursor |
| Input text | Yes | User-entered text |
| Supporting text | No | Help text or character counter |

### Outlined Text Field Anatomy

| Element | Required | Description |
|---------|----------|-------------|
| Container outline | Yes | Border around container |
| Label text | Yes | Moves inside border when populated |
| Leading icon | No | Visual indicator or action trigger |
| Trailing icon | No | Action icon or error indicator |
| Caret | Yes | Text cursor |
| Input text | Yes | User-entered text |
| Supporting text | No | Help text or character counter |

### Input Text Types

| Type | Use When | Behavior |
|------|----------|----------|
| Single-line | Short input expected | Text scrolls horizontally when long |
| Multi-line | Medium-length input | Expands vertically as needed |
| Text area | Long responses expected | Fixed height, scrolls vertically |

### Icon Types

| Icon Type | Purpose | When to Use |
|-----------|---------|-------------|
| Icon signifier | Describe input type | Calendar, search, etc. |
| Valid/error icon | Show validation state | Form validation |
| Clear icon | Clear input | When text is present |
| Voice input | Voice input option | Speech-to-text features |
| Dropdown | Nested selection | Date pickers, dropdowns |
| Image | Contextualize input | Credit card, country flags |

### Error Handling

| Rule | Description |
|------|-------------|
| Replace supporting text | Swap supporting text with error text, don't add both |
| Show error icon | Always include error icon for accessibility |
| Single error message | Describe how to avoid the most likely error |
| Prevent layout shifts | Error text replaces, not adds to, supporting text |

### Adaptive Design Guidelines

| Window Size | Text Field Width | Guidelines |
|-------------|------------------|------------|
| Compact | Full width | Can span entire display |
| Medium/Expanded | Flexible margins | Bound by containers, not full width |
| All sizes | Flexible dimensions | Set min/max values for margins and padding |

## Common Patterns

### Contact Form

- **Type**: Outlined text fields (multiple fields together)
- **Components**: Name, email, phone, message fields
- **Use case**: Collecting contact information
- **Guidelines**: Use outlined type for reduced visual emphasis

### Login Form

- **Type**: Outlined text fields
- **Components**: Username, password fields with icons
- **Use case**: User authentication
- **Guidelines**: Include clear labels and error handling

### Payment Form

- **Type**: Mix of filled and outlined (separate sections)
- **Components**: Card number with image, expiration, CVV
- **Use case**: Payment information entry
- **Guidelines**: Use prefix/suffix for clarity, show validation errors

### Profile Settings

- **Type**: Mixed (separated by section)
- **Components**: Various input types with supporting text
- **Use case**: User profile management
- **Guidelines**: Use character counters for limits, clear validation
