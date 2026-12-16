# Cross-Browser Animation Testing

Animation behavior can differ across browsers, devices, and rendering engines. Use this guide during review.

## Browser coverage
- Test the latest supported versions of major desktop browsers.
- Check at least one mobile browser.
- Verify layout and animation behavior at narrow and wide viewport sizes.

## Visual checks
- Confirm transitions begin and end in the intended state.
- Look for flicker, clipping, unexpected stacking, and layout shifts.
- Check that text remains readable while elements move.
- Verify that animation does not introduce unwanted horizontal scrolling.

## Interaction checks
- Test keyboard focus while animated elements are visible.
- Check hover and touch interactions separately.
- Confirm controls remain usable during transitions.

## Accessibility and performance
- Verify reduced-motion preferences are respected.
- Watch for dropped frames on lower-powered devices.
- Avoid unnecessary continuous animations.
- Ensure important information is not communicated through motion alone.

Record browser, device, viewport, and reproduction steps for any issue found.
