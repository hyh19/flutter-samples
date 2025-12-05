---
description: Material Design 3 guidelines for applying icons in applications. Covers Material Symbol styles, customization axes (weight, fill, grade, optical size), typography integration, accessibility requirements, and localization best practices.
alwaysApply: false
---

# Material Design 3 Applying Icons

## When to Use

Apply these guidelines when implementing icons in Material Design 3 applications. Use this rule when:

- Choosing icon styles (outlined, rounded, sharp) for your application
- Customizing Material Symbols using variable font axes
- Integrating icons with typography
- Ensuring icon accessibility
- Localizing icons for different markets and cultures

## Overview

Material Symbols are the new default icon system for Material Design 3. They are available in three styles: **outlined**, **rounded**, and **sharp**. Material Symbols have variable font capabilities that allow for fine-tuned customization through four axes: weight, fill, grade, and optical size.

Icons are small symbols that help users easily identify actions and categories. When applied correctly, they enhance usability and create a cohesive branded experience.

## Icon & Material Symbol Styles

Material Symbols are available in three distinct styles, each suited for different design contexts:

### Outlined Style

Outlined symbols use stroke and fill attributes for a light, clean style that works well in dense UIs.

**Characteristics:**

- Uses stroke and fill attributes
- Light, clean appearance
- Works well in dense user interfaces
- Stroke weight can be adjusted to complement or contrast typography weight
- 2dp outlined icons remain readable across sizes and applications

**When to Use:**

- Dense layouts requiring visual clarity
- When stroke weight should mirror typography weight
- Applications with thin typography that benefit from matching icon weight

**Special Cases:**

- Some symbols should remain filled for optimal legibility and recognition, such as:
  - Full body human icons
  - Proprietary icons

**Do:**

- Use outlined style in dense UIs
- Adjust stroke weight to match typography
- Keep some symbols filled when necessary for recognition

**Don't:**

- Don't use outlined style when rounded or sharp better match your brand

### Rounded Style

Rounded symbols use a corner radius that pairs well with brands that use heavier typography, curved logos, or circular elements to express their style.

**Characteristics:**

- Corner radius applied to symbol edges
- Pairs well with heavier typography
- Complements curved logos and circular design elements
- Creates a softer, more approachable aesthetic

**When to Use:**

- Brands with curved logos or circular design elements
- Applications using heavier typography
- When you want a softer, more approachable visual style

**Do:**

- Use rounded style when it matches your brand's visual language
- Pair with rounded buttons and other rounded design elements

**Don't:**

- Don't use rounded style if sharp style better reflects your brand

### Sharp Style

Sharp symbols display corners with straight edges, for a crisp style that remains legible even at smaller scales. These rectangular shapes can support brand styles that aren't well-reflected by rounded shapes.

**Characteristics:**

- Straight edges with 0dp corner radius
- Crisp, clean appearance
- Remains legible at smaller scales
- Rectangular shapes support non-rounded brand styles

**When to Use:**

- Brands with rectangular design details
- When crisp, sharp edges match your brand identity
- Applications requiring maximum legibility at small sizes

**Do:**

- Use sharp style when it echoes your app's rectangular design details
- Leverage sharp style for maximum legibility at small scales

**Don't:**

- Don't use sharp style if rounded style better matches your brand

## Customizing Symbols

Material Symbols have four adjustable stylistic variable font attributes called **axes**. An axis is a typographic term referring to an attribute of a symbol that can be altered to create visual variations.

Each style symbol contains four axes: **weight**, **fill**, **grade**, and **optical size**.

### Weight

Weight defines the symbol's stroke weight, with a range of weights between thin (100) and bold (700). Weight can also affect the overall size of the symbol.

**Range:** 100 (thin) to 700 (bold)

**Guidelines:**

- Minimum weight for standard-size (24dp) icons is 200
- 400 is the regular weight for standard navigation and modal navigation drawers
- Apply weights consistently across related icons
- Be careful using excessive weight for standard 24dp symbols

**Do:**

- Use minimum weight of 200 for 24dp icons
- Apply weights consistently across icon sets
- Use 400 regular weight for standard navigation elements

**Don't:**

