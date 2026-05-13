# Airnet Computers

A full-stack internet café management web application for Airnet Computers, Basavakalyan, Karnataka. It provides digital government services, banking tools (passbook generator), and customer record management.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/airnet run dev` — run the React frontend
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Wouter, TanStack Query, shadcn/ui, Tailwind CSS
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- PDF/image: html2canvas + jsPDF
- Excel export: xlsx

## Where things live

- `lib/api-spec/openapi.yaml` — API contract source of truth
- `lib/db/src/schema/services.ts` — services table
- `lib/db/src/schema/records.ts` — customer records table
- `artifacts/api-server/src/routes/services.ts` — services API routes
- `artifacts/api-server/src/routes/records.ts` — records API routes
- `artifacts/airnet/src/pages/` — all frontend pages
- `artifacts/airnet/src/components/layout.tsx` — shared navbar + footer
- `attached_assets/Logo_4_1778335087539.png` — Airnet logo (referenced via @assets alias)

## Architecture decisions

- OpenAPI-first: all contracts in `lib/api-spec/openapi.yaml`, codegen produces React Query hooks and Zod schemas
- Preloaded services are seeded on first API boot if DB is empty
- Passbook card is rendered in-DOM and captured via html2canvas for PDF/PNG download
- Balance amount is auto-calculated (total - paid) on the frontend form
- Customer IDs are 10-digit random numbers generated server-side on record creation

## Product

- **Home**: Hero with branding, service highlights, contact details, banking partner links
- **Services**: Clickable cards for 20+ government portals; add/remove custom services
- **Banking**: Quick links to banking portals, IndusInd account opening, full passbook generator with live preview, PDF/PNG/Print download
- **Records**: Customer record entry with auto-calculated balance, searchable table, delete with confirmation, Excel export

## User preferences

- Primary color: #032e60 (dark navy)
- Navbar: white text, Arial Bold
- Logo: attached_assets/Logo_4_1778335087539.png
- Passbook auto-filled fields: IFSC INDB0000058, MICR 580234002, Branch Hubli, Merchant ID I0027559

## Gotchas

- Preloaded services are seeded only if the services table is empty on boot
- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec changes before touching route types

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
