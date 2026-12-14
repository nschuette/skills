# Default values

Use these values only if the project has no design tokens.
If the project has tokens for one area, use the tokens for this area and these values for the rest.
Define the values once, for example as CSS custom properties. Do not repeat raw values in components.

## Spacing

Scale in px: 4, 8, 12, 16, 24, 32, 48, 64, 96.

- Use 4 and 8 inside a component, for example between an icon and its label.
- Use 12 to 24 between elements of a group.
- Use 32 and more between groups and sections.

## Font sizes

Scale in px: 12, 14, 16, 20, 24, 32.

| Use | Size | Weight | Line height |
| --- | --- | --- | --- |
| Caption, meta data | 12 or 14 | 400 | 1.4 |
| Body text | 16 | 400 | 1.5 |
| Section heading | 20 | 600 | 1.3 |
| Page heading | 24 or 32 | 600 or 700 | 1.2 |

- Use a system font stack if the project has no font.
- Use 3 font weights or fewer.

## Color

- Use one neutral gray scale for text, borders and backgrounds.
- Use one accent color for primary actions and links.
- Use separate colors for error, warning and success. Always add text or an icon (see "Not color alone").
- Check each pair of text and background against the contrast rule in `SKILL.md`.

## Radius and shadow

- Use one radius for controls, for example 6 px, and one for containers, for example 12 px.
- Use shadow only for elements that float above the page: menus, dialogs, popovers.

## Motion

| Use | Duration | Easing |
| --- | --- | --- |
| Hover, small state change | 150 ms | ease-out |
| Element enters | 200 to 300 ms | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Element exits | 150 to 200 ms | ease-in |
