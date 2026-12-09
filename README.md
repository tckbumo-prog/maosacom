# MAOSACOM

> Case study — internal web app for the Commercial area of **MAOSA** (Manuel Arroyo Ortega y Sucesores, S.A. de C.V.), a Pemex associated fuel distributor based in Morelia, Michoacán, Mexico.
> Source code is private and owned by the company; this repository documents the problem, architecture, decisions and results.

🇲🇽 [Leer en español](README.es.md)

**My role:** Web Development & Digitalization, Commercial Area (at MAOSA since June 2026) — designer and developer of the app end to end: Lovable prototype, migration to the company platform, data model and SQL migrations, API, frontend, integrations and releases.  
**Period:** July 2026 – present · **Status:** in production — used daily by the commercial coordinators, assistants and account executives, daily by Operations to issue withdrawal vouchers, and weekly by Finance to consult the customer catalog.

---

## The problem

The Commercial area handled its day-to-day work by hand: withdrawal vouchers and carrier responsibility letters were filled in one by one from document templates, folio numbers were tracked manually, customer and station data lived in separate files, customer satisfaction surveys had no central place, and following each executive's orders meant asking around. There was no history of who changed what, and every report was assembled manually.

## The solution

A web app (installable on phones as a PWA) that brings the Commercial area's work into one place, with permissions per user level (coordination, account executive, sales, operations, finance, developer):

| Area | What it does |
|---|---|
| **Withdrawal vouchers (vales de retiro)** | Batches of up to 500 vouchers with sequential folios per coordination that never repeat, reuse of a previous batch as a template, preview and history |
| **Carrier responsibility letters (cartas responsivas)** | Guided wizard: one letter per carrier and terminal, signers' ID attachments, duplicate button and history |
| **Catalogs & customers** | Customer catalog with executive assignment, carriers, units and operators, comparison against the company's Station Portal with sign-up of missing records, Excel/CSV export |
| **Customer surveys** | Internal survey tracking (progress by coordination, who is still pending, answer-by-answer or summary view) plus a separate public survey page for customers |
| **Order scheduling (programaciones)** | Each executive's orders, summary, ranking, "reviewed" mark and notes; sensitive cost fields are never shown |
| **Daily shipments (embarques)** | Shipments of the day by terminal and shift, with a light "last copy" refresh |
| **Sales & stations dashboard** | Sales, customers, pending invoicing and receivables per station; station profile with document expiry dates |
| **Osam assistant** | In-app helper with 9 moods that answers from the user manual and can take the user to the right screen; an AI mode with Gemini (Vertex AI) is built and tested, not yet enabled in production |
| **Telegram notices (n8n)** | Users link their Telegram with a one-time code and receive on-demand messages through an n8n workflow |
| **Reports** | PDF and Word documents generated in the browser (vouchers, letters, survey reports) and Excel exports |
| **Training & news** | Training manuals, news, notices bell, user and level management, change history |

