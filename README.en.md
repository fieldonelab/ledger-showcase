[English](README.en.md) | [한국어](README.md)

# Field One Lab Ledger

[Repository diagram](docs/구조도.md)

Field One Lab built this web app for its own bookkeeping, supporting documents and tax preparation. This showcase illustrates the screens and workflows we develop for small businesses. The application source is private. All screenshots use test data with fictional names, contact details and numbers. They contain no actual transactions, customer or bank account details.

![Today's tasks, monthly figures, receivables, review items and upcoming deadlines](screens/today.jpg)

### Import and review

Preview card and bank CSV files before importing them, and undo an import if necessary. Store receipt photos and evidence links, match receipts to candidate transactions by date and amount, or enter cash transactions and simplified receipts manually. Review ambiguous transactions individually, classify them and add notes. Corrections appear in the change history. Browse the ledger by month or search across records.

### Sales and billing

Manage customers, quotes and invoices. Export PDFs, convert quotes to invoices and track receivables and overdue invoices. Match deposits to invoices, including partial allocations. Prepare recurring invoice drafts, manage rates and defaults, distinguish partners and log customer contacts. Organize sales, tax invoices, projects and support programs, forecast cash flow and review monthly summaries. Users issue tax invoices directly in Hometax.

### Payments and withholding

Record vehicle trips, recurring expenses, daily workers’ shifts and suggested tax amounts per payment. The outsourcing ledger groups payments by month and prepares totals for manual filing and tables for simplified payment statements. The interface shows whether the source for each rule has been checked. Users file and pay directly.

### Tax preparation and accountant review

Prepare tables for daily workers, 3.3% withholding, VAT and comprehensive income tax, then enter them in Hometax manually. Preview missing items before exporting a ZIP for the accountant. An optional AI assistant, disabled by default, supports local or external models. Users preview and approve the information sent. Answers include reference links, and the accountant makes the final assessment. The app does not automatically access Hometax, card providers or banks.

### Access and backups

Sign-in, registration approval and two-factor authentication control access. Staff menus hide screens showing monetary amounts. Daily backups support optional encryption and an additional copy in another folder. A review tool detects and masks patterns resembling personal information in stored data.

## Screens

| Workflow | Screenshot |
|---|---|
| Customers, receivables and invoices | ![Billing overview](screens/billing.jpg) |
| Edit quotes and convert them to invoices | ![Quotes](screens/quotes.jpg) |
| Match incoming payments to invoices | ![Invoice matching](screens/invoices.jpg) |
| Suggested tax per daily-worker payment | ![Payments](screens/payments.jpg) |
| Monthly withholding and filing totals | ![Withholding ledger](screens/withholding.jpg) |
| Approve accounts and assign roles | ![Owner view](screens/access-grades.jpg) |
| Staff access | ![Staff menus](screens/access-staff.jpg) |
| Classify a transaction and record an expense decision | ![Review](screens/check.jpg) |
| Monthly transactions | ![Ledger](screens/book.jpg) |
| Uploads and import history | ![Import](screens/upload.jpg) |
| Today's tasks on a phone | ![Mobile view](screens/today-phone.jpg) |

## Implementation and inquiries

The app shares the website’s design system, with colors, fonts and spacing managed in one file. It supports light and dark themes, phone layouts and visible keyboard focus. Data stays on the installed PC unless someone explicitly approves sending it. Each feature has automated tests.

Field One Lab provides software development, technical services for government-funded projects, engineering analysis and simulation (including dynamics), and AI solutions (LLM integration and local models). We work with trusted specialists when needed and offer reasonably priced remote services from consultation through delivery. We provide a quote after reviewing the scope.

contact@fieldonelab.com · https://fieldonelab.com

When updating the Korean README, update README.en.md in the same change.
