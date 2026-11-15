# POS and Inventory Management System — Project Handbook

> Owner: `vaishnavsawant1994-stack` · Repository: `POS-management-system` · Reviewed: 15 November 2026  
> Documentation maturity: repo/source/manifest inspection; **not** an independent live release certification.

## Project overview and audience
Retail point-of-sale and inventory operations platform, covering checkout, products, stock, warehouses, receipts, payments and management reporting.

**Intended users:** Retail store operators, cashiers and inventory/finance administrators.

## Main features / user journeys
1. Product/category and warehouse inventory workflows.
2. Checkout, billing, payments and receipts.
3. Stock movement, sales reporting and dashboards.
4. Barcode/QR and provider integration foundations.

These items are code areas and project goals; individual end-to-end flows must be qualified separately.

## Architecture, stack and repository layout
Full-stack `frontend/` React/Vite/TypeScript and `backend/` Express/TypeScript with Prisma/PostgreSQL/Neon support. Docker Compose and `artifacts/` included. Backend provider packages alone do not prove configured payment/email/AI integrations.

## What is actually qualified or still outstanding
Runnable full-stack development foundation, not a certified retail or tax-compliant financial system. Verified payment settlement, stock locking, returns and reporting correctness require integration evidence.

Source code and historical QA reports are distinct from passing current CI, real integrations, live deployment and production acceptance.

## Installation and developer operations
Follow README's Docker Compose workflow in an isolated environment; inspect frontend and backend package scripts and `.env` templates before running migrations. Record test results for stock/cash invariants.

Before running migrations, scripts or providers, verify environment, branches, private credentials, target database and rollback. Do not use actual user/customer records in unqualified development.

## Security and quality requirements
- Enforce cashier/admin role limits and immutable transaction/audit records.
- Protect inventory from double-sale/race conditions.
- Never use sample tax, invoice or payment logic as legally certified.
Release acceptance also requires role/session auditing, dependency/security review, accessible interaction, observability, backups, restore and a controlled rollback where applicable.

## Prioritized roadmap
1. Publish data flow and API contract for checkout/stock/returns.
2. Add concurrency, idempotency and refund tests.
3. Qualify payment gateway and receipt delivery separately.
4. Document backups, reconciliation and safe upgrades.

## Source-of-truth documents
- [`README.md`](../README.md)
- [`backend/`](../backend/)
- [`frontend/`](../frontend/)
- [`docker-compose.yml`](../docker-compose.yml)

**Maintenance:** Revisit this guide when functional implementation, project boundaries or deployment gates change. For precise status, read qualified exact-commit test and release artifacts.
