# ACCTIQ — Finance Intelligence Workspace (v4)

A mobile-first React + Vite frontend prototype for ACCTIQ, an AI-enabled finance workspace designed around Ugandan business operations.

## Product direction
The interface is organised around a single workflow: capture business records, understand transactions, organise supporting documents, prepare finance tasks and review compliance information.

## Included in this build
- Responsive workspace shell with clear navigation and business profile
- Overview dashboard with income, expenses, net movement and document counts
- Transaction register with search, type filters, add/delete and CSV export
- Local document hub with multi-file selection and file metadata listing
- AI assistant interaction with suggested tasks and contextual demo responses
- Sales invoices and supplier bills with create, status update and delete
- Expense view, Uganda tax preparation centre, payroll, banking and report workspaces
- Business profile settings and browser-local persistence
- UGX formatting and Uganda-oriented VAT, PAYE, NSSF and EFRIS preparation areas

## Run locally
Requires Node.js 18 or newer.

```bash
npm install
npm run dev
```

Build for deployment:

```bash
npm run build
npm run preview
```

## Important: prototype boundaries
This is a frontend prototype, not production accounting or tax software.

- Data is stored in the current browser's localStorage. It is not synced, encrypted by a backend, backed up or shared across devices.
- Selected files are listed locally. Their contents are not uploaded to a server, OCR-read, classified or reconciled.
- The AI assistant uses local demonstration responses. It is not connected to an AI model or ACCTIQ knowledge base.
- Financial totals are derived from the sample/local transaction list. The chart is illustrative.
- VAT, PAYE, NSSF and EFRIS screens are preparation workspaces only. No statutory calculations, filings or URA/EFRIS connections are implemented.
- Bank feeds, payment execution, double-entry posting, inventory valuation, payroll runs, user authentication and role permissions are not implemented.

Do not enter sensitive customer or financial information into this prototype or rely on its outputs for filing, payment or accounting decisions.

## Production engineering roadmap
1. Secure backend, authentication, business tenancy and role-based access.
2. Durable database, encrypted document storage, backups, export and deletion workflows.
3. Accounting ledger with validated double-entry posting, periods, journals and audit trail.
4. Document pipeline: upload API, malware scanning, OCR, field extraction, confidence scores and human correction.
5. Uganda tax knowledge service with source/version/date tracking and accountant-reviewed rules.
6. Deterministic VAT, PAYE and NSSF calculation engines with effective dates and test fixtures.
7. Reconciliation, bank/mobile money integrations and permissioned external connections.
8. AI orchestration/RAG that retrieves approved business records and tax sources while never inventing financial figures.
9. Offline queue and safe sync for mobile/low-connectivity use.
10. Security, privacy, penetration, accessibility and accountant-led pilot testing.

## Report alignment
The design reflects the ACCTIQ extended concept note: conversational finance access, bookkeeping, receipt/invoice handling, financial summaries, EFRIS/PAYE/NSSF preparation, mobile-first use, data protection planning and a staged Kampala pilot. Planned capabilities are labelled as planned or not yet connected rather than represented as completed integrations.
