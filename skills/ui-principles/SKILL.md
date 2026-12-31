---
name: ui-principles
description: UI principles as if-then rules for feedback, layout, states, accessibility and motion. Load this skill before you plan, build, change or review a user interface or a UI component. A design system of the project has priority.
---

# UI principles

These rules describe how the user wants to plan, build and review a UI.
They apply in each project with a web UI, private and at work.
The rules give no brand colors, fonts or components. These come from the design system of the project.

## How to use

1. If the project has a design system, follow it. A rule here only fills a gap. Reason: the team agreed on it.
2. If the project has a component for a need, use it. Do not build a second component.
3. If the project has no design tokens, read `references/defaults.md`. Use its values.
4. If the task conflicts with a rule, follow the task. Name the conflict to the user.
5. If you review a UI change, report each violation with the name of the rule.
6. Do not report a violation that lint, the formatter or an accessibility check finds.

## Feedback and speed

- **Respond in 400 ms.** Show a visible reaction to each action within 400 ms.
  Reason: after 400 ms, users lose the flow and click again.
- **Optimistic update.** If an action will most likely succeed, update the UI at once.
  Sync with the server in the background.
  Example: a like counter changes from 128 to 129 at the click, not after the response.
- **Roll back on failure.** If an optimistic update fails, restore the old state and show the error.
- **No optimism for risk.** If an action moves money, deletes data or the user cannot undo it, wait for the server.
  Show the pending state on the button that started the action, not on the full page.
- **Skeleton after 300 ms.** Show no loading state in the first 300 ms. Reason: a short loading state only flickers.
  If the content is still missing then, show a skeleton in the shape of the layout.

## Targets and choices

- **Large targets.** Make each target at least 24 × 24 px.
  Make primary targets and touch targets at least 44 × 44 px.
  Reason: a large, near target is fast to hit (Fitts's law).
- **Click the whole item.** If a row or a card has one action, make the whole item the target.
- **Distance for danger.** Put destructive actions away from frequent actions.
- **One primary action.** Give each view one primary action. Show other actions as secondary.
  Reason: each equal option makes the decision slower (Hick's law).
- **Group long choices.** If a choice has more than about 7 options, group them, add a search or hide rare options.
- **Familiar patterns.** Use the pattern that users know from other apps.
  Invent a new pattern only for a clear reason. Name the reason to the user.

## Layout and hierarchy

- **One spacing scale.** Take each spacing value from one scale. Do not use free values.
- **Group by space.** Use less space inside a group than between groups.
  Reason: space shows which elements belong together, without borders.
- **Few font sizes.** Use 6 font sizes or fewer.
  Show hierarchy with size, weight and color. Do not make all text bold.
- **Readable text.** Use at least 16 px for body text. Keep lines between 45 and 75 characters.
- **Align to a grid.** Align elements to shared edges.

## States and forms

- **Build all states.** For each view with data, build the loading, empty, error and success state.
  Reason: agents tend to build only the success state.
- **Useful empty state.** If a list is empty, tell why and offer the next action.
- **Helpful errors.** Show an error next to its cause. Tell what happened and how to fix it.
  Keep the input of the user.
- **Visible labels.** Give each input a visible label. Do not use the placeholder as the label.
  Reason: the placeholder disappears when the user types.
- **Validate late.** Validate a field when it loses focus or on submit.
  Do not show an error while the user types.
- **Explain disabled.** If a button is disabled, show the reason.

## Accessibility

- **Contrast.** Give text a contrast of at least 4.5:1 against its background.
  Give large text, icons and the borders of controls at least 3:1.
- **Visible focus.** Give each interactive element a visible focus state.
  Do not remove the outline without a replacement.
- **Keyboard first.** Make each action work with the keyboard.
  Use native elements such as `button`, `a` and `label`. Reason: they bring keyboard and screen reader support.
- **Not color alone.** Do not show a meaning only with color. Add text or an icon.
- **Name icon buttons.** Give each icon button an accessible name.

## Motion

- **Motion explains.** Animate only to show where an element comes from or goes to.
  Do not animate for decoration. Reason: motion takes attention.
- **Short and eased.** Keep UI animations between 150 and 300 ms.
  Use ease-out for elements that enter.
- **No motion for frequent actions.** If users do an action many times a day, do not animate it.
- **Transform and opacity.** Animate only `transform` and `opacity`. Reason: other properties can cause layout work and stutter.
  If a pattern in `references/motion.md` names another property, use it only for small elements.
- **Reduced motion.** If the user sets `prefers-reduced-motion`, replace movement with a fade or with no animation.
- **Motion patterns.** Before you build an animation, read `references/motion.md`.
