# Scroll progress animation

The application uses Motion's `useScroll` hook in `src/App.jsx` to read the page's scroll progress.

That progress value controls the horizontal scale of a fixed bar. The `origin-left` utility makes the bar grow from left to right as the visitor scrolls.

When adjusting this effect, check it on both short and long pages and keep it visually unobtrusive.
