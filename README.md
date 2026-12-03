# POS Bazar

Point-of-sale app for bazaar cashiers. Manage a product catalog, take orders, record payments (cash, QRIS, or transfer), print receipts, and review a sales summary. If a request to the API fails, the client keeps working from browser `localStorage`.

**Live demo (static client):** https://fiastaraa.github.io/pos_bazar/

The GitHub Pages demo is the frontend only. It is built without `VITE_API_URL`, so API calls stay on the page origin and fall back to `localStorage`. Product and order APIs run locally (see below).

## Tech stack

| Layer | Stack |
| --- | --- |
| Client | React 18, Vite 5, TypeScript, Tailwind CSS, Axios, Lucide React |
| Server | Express, TypeScript, Prisma, PostgreSQL, Zod, Multer, ExcelJS, Bun |
| Deploy | GitHub Pages (client), local or self-hosted API on port 5000 |

GitHub Pages builds the client with Node.js 20 and npm (`.github/workflows/deploy.yml`). Local `client/` and `server/` scripts and lockfiles use Bun.

## What's in the repo

```
pos_bazar/
├── client/          # Vite + React POS UI
│   ├── src/pages/   # PosPage, ProductsPage, SummaryPage
│   └── src/components/  # Cart, payment, receipt, product card, header
└── server/          # Express API
    ├── prisma/      # schema + seed
    └── src/         # routes for products, orders, summary, uploads
```

Client pages: cashier POS, product admin, and sales summary. Server routes are mounted at `/api/products`, `/api/orders`, `/api/summary` (daily summary and Excel export), and `/api/upload` (product image as a base64 data URL). `GET /api/health` is a health check.

## Prerequisites

- [Bun](https://bun.sh/) for local install and scripts (`client/bun.lock` and `server/bun.lock`; server scripts call `bun`)
- PostgreSQL
- Node.js 20 if you are reproducing the GitHub Pages client build (`npm install` and `npm run build` in `client/`)

## Run the server

```bash
cd server
cp .env.example .env
# Edit DATABASE_URL if your Postgres credentials differ.
# .env.example sets:
#   PORT=5000
#   DATABASE_URL="postgresql://postgres:postgres@localhost:5432/bazar_pos?schema=public"
# PORT is optional; src/index.ts defaults to 5000 when it is unset.

bun install
bunx prisma generate
bunx prisma db push
bun prisma/seed.ts
bun --watch src/index.ts
```

Do not commit `server/.env`. It is listed in the root `.gitignore`.

Useful scripts from `server/package.json`:

- `bun run dev` — `bun --watch src/index.ts`
- `bun run start` — `bun src/index.ts` (runs TypeScript source with Bun, not `dist/`)
- `bun run build` — `tsc` (emits JavaScript to `server/dist`)
- `bun run prisma:generate` — `bunx prisma generate`
- `bun run prisma:push` — `bunx prisma db push`
- `bun run prisma:seed` — `bun prisma/seed.ts`
- `bun run prisma:studio` — `bunx prisma studio`

The API listens on **http://localhost:5000**. Prisma reads `DATABASE_URL`. `NODE_ENV=development` turns on Prisma query logging; it is not required to start the server.

## Run the client

```bash
cd client
bun install
bun run dev
```

Scripts from `client/package.json`:

- `bun run dev` — Vite dev server
- `bun run build` — `tsc -b && vite build`
- `bun run preview` — `vite preview`

`client/vite.config.ts` sets the dev server to **http://localhost:3000** and proxies `/api` and `/uploads` to `http://localhost:5000`. With the server running, leave `VITE_API_URL` unset so the client calls `/api` and uses that proxy.

To point the client at another API origin, set `VITE_API_URL` to the origin only (no `/api` suffix). `client/src/services/api.ts` requests `${VITE_API_URL}/api`.

## Author

Fiastara Seikha Arthanev
