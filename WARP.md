# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Common commands

### Setup
- Install deps (uses `pnpm` under the hood via @antfu/ni):
  - `ni`

### Build
- Build the publishable packages (Turbo + an extra build step for `grab`):
  - `nr build`

### Dev
- Run package dev watchers via Turbo:
  - `nr dev`
- Run a specific package in dev mode:
  - `pnpm --filter react-grab dev`
  - `pnpm --filter @react-grab/cli dev`
  - `pnpm --filter @react-grab/cursor dev`
- Playgrounds / demos (useful for manual testing):
  - `pnpm --filter @react-grab/vite-playground dev`
  - `pnpm --filter @react-grab/next-playground dev`
  - `pnpm --filter @react-grab/website dev`
  - Agent playground (starts a provider server + runs a Vite app):
    - `pnpm --filter @react-grab/agent-playground dev:claude`
    - `pnpm --filter @react-grab/agent-playground dev:cursor`

### Lint / format
- Lint (repo root delegates to `react-grab`):
  - `nr lint`
  - `nr lint:fix`
- Lint + formatting checks:
  - `nr check`
- Format:
  - `nr format`

### Tests
- Run CLI tests (Vitest):
  - `pnpm --filter @react-grab/cli test`
- Run a single test file:
  - `pnpm --filter @react-grab/cli test -- test/install.test.ts`
- Run a single test by name:
  - `pnpm --filter @react-grab/cli test -- -t "detect"`

### Changesets / publishing
- Add a changeset (for changes affecting published packages):
  - `nr changeset`
- Version packages:
  - `nr version`
- Publish (builds first):
  - `nr release`

### Web extension
- Dev:
  - `nr extension:dev`
- Build:
  - `nr extension:build`

## Architecture overview (big picture)

### Monorepo layout
- This repo is a `pnpm` workspace (`pnpm-workspace.yaml`) orchestrated by Turborepo (`turbo.json`).
- Most packages emit build artifacts to `dist/` and use `tsup` for bundling.

### Core runtime: `packages/react-grab`
- **Purpose:** browser overlay that lets users “grab” DOM elements and copy a context snippet (HTML preview + source/component info).
- **Entry points:**
  - `packages/react-grab/src/index.ts` auto-initializes a global `window.__REACT_GRAB__` instance and emits `react-grab:init`.
  - `packages/react-grab/src/core.tsx` implements `init()` and the full overlay state machine (pointer tracking, drag selection, copy, keyboard shortcuts, etc.).
- **React/stack introspection:**
  - `packages/react-grab/src/context.ts` uses `bippy` instrumentation to map a host element to an owner stack, then formats it into “element context” text.
  - The formatted snippet is produced by `packages/react-grab/src/utils/generate-snippet.ts` (fan-out over elements, join results).
- **Agent sessions (optional):**
  - `packages/react-grab/src/agent.ts` manages agent sessions (start/resume/abort/undo), persists sessions via `AgentSessionStorage` (typically `sessionStorage`), and streams status updates into the overlay.
  - The public agent surface area is defined by `AgentProvider` / `AgentOptions` in `packages/react-grab/src/types.ts`.

### Package aliasing: `packages/grab`
- **Purpose:** publish the same browser/runtime payload under the npm name `grab`.
- **How it works:** `packages/grab/scripts/build.js` copies `packages/react-grab/dist` into `packages/grab/dist`, rewrites README references, and syncs metadata (version/description/etc.).
- Practical implication: when changing runtime code, ensure `grab` is rebuilt (the root `nr build` does this).

### CLI installer: `packages/cli`
- **Purpose:** interactive installer invoked by users via `npx grab@latest init` (or `npx @react-grab/cli`).
- **Where to look:**
  - `packages/cli/src/cli.ts` is the entry.
  - `packages/cli/src/commands/*` are subcommands.
  - `packages/cli/src/utils/*` contains detection/transforms/templates/diffing used to modify a target project.

### Agent provider packages: `packages/provider-*`
- **Purpose:** bridge the in-browser React Grab overlay to a specific coding agent.
- **Typical shape (see `packages/provider-cursor` as reference):**
  - `src/client.ts`: creates an `AgentProvider` that talks to a local server; also provides `attachAgent()` which waits for `react-grab:init` and calls `api.setAgent(...)`.
  - `src/server.ts`: Node server (HTTP + SSE) that receives element context and forwards it to the underlying agent backend (CLI/SDK), streaming status back.
  - `src/cli.ts`: “quick start” entry that spawns the server as a detached background process.
- **Shared utilities:** providers rely on `@react-grab/utils` (`packages/utils`) for common client/server helpers like SSE streaming, connection checks, and message formatting.

## Repo-specific coding rules (from `AGENTS.md` / `CONTRIBUTING.md`)
- Use `@antfu/ni`: `ni` to install, `nr <script>` to run scripts.
- Prefer TypeScript `interface` over `type`.
- Prefer arrow functions over function declarations.
- Use kebab-case for filenames.
- Use descriptive variable names (avoid 1–2 character shorthands).
- Avoid type casts (`as`) unless absolutely necessary.
- Keep interfaces/types at the global scope.
- Avoid comments unless absolutely necessary; if unavoidable, prefix hacks with `// HACK: reason`.