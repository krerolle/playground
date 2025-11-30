# Minimalist Vue Blog (playground)

A simple, modern, minimalist blog UI built with Vue 3, Vite, TypeScript, Pinia and Tailwind CSS. The app supports creating, editing and deleting posts, and includes a light/dark theme toggle.

Persistence
- Default/selected: localStorage (client-only).
- The store uses a small adapter pattern so you can swap localStorage for a hosted backend (Supabase, Firebase, or a REST API) later without changing components. See DESIGN.md.

Features
- Create, edit and delete posts
- Minimalist responsive design
- Light and dark modes
- Client-side persistence (localStorage by default)
- GitHub Actions CI for lint & build

Quick start (local)
1. Clone the repo
2. Install dependencies:
   - npm install
3. Run dev server:
   - npm run dev
4. Build:
   - npm run build
5. Preview production build:
   - npm run preview

Scripts
- dev: run Vite dev server
- build: build for production
- preview: preview the production build locally
- lint: run ESLint (configured)
- format: run Prettier (if configured)

Design & Extensibility
- The store is implemented with Pinia and uses an adapter layer so persistence can be replaced by a remote backend (Supabase/Firebase/REST) later without changing components.
- Styling is Tailwind-first for quick iteration and a clean minimalist aesthetic.

CI
A simple GitHub Actions workflow runs on push and PRs to main, installing dependencies, running lint, and building the app.

Next steps
- If you later want a hosted backend, tell me which option and I will add an adapter and integration instructions.
- Decide whether posts should support Markdown (currently plain text).
- Optionally add user authentication (Supabase / Firebase) if you want per-user posts.

See DESIGN.md for implementation notes and decisions.
