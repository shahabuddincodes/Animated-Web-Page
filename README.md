# Animated Web Page

A React-based frontend project exploring animated user interfaces. The project uses **Motion** for animation and **Tailwind CSS v4** for utility-first styling, with Vite providing the development and build workflow.

## Tech Stack

- React 19 and React DOM
- Motion for declarative UI animation
- Tailwind CSS v4
- Vite and the React plugin
- ESLint for code-quality checks

## Getting Started

### Prerequisites

Install Node.js and npm:

```bash
node --version
npm --version
```

### Clone the repository

```bash
git clone https://github.com/shahabuddincodes/Animated-Web-Page.git
cd Animated-Web-Page
```

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal.

## Available Scripts

- `npm run dev` — start the local development server.
- `npm run build` — generate the production build.
- `npm run preview` — preview the production build.
- `npm run lint` — check source files with ESLint.

## Animation Learning Goals

The project provides a place to practise frontend motion concepts such as:

- Animating elements between visual states.
- Coordinating entrance and exit transitions.
- Building smooth interactions without manually managing animation timers.
- Combining animation with responsive layouts.
- Keeping motion purposeful and supportive of the user experience.

These are learning topics rather than a claim that every item is already implemented.

## Development Checklist

Before pushing changes, run:

```bash
npm run lint
npm run build
```

Keep components focused, prefer reusable animation patterns, and ensure that motion does not make the interface difficult to use.

## Author

**Shahab Uddin** — [GitHub profile](https://github.com/shahabuddincodes).

## Motion and Accessibility

Animation should communicate hierarchy or state changes rather than distract. Prefer short, consistent transitions and avoid animating large numbers of elements at once.

Consider reduced-motion preferences when implementing transitions. Important content and controls should remain usable when animation is reduced or disabled.

## Suggested Next Steps

- Keep animation variants reusable where patterns repeat.
- Check layouts at mobile and desktop widths.
- Test interactive elements with keyboard navigation.
- Run the lint and production build commands before publishing.

