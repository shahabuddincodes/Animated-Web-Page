# Responsive Animation Quality Checklist

Use this checklist when reviewing animated pages across screen sizes.

## Layout and motion
- [ ] Motion does not cause horizontal overflow.
- [ ] Transforms remain within the intended visual container.
- [ ] Animation distance and timing feel appropriate on narrow screens.
- [ ] Important content remains visible if animation is delayed or disabled.

## Performance
- [ ] Prefer `transform` and `opacity` for common motion effects.
- [ ] Avoid animating layout-heavy properties unless necessary.
- [ ] Large images and media have explicit dimensions or aspect ratios.
- [ ] Long-running effects are paused or reduced when off-screen where practical.

## Input and accessibility
- [ ] Hover-only interactions have a touch-friendly alternative.
- [ ] Focus indicators remain visible during motion.
- [ ] Reduced-motion preferences are respected.
- [ ] Motion does not block reading or essential controls.

## Testing
Check a small phone, a larger phone, tablet, and desktop. Test portrait and landscape where relevant, and inspect slow-network or reduced-motion behavior.