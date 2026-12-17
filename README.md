# GearUp (JatraGear) — Backend API

Express 5 + TypeScript + Prisma 7 + PostgreSQL REST API for the **GearUp** sports and outdoor equipment rental platform, supporting Customer, Provider, and Admin roles, gear catalog management, rental order lifecycles, reviews, Cloudinary uploads, and Stripe payments.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture & Data Model](#architecture--data-model)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Endpoints](#api-endpoints)
- [Known Limitations & Security Note](#known-limitations--security-note)

## Key Features

- **JWT Authentication & Roles** (`src/modules/auth/`, `src/modules/user/`): Registration (rate-limited at 10 req/hr), login, refresh token rotation, logout, profile get/update, and Admin user management (`Admin`, `Customer`, `Provider`).
- **Categories & Gear Catalog** (`src/modules/category/`, `src/modules/gear/`): Public category and gear browsing, Provider gear CRUD, and Admin category/gear management.
- **Rental Order Lifecycle** (`src/modules/rental/`): Customer rental placement and history (`PLACED -> CONFIRMED -> PAID -> PICKED_UP -> RETURNED | CANCELLED`), Provider order management, and Admin rental oversight.
- **Stripe Payments** (`src/modules/payment/`): Stripe PaymentIntent creation (`bdt` currency), raw-body webhook handling (`/api/payment/webhook`), payment confirmation (with optional mock confirmation in non-production or when `ALLOW_MOCK_PAYMENTS=true`), and payment history.
- **Media & Reviews** (`src/modules/review/`): Cloudinary image uploads via `multer` (`POST /api/upload`) and customer gear reviews.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Runtime & Language** | Node.js (ESM), TypeScript 6 (`tsx` in dev) |
| **Framework** | Express 5 (`express@5.2.1`), Helmet, CORS, `cookie-parser`, `express-rate-limit`, Morgan |
| **Database & ORM** | PostgreSQL (`pg`), Prisma 7 (`@prisma/adapter-pg`) |
| **Auth & Validation** | `jsonwebtoken`, `bcryptjs`, Zod 4 |
| **Payments & Media** | Stripe (`stripe@22`), Cloudinary, Multer |
| **Deployment** | Vercel (`vercel.json` -> `src/app.ts`) |

## Architecture & Data Model

```mermaid
flowchart LR
    Client["GearUp Frontend"] --> Express["Express 5 (src/app.ts, /api/*)"]
    Express --> Webhook["POST /api/payment/webhook (express.raw)"]
    Express --> Modules["auth, user, category, gear, rental, payment, review"]
    Modules --> Prisma["Prisma 7 (@prisma/adapter-pg)"]
    Prisma --> PG[("PostgreSQL")]
    Modules --> Ext["Stripe / Cloudinary"]
```

### Prisma Models (`prisma/schema/*.prisma`)

`User`, `Category`, `GearItem`, `RentalOrder`, `Payment`, and `Review`.

## Repository Structure

```text
.
├── prisma/schema/           # Multi-file Prisma 7 schema
├── src/
│   ├── app.ts               # Express app, Helmet, CORS, rate limiting, and /api routes
│   ├── server.ts            # Prisma connect and HTTP listener
│   ├── config/index.ts      # Environment configuration
│   └── modules/             # auth, user, category, gear, rental, payment, review
├── vercel.json              # Vercel deployment config
└── .env.example
```

## Prerequisites

- **Node.js** `20+`
- **PostgreSQL** database
- **Stripe** and **Cloudinary** credentials

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/jatragear-backend.git
cd jatragear-backend
cp .env.example .env
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
```

## Environment Variables

Defined in `.env.example` and `src/config/index.ts`:

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `PORT` | No | HTTP server port |
| `APP_URL` | Yes | Allowed frontend CORS origin |
| `BCRYPT_SALT_ROUNDS` | No | Password hashing salt rounds |
| `JWT_ACCESS_SECRET` | Yes | Secret for signing access tokens |
| `JWT_REFRESH_SECRET` | Yes | Secret for signing refresh tokens |
| `JWT_ACCESS_EXPIRATION` | No | Access token TTL |
| `JWT_REFRESH_EXPIRATION` | No | Refresh token TTL |
| `STRIPE_SECRET_KEY` | Yes | Stripe secret API key |
| `STRIPE_WEBHOOK_SECRET` | Yes | Stripe webhook signing secret |
| `STRIPE_PRICE_ID` | No | Stripe price ID |
| `STRIPE_PRODUCT_ID` | No | Stripe product ID (listed in `.env.example`) |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |
| `ALLOW_MOCK_PAYMENTS` | No | Set to `true` to allow `mock_` payment confirmation |
| `NODE_ENV` | No | `development` or `production` |

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `tsx watch src/server.ts` | Start dev server with watch mode |
| `build` | `prisma generate && tsc` | Generate Prisma client and compile TypeScript |
| `vercel-build` | — | Vercel build hook |
| `start` | `node dist/server.js` | Run compiled production build |
| `stripe:webhook` | — | Local Stripe webhook forwarding helper |
| `test` | — | Placeholder (no automated test suite implemented) |

## API Endpoints

All endpoints are mounted under `/api`:

- **Auth & Users**: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/refresh-token`, `POST /api/auth/logout`, `GET /api/auth/me`, `PUT /api/auth/me`, `POST /api/upload`, `GET /api/admin/users`, `PATCH /api/admin/users/:id`
- **Categories & Gear**: `GET /api/categories`, `POST/PUT/DELETE /api/categories`, `GET /api/gear`, `GET /api/gear/:id`, `POST/PUT/DELETE /api/provider/gear`, `GET /api/admin/gear`
- **Rentals & Reviews**: `POST/GET /api/rentals`, `GET /api/rentals/:id`, `GET /api/provider/orders`, `PATCH /api/provider/orders/:id`, `GET /api/admin/rentals`, `POST /api/reviews`
- **Payments**: `POST /api/payment/webhook`, `POST /api/payments/create`, `POST /api/payments/confirm`, `GET /api/payments`, `GET /api/payments/:id`

## Known Limitations

- **No Automated Tests**: `npm test` is unimplemented.
- **Payment Gateway Scope**: Only Stripe is implemented (SSLCommerz is not implemented).