- Don't use the lightest weight (100) for standard-size (24dp) icons
- Don't mix different weights inconsistently
- Don't use excessive weight for standard 24dp symbols

### Fill

Fill gives you the ability to transition from a more outlined style to a reversed or more filled style.

**Range:** 0 (unfilled) to 1 (completely filled)

**Guidelines:**

- Fill attribute can be used to convey state transitions
- Values range from 0 to 1, with 1 being completely filled
- Along with weight, fill is a primary attribute that impacts the overall look of a symbol
- Use fill to create unfilled and filled states for interactive elements

**Common Use Cases:**

- Bottom navigation with filled symbols in selected and unselected states
- Toggle buttons transitioning from unfilled to filled
- State indicators showing active/inactive states

**Do:**

- Use fill to create clear state transitions
- Set fill to 0 for unfilled states
- Set fill to 1 for completely filled states

### Grade

Weight and grade affect a symbol's thickness. Adjustments to grade are more granular than adjustments to weight and have a smaller impact on the size of the symbol.

**Characteristics:**

- More granular than weight adjustments
- Smaller impact on symbol size compared to weight
- Can be matched with text font grade for harmonious visual effect
- Compensates for visual bleed (when images look bigger or smaller depending on color contrast)

**Guidelines:**

- At grade 0, the thickness of the symbol does not change
- At negative grade, the thickness appears lighter
- Default grade for dark icon on light background: 0
- Default grade for light icon on dark background: -25
- Use positive value grade to make strokes heavier and more emphasized (e.g., active icon states)

**Do:**

- Use grade 0 for dark icons on light backgrounds
- Use grade -25 for light icons on dark backgrounds
- Use positive grade values for active states requiring emphasis
- Match grade levels between text and symbols when possible

**Don't:**

- Don't ignore grade when matching icon appearance with text fonts

### Optical Size

Optical sizes range from 20dp to 48dp. For the image to look the same at different sizes, the stroke weight (thickness) changes as the icon size scales. Optical size offers a way to automatically adjust the stroke weight when you increase or decrease the symbol size.

**Range:** 20dp to 48dp

**Guidelines:**

- Traditionally, icons resized from a 24dp source vector result in large scaled icons that are too heavy compared to the original
- With optical size axis, you can maintain stroke weight (thickness) as icon size grows
- Use 20dp optical size value for dense layouts on desktop
- Use larger size 40dp–48dp symbols when primary actions need to be highlighted

**Do:**

- Use 20dp optical size for dense desktop layouts
- Use 40dp–48dp optical size for highlighted primary actions
- Let optical size automatically adjust stroke weight with size changes

**Don't:**

- Don't manually scale icons without considering optical size adjustments

## Using Material Symbols with Typography

Material Symbols are designed with similar considerations to typefaces, and often appear alongside text. Choosing the right icon set can tie the content of an interface together, enhancing the cohesive branded feel of your product.

### Size Matching

**Rule:** Use the same size for your Material Symbols and text.

**Do:**

- Match icon size with text size
- Ensure visual consistency between symbols and text

**Don't:**

- Don't mix different sizes between symbols and text
- Don't use small icons with large text or vice versa

### Weight Matching

**Rule:** Use the same optical weight for your symbol and text.

**Do:**

- Match optical weight between symbols and text
- Create harmonious visual relationships

**Don't:**

- Don't use different optical weights for Material Symbols and text
- Don't create visual inconsistencies between symbol and text weight

### Baseline Alignment

**Rule:** Shift down the baseline of symbols to approximately 11.5% of the text size.

**Do:**

- Shift symbol baseline down 11.5% of text size
- Ensure proper visual alignment with text

**Don't:**

- Don't use the same baseline for Material Symbols and text
- Don't align symbols and text on the same baseline

## Accessibility

Icons must be accessible to all users. Follow these guidelines to ensure icons are usable and understandable.

### Icons with Label Text

Label text provides short, meaningful descriptions when symbols are more abstract. This can prove helpful in the case of navigation.

**Guidelines:**

- Label text provides short descriptions, especially useful for navigation
- Use caution if icons are displayed without labels
- Icon meaning should always be unambiguous and accessible for all users
- Text labels can be omitted in specific circumstances where reduced visual impact is necessary

