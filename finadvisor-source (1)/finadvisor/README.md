# PERSONAL FINANCE ADVISOR BOT

A responsive finance dashboard built with HTML, CSS, JavaScript, Python Flask and a real C calculation engine. The published app uses Manus account authentication and project-managed MySQL for durable, account-isolated finance records. Every finance API route requires a verified Manus session, and each transaction, budget, insight and CSV report is scoped to the signed-in account. Calculations run in the compiled C shared library through Python `ctypes`. Financial insights are educational prompts, not professional financial, tax or investment advice.

## Online sign-in and data privacy

The published site is public to open, but finance data and write operations require a Manus account sign-in. The app validates the project JWT server-side, verifies the account identity, synchronizes first-time users, and uses a CSRF token for writes. Database queries include the authenticated account's stable ID; users cannot select another account's records by changing an ID or URL. The MySQL schema is applied through the committed versioned migration under `migrations/`. New accounts start empty—no fake/sample financial transactions are mixed into personal records. The platform-managed database is shared by Preview and production and persists across container restarts. Avoid storing bank credentials, government IDs or other highly sensitive information.

GitHub repository storage is separate from website hosting. GitHub Pages cannot run this Flask API, the C shared library or MySQL-backed account operations.

## Runtime and setup

The production container requires these platform-provided runtime values: `DATABASE_URL`, `MANUS_PROJECT_ID`, `MANUS_JWT_SECRET`, `MANUS_OAUTH_PORTAL_URL`, and `MANUS_OAUTH_API_URL`. They are injected by the connected Webdev project; do not commit them, print them, or put them into browser code. The app fails closed if required authentication/database services are missing. A local process without the Webdev runtime values cannot sign users in or access production data; do not disable authentication to work around that.

The container uses Python 3.12, Waitress, GCC and the pinned dependencies in `requirements.txt`. It compiles `finance_engine.c` and runs the Flask app on the injected `PORT` (3000 by default). At startup, it applies the checked-in, idempotent MySQL migration. There is no SQLite migration or import of the previous sample database; no old sample records are copied into account data.

## C calculation engine

`app.py` compiles `finance_engine.c` as `finance_engine.so`, loads it through `ctypes`, and sends monthly transaction amounts to C. The C library calculates income and expense totals, balance, savings, savings percentage, budget utilization, yearly projections, discretionary category signals, review candidates and recommendation codes. Flask validates inputs and renders the C-derived values; calculations are not merely described or duplicated in browser JavaScript.

Possible flexible-spend review thresholds are Shopping at $50+, Travel at $100+, and Entertainment at $25+. They are category-and-amount prompts only and cannot determine whether a purchase was necessary.

## Features

- Manus account sign-in and sign-out; private, account-scoped data.
- Dashboard with income, expenses, balance, savings, chart and recent activity.
- Income and expense create, edit, delete and category management.
- Monthly budget planner with progress and overspend warning.
- Savings rate and simple 12-month projection.
- Explainable rule-based money insights and spending-review prompts.
- Monthly category breakdown, charts and authenticated UTF-8 CSV export.
- Responsive navigation, light/dark theme and input validation.
- TLS MySQL connection, per-user foreign keys, authenticated API endpoints, CSRF protection, no-store API responses and CSV formula-injection protection.

## API overview

`/api/health` is unauthenticated for platform readiness checks and exposes no financial data. `/api/auth/me`, `/api/auth/start` and `/api/auth/callback` implement the account session lifecycle. All finance APIs require a verified account session: `GET /api/summary`, `GET /api/transactions`, `POST/PUT/DELETE /api/transactions`, `PUT /api/budget`, `GET /api/advice` and `GET /api/report.csv`. Write endpoints additionally require the account's CSRF token. IDs are always combined with the authenticated account ID in database predicates.

## Repository layout

```text
app.py                                  Flask API, Manus auth, account authorization, MySQL and C bindings
finance_engine.c / finance_engine.h    C calculation and recommendation functions
migrations/001_account_scoped_finances.sql  account-scoped tables and constraints
requirements.txt                        pinned Python dependencies
Dockerfile                              production Waitress image and C compiler
static/index.html                       sign-in gate, landing page and dashboard structure
static/css/styles.css                   responsive styling and themes
static/js/app.js                        authenticated API interactions, charts and reports
plan.md / TODO.md                       implementation plan and project status
```

## GitHub

The project is currently stored in its Manus-managed repository. The requested push to `mhtnandanwar-pixel` has not yet completed; it needs the official GitHub connection/owner confirmation and a confirmed repository target. Never commit database credentials, session tokens or real finance data. Keep the database outside Git and do not use a public static host for this server-backed app.

## Important limits

This software is for learning and organization; its rules are not financial advice. The app authenticates individual Manus accounts and isolates records in the database, but it is not a bank-grade or regulated financial service. Do not store bank passwords, account credentials or highly sensitive identifiers. Verify exports before using them for taxes or other formal decisions.
