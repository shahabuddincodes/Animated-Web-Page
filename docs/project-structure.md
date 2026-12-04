# Project structure

The application source lives in `src/`.

- `App.jsx` composes the page sections and scroll progress indicator.
- `main.jsx` mounts the React application.
- `index.css` imports Tailwind CSS.
- `Components/` contains reusable interface components.
- `Pages/` contains larger page sections such as the home and contact sections.
- `assets/` stores local assets used by the interface.

Keep shared UI in Components and page-level composition in Pages.
