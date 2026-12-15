# Responsive Animation Guidance

Animations should remain clear, usable, and performant across screen sizes and input methods.

## Responsive behavior
- Avoid assuming every visitor has a large viewport.
- Reduce large movement distances on narrow screens when needed.
- Check that animated elements do not cover navigation, forms, or important content.
- Test both portrait and landscape layouts.

## Performance
- Prefer animating transform and opacity where possible.
- Avoid repeatedly triggering expensive layout changes.
- Keep continuous animations limited to elements that genuinely need them.
- Check performance on lower-powered devices, not only a development machine.

## Accessibility
- Respect the prefers-reduced-motion setting.
- Provide a reduced-motion experience that preserves the information and functionality.
- Do not use flashing effects that could create discomfort.
- Ensure motion is not the only way important information is communicated.

## Interaction
- Make hover effects usable alternatives on touch devices.
- Avoid animations that delay access to essential controls.
- Keep focus indicators visible while elements animate.

## Review checklist
- Test common mobile, tablet, and desktop widths.
- Verify that content remains readable during transitions.
- Check reduced-motion behavior.
- Confirm animations do not cause horizontal scrolling or block interaction.
