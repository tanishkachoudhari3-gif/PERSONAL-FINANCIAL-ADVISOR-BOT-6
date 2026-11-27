# Personal Finance Advisor Bot — Implementation Plan

## Product and implementation

A single-user personal finance web application with a marketing landing page and interactive dashboard. The frontend is semantic HTML5, responsive CSS3 and browser JavaScript. A Flask API provides CRUD and analytics routes. SQLite stores income, expenses and the monthly budget. A real C module (`finance_engine.c` / `finance_engine.h`) is compiled as a shared library at startup/build time and called from Python with `ctypes`; core totals, balance, savings ratio, budget utilization, unnecessary-spend detection, projections and recommendation signals are evaluated in C. Python handles HTTP, validation, database operations and presentation of rule-based recommendations. Seed realistic demonstration transactions when the database is empty. Keep data local and clearly identify the advisor as educational, not regulated financial advice. The app will listen on the Webdev preview port and be runnable as a standalone Flask application. GitHub Pages can host only the static frontend; Flask/C/SQLite require a separate backend host.

## Project structure

- `app.py`: Flask routes, validation, SQLite repository, C shared-library loading and API orchestration.
- `finance_engine.c`, `finance_engine.h`: financial calculations and recommendation signal functions.
- `static/index.html`: landing page and dashboard shell, navigation, forms and modals.
- `static/css/styles.css`: responsive light/dark design system and components.
- `static/js/app.js`: API-backed dashboard, navigation, forms, charts, theme, report export.
- `data/`: local SQLite database (ignored by Git; initialized with demo transactions).
- `requirements.txt`: pinned Flask dependency.
- `README.md`, `.gitignore`: setup, API/C explanation, deployment limitations, and safe repository defaults.
- `manus-routes.json`: website page route manifest.

## Design direction

Three low-probability directions considered: **Swiss editorial ledger** (0.08), **neon fintech control room** (0.06), and **warm, polished wealth studio** (0.07). Chosen: warm, polished wealth studio, a calm editorial SaaS dashboard with precise financial information architecture.

- **Design Movement:** Contemporary Swiss editorial meets boutique wealth-management software.
- **Core Principles:** legibility before decoration; reassuring hierarchy; meaningful whitespace; every number has context.
- **Color Philosophy:** Deep ink and soft ivory establish trust; a distinctive vivid cobalt signals active controls; mint marks positive cash flow, with restrained coral reserved for risk and overspend.
- **Layout Paradigm:** A persistent narrow navigation rail opens into a broad, asymmetric dashboard canvas, with a focused balance summary and offset chart and activity panels.
- **Signature Elements:** A cobalt “orbit” brand mark; a softly tinted hero balance card with a thin progress arc; small category glyph chips with consistent color coding.
- **Interaction Philosophy:** Changes are immediate and reversible; forms validate inline; high-signal totals animate subtly; each empty/error state offers a clear next step.
- **Animation:** Short 160–220ms ease-out fades and rises for cards, tab changes and modals; respect `prefers-reduced-motion`; no continuous motion.
- **Typography System:** Manrope for headings and navigation, Inter for body/interface, tabular numerals for currency; clear size and weight contrast.
- **Brand Essence:** A practical, private-feeling money cockpit for people who want clarity and steady progress; calm, capable, candid.
- **Brand Voice:** Headlines are concise and human; buttons name the action; microcopy explains trade-offs without judgment. Examples: “Give every dollar a direction.” “You’re using 72% of this month’s plan.”
- **Wordmark & Logo:** “finwise” wordmark paired with a cobalt orbit enclosing a small white center dot; application title remains “Personal Finance Advisor Bot.”
- **Signature Brand Color:** Cobalt `#4768F5`.


## Secure online upgrade (confirmed 2026-11-27)

Keep the existing Flask, HTML/CSS/JavaScript and C-calculation-engine architecture. Use the platform's Manus account authentication (default provider), validate the platform-issued project JWT and account identity server-side, and require an authenticated identity for every finance API route and CSV report. Provide an explicit logged-out/login UI and logout; never simulate Preview identities or allow anonymous access to financial APIs. Persist users' transactions and monthly budgets in the platform-managed MySQL database using additive, versioned migrations. Scope every query, update and delete by the authenticated account's stable `openId`; seed demonstration data only for a newly created account, never share sample/other users' rows. Preserve C-backed calculations, input validation and CSV formula-injection protection. Enable writes only after authentication is enforced. Mark the project as an educational tool, not professional financial advice. Development Preview and production share this database. GitHub repository connection/push is a separate requested handoff and remains pending authorized repository confirmation.

## Updated project structure

- `app.py`: Flask routes, validated Manus JWT/session identity, per-user authorization, MySQL repository, migrations/seeding, C-engine integration, reports.
- `finance_engine.c`, `finance_engine.h`: existing financial calculations.
- `static/index.html`, `static/css/styles.css`, `static/js/app.js`: existing responsive dashboard plus login/logout and authenticated-fetch states.
- `migrations/`: additive, versioned MySQL schema migration for users, transactions and per-user monthly budgets.
- `requirements.txt`, `Dockerfile`: pinned production dependencies and database-backed runtime.
- `README.md`, `TODO.md`: secure sign-in, persistence, setup and deployment limitations.