The carrier, unit and operator catalogs are loaded from, and kept in sync with, my separate [**Transportistas DB**](https://github.com/tckbumo-prog/maosa-transportistas-db): MAOSA's first formal carrier registry, with its own case study.

## Architecture

```mermaid
flowchart LR
    P["Prototype<br/>Lovable + Supabase<br/>(Jul–Oct 2026)"] -.->|migrated Oct 2026| W
    U["Browser / PWA"] -->|session cookie| S["Platform Shell<br/>BFF / reverse proxy<br/>Auth0 login"]
    S --> W["comercial-web<br/>React SPA on nginx"]
    S -->|"Bearer token + grants"| A["comercial-api<br/>FastAPI on Cloud Run"]
    A --> DB[("Cloud SQL<br/>PostgreSQL<br/>row-level security")]
    A -.->|"AI mode, not yet enabled"| G["Gemini<br/>Vertex AI"]
    A -->|outbound webhook| N["n8n"] --> T["Telegram"]
    W --> R["PDF / Word / Excel<br/>generated in the browser"]
    Q["Public survey page<br/>Cloud Run + Firestore"] -.->|import bridge| DB
```

- **Hub & spoke micro-frontends:** the company Shell handles login and proxies each module. The module never sees the access token; the backend is private (internal ingress only).
- **Security in the database, row by row:** each request runs under a restricted database role carrying the user's identity, so the 76 row-level security policies brought over from Supabase decide what each person can read or write — even through the API. File access follows 15 equivalent rules.
- **Releases:** tag-triggered builds on Google Cloud Build deploy to Cloud Run (backend first, then frontend); database changes ship as versioned SQL migration files, never by hand.

## Tech stack

- **Backend:** Python, FastAPI, SQLAlchemy 2, psycopg 3, Pydantic, PostgreSQL, google-genai
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Router & Query, Radix UI, Recharts, react-hook-form + zod, pdf-lib, docx, PWA (manifest + service worker)
- **AI & automation:** Gemini on Vertex AI with tool calling (built, not yet enabled), n8n, Telegram bot
- **Cloud:** Google Cloud Run, Cloud SQL, Cloud Build, Cloud Storage, Firestore, Auth0; prototype on Lovable + Supabase
- **Practices:** versioned SQL migrations, row-level security, end-to-end tests against PostgreSQL, audit history, Git with release tags
- **AI-assisted development:** Claude Code (Anthropic) for implementation, refactoring and code review, with every change reviewed and tested locally by me before release

## Key decisions

- **Prototype in Lovable, then migrate.** Lovable + Supabase let the area use and shape the app within weeks. Once it proved useful, it moved to the company platform (central login, Cloud SQL, governance) — without rewriting the screens: a drop-in replacement for the Supabase client sends the same calls to a few generic, validated API endpoints.
- **Keep authorization where the data is.** Instead of re-coding permissions in the API, the same row-level security policies and database functions from Supabase were kept and are enforced by PostgreSQL on every request.
- **Watch the cloud bill.** Queries filtered by date range with row limits, no background jobs or frequent polling, a small connection pool with a per-query time limit and a slow-query log, and a cheap "last copy" check before refreshing shipments. The production service is also prevented from writing to the database on its own.
- **An AI assistant that only sees what the user can see.** Each assistant tool runs in a database session *as that person*, so row-level security applies to the AI exactly as to the screens. Tool calls, rows sent to the model and chat history are capped; conversations are not stored and logs carry no personal data. Without AI, Osam still answers from the manual.
- **Integrations that only go out.** n8n receives outbound messages and never touches the database; Telegram linking uses one-time codes.
- **Public survey kept apart.** Customers answer on a separate page with its own storage; answers are imported into the app through a controlled bridge.

## Challenges solved

- Moving a live Supabase app to Cloud SQL and the company platform, including data and files, while users kept working.
- The platform proxy does not forward image file paths: images are bundled into the app and PWA icons are served without extensions.
- A latency alert caused by a single database connection queueing slow queries: fixed with a small pool, query time limits and slow-query logging, within the shared database's connection budget.
- Unifying "which order belongs to whom" (catalog, Station Portal and who scheduled it) into one database function used by every screen and by the assistant.
- Data quality: duplicated carriers merged, customers linked to the Station Portal by a stable ID, survey answers submitted without a station reconciled.
- Folio numbers that never repeat even when a batch is reused as a template.

## Results

- The Commercial area, Operations and Finance work from one app instead of templates and separate files.
- Vouchers and letters come out of the system with their folios and history; nobody tracks folio numbers by hand anymore.
- 80+ versions released (backend + frontend) and 38 versioned SQL migration files, with no change applied outside version control.
- 76 row-level security policies verified by 18 end-to-end tests against PostgreSQL.

---

*Built on MAOSA's shared micro-frontend platform (Shell, authentication and CI/CD templates maintained by the platform team). The assistant's AI core was adapted from another platform module. Published with the company's authorization. No source code, credentials or business data are included.*
