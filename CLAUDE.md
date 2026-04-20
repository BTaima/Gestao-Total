# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start Vite dev server on port 8080
npm run build     # Production build to dist/
npm run lint      # ESLint check
npm run preview   # Preview production build locally
```

There is no test framework configured in this project.

## Architecture

**Gestao-Total** is a mobile-first SPA for multi-role business management (hairdressers, trainers, therapists, etc.) targeting Brazilian users. All UI text is in Portuguese (pt-BR).

### Tech Stack
- **React 18 + TypeScript** (strict: false, permissive type checking)
- **Vite** with path alias `@/*` → `src/*`
- **Tailwind CSS** + **Shadcn/UI** (Radix-based components in `src/components/ui/`)
- **Supabase** for auth and PostgreSQL database
- **TanStack React Query** for data caching
- **React Router v6** for routing
- **React Hook Form + Zod** for form validation

### State Management
All global state lives in `src/context/AppContext.tsx` (~1200 lines). This single context manages authentication, all entity CRUD operations, and business logic. It exposes: `usuario`, `clientes`, `agendamentos`, `servicos`, `transacoes`, `lembretes`, `profissionais`, `avaliacoes`, `bloqueios`, and methods to manipulate them. Data is persisted to Supabase.

### Routing & Roles
`src/App.tsx` sets up role-based routing for three user types defined in `TipoUsuario`:
- **administrador** — full access at `/administrador/*` (dashboard, agenda, clients, finances, staff, settings, reports)
- **profissional** — limited routes (agenda, profile, reviews)
- **cliente** — booking-facing routes at `/cliente/*` (home, book, my-appointments, link)

After login, users are redirected based on their `tipo` and `setupCompleto` flag.

### Data Model
Core entities are defined in `src/types/index.ts`: `Usuario`, `Estabelecimento`, `Cliente`, `Profissional`, `Agendamento`, `Servico`, `Transacao`, `Lembrete`, `Avaliacao`, `Bloqueio`, `Notificacao`. The Supabase auto-generated types live in `src/integrations/supabase/types.ts`.

### Supabase Integration
Client is initialized in `src/integrations/supabase/client.ts`. Auth uses localStorage persistence with auto-refresh. The anon key is intentionally public (client-side SDK pattern).

### Design System
- Theme colors (purple primary, pink secondary) are defined as CSS variables in `src/index.css`
- Dark mode is class-based (toggle `dark` on `<html>`)
- Mobile navigation uses `src/components/common/BottomNav.tsx` + FAB pattern
- Shadcn components are pre-installed in `src/components/ui/` — add new ones with `npx shadcn-ui@latest add <component>`

### Project Origin
This project was scaffolded via [Lovable](https://lovable.dev). The Lovable web editor auto-commits changes to this repo, so commit history may include editor-generated commits.
