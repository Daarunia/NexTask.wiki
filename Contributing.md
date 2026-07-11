# Contributing

Conventions and tooling that keep the codebase consistent. This project is a personal, evolving codebase — these guidelines exist to keep it clean as it grows.

## Before you start

1. Follow [[Getting Started]] to set up your environment.
2. Skim [[Architecture]] and [[Project Structure]] so you know where things live.
3. Run the app (`npm run dev`) and the tests (`npm test`) to confirm a green baseline.

## Coding conventions

- **Language:** TypeScript across main and renderer; Vue **`<script setup>`** with the Composition API.
- **Modules:** the project is ESM (`"type": "module"`); use `import`/`export` and include file extensions where the existing code does.
- **Vue components:** keep them small and single-purpose; lift shared state into a **Pinia store** rather than passing it through many layers.
- **API access:** the renderer must go through a **store action**, never call Axios directly from a component.
- **Match the surrounding style:** comments in this codebase are largely in **French** — follow the convention of the file you're editing.
- **Selectors for tests:** when adding interactive UI, include a `data-testid` so it can be targeted by [[Testing|the e2e tests]].

## Formatting — Prettier

Formatting is enforced by **Prettier** (`.prettierrc.json`) and applied automatically to staged files via **lint-staged**:

```json
"lint-staged": {
  "*.{js,ts,vue,json,md,css}": "prettier --write ."
}
```

You can also format on demand with your editor's Prettier integration.

## Git hooks — Husky

Hooks are installed automatically by the `prepare` script during `npm install`. The **pre-commit** hook runs:

1. **lint-staged** → Prettier on staged files.
2. **`scripts/pre-commit-checks.js`** → a guard that **blocks the commit** if any staged file contains `TODO`, `FIXME`, or `console.log`.

### The `jcp --ignore-checks` escape hatch

The keyword guard is intentionally strict. Two ways a file is exempt:

- Files under `scripts/` and `package.json` are **always skipped**.
- Any file containing the marker string **`jcp --ignore-checks`** is skipped (used by the build/dev scripts themselves).

So: don't commit stray `console.log` or `TODO`/`FIXME` markers in application code. Use the project logger instead of `console.log`:
- Renderer: `getLogger()` (`utils/logger.ts`, `vue-logger-plugin`).
- Main: `electron-log` (`import Logger from 'electron-log'`).

## Type checking

Type-check the main process without emitting files:

```bash
npm run typecheck
```

Each area (`main`, `preload`, `prisma`, `renderer`) has its own `tsconfig.json`.

## Static analysis — SonarQube

If you run a local SonarQube instance (`sonar-project.properties` targets `http://localhost:9000`):

```bash
npm run sonar
```

Project key `nextask`, sources `src`.

## Working with the database

- In **development**, schema changes are made with the Prisma CLI (`npx prisma migrate dev`), **not** the runtime migration runner.
- Add a migration folder under `src/main/prisma/migrations/` and, if it needs default data, a seed file under `src/main/prisma/seeds/`.
- Remember seeds run at **every** startup and must be **idempotent**.

See [[Database]] for the full migration/seed model.

## Suggested workflow

```bash
# 1. Branch
git checkout -b feature/my-change

# 2. Develop with live reload
npm run dev

# 3. Keep types honest
npm run typecheck

# 4. Verify behavior end-to-end
npm test

# 5. Commit (hooks run Prettier + the keyword guard)
git add -p
git commit -m "feat: describe your change"
```

## Pull requests

- Keep changes focused and describe **what** and **why**.
- Make sure `npm run typecheck` and `npm test` pass.
- Update the relevant wiki page if you change behavior, the API, or the data model.

## Related pages

- [[Testing]] — how to run and write tests
- [[Build and Packaging]] — the build pipeline
- [[Useful Commands]] — the full command list
