## Prompt 1

**Component:** Buttons

**Prompt I gave AI:**
"Create reusable primary and secondary buttons using HTML and CSS."

**What I accepted from AI:**

- Basic button structure
- Hover styles

**What I changed and why:**

- Replaced hardcoded colors with CSS variables
- Renamed classes to follow consistent naming
- Adjusted spacing to match my scale

**Mistakes AI made:**

1. Used hardcoded hex colors
2. Did not include disabled state
3. Inconsistent class naming

## Prompt 2

**Component:** Inputs + Error States

**Prompt I gave AI:**
"Create a reusable input component with an error state using HTML and CSS."

**What I accepted from AI:**

- Basic input structure
- Idea of an error class
- Error message below input

**What I changed and why:**

- Introduced a wrapper `.field` for better layout control
- Used BEM-style naming for consistency
- Replaced hardcoded red color with CSS variable
- Ensured spacing matches the design system

**Mistakes AI made:**

1. Used inline styles instead of classes
2. Hardcoded colors instead of CSS variables
3. Did not separate layout and state clearly

## Prompt 3

**Component:** Card

**Prompt I gave AI:**
"Create a reusable card component using HTML and CSS."

**What I accepted from AI:**

- Basic container structure
- Title and text separation

**What I changed and why:**

- Applied BEM naming for consistency
- Removed unnecessary wrapper divs
- Reused existing button component instead of new styles
- Ensured spacing matched the system variables

**Mistakes AI made:**

1. Over-nested HTML structure
2. Introduced new button styles instead of reusing `.btn`
3. Used fixed pixel values inconsistently

## Prompt 4

**Component:** Badges

**Prompt I gave AI:**
"Create small badge components with different status colors using HTML and CSS."

**What I accepted from AI:**

- Concept of a base badge with modifiers
- Use of inline elements

**What I changed and why:**

- Aligned color usage with existing CSS variables
- Simplified padding and font sizes
- Ensured naming consistency with other components

**Mistakes AI made:**

1. Used new color values instead of design tokens
2. Suggested unnecessary size variants
3. Used class names inconsistent with previous components

## Prompt 5

**Component:** Alerts

**Prompt I gave AI:**
"Create alert components for success and error states using HTML and CSS."

**What I accepted from AI:**

- Base alert container
- Modifier classes for different states

**What I changed and why:**

- Simplified structure to avoid unnecessary icons
- Adjusted padding and radius to match design system
- Chose softer background colors for readability

**Mistakes AI made:**

1. Used strong colors that reduced readability
2. Included icons without providing icon system
3. Used inconsistent spacing values

## Prompt 6

**Component:** Navbar

**Prompt I gave AI:**
"Create a simple responsive navbar using HTML and CSS."

**What I accepted from AI:**

- Flexbox layout
- Separation of brand and links

**What I changed and why:**

- Removed responsiveness and dropdown logic
- Used BEM naming for clarity
- Simplified structure to focus on reusability
- Reused spacing and color tokens

**Mistakes AI made:**

1. Added unnecessary media queries
2. Included JavaScript for mobile menus
3. Used hardcoded spacing values

## Prompt 7

**Component:** Modal

**Prompt I gave AI:**
"Create a static modal component using HTML and CSS, with a title, content, and close button."

**What I accepted from AI:**

- Base modal container
- Content structure
- Close button

**What I changed and why:**

- Removed JavaScript functionality for simplicity
- Ensured colors, spacing, and radius matched design system
- Used existing button styles instead of new ones
- Simplified overlay to use CSS only

**Mistakes AI made:**

1. Suggested JS for opening/closing modal
2. Added unnecessary extra wrapper divs
3. Used fixed pixel sizes instead of relative spacing
