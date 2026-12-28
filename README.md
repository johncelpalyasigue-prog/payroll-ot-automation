# Attendance & Overtime Payroll Automation

> **Portfolio Note:** Built as part of internal e-commerce and operations automation tooling (originally committed under company dev account `homecartelmarketing-lgtm`, mirrored here for portfolio review).

Full-stack semi-monthly payroll and attendance console built with **Next.js 15, React 19, TypeScript, and PostgreSQL/Supabase**. Automatically ingests employee Time In / Time Out records from Zoho Forms (via OAuth 2.0, webhooks, or CSV fallback), pairs daily punches, routes overtime and attendance exceptions to HR approval queues, computes pay using a 44-code Philippine day-type rules engine, and exports payroll-ready Excel registers and printable DTR statements.

## Architecture

```mermaid
flowchart LR
    ZF["Zoho Forms\n(OAuth 2.0 / Cron / Webhook / CSV)"] --> ING["Ingestion & Normalizer\nsrc/lib/zoho.ts"]
    ING --> DB[("PostgreSQL / Supabase")]
    DB --> PAIR["Daily Punch Pairer\nsrc/lib/payroll-engine/punch-pairer.ts"]
    PAIR --> EXC["HR Exceptions Queue"]
    PAIR --> OT["HR OT Approval Queue"]
    EXC & OT --> CALC["44-Code PH Payroll Engine\nsrc/lib/payroll-engine/calculator.ts"]
    CALC --> UI["Cutoff Dashboard (1-15 & 16-EoM)"]
    CALC --> XLS["Multi-Sheet Excel (.xlsx) via ExcelJS"]
    CALC --> PDF["Printable Individual DTR (PDF)"]
```

## Key Features

- **Multi-Source Zoho Forms Sync:** OAuth 2.0 scheduled polling, webhook receiver (`/api/webhooks/zoho`), configurable field mapper, and CSV upload fallback.
- **Automated Punch Pairing & Triage:** Pairs separate IN/OUT punches per employee per day and flags missing punches, absences, and overtime above threshold into HR queues.
- **44-Code Philippine Payroll Formula Engine:** Pure TypeScript engine handling EEMR, daily/monthly minimum-day rules, regular/rest-day/special/regular-holiday OT, night differential, paid leaves, and COLA — covered by **Vitest** unit tests.
- **PostgreSQL Auth & Multi-Format Exports:** Role-based authentication stored in PostgreSQL (`users` table), multi-sheet `.xlsx` payroll register & per-employee DTR export (`exceljs`), and printable individual DTR statements.

## Tech Stack

| Layer | Technologies |
|---|---|
| **Framework** | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| **Database** | PostgreSQL (`pg`), Supabase schema migrations (`scripts/migrate.ts`) |
| **Validation & Testing** | Zod, Vitest |
| **Exports & Integrations** | ExcelJS, Zoho Forms REST API (OAuth 2.0), Webhooks |
| **Deployment** | Vercel (`vercel.json`) |

## Local Development

```bash
npm install
cp .env.example .env.local   # Configure DATABASE_URL and Zoho OAuth keys
npm run db:migrate
npm test                     # Run Vitest payroll engine tests
npm run dev                  # http://localhost:3000
```

See [`docs/`](docs/) for detailed architecture notes, formula references, and HR cutoff workflow guides.
