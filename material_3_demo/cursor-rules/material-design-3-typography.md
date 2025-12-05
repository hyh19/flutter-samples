---
description: Material Design 3 typography guidelines for applying type styles. Covers typography roles, typesetting methods, readability guidelines, and accessibility requirements.
alwaysApply: false
---

# Material Design 3 Typography

## When to Use

Apply these guidelines when implementing typography in Material Design 3 applications. Use this rule when:

- Applying typography styles to UI components
- Choosing appropriate typography roles for different content types
- Implementing typesetting for web, iOS, or Android platforms
- Ensuring text readability and accessibility
- Aligning Material Symbols with typography

## Overview

The Material Design 3 type scale organizes styles into five roles that are named to describe their purposes: display, headline, title, label, body. Each role has three sizes: large, medium, and small. These roles and sizes create clear page hierarchy and work across many devices.

**Key characteristics**:

- Five typography roles: display, headline, title, body, label
- Three sizes per role: large, medium, small
- Platform-specific typesetting methods (web/iOS vs Android)
- Optimized line height ratios for readability
- Accessibility requirements for color contrast

## Typography Roles

### Display

Display styles are the largest text on the screen, reserved for short, important text or numerals. They work best on large screens.

**Sizes**: Large, medium, small

**Usage guidelines**:

- Use for short, important text or numerals
- Best suited for large screens
- Can use expressive fonts (handwritten or script styles)
- Set appropriate optical size when available

**Do**:

- Use display styles for prominent, eye-catching text on large screens
- Consider expressive typefaces for display text
- Keep display text brief and impactful

**Don't**:

- Don't use display styles for body text or long passages
- Don't use display styles on small screens where they may be overwhelming

**Examples**:

- Large hero text on landing pages
- Prominent numerals or statistics
- Eye-catching headlines in cards

### Headline

Headlines are best-suited for short, high-emphasis text on smaller screens. These styles can be good for marking primary passages of text or important regions of content.

**Sizes**: Large, medium, small

**Usage guidelines**:

- Use for short, high-emphasis text
- Effective on smaller screens
- Can use expressive typefaces with appropriate line height and letter spacing
- Good for marking primary passages or important content regions

**Do**:

- Use headline styles for short, high-emphasis text
- Maintain readability when using expressive fonts
- Use for primary content sections

**Don't**:

- Don't use headline styles for long body text
- Don't sacrifice readability for expressive fonts

**Examples**:

- Contact names in contact cards
- Dialog titles
- Section headers in mobile interfaces

### Title

Titles are smaller than headline styles, and should be used for medium-emphasis text that remains relatively short. Use title styles to divide secondary passages of text or secondary regions of content.

**Sizes**: Large, medium, small

**Usage guidelines**:

- Use for medium-emphasis, relatively short text
- Divide secondary passages or content regions
- Use caution when using expressive fonts (display, handwritten, script styles)

**Do**:

- Use title styles for medium-emphasis headings
- Use for category headers and section divisions
- Keep titles concise

**Don't**:

- Don't use overly expressive fonts for titles without careful consideration
- Don't use titles for long body text

**Examples**:

- App bar titles
- Category headers (e.g., "Top News")
- Article titles in cards

### Body

Body styles are used for longer passages of text in your app.

**Sizes**: Large, medium, small

**Usage guidelines**:

- Use typefaces intended for body styles
- Must be readable at smaller sizes
- Comfortable for reading in longer passages
- Avoid expressive or decorative fonts

**Do**:

- Use body styles for all longer text passages
- Choose readable typefaces optimized for body text
- Ensure comfortable reading experience

**Don't**:

- Don't use expressive or decorative fonts for body text
- Don't use display, headline, or title styles for body content

**Examples**:

- Article content
- Setup flow instructions
- Long-form content throughout the app

### Label

Label styles are smaller, utilitarian styles, used for things like the text inside components or for very small text in the content body, such as captions.

**Sizes**: Large, medium, small

**Usage guidelines**:

- Use for text inside components
- Use for very small text (captions)
- Must enable quick reading at small sizes
- Buttons use label large style

**Do**:

- Use label styles for component text
- Use for captions and small utility text
- Ensure readability at small sizes

**Don't**:

- Don't use label styles for body text or longer passages
- Don't make labels too small to read comfortably

**Examples**:

- Button text (label large)
- Navigation bar destination text
- Timecode displays
- Captions and metadata

## Typesetting

Vertical typesetting relies on padding, bounding boxes, and baselines to ensure text legibility at any size. Take engineering considerations and the conventions of your platform into account when making decisions for typesetting, text resizing, density, and using text in adaptive layouts.

### Using Padding and Bounding Boxes

Use this method for web products and iOS products, where applicable.

**Key principles**:

- In web UIs, the line height and bounding box height are the same
- Text is vertically centered within the bounding box, following the "half-leading" behavior established by CSS
- The vertical position of the text isn't controlled directly, but through the combination of the bounding box and font metrics

**Implementation**:

- **Line height**: Measure the height of the bounding box
- **Centering**: Ensure equal top and bottom padding around the inner edge of the bounding box by using center align
- **Spacing**: Use the height of the bounding box, and top and bottom padding to determine spacing

**Do**:

- Use line-height, padding, and container measurements for setting typography on the web and iOS
- Specify the distance of UI elements from fixed reference points, such as the container edge
- Automate calculations using Sass or CSS for web

**Don't**:

- Don't directly control vertical text position
- Don't ignore platform conventions for web and iOS

### Using the Baseline

