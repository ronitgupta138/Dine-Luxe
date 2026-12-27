<div align="center">

# Dine-Luxe

### **Full-Stack Restaurant Operating System, Table Reservations & Order Management Platform**

![Next.js 15](docs/badges/nextjs.svg)
![React 19](docs/badges/react.svg)
![TypeScript](docs/badges/typescript.svg)
![Express 4.19](docs/badges/express.svg)
![Prisma 30 models](docs/badges/prisma.svg)
![Redis ioredis](docs/badges/redis.svg)
[![Live App](docs/badges/live.svg)](https://dine-luxe.vercel.app)
[![MIT License](docs/badges/license.svg)](LICENSE)

</div>

> **Live Deployment:** **[`https://dine-luxe.vercel.app`](https://dine-luxe.vercel.app)** — Turborepo monorepo (`frontend`, `backend`, `shared`) backed by PostgreSQL (Supabase), Prisma ORM, and Redis (`ioredis`).

---

## Key Features

- **Multi-Branch Restaurant OS:** Branch management, custom branding, drag-and-drop floor layouts (`@dnd-kit`), table merging, and real-time queue entries.
- **Concurrency-Safe Reservations:** Redis distributed locks (`ioredis`) and validation middleware guard table booking endpoints against double-booking races.
- **Ordering, Delivery & Payments:** Digital menu browsing, order lifecycle (`Order` / `OrderItem`), QR codes, coupons, payments, delivery partner assignment, and customer loyalty accounts.
- **Inventory & Operations:** Ingredient recipe tracking, waste logging, branch alerts, staff feedback, support tickets, and audit logs.
- **Security & Observability:** Helmet, HPP, CORS, JWT auth, bcrypt hashing, Redis-backed rate limiting (`express-rate-limit` + `rate-limit-redis`), and Winston/Morgan logging.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Monorepo** | Turborepo (`turbo`), `pnpm@9.12.2` workspaces (`frontend`, `backend`, `shared`) |
| **Frontend** | Next.js 15, React 19, TypeScript, TanStack Query, Framer Motion, `@dnd-kit`, Leaflet, `qrcode.react`, `next-pwa` |
| **Backend** | Node.js, Express 4.19, TypeScript, JWT, `ioredis`, Helmet, HPP, PDFKit, Resend, Sharp, Winston |
| **Data** | PostgreSQL (Supabase), Prisma ORM (**30 relational models**), Redis |
| **Tests** | `node tests/reservation.test.js` + backend smoke tests (`smoke:test`) |

---

## Workspace Structure

```text
Dine-Luxe/
├── frontend/      # Next.js 15 + React 19 PWA client & dashboards
├── backend/       # Express 4 + TypeScript REST API
├── shared/        # Shared types, schemas & utilities
├── prisma/        # Prisma schema (30 models) & config
├── supabase/      # Supabase configuration
├── tests/         # Automated reservation & lock-safety tests
└── docs/          # Architecture notes & local SVG badges
```

---

## Quick Start

```bash
# Install dependencies (pnpm workspace)
pnpm install

# Configure environment variables
cp .env.example .env

# Run all workspace dev servers via Turborepo
pnpm dev

# Run tests, typecheck & build
pnpm test
pnpm typecheck
pnpm build
```

---

## License

Open-source under the [MIT License](LICENSE).
