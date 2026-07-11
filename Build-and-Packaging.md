# Build and Packaging

How NexTask goes from TypeScript source to a running dev app, and to a distributable desktop installer. The pipeline is driven by custom Node scripts in `scripts/` plus `electron-builder`.

## Overview

There are three distinct build "surfaces":

1. The **main process** (`src/main`) — compiled with TypeScript.
2. The **preload** (`src/main/preload`) — compiled with TypeScript.
3. The **renderer** (`src/renderer`) — bundled with Vite.

Compiled output lands in `build/` (git-ignored). Packaged installers land in `dist/`.

## Development: `npm run dev`

Runs `scripts/dev-server.js`, which orchestrates a live-reloading environment:

```mermaid
flowchart TD
    A["npm run dev"] --> B["Set NODE_ENV=development, load .env"]
    B --> C["Start Vite dev server (renderer, :8080)"]
    C --> D["Compile main (tsc)"]
    D --> E["Copy static files → build/main/static"]
    E --> F["Launch Electron with rendererPort arg"]
    F --> G["chokidar watches src/main"]
    G -- "on change" --> H["Restart Electron"]
```

Notes:
- The renderer port is read from the Vite server and passed to Electron as `process.argv[2]`; the main process loads `http://localhost:<port>`.
- Only `src/main` is watched for restarts — renderer changes hot-reload through Vite.
- `tsc` doesn't copy non-TS assets, so the script manually copies `static/` into `build/main`.

## Compile only: `npm run build:dev`

Runs `scripts/build.js` (no packaging):

```mermaid
flowchart TD
    A["npm run build:dev"] --> B["Remove build/"]
    B --> C["Compile main (tsc → build/main)"]
    C --> D["Compile preload (tsc)"]
    D --> E["Build renderer (Vite, production → build/renderer)"]
    E --> F["Ready for electron-builder"]
```

This is the compilation step that every packaging command runs first.

## Package: `npm run build` (+ per-platform)

`npm run build` = `node scripts/build.js && electron-builder`. The platform-specific scripts pass a target flag:

| Command | Output |
| --- | --- |
| `npm run build` | Compile + package for the current platform |
| `npm run build:win` | Windows — `nsis` installer + `zip` |
| `npm run build:mac` | macOS |
| `npm run build:linux` | Linux — `snap` |

Installers are written to `dist/`.

## What gets packaged

From `electron-builder.json`:

**Bundled into the app (`files`):**
- `build/main` → `main`
- `src/main/static` → `static`
- `build/renderer` → `renderer`

**Shipped as extra resources (`extraResources`)** — needed by the runtime migration/seed system:
- `build/main/prisma` → `prisma` (the generated Prisma client)
- `src/main/prisma/migrations` → `prisma/migrations`
- `src/main/prisma/seeds` → `prisma/seeds`

At startup, the packaged app applies any pending migrations and runs seeds from these resource folders (see [[Database]]).

## Native modules

`better-sqlite3` is a native module and must match the Electron ABI. If a packaged or freshly-installed app fails to load it:

```bash
npm run rebuild   # @electron/rebuild
```

This requires the C++ build tools (see [[Getting Started]]).

## Bundle analysis

The Vite build runs `rollup-plugin-visualizer`, which writes an interactive bundle-size report to **`dist/bundle-analysis.html`** and opens it automatically after a renderer build.

## Related pages

- Environment & packaging settings: [[Configuration]]
- The scripts in context: [[Project Structure]]
- Command cheat-sheet: [[Useful Commands]]
