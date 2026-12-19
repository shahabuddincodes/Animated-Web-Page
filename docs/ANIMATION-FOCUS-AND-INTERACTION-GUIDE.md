# Animation Focus and Interaction Guide

Animations should not interfere with focus, input, or access to interactive controls.

## Focus behavior
- Keep visible focus indicators when elements transition.
- Avoid moving focused controls unexpectedly.
- Ensure keyboard users can reach controls even if an entrance animation is skipped.

## Interaction timing
- Do not delay essential actions behind long decorative motion.
- Keep transitions short enough that the interface feels responsive.
- Avoid disabling controls without clear feedback during a transition.

## Motion and usability
- Respect reduced-motion preferences.
- Ensure content remains available if animation fails or is turned off.
- Avoid motion that makes text or form controls difficult to follow.

## Testing checklist
- Navigate the page using only a keyboard.
- Move focus to controls before, during, and after transitions.
- Test touch interactions on a mobile device.
- Verify focus is not hidden behind overlays or animated layers.
