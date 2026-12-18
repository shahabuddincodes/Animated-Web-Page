# Scroll Animation UX Guide

Scroll-based motion should support the content rather than distract from it.

## Use motion with purpose
- Animate elements when it helps explain hierarchy or guide attention.
- Avoid animating every section just because the page scrolls.
- Keep important text and controls readable throughout the effect.

## Performance
- Prefer efficient transform and opacity changes.
- Avoid expensive work on every scroll event.
- Use browser-friendly techniques and test on mobile devices.
- Prevent scroll-linked effects from causing layout shifts.

## Accessibility
- Respect prefers-reduced-motion.
- Make sure content is visible when animation is unavailable.
- Avoid parallax or movement that makes reading difficult.
- Do not hide essential information behind an animation trigger.

## Testing checklist
- Test fast and slow scrolling.
- Check touch devices and keyboard navigation.
- Verify reduced-motion behavior.
- Confirm no content is clipped or made unreachable.
