# React Starter

A clean, modern starter template: **React 19 + TypeScript (strict) + Vite 8 + Tailwind CSS v4**, with Vitest + Testing Library, ESLint, and Prettier preconfigured.

## Stack

| Concern     | Choice                                           |
| ----------- | ------------------------------------------------ |
| Framework   | React 19                                         |
| Language    | TypeScript 6 (strict)                            |
| Build / dev | Vite 8 (`@vitejs/plugin-react`)                  |
| Styling     | Tailwind CSS v4 (`@tailwindcss/vite`)            |
| Testing     | Vitest + Testing Library + jsdom                 |
| Linting     | ESLint 10 (flat config) + react-hooks            |
| Formatting  | Prettier (integrated via eslint-config-prettier) |

## Prerequisites

- Node.js 20.19 or newer
- [pnpm](https://pnpm.io) 11 or newer (via Corepack: `corepack enable`)

## Setup

```bash
pnpm install
pnpm dev
```

## Scripts

| Script               | Description                              |
| -------------------- | ---------------------------------------- |
| `pnpm dev`           | Start the Vite dev server with HMR       |
| `pnpm build`         | Type-check (`tsc -b`) and build for prod |
| `pnpm preview`       | Preview the production build locally     |
| `pnpm lint`          | Lint with ESLint                         |
| `pnpm format`        | Format the codebase with Prettier        |
| `pnpm format:check`  | Check formatting without writing         |
| `pnpm typecheck`     | Type-check without emitting              |
| `pnpm test`          | Run the test suite once                  |
| `pnpm test:watch`    | Run tests in watch mode                  |
| `pnpm test:coverage` | Run tests with a coverage report         |

## Project Structure

```
src/
├── App.tsx            # Root component
├── main.tsx           # Entry point — mounts React to #root
├── index.css          # Tailwind entry (@import "tailwindcss")
├── components/        # Reusable UI components (e.g. Button.tsx)
├── lib/               # Framework-agnostic helpers (e.g. cn.ts)
├── test/              # Test setup (Vitest + Testing Library)
└── assets/            # Static assets imported by code
```

### Suggested folders (add as the app grows)

These aren't created yet to keep the template lean. Add them when you need them:

- `pages/` — route-level components
- `api/` — data-fetching clients and request functions
- `store/` — global client state
- `constants/` — shared constant values

## Path alias

`@/` resolves to `src/`, configured in both `vite.config.ts` and `tsconfig.app.json`:

```ts
import { Button } from '@/components/Button'
import { cn } from '@/lib/cn'
```

## Recommended Additions

This starter intentionally omits routing, server-state, and global state so it stays
useful for both small and large projects. Add these when the application needs them:

- **Routing** — [TanStack Router](https://tanstack.com/router) (type-safe, file-based)
- **Server state** — [TanStack Query](https://tanstack.com/query)
- **Client state** — [Zustand](https://zustand-demo.pmnd.rs/)

## Testing

Tests live next to the code they cover (`*.test.ts` / `*.test.tsx`) and run on
Vitest with a jsdom environment. Global setup (matchers + auto-cleanup) is in
`src/test/setup.ts`.

```bash
pnpm test
```

## License

MIT
