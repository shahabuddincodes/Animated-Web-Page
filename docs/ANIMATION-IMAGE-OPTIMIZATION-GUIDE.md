# Animation and Image Optimization Guide

Images and motion can make a page engaging, but both should be optimized to keep the experience fast.

## Image delivery
- Choose dimensions appropriate for the rendered image size.
- Use modern image formats when supported by the project.
- Compress images while keeping acceptable visual quality.
- Provide width and height or an aspect ratio to reduce layout shifts.
- Lazy-load offscreen images where appropriate.

## Animated media
- Avoid large animated assets when a lightweight CSS or SVG effect is sufficient.
- Keep decorative motion from competing with important content.
- Provide a static or reduced-motion alternative when appropriate.

## Loading strategy
- Prioritize images visible near the top of the page.
- Load below-the-fold media as it approaches the viewport.
- Use placeholders when image loading would otherwise cause layout movement.

## Review checklist
- Inspect image file sizes.
- Check mobile loading performance.
- Verify image dimensions and aspect ratios.
- Test reduced-motion preferences.
- Confirm important content remains visible if media fails.
