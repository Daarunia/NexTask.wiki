# Useful Commands

This page lists the most common development commands used in the project.

---

# Project Setup

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Build the project:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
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

---

# Database

Seed the database (if configured):

```bash
npm run prisma:seed
```

---

# Sonar (Code Quality)

Run the Sonar scanner:

```bash
sonar-scanner
```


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

