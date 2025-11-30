Project design notes

Goals
- Minimalist, modern UI
- Fast local dev with Vite
- Easy to switch from local to hosted persistence
- Accessible light/dark theme
- Small, focused feature set (CRUD posts)

Persistence decision (selected)
- Default persistence is localStorage (client-only). This was chosen to keep the initial scaffold simple and fully functional without any external services or credentials.
- To switch to a hosted backend later, implement the same adapter shape used by the store (load/save/create/update/delete) and inject it at store initialization.

Major decisions
- Vue 3 + Composition API + TypeScript for future safety and readability.
- Pinia for straightforward state management.
- Tailwind CSS for a modern minimalist UI quickly.
- LocalStorage adapter by default to avoid needing credentials or hosting.
- Components are small and composable: PostList, PostItem, PostEditor.
- Router paths: '/', '/new', '/edit/:id'

Theme
- theme stored in localStorage with CSS variables + Tailwind class-based dark support.

Testing & CI
- CI builds and lints. Unit tests can be added if/when needed.
