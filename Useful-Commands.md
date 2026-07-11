# Useful Commands

This page lists the most common development commands used in the project. For the reasoning behind them, follow the links to the deep-dive pages: [[Getting Started]], [[Build and Packaging]], [[Testing]] and [[Database]].

---

# Project Setup

Install dependencies:

```bash
npm install
```

Run the development server (starts Vite **and** Electron together, with hot-reload):

```bash
npm run dev
```

Rebuild native modules (e.g. `better-sqlite3`) against the current Electron version.
Required after installing dependencies or upgrading Electron — needs the C++ build tools installed:

```bash
npm run rebuild
```

Type-check the main process without emitting files:

```bash
npm run typecheck
```

---

# Build

Full production build (compiles the app, then packages it with electron-builder):

```bash
npm run build
```

Compile only, without packaging:

```bash
npm run build:dev
```

Package for a specific platform:

```bash
npm run build:win
npm run build:mac
npm run build:linux
```

---

# Testing

Run the Playwright end-to-end tests:

```bash
npm test
```

Run the tests in interactive UI mode:

```bash
npm run test:ui
```

---

# Prisma Commands

Generate the Prisma client:

```bash
npx prisma generate
```

Create and apply a new migration during development:

```bash
npx prisma migrate dev
```

Create a migration without applying it:

```bash
npx prisma migrate dev --create-only
```

Apply migrations in production:

```bash
npx prisma migrate deploy
```

Open Prisma Studio (database GUI):

```bash
npx prisma studio
```

Reset the database (⚠ deletes all data):

```bash
npx prisma migrate reset
```

> **Note:** the database is **seeded automatically** when the app starts — there is no separate seed command to run.

---

# Sonar (Code Quality)

Run the Sonar scanner:

```bash
npm run sonar
```

---

# Clean Install (useful when dependencies break)

Remove dependencies and reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
```

---

# Environment

Make sure the environment file exists:

```bash
cp .env.template .env
```

---

# Type Checking

Type-check the main process without emitting files:

```bash
npm run typecheck
```

---

# See Also

- [[Getting Started]] — first-time setup, step by step
- [[Build and Packaging]] — what `dev` and `build` actually do
- [[Database]] — the migration & seed system behind the Prisma commands
- [[Contributing]] — Prettier, Husky and the pre-commit checks
