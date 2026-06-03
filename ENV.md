# Environment Variables

This document lists the environment variables expected by each app and package in the monorepo.

---

## Root

None required at the root level.

---

## `apps/api` (Express backend)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `PORT` | No | `4000` | Port the Express server listens on. |
| `DATABASE_URL` | **Yes** | — | PostgreSQL connection string used by Prisma. |

### Example `apps/api/.env`

```env
PORT=4000
DATABASE_URL=postgresql://user:password@localhost:5432/taskflow
```

---

## `apps/web` (Next.js frontend)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `NEXT_PUBLIC_API_URL` | No | `http://localhost:4000` | Base URL of the TaskFlow API used by client-side code. |

### Example `apps/web/.env`

```env
NEXT_PUBLIC_API_URL=http://localhost:4000
```

---

## `packages/db` (Prisma database)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | **Yes** | — | PostgreSQL connection string. Referenced in `prisma/schema.prisma`. |

### Example `packages/db/.env`

```env
DATABASE_URL=postgresql://user:password@localhost:5432/taskflow
```

---

## Quick Start

Copy the relevant `.env.example` file to `.env` in each app/package directory before running the project:

```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
cp packages/db/.env.example packages/db/.env
```

Then run:

```bash
npm install
npm run dev
```
