# Mart Shop — Pakistani-style Online Mart

A vibrant, mobile-first grocery e-commerce app inspired by PandaMart. Customers
browse products, add to cart, and checkout via WhatsApp. An admin panel allows
managing products, viewing orders, updating store settings, and resetting
customer data.

## Stack

- **Monorepo**: pnpm workspace
- **Frontend**: React + Vite + Tailwind v4 + shadcn/radix + wouter + TanStack Query
- **Backend**: Node + Express 5 + pino logging + express-session (cookie auth)
- **Database**: PostgreSQL via Drizzle ORM
- **API contract**: OpenAPI YAML → Orval-generated React Query hooks + Zod schemas

## Artifacts

- `artifacts/shop` — Customer storefront and admin panel (mounted at `/`)
- `artifacts/api-server` — Express API server (`/api/*`)
- `artifacts/mockup-sandbox` — Component prototyping (mounted at `/__mockup`)

## Routes

### Storefront
- `/` Home with hero, search, categories, product grid
- `/category/:slug` Filtered product grid per category
- `/product/:id` Product detail
- `/cart` Cart review
- `/checkout` Checkout form (creates order + WhatsApp deep link)
- `/order-success` Confirmation page

### Admin (cookie-protected)
- `/admin/login` (password: `bilal` by default — override with `ADMIN_PASSWORD`)
- `/admin` Dashboard with stats and "Reset All Customer Data" action
- `/admin/products` CRUD
- `/admin/orders` Orders table
- `/admin/settings` Store settings (storeName, whatsappNumber, currency,
  deliveryFee, minOrder, tagline)

## API Endpoints (`/api`)

Public: `GET /healthz`, `GET /categories`, `GET /products`, `GET /products/:id`,
`POST /orders`, `GET /settings`, `POST /admin/login`, `POST /admin/logout`,
`GET /admin/me`.

Admin: `POST /products`, `PATCH /products/:id`, `DELETE /products/:id`,
`GET /orders`, `DELETE /orders` (reset), `PATCH /settings`, `GET /dashboard`.

## Database

- `categories` (id, name, slug, icon)
- `products` (id, name, description, price, comparePrice, unit, imageUrl,
  categoryId, stock, featured, createdAt)
- `orders` (id, customerName, phone, address, notes, items jsonb, total, status,
  createdAt)
- `settings` (id, storeName, whatsappNumber, currency, deliveryFee, minOrder,
  tagline)

Drizzle migrations are pushed via `pnpm --filter @workspace/db run push`.
Seed script: `pnpm exec tsx artifacts/api-server/src/seed.ts`.

## Environment Variables

- `DATABASE_URL` (provisioned automatically)
- `SESSION_SECRET` (already set — required for admin sessions)
- `ADMIN_PASSWORD` (optional; defaults to `bilal`)

## Notes

- Cart state is persisted to `localStorage` under key `mart-cart`.
- WhatsApp deep link is built server-side in `POST /api/orders` from current
  settings to avoid client tampering.
- All admin routes require a valid session cookie (`mart.sid`).
- Order totals are re-priced server-side from the products table.
