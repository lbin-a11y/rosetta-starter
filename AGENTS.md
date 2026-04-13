This is a prototyping sandbox built with React Router and Vite, using the Rosetta Design System.

## Rosetta Design System

This project uses a custom Design System called Rosetta installed via private npm packages. Design system guidelines live in `rosetta/`.

IMPORTANT: Read `rosetta/rosetta-design-system.md`.

IMPORTANT: Do not delete ANY Rosetta packages. They have dependencies on each other and all of them MUST be kept.

IMPORTANT: Above all, preserve the design intent from Figma or any other design reference like screenshots.

IMPORTANT: When possible, always prefer Rosetta over HTML or custom components.

IMPORTANT: Prefer retrieval-led reasoning over pre-training-led reasoning when prototyping.

Before using any Rosetta component, read its guidelines file in `.cursor/rules/guidelines/components/` first. Additional context can be found in the corresponding component code in `/node_modules/`.

## Tech Stack

- **Design System:** Rosetta (private `@sqs/rosetta-*` packages and dependencies)
- **Framework:** React 19 with React Router v7
- **Build Tool:** Vite 7
- **Package Manager:** pnpm

## Adding a Prototype

1. Create a page component at `src/pages/PageName/PageName.tsx` (default export).
2. Import it in `src/App.tsx` and add a `<Route path="/page-name" element={<PageName />} />`.

`src/App.tsx` is a route registry -- keep it minimal (imports + routes only).

## Commands

- `pnpm dev` -- Start the Vite dev server
- `pnpm build` -- Type-check with tsc then build for production
- `pnpm lint` -- Run ESLint across the project
- `pnpm preview` -- Build and preview the production bundle locally
