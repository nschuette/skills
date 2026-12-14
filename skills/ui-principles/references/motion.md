# Motion patterns

Use a pattern only if it fits the rules in the section "Motion" of `SKILL.md`.
Each pattern names when to use it, how to build it and when not to use it.

## General rules

- Make each animation interruptible. If the user acts again, stop the running animation and start from its current state.
  Reason: a UI that waits for an animation feels slow.
- Prefer springs to fixed durations for drag and for interruptible motion.
- Make an exit faster than the entry, at about 2/3 of the entry duration.
- If the project has a motion library, use it.
  If it has none, use CSS transitions first and the View Transitions API second.
- Do not add a motion library without approval of the user.
- Give each pattern a fallback for `prefers-reduced-motion`: a fade or no animation.

## Pulse to confirm

- Use: an action changed a value, for example a like or an item in the cart.
- Build: scale the changed element from 1 to 1.15 and back to 1, in about 250 ms.
- Do not use: for errors, or for actions that users repeat in fast sequence.

## Expand the same element

- Use: an element opens its details, for example a card opens a detail view.
- Build: grow the clicked element to its new position and size.
  Use the View Transitions API or the FLIP technique.
  Reason: the user keeps the context and sees where the details come from.
- Do not use: if the start and the end have no shared content.

## Crossfade icons with blur

- Use: an icon changes its state, for example copy to check or play to pause.
- Build: animate the old icon to opacity 0, scale 0.8 and blur 4 px.
  Animate the new icon from these values to its normal state. Use 150 to 200 ms.
- Do not use: for icons at different positions.

## Rubber band past the edge

- Use: a custom drag goes past a limit, for example in a bottom sheet, a carousel or a slider.
- Build: move the element less than the pointer past the limit. On release, spring back to the limit.
  Reason: the user feels the limit and sees that the input worked.
- Do not use: for normal scroll. The browser or the operating system does it already.

## Reveal with masks

- Use: content appears step by step, for example an image or a heading.
- Build: animate `clip-path` or `mask` to reveal the content. Do not move the full block.
- Do not use: in work UIs that users open many times a day. The pattern fits landing pages better.

## Stage the focus

- Use: some elements appear together, or a dialog needs the full attention of the user.
- Build: show the elements one after the other, with 30 to 50 ms between them.
  Use 5 steps or fewer. For a dialog, dim the background.
- Do not use: for long lists. Reason: the stagger then delays the content.
