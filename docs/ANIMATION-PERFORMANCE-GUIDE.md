# Animation Performance Guide

## Prefer compositor-friendly properties

When possible, animate `transform` and `opacity`. Animating layout-heavy properties such as width, height, top, or left can trigger extra layout and painting work.

## Practical checklist

- Keep motion purposeful and avoid animating every element.
- Use CSS transforms for movement and scaling.
- Avoid repeatedly reading layout measurements during animation.
- Respect `prefers-reduced-motion` and provide a calmer experience.
- Test on a mid-range mobile device, not only a desktop.
- Pause or simplify decorative motion when it is not visible.

## Review

Check that animations remain smooth while scrolling, do not obscure content, and do not prevent users from completing the page's main task.