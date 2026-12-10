# Crete Chem — Construction Chemicals Catalog & Admin Dashboard

A clean, Vercel-ready Next.js + PostgreSQL (Prisma) single-page catalog landing page and authenticated Admin Dashboard for **Crete Chem** (*We Understand Concrete*).

## Features

- **Single-Page Product Catalog**: Visitors browse products organized under **Services → Subcategories → Products**, with service tabs, subcategory filter pills, and instant search.
- **Direct WhatsApp Quotation & Google Maps Directions**: Every general CTA and product card opens WhatsApp (`+923008548956`) pre-filled with `"I want a quotation of your products"`, and Directions buttons open your Google Maps address.
- **Protected Admin Dashboard (`/admin`)**:
  - Secure email/password login (`bcryptjs` + signed HTTP-only JWT cookie).
  - Full CRUD for **Services**, **Subcategories**, and **Products** (including product image upload or URL).
  - **Settings & Maps** tab to update WhatsApp number, quote message, street address, Google Maps URL, and admin password live.
- **Zero-Friction Vercel + Prisma Bootstrap**:
  - Includes `binaryTargets = ["native", "rhel-openssl-3.0.x"]` and Next.js `outputFileTracingIncludes` so Vercel serverless functions bundle the Prisma Linux query engine reliably.
  - Builds cleanly with `prisma generate && next build` (no database connection required during build).
  - Automatically detects `DATABASE_URL`, `POSTGRES_PRISMA_URL`, `POSTGRES_URL`, or `NEON_DATABASE_URL`, creates PostgreSQL tables idempotently on first visit, and seeds all 5 services, 25 subcategories, initial products, site settings, and admin user.

## Deploying to Vercel

1. Push this repository to GitHub and import it into [Vercel](https://vercel.com).
2. In your Vercel project, go to **Storage → Create Database → Neon Postgres** (or connect any PostgreSQL database like Supabase/Railway). This sets `DATABASE_URL` (or `POSTGRES_PRISMA_URL`).
3. Under **Project Settings → Environment Variables**, add:
   - `DATABASE_URL` *(auto-set when connecting Neon / Vercel Postgres)*
   - `JWT_SECRET` *(any long random string)*
   - `ADMIN_EMAIL` *(optional, defaults to `admin@cretechem.com`)*
   - `ADMIN_PASSWORD` *(optional, defaults to `CreteChem@2026`)*
4. Deploy! No manual `prisma db push` is required — tables and initial data initialize automatically on the first request.

### Default Admin Credentials
- **Email**: `admin@cretechem.com`
- **Password**: `CreteChem@2026`

## Local Development

1. Ensure PostgreSQL is running and `.env` is configured (see `.env.example`).
2. Run:
   ```bash
   npm install
   npm run dev
   ```
3. Visit `http://localhost:3000` (landing page) and `http://localhost:3000/admin` (admin dashboard).
