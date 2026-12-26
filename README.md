# ACCTIQ Core

A dark-mode React + Vite frontend foundation for ACCTIQ, a conversational finance and tax-document workspace designed around the needs of businesses in Uganda.

## Included in this codebase

- Overview dashboard with illustrative financial metrics and charts
- AI assistant interface with preview responses
- Transaction list, local transaction entry, filtering and CSV export
- Sales and invoices workspace
- Purchases and supplier bills workspace
- Expenses and banking workspaces
- Payroll workspace
- Uganda tax centre interface
- Reports and insights workspace
- Document library interface
- Business profile and settings screens
- Responsive layout for desktop and mobile
- Dark visual theme using black, green and white
- Local browser storage for the demo transactions

## Requirements

- Node.js 18 or newer
- npm
- A modern browser

## Run locally

```bash
npm install
npm run dev
```

Vite will print a local development URL in the terminal.

## Build for deployment

```bash
npm install
npm run build
```

The production site is generated in the `dist` directory.

## Render deployment

For a Render **Static Site** connected to this repository, use:

- **Build command:** `npm install && npm run build`
- **Publish directory:** `dist`

If the existing Render service is already configured for this Vite project, you generally only need to commit the updated files to the connected GitHub branch. Render should then start a new deployment automatically.

## Important: prototype limitations

This repository is a frontend prototype, not a complete production accounting platform.

- Dashboard figures and example records are illustrative sample data.
- Transactions added in the demo are stored in the current browser's local storage. They are not synced to a cloud database or shared with other users/devices.
- The assistant uses demo responses. It is not connected to a live AI model or business records.
- Document upload, OCR, secure document storage and EFRIS verification are not implemented.
- Tax screens are organisational interfaces only. They do not calculate, submit or file official Uganda taxes.
- Payroll, banking, invoice delivery, payment processing, team access and external integrations require backend services and appropriate security controls.

Do not use the sample figures or demo outputs as actual business accounts, tax calculations or compliance records.

## Suggested next development stages

1. Add a secure backend API and database with user authentication and business-level data separation.
2. Implement document upload, storage, OCR and transaction extraction.
3. Build a proper accounting ledger with double-entry bookkeeping, audit history and reconciliation.
4. Connect the assistant to approved business data and a maintained, source-checked Uganda tax knowledge base.
5. Add tax computation tests and review workflows before any official filing functionality.
6. Implement EFRIS and other integrations only through supported, authorised interfaces.
7. Add automated tests, backups, monitoring and production security review.

## Main project files

```text
acctiq-core/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    └── style.css
```

## Project identity

**ACCTIQ** — conversational finance and tax intelligence for businesses.
