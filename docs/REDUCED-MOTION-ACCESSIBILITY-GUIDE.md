# Reduced Motion Accessibility Guide

Animations can improve feedback and visual flow, but some visitors prefer less motion or may experience discomfort from it.

## Practical guidelines
- Respect the user's operating-system reduced-motion preference.
- Avoid large parallax, zoom, and continuous movement when reduced motion is enabled.
- Keep essential information visible without animation.
- Do not rely on motion alone to communicate state.
- Check keyboard focus and screen-reader behavior independently.

## CSS example
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Test the page with reduced motion enabled and confirm interactions still make sense.
