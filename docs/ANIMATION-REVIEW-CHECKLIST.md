# Animation Review Checklist

Use this checklist when reviewing motion and transitions in the interface. It is a planning and review aid; it does not imply that every item is currently implemented.

## Purpose

- Does the animation communicate a state change or guide attention?
- Does it support the content rather than distract from it?
- Can the same information be understood without motion?

## Timing and Performance

- Keep durations consistent across similar interactions.
- Avoid unnecessary movement on large page sections.
- Prefer transform and opacity for common transitions.
- Avoid triggering repeated layout work during animation.
- Check performance on a modest mobile device.

## Accessibility

- Respect reduced-motion preferences.
- Do not make essential information available only through animation.
- Preserve keyboard access and visible focus.
- Avoid rapid flashing or disorienting movement.

## Responsive Behaviour

- Check the animation at narrow and wide viewport sizes.
- Ensure moving elements do not cover controls or text.
- Verify that content remains readable when the layout changes.

## Final Checks

- Run `npm run lint`.
- Run `npm run build`.
- Manually test the relevant interaction in a browser.
