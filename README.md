# Personal Money Flow Tracker

> Every rupee has a source, every expense has an allocation, and every
> remaining amount has a clear owner and history.

Personal Money Flow Tracker is a responsive web application for managing
personal finances when money comes from multiple people or is set aside for
different purposes. It connects people, purpose-specific funds, receipts,
expenses, funding allocations, Pocket Money, bank activity, settlements, and
quick-capture notes in one user-owned financial history.

Unlike a basic expense list, the application records not only how much was
spent, but also whose money funded the expense, which purpose-specific balance
it came from, and whether a personal contribution is expected to be reimbursed.
The core ledger is manual and user-controlled: bank transactions are entered
by the user, and voice notes do not automatically create financial entries.

## What the application is for

The application addresses a common money-management problem: funds received
from different people and for different purposes can easily become mixed
together. A user may receive money for groceries, receive another amount for
travel, pay part of an expense personally, and later return unused money or
receive reimbursement. A conventional expense tracker may record the amount
but not preserve these relationships.

This application models those relationships explicitly. Its central rules are:

- Each fund belongs to a person and represents a purpose-specific pool of
  entrusted money.
- Receipts add money to a fund; expenses consume money through explicit
  allocations.
- An expense can be divided between multiple funds and Pocket Money.
- Allocations must add up to the expense total, and a fund allocation cannot
  exceed that fund's available balance.
- Reimbursement is tracked separately from the original expense and can be
  marked as expected or not expected for personal contributions.
- Transfers and returns are recorded as settlements rather than silently
  changing a balance.
- Bank-account balances and logical fund balances are tracked separately.

## Main capabilities

### Accounts and people

Users can register, sign in and out, edit their profile, and change their
password. Each user's financial records are associated with that account.
People represent providers or other individuals relevant to the user's money
history; a person can have multiple funds for different purposes.

### Funds and receipts

A fund represents money associated with both a person and a purpose. Users can
create funds and record one or more receipts against them. Receipts capture
information such as amount, date, payment method, reference, and notes. Fund
history and balance calculations are based on recorded receipts, expense
allocations, transfers to Pocket Money, and returns to the provider.

### Expenses and allocations

Users can record an expense with a date, category, title, amount, and optional
merchant, payment method, reference, and description. Each expense has one or
more funding allocations. An allocation can use a particular fund or Pocket
Money, and a personal allocation can indicate whether reimbursement is
expected.

The application validates that:

1. The expense amount is greater than zero.
2. There is at least one allocation.
3. Every allocation amount is positive.
4. The sum of allocations exactly equals the expense amount.
5. Each referenced fund belongs to the current user and has enough available
   balance.

### Pocket Money and settlements

Pocket Money is the user's personal-money ledger. It records personal spending,
contributions to expenses, reimbursements, and authorized transfers from
entrusted funds.

The settlement workflows support:

- Transferring unused money from a fund to Pocket Money.
- Returning unused money from a fund to its provider.
- Recording reimbursement for a personal contribution.

Where applicable, a settlement and its associated Pocket Money or bank entry
are recorded together so the related ledger effects stay connected. The
application also calculates outstanding reimbursement amounts from eligible
personal contributions and reimbursements already recorded.

### Manual bank tracking

Users can record bank accounts with opening balances and manually enter bank
transactions. Transactions can be reviewed as unclassified and linked to
relevant receipts, expenses, or settlements when appropriate. Bank balance
summaries are distinct from fund balances: a bank account describes where
money is held, while a fund describes how the user is tracking its source and
purpose. The application does not import transactions directly from a bank.

### Dashboard, reports, and backups

The dashboard and reports summarize recorded money flows, balances, and
spending. The reporting features include:

- Transaction export to CSV.
- Multi-sheet Excel workbook export.
- User-scoped JSON backup and restore.
- Monthly cash-flow trends and spending by category.

### Voice notes and optional location

Users can capture a voice or text note, review it later, and link it to an
existing expense. A note may include an optional location captured at the
user's request. Audio is stored in user-specific upload directories and is
served through authenticated application routes. Location is not continuously
tracked.

### Progressive Web App and offline drafts

The web application includes a web app manifest, a service worker, an offline
page, and browser-side draft storage using IndexedDB. A draft can be
synchronized after the browser is back online. Synchronization uses a client
draft identifier so retries do not create duplicate notes. A synchronized
offline draft is saved as an unreviewed note; it is not automatically
converted into a confirmed receipt or expense.

