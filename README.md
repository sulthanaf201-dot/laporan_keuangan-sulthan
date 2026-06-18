# Keuangan Sulthan

Personal finance MVP built with Next.js, Tailwind CSS, shadcn-style components, Next.js API route handlers, Drizzle ORM, Better Auth, and PostgreSQL via Postgres.js.

## Run locally

```bash
npm install
npm run db:migrate
npm run dev
```

Open `http://localhost:3000`.

## Environment

Copy `.env.example` to `.env.local` and set:

```bash
DATABASE_URL="postgres://postgres:postgres@localhost:5432/keuangan_sulthan"
BETTER_AUTH_SECRET="replace-with-at-least-32-random-characters"
BETTER_AUTH_URL="http://localhost:3000"
```

For the Docker setup used in this project:

```bash
DATABASE_URL="postgres://keuangan:keuangan@localhost:55432/keuangan_sulthan"
BETTER_AUTH_URL="http://localhost:3002"
```

## Database

```bash
npm run db:generate
npm run db:migrate
npm run db:seed
npm run db:studio
```

The first migration is in `drizzle/`.

## Docker Postgres

```bash
docker run --name keuangan-sulthan-postgres \
  -e POSTGRES_USER=keuangan \
  -e POSTGRES_PASSWORD=keuangan \
  -e POSTGRES_DB=keuangan_sulthan \
  -p 55432:5432 \
  -d postgres:16
```

## API Routes

- `GET /api/health`
- `GET|POST /api/auth/[...all]`
- `GET|PATCH /api/profile`
- `GET /api/dashboard`
- `GET|POST /api/categories`
- `PATCH|DELETE /api/categories/:id`
- `GET|POST /api/transactions`
- `PATCH|DELETE /api/transactions/:id`
- `GET /api/reports`
