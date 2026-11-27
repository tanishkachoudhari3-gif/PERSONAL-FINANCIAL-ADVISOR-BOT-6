# TODO

## C financial engine and Python integration — complete
- [x] Create a separate C module named `finance_engine.c` and `finance_engine.h`.
- [x] Implement C functions to calculate total monthly income, total monthly expenses, remaining balance, monthly savings, savings percentage, budget utilization, flag possible unnecessary-spend review candidates using documented category-and-amount thresholds, generate basic budget recommendations, and calculate monthly and yearly savings projections.
- [x] Compile the C program as a shared library and connect it with the Python Flask backend.
- [x] Ensure financial calculations actually execute using C functions; Flask `ctypes` calls return the checked monthly totals and projections.

## Persistent Flask application and project handoff
- [x] Use Python Flask as the backend API to connect frontend with C; use SQLite to store financial data.
- [x] Persist data using SQLite, seed sample financial data for demonstration, validate forms and API input, and neutralize spreadsheet formula-leading text in CSV exports.
- [x] Create a GitHub-ready structure with C source/header, `app.py`, `requirements.txt`, HTML, CSS, JavaScript, database setup, README and `.gitignore`.
- [x] Include setup and execution instructions, GitHub push instructions, and an explanation of where/how C is used.
- [x] Prepare the static frontend for GitHub Pages and explain that Flask, SQLite writes and C require separate backend hosting.
- [ ] Commit the project with a meaningful message and push the checkpoint to the Manus-managed project remote.
- [ ] Push to the user's GitHub repository (`mhtnandanwar-pixel`) once an authorized GitHub connection or repository access is available. Do not invent credentials.

## Responsive site design and navigation — complete
- [x] Build a complete, professional, modern and functional website named “PERSONAL FINANCE ADVISOR BOT.”
- [x] Use C for core calculations, HTML5 for structure, CSS3 for responsive styling, JavaScript for interactions, Flask for the API and SQLite for persistence.
- [x] Create the premium SaaS-style dashboard with rounded cards, smooth transitions, responsive layouts, sidebar navigation, dark/light themes, charts, icons, and a blue/purple/white theme.
- [x] Make interface actions functional, calculations correct, frontend connected to Flask, and layout responsive.

## Landing page and main dashboard — complete
- [x] Landing page includes the introduction, features, how it works, and a Get Started action.
- [x] Dashboard shows income, expenses, savings, remaining balance and the income-versus-expenses chart.

## Income and expense management — complete
- [x] Income management supports adding, editing, deleting, and category selection.
- [x] Expense tracking supports adding, editing, deleting, and the requested Food, Shopping, Education, Travel, Bills and Entertainment categories.

## Budget and savings tools — complete
- [x] Budget planner allows setting a monthly budget, tracks use and remaining budget, and warns when spending exceeds the budget.
- [x] Savings calculator shows monthly savings, a yearly projection and savings percentage.

## Advisor and reports — complete
- [x] Rule-based financial advisor analyzes income and expenses, suggests budgets and saving strategies, highlights overspending, and flags possible discretionary expenses for review using category/amount heuristics (not as certain judgments).
- [x] Reports show a monthly summary and expense-category breakdown, use interactive canvas charts, and download as CSV.


## Secure authenticated online finance app — in progress
- [ ] Use Manus account sign-in; validate the platform-issued session/JWT on the server and show a real logged-out state until authentication succeeds. Do not create a simulated Preview user or bypass auth in development.
- [ ] Require authentication for every transaction, budget, summary, advice and CSV endpoint; reject anonymous requests and scope all reads/writes/deletes to the authenticated user's stable account ID.
- [ ] Replace hosted SQLite with the platform-managed durable MySQL database; add a committed, versioned migration for account-scoped transactions and budgets; preserve the existing sample dataset only as per-account seed data for newly initialized accounts, not shared records.
- [ ] Restore income/expense create, update and delete plus monthly budget writes only behind authenticated per-user authorization; keep C-backed calculations, input validation and CSV formula-injection protection.
- [ ] Add sign-in/sign-out controls and states in the UI; do not expose another account's financial data or claim professional financial advice.
- [ ] Validate login/session behavior, user isolation, API authorization, persistent schema, and production startup before publishing the secure revision.

## GitHub delivery — pending authorization
- [ ] Connect the project's canonical repository to the user's GitHub using the official owner-confirmed transfer flow, create the confirmed private repository under `mhtnandanwar-pixel`, and transfer the latest accepted checkpoint; do not invent credentials or claim a push before transfer completion.
