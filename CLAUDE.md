# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start Vite dev server (hot reload)
npm run build     # Production build
npm run preview   # Preview production build locally
npm run lint      # Run ESLint
```

## Architecture

This is a React 19 + Vite educational project for a CircuitStream front-end development course (Lesson 2: JSX Expressions).

**Entry point:** `index.html` → `src/main.jsx` → `src/App.jsx` → component

**Current render tree:**
- `App.jsx` renders `JSX_Expressions_Interactive_Lesson.jsx` — a multi-step interactive lesson using `useState` to track the current lesson step, user code input, and output. Lesson content (concept text, starter code, solutions) is defined as a `lessons` array inside the component.
- `JSXExpressionChallenges.jsx` exists in `src/components/` but is **not currently imported or rendered** in `App.jsx`. It is a separate coding challenge component with scoring, hints, and answer reveal functionality.

**Icons:** `lucide-react` is used throughout both components for UI icons.

## ESLint Rules

`no-unused-vars` is set to error, but **PascalCase variables (e.g., component names) are exempt** via `varsIgnorePattern: '^[A-Z_]'`. This means imported React components that aren't explicitly used in JSX will not trigger a lint error.
