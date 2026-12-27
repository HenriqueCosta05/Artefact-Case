<h1 align="center">ArtefactAI · Tasks</h1>
<h3 align="center">Task manager (CRUD) with Next.js and tRPC in an npm workspaces monorepo</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/tRPC-2596BE?style=for-the-badge&logo=trpc&logoColor=white" alt="tRPC" />
  <img src="https://img.shields.io/badge/TanStack_Start-20232A?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Start" />
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
</p>

A task list with create, edit, delete and infinite scroll. The front end is Next.js 16 (App Router, SSR, TanStack Query) and the back end is a separate tRPC 11 server. Tasks are kept in memory and are lost when the server restarts.

```
.claude/   Claude Code hooks (quality gate)
server/    tRPC back end (TypeScript run natively by Node)
client/    Next.js front end
```

## How it works

![Request flow from the browser through the Next.js rewrite to the tRPC server and its in-memory repository](.github/assets/request-flow.svg)

**Back end (`server/`).** A task has `id` (generated UUID), `titulo` (required), `descricao` (optional) and `dataCriacao`. The `task` router exposes `list`, `byId`, `create`, `update` and `delete`.

- **Validation** uses zod at the boundary. An empty or blank title returns `BAD_REQUEST` with `fieldErrors` per field.
- **Business errors** become `TRPCError`, for example `NOT_FOUND`.
- **Persistence** sits behind the `TaskRepository` interface, so a database can replace the in-memory version without changing the router.

**Front end (`client/`).**

- **List (`/`)** is rendered on the server for each request. The server component prefetches the first page and hydrates the client's infinite query.
- **Scrolling and deleting:** more pages load when the end of the list comes into view (`IntersectionObserver`), with a "load more" button as an alternative. Deleting takes two clicks and reports success or failure.
- **Create and edit (`/tasks/new`, `/tasks/[id]/edit`)** share one form. It shows front-end and back-end errors and disables the button while saving. An unknown id gives a 404.

The user interface text is in Portuguese.

## Setup

You need Node.js 24 or newer (the server runs `.ts` files through type stripping) and npm. PowerShell 7 is only needed for the Claude Code hooks.

Run install at the repository root, never inside `client/` or `server/`, so the workspaces stay linked:

```bash
npm install
SEED_TASKS=30 npm run dev
```

In PowerShell: `$env:SEED_TASKS=30; npm run dev`. The tRPC server starts on `:4000` and Next.js on `:3000`. `SEED_TASKS` is optional and creates sample tasks.

## Scripts

| Script (root) | What it does |
| --- | --- |
| `npm run dev` | tRPC server and Next.js together |
| `npm test` | tests for both workspaces (Vitest) |
| `npm run lint`, `npm run typecheck` | ESLint and `tsc` on both |
| `npm run build` | production build of the client |

Production:

```bash
npm run build
npm run start --workspace server
npm run start --workspace client   # second terminal
```

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `4000` | tRPC server port |
| `SEED_TASKS` | `0` | number of sample tasks |
| `TRPC_SERVER_URL` | `http://localhost:4000/trpc` | server URL seen by Next.js. Read at build time, so set it before `npm run build` |

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `SyntaxError` or `ERR_UNKNOWN_FILE_EXTENSION` starting the server | Node older than 24. Upgrade |
| `EADDRINUSE` on `:3000` or `:4000` | Free the port, or set `PORT` for the server and `TRPC_SERVER_URL` for the client |
| The list says tasks could not be loaded | The tRPC server is down. Use `npm run dev` at the root |
| `Cannot find module '@artefactai/server'` | `npm install` was run inside a workspace. Delete the `node_modules` folders and install at the root |

## Design decisions

- **Separate back-end workspace:** the client imports only the `AppRouter` type, so no server code reaches the browser bundle.
- **Rewrite instead of CORS:** the browser talks to the Next.js origin and the server URL is not exposed.
- **superjson:** `dataCriacao` arrives as a `Date`.
- **Cursor on the sort key** (`dataCriacao:id`): deleting while scrolling neither skips nor repeats items.
- **Fixed time zone** (`America/Sao_Paulo`) so server and browser render identical dates.
- **Validation limits duplicated in the client** for immediate feedback. The server stays the source of truth.

## Quality

Server tests cover the repository (pagination after deletes) and the router. Client tests cover the validation rules and the form. Hooks in `.claude/` check cyclomatic complexity of edited files; they depend on scripts installed outside this repository. The visual identity is in [`client/DESIGN.md`](client/DESIGN.md).
