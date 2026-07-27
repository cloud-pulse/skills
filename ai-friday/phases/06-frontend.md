# Phase 6: Frontend Generation

**Phase Number:** 6 of 10  
**Duration Estimate:** 30–60 minutes  
**Entry Criteria:** Phase 5 (Backend Generation) complete and approved

**Compatibility Note:** This legacy phase maps to `/aifriday frontend` and the `frontend` workflow module. Frontend work now consumes approved artifacts and produces versioned outputs in `.ai-friday/`.

---

## Objective

Generate the complete frontend application following the approved architecture and implementation plan. The frontend includes Vite + React + TypeScript setup, shadcn/ui components, React Query integration, React Router configuration, and feature-specific pages.

---

## Activities

1. **Scaffold Frontend Project**
   - Create Vite + React + TypeScript project structure
   - Configure TailwindCSS
   - Initialize shadcn/ui with `components.json`
   - Create `src/lib/utils.ts` utility

2. **Generate Core Infrastructure**
   - `src/lib/api-client.ts` — Axios-based API client with interceptors
   - `src/lib/constants.ts` — Application constants
   - `src/types/api.ts` — API response/request types
   - `src/types/domain.ts` — Domain model types

3. **Generate Component Library**
   - Base UI components (Button, Input, Card, etc.) using shadcn/ui
   - Layout components (AppLayout, Sidebar, Header)
   - Shared components (DataTable, StatsCard, Form)

4. **Generate Routes**
   - `src/routes/index.tsx` — Route definitions with React Router
   - Public routes (login)
   - Protected routes (dashboard, features)

5. **Generate Feature Modules**
   - For each feature: pages, components, API functions, hooks
   - Handle all states: loading, error, empty, success

6. **Generate Entry Points**
   - `src/main.tsx` — QueryClientProvider, BrowserRouter
   - `src/App.tsx` — Root component
   - `index.html` — HTML entry with proper meta tags

---

## UI Generation Rules

- **Use shadcn/ui components** — Do not invent custom HTML/CSS
- **Use TailwindCSS utility classes** — No custom CSS files
- **Use React Query** for all server state management
- **Use React Router** for all navigation
- **Type everything** — No `any` types in component props
- **Accessibility** — ARIA labels, keyboard navigation, focus management
- **Responsive design** — Mobile-first with Tailwind breakpoints
- **Loading states** — Skeleton components for every page
- **Error states** — Error boundaries and error display components

---

## Deliverables

- Complete frontend directory with all files
- Vite configuration with proxy to backend
- TailwindCSS configuration
- shadcn/ui components.json
- `.env.example` with frontend variables

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| Directory structure matches architecture | 100% match |
| All imports resolve | No missing dependencies |
| API client connects to backend | Proxy configured |
| Routes defined | All pages have routes |
| UI components use shadcn/ui | No custom HTML components |
| User confirms | User agrees frontend is complete |

---

## Guards

- Generate ONE file at a time — wait for user confirmation
- Never invent random HTML — compose from shadcn/ui
- Never use `any` type in props
- Always handle loading, error, and empty states
- After completing, ask: *"Do you approve the frontend generation?"*

---

## Next Phase

→ [Phase 7: Review & Quality Check](07-review.md)

---

## Prompt Reference

Load: `prompts/code-generation.md` for this phase.

Canonical command: `/aifriday frontend`