Use this method for Android products or platform-agnostic specs.

**Key principles**:

- The baseline is the invisible line upon which a line of text rests
- In Material Design, the baseline is an important specification in measuring the vertical distance between text and an element
- For Android, specifying distances relative to baseline enables accurate implementation
- The baseline can be used to communicate text position between designers in a way that's agnostic to the platform or design tool

**Implementation**:

- **Line height**: Measure distance from the text baseline of one line to the text baseline of the next line
- **Centering**: Specify center alignment as a reference instead of measuring the distance to the text baseline
- **Spacing**: Use the distance from a reference point to the text baseline

**Do**:

- Use baseline measurements for Android screens
- Rely on distance to baselines for spacing on Android
- Use baseline method for platform-agnostic specifications

**Don't**:

- Don't mix baseline and bounding box methods inconsistently
- Don't ignore platform-specific requirements

## Ensuring Readability

### Line Height

Line height is the space between each line of text and is directly connected to type size. Material's type tokens are optimized for intended size and use.

**Guidelines**:

- **Larger types** (display, headline, title): Use a line height ratio of **1.2 times** the type size
- **Smaller types** (body, label): Use a line height ratio of **1.5 times** the type size

**Do**:

- Use appropriate line height ratios for each typography role
- Ensure text flow is maintained (not too tight or too loose)
- Keep lines cohesive and readable

**Don't**:

- Don't use line heights that are too tight (undermines text flow)
- Don't use line heights that are too loose (lines won't feel cohesive)

### Tabular Numbers

Use tabular figures (also known as monospaced numbers) rather than proportional digits in tables or places where values may change often, such as clocks.

**Guidelines**:

- Use monospaced tabular numbers to keep values optically aligned for better scanning
- Prevents layout shifting when values change

**Do**:

- Use tabular numbers in tables
- Use tabular numbers for dynamic values (clocks, counters)
- Ensure values remain aligned when numbers change

**Don't**:

- Don't use proportional numbers where alignment is important
- Don't use tabular numbers for body text (use proportional)

**Examples**:

- Clock displays
- Data tables
- Financial figures
- Statistics that update dynamically

## Using Material Symbols with Typography

Properly aligning typography with Material Symbols can improve cohesion and unity in your product.

**Guidelines**:

- Align Material Symbols with typography for visual consistency
- Ensure icons and text work together harmoniously
- Maintain proper spacing between icons and text

**Do**:

- Align Material Symbols with typography styles
- Ensure visual cohesion between icons and text
- Use appropriate spacing

## Accessibility

### Color & Contrast

Support visual accessibility by choosing the appropriate color contrast between your product's text and background. Contrast is the perceived difference between the lightness or darkness of two colors, and is quantified by a contrast ratio.

**Contrast requirements**:

- **Large text**: Should achieve a contrast ratio of **3:1**
- **Small text**: Should achieve a contrast ratio of **4.5:1**

**Do**:

- Ensure all text meets minimum contrast requirements
- Test contrast ratios for both light and dark themes
- Use appropriate contrast for text size

**Don't**:

- Don't use text colors that fail contrast requirements
- Don't assume colors work in both light and dark themes without testing

### Typography Colors

**Default colors**:

- Default color for typography is **`on surface`**
- **`on surface variant`** is a strong alternative for lower emphasis text

**Hyperlinks**:

- For hyperlinked text appearing on top of a surface color, use **`primary`** color
- **`tertiary`** can be used to make links less prominent
- Hyperlinked text **must be underlined**

**Do**:

- Use `on surface` as the default text color
- Use `on surface variant` for secondary text
- Use `primary` or `tertiary` for hyperlinks
- Always underline hyperlinked text

**Don't**:

- Don't use hyperlinks without underlines
- Don't use colors that break contrast requirements
- Don't mix incompatible color roles with typography

## Implementation Checklist

When implementing typography, verify:

- [ ] Appropriate typography role selected for content type (display, headline, title, body, label)
- [ ] Correct size chosen (large, medium, small) for the role
- [ ] Typesetting method matches platform (padding/bounding boxes for web/iOS, baseline for Android)
- [ ] Line height ratios applied correctly (1.2x for larger types, 1.5x for smaller types)
- [ ] Tabular numbers used for tables and dynamic values
- [ ] Material Symbols properly aligned with typography
- [ ] Color contrast meets requirements (3:1 for large text, 4.5:1 for small text)
- [ ] Default text color is `on surface` (or `on surface variant` for secondary text)
- [ ] Hyperlinks use `primary` or `tertiary` color and are underlined
- [ ] Expressive fonts used appropriately (display/headline only, with caution for titles)
- [ ] Body text uses readable typefaces, not expressive fonts

## Anti-patterns

**Don't**: Use display styles for body text or long passages.

**Do**: Use display styles only for short, important text on large screens.

**Don't**: Use expressive fonts for body text.

**Do**: Use readable typefaces intended for body styles.

**Don't**: Mix typesetting methods inconsistently across platforms.

**Do**: Use padding/bounding boxes for web/iOS, baseline method for Android.

**Don't**: Use proportional numbers in tables or dynamic value displays.

**Do**: Use tabular (monospaced) numbers for alignment and preventing layout shifts.

**Don't**: Create hyperlinks without underlines.

**Do**: Always underline hyperlinked text and use `primary` or `tertiary` color.

**Don't**: Ignore contrast requirements for text colors.

**Do**: Ensure all text meets minimum contrast ratios (3:1 for large, 4.5:1 for small).