## Typical user and data flow

The following flow describes the main financial lifecycle in the application:

```text
Register / sign in
        |
        v
Add people and purpose-specific funds
        |
        v
Record money received as receipts in a fund
        |
        v
Record an expense and allocate its full amount
        |                         |
        |                         +--> Fund allocation reduces that fund's
        |                              available balance
        |
        +--> Pocket Money allocation records personal money used
                                      |
                                      +--> Optionally mark reimbursement expected
        |
        v
Review balances and reports
        |
        +--> Transfer unused fund money to Pocket Money
        +--> Return unused money to the provider
        +--> Record reimbursement received
        +--> Reconcile manually entered bank activity
```

### Example: an expense shared between entrusted and personal money

Suppose a user has a fund containing INR 1,000 and records an INR 1,300
expense. The user can allocate INR 1,000 to the fund and INR 300 to Pocket
Money. The two allocations must total INR 1,300. The fund balance becomes
zero, and the personal contribution can be marked as reimbursable if the user
expects the provider to repay it.

If INR 300 is later reimbursed, the user records a reimbursement settlement.
That settlement is reflected in the Pocket Money ledger and reduces the
outstanding receivable. It does not rewrite the original expense.

### Balance and transaction flow

- **Fund balance:** total receipts minus expense allocations, transfers to
  Pocket Money, and returns to the provider.
- **Pocket Money balance:** derived from its ledger entries, which include
  personal income or opening money, personal expenses, fund transfers,
  reimbursements, and adjustments.
- **Outstanding receivable:** eligible personal contributions minus
  reimbursements recorded for those contributions, with the result never
  below zero.
- **Bank balance:** calculated from the account's opening balance and its
  manually recorded bank transactions.

The separate balances serve different purposes and should not be treated as
interchangeable. A bank balance reflects recorded account activity; a fund
balance represents money tracked for a particular person and purpose.

## Voice-note and offline-capture flow

```text
Capture audio or text note
        |
        +--> Optionally attach a one-time location
        |
        +--> If offline: save a draft in browser IndexedDB
        |                   |
        |                   +--> Synchronize when connected
        |
        v
Review unreviewed note
        |
        +--> Keep, archive, or delete it
        +--> Link it to an existing expense
```

Voice capture is a reminder and context feature, not an automated bookkeeping
agent. Linking a note to an expense is a user-controlled action. Offline
synchronization saves a note for later review and does not claim that a
financial transaction has been committed.

## Technology and architecture

- **Language:** Python.
- **Web framework:** Flask, using an application factory and route blueprints.
- **Page rendering:** Jinja templates with HTML, CSS, and JavaScript.
- **Database:** SQLAlchemy and Flask-SQLAlchemy.
- **Authentication and forms:** Flask-Login, Flask-WTF, and WTForms.
- **Schema migrations:** Flask-Migrate and Alembic.
- **Local database:** SQLite.
- **Production database option:** PostgreSQL.
- **Spreadsheet exports:** openpyxl.
- **Production serving:** WSGI entry point suitable for Gunicorn and
  serverless deployment configurations.
- **Browser features:** Chart.js reporting, Leaflet map support, IndexedDB
  drafts, web app manifest, and service worker.

### Repository structure

```text
app/
  models/       Database models for users and financial records
  routes/       Authentication, finance, reports, notes, and sync endpoints
  services/     Balance, allocation, settlement, report, and audit logic
  templates/    Server-rendered page templates
  static/       CSS, JavaScript, icons, and PWA assets
migrations/     Alembic database migration history
tests/          Automated application and business-rule tests
api/            Serverless API entry point
config.py       Environment-based application and database configuration
run.py          Local development entry point
wsgi.py         WSGI entry point
```

The service layer keeps important financial operations out of page handlers.
For example, allocation validation and balance calculations are implemented in
services and reused by the relevant routes. Database entities include users,
people, funds, receipts, expenses, expense allocations, bank accounts, bank
transactions, settlements, Pocket Money entries, categories, audit events,
voice notes, and locations.

## Financial accuracy, security, and privacy

- Monetary values are stored and calculated as integer paise to avoid
  floating-point rounding errors (`100 paise = INR 1.00`).
