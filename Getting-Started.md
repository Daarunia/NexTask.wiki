# Getting Started

This page walks you through setting up NexTask on your machine, running it in development, and understanding what happens on first launch.

For a compact command cheat-sheet, see [[Useful Commands]]. For how the pieces fit together, see [[Architecture]].

## Prerequisites

Make sure you have the following installed:

| Tool | Version | Notes |
| --- | --- | --- |
| **Node.js** | `24.x` | The project pins `engines.node` to `24.x`. |
| **npm** | `12+` | Declared as the `packageManager`. |
| **C++ build tools** | — | Required to compile native modules (`better-sqlite3`) against Electron. On Windows, install the "Desktop development with C++" workload; on Linux, `build-essential`; on macOS, the Xcode Command Line Tools. |

## 1. Clone the repository

```bash
git clone https://github.com/Daarunia/NexTask
cd NexTask
```

## 2. Install dependencies

```bash
npm install
```

This also runs Husky's `prepare` script to install the Git hooks (see [[Contributing]]).

## 3. Create the environment file

NexTask reads a `.env` file for a couple of renderer-side variables. Copy the template:

```bash
cp .env.template .env
```

Default contents:

```dotenv
VITE_BASE_URL="http://localhost:3000"   # base URL of the embedded Fastify API
VITE_LOG_LEVEL="debug"                  # error | warn | debug | trace
```

See [[Configuration]] for the full list of settings.

## 4. Rebuild native modules (if needed)

`better-sqlite3` is a native module and must be compiled against the Electron runtime. If you hit an error mentioning `NODE_MODULE_VERSION` or a broken `better-sqlite3`, run:

```bash
npm run rebuild
```

This is typically only needed after installing dependencies or upgrading Electron. It requires the C++ build tools listed above.

## 5. Run in development

```bash
npm run dev
```

This single command (`scripts/dev-server.js`) does a lot:

1. Sets `NODE_ENV=development` and loads `.env`.
2. Starts the **Vite dev server** for the renderer (default port `8080`), with hot-reload.
3. Compiles the **Electron main process** with TypeScript.
4. Launches **Electron**, pointing the window at the Vite dev server.
5. Watches `src/main` with `chokidar` and **restarts Electron** on any change.

In development the window opens **maximized** with **DevTools open**.

## What happens on first launch

When the app boots (`src/main/main.ts`), in order:

1. **Migrations** run (`setupDatabase()`). In development this is a **no-op** — you are expected to manage the schema yourself with `npx prisma migrate dev`. In a packaged build, a lightweight custom runner applies any pending SQL migrations.
2. **Seeds** run (`applySeeds()`). This runs in **both** dev and prod and is idempotent. On a fresh database it inserts the four default columns:

   > **A faire** · **En cours** · **En attente** · **Terminé**

3. The **Fastify API** starts on `http://localhost:3000`, with **Swagger UI** at `http://localhost:3000/docs`.

See [[Database]] for details on the migration/seed system.

## Development vs. packaged behavior

| Aspect | Development | Packaged (production) |
| --- | --- | --- |
| Renderer source | Vite dev server (`localhost:8080`) | Bundled `renderer/index.html` |
| Database file | `dev.db` in the project root | `app.db` in the OS user-data directory |
| Migrations | Manual (`prisma migrate dev`) | Auto-applied at startup |
| DevTools | Open | Closed |
| Window | Maximized | Default 800×600 |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `better-sqlite3` fails to load / `NODE_MODULE_VERSION` mismatch | `npm run rebuild` |
| Renderer can't reach the API | Check that `VITE_BASE_URL` matches the Fastify port (`3000`) and that the API started (look for `Fastify API -> http://localhost:3000` in the logs) |
| Vite can't find `.env` | Ensure the file is at the project root — Vite's `envDir` is set explicitly because the renderer root is `src/renderer` |
| Dependencies seem broken | Do a clean install: remove `node_modules` and `package-lock.json`, then `npm install` |
| Want to inspect the DB | `npx prisma studio` |

## Next steps

- Learn the layout: [[Project Structure]]
- Understand the runtime: [[Architecture]]
- Start hacking on the UI: [[Frontend]]