**Do:**

- Provide label text for abstract symbols
- Use labels in navigation contexts
- Ensure icon meaning is clear even without labels when labels are omitted

**Don't:**

- Don't use unlabeled icons when meaning is ambiguous
- Don't omit labels in navigation without careful consideration

### Small Icons

Material Symbols can scale up or down in size without a loss of fidelity. Simple symbols, like stars for ratings, can be used on their own at any size, as long as they remain identifiable.

**Guidelines:**

- Simple symbols can be used alone at any size if they remain identifiable
- Symbols below 20dp should have an accompanying text label to ensure their meaning is clear and to maintain accessibility
- Icons requiring labels include:
  - Complex icons, which are highly detailed or have multiple parts
  - Icons with a key action, which are essential to using the product

**Do:**

- Use simple symbols alone when they're clearly identifiable
- Provide labels for icons below 20dp that are complex or represent key actions

**Don't:**

- Don't use complex or key action icons below 20dp without labels

### Target Size

Adequate space should surround icons to allow legibility and interaction.

**Guidelines:**

- Symbols of 24dp should have a target size of 48dp by default
- When mouse and keyboard are the primary input methods, measurements may be condensed to accommodate denser layouts
- A 20dp size symbol can use a target size of 40dp (desktop)

**Do:**

- Provide 48dp target size for 24dp icons (touch interfaces)
- Use 40dp target size for 20dp icons (desktop with mouse/keyboard)
- Ensure adequate space around icons for interaction

**Don't:**

- Don't place icons too close together without adequate spacing
- Don't use touch-sized targets when mouse/keyboard are primary inputs

## Localizing Icons

To make sure iconography translates effectively in local markets, test it across age groups, cultures, and languages, and follow these best practices.

### Best Practices

**Guidelines:**

- Use labels when icons and symbols are more abstract
- Remember that navigation items must have labels for clarity and accessibility
- Consider tech knowledge: people who use the internet a lot may have different understandings of icons than people who use the internet less
- Translate icons for local markets (e.g., different locales may prefer a cart, bag, or basket for checkout experiences)

**Do:**

- Test icons across age groups, cultures, and languages
- Use labels for abstract icons
- Always provide labels for navigation items
- Consider local preferences (e.g., cart vs. bag vs. basket)

**Don't:**

- Don't assume universal icon understanding
- Don't omit labels in navigation
- Don't ignore cultural differences in icon interpretation

### Cultural Influence of Colors and Symbols

Color carries cultural significance and can convey different emotions in different cultures. White is commonly associated with purity in western cultures but symbolizes mourning in some eastern cultures.

**Guidelines:**

- Consider cultural interpretations of symbols
- In many western cultures, owls represent wisdom, while some eastern cultures view them as a negative omen
- When using or creating symbols, be mindful that their meanings can vary significantly across cultures
- Some locales use red as a warning color, while others use green

**Do:**

- Research cultural meanings of colors and symbols
- Test iconography with users from target cultures
- Be mindful of cultural variations in symbol interpretation
- Consider local color associations (e.g., red vs. green for warnings)

**Don't:**

- Don't assume universal cultural understanding
- Don't ignore cultural differences in color and symbol meanings

## Implementation Checklist

When applying icons in Material Design 3 applications, verify:

- [ ] Icon style (outlined, rounded, sharp) matches brand identity
- [ ] Weight is set appropriately (minimum 200 for 24dp icons)
- [ ] Weight is applied consistently across related icons
- [ ] Fill is used appropriately for state transitions
- [ ] Grade compensates for visual bleed (0 for dark on light, -25 for light on dark)
- [ ] Optical size is appropriate for context (20dp for dense layouts, 40dp–48dp for primary actions)
- [ ] Icon size matches text size
- [ ] Icon optical weight matches text weight
- [ ] Symbol baseline is shifted down 11.5% of text size
- [ ] Labels are provided for abstract symbols and navigation
- [ ] Icons below 20dp have labels if complex or representing key actions
- [ ] Target sizes are appropriate (48dp for 24dp icons, 40dp for 20dp icons on desktop)
- [ ] Icons are tested for cultural appropriateness in target markets
- [ ] Navigation items always have labels
