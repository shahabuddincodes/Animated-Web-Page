# Animation Loading State Patterns

A polished animation experience should communicate when content is loading and when it is ready.

## Loading feedback
- Use a simple progress or placeholder treatment when loading takes noticeable time.
- Avoid distracting continuous movement for brief operations.
- Keep the loading indicator near the content it represents.

## Transition into content
- Animate only meaningful changes such as appearance or position.
- Avoid making users wait for decorative transitions before they can interact.
- Prevent layout jumps by reserving space for content.

## Failure and reduced motion
- Provide a clear fallback if animated content fails to load.
- Respect prefers-reduced-motion and offer a less animated state.
- Ensure essential content remains available without animation.

## Review
- Test slow network conditions and empty content.
- Confirm loading indicators stop when content arrives.
- Check mobile performance and keyboard interaction.