- Expense allocations are validated against the expense total and available
  fund balances.
- Application workflows check record ownership when accessing user-specific
  financial information.
- Passwords are handled using the framework's password-hashing facilities;
  authentication uses user sessions.
- CSRF protection, secure production session-cookie settings, and security
  response headers are configured in the application.
- Voice-note audio is stored outside the static asset tree and accessed
  through authenticated routes.
- Location capture is optional and user-initiated; continuous background
  tracking is not part of the design.
- CSV, Excel, and JSON exports are scoped to the user's data.
- The application has no requirement for paid third-party services for local
  use. Hosting, database, storage, and network services may have their own
  provider costs and limitations.

## Current scope and future possibilities

The repository implements the primary finance workflows, reports, manual bank
tracking, voice-note capture and linking, and offline draft synchronization.
Bank activity is entered manually; automatic bank feeds are not part of the
current workflow.

The product requirements discuss optional AI-assisted transcription and
transaction extraction. Treat those as proposed or future capabilities, not
as implemented automated bookkeeping. Current financial records remain under
direct user control, and voice notes or offline drafts do not automatically
become ledger transactions.

Offline support applies to draft capture and synchronization, not to the
entire financial ledger. Hosting characteristics, persistence, and backup
behavior depend on the selected deployment environment.

## Requirements

- Python 3.10 or later.
- Git.
- Dependencies listed in [`requirements.txt`](requirements.txt).
- SQLite for a default local setup, or PostgreSQL for a configured deployment.

## Local development setup

From the repository root:

```powershell
# Create and activate a virtual environment (Windows PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Start the local application
python run.py
```

Then open [http://127.0.0.1:5000](http://127.0.0.1:5000).

On Linux or macOS, activate the environment with:

```bash
source venv/bin/activate
```

The local configuration uses SQLite by default. To use PostgreSQL or override
other settings, provide environment variables before starting the application.
Common settings include:

- `SECRET_KEY`: secret used to sign application sessions; set a strong random
  value outside local development.
- `DATABASE_URL`: SQLAlchemy database URL. PostgreSQL URLs are supported;
  without a database URL the app uses its local SQLite database.
- `UPLOAD_FOLDER`: location for uploaded voice-note audio. Use persistent
  storage in deployments where uploaded files must survive restarts.
- `FLASK_ENV`: application environment, such as `development` or `production`.
- `AUTO_INIT_DB`: WSGI deployment option controlling automatic table
  initialization where enabled by that deployment setup.

Use the migration history to create or update the database schema:

```bash
flask db upgrade
```

Do not commit production secrets or real database credentials to the
repository.

## Tests

Run the automated test suite from the repository root:

```bash
python -m pytest -v
```

Tests cover authentication and user isolation; funds, receipts, expenses, and
allocations; bank accounts and transactions; Pocket Money and settlements;
reports and exports; voice notes; offline synchronization; and production
configuration/security behavior. Run the suite for the current pass count and
status rather than relying on a number recorded in older documentation.

## Production and deployment

The project has a WSGI entry point in `wsgi.py` and supports PostgreSQL through
`DATABASE_URL`. A typical Gunicorn command is:

```bash
gunicorn -w 4 -b 127.0.0.1:5000 wsgi:app
```

For production:

1. Set `FLASK_ENV=production`.
2. Set a strong `SECRET_KEY` and a production `DATABASE_URL`.
3. Configure HTTPS at the application host or reverse proxy.
4. Configure persistent upload storage if voice recordings must survive
   application restarts or serverless invocations.
5. Apply database migrations and establish a backup plan for both the database
   and uploaded media.
6. Review hosting-provider limits for temporary files, request size, database
   connections, and background processing.

The repository also contains a serverless API entry point. Follow the
deployment configuration and environment-variable requirements of the chosen
hosting platform; serverless local filesystems may be temporary and should not
be treated as durable storage.

## Project documentation

- [`PROJECT_DESCRIPTION.txt`](PROJECT_DESCRIPTION.txt): report-oriented
  project summary and feature reference.
- [`project_requirements.md`](project_requirements.md): detailed product
  requirements and design baseline.
- [`UI.png`](UI.png): interface design reference.
- [`requirements.txt`](requirements.txt): Python dependencies.
