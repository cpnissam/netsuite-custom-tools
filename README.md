# NetSuite Custom Business Tools — SuiteScript 2.1

Nine Suitelets I designed and run in production at a Dubai-based audio retailer, so that sales, accounts and management can get answers in seconds instead of running reports by hand.

![Item Search preview](preview-item-search.gif)

### ▶ Watch the 90-second demo

[![Watch the demo](thumbnail.jpg)](https://cpnissam.github.io/netsuite-custom-tools/)

*Click the image to play the video.*

### ▶ New: three more tools (45 seconds)

[![Watch the new tools](thumbnail-more-tools.jpg)](https://cpnissam.github.io/netsuite-custom-tools/#more)

| Transaction Search | Serial Tracker | Cheque Writer |
|---|---|---|
| ![Transaction Search](preview-transaction-search.gif) | ![Serial Tracker](preview-serial-tracker.gif) | ![Cheque Writer](preview-cheque-writer.gif) |

> All screens in the demos are recreated with **sample data**. No company, customer or bank data is shown.

---

## The tools

| # | Tool | What it solves | How it works |
|---|---|---|---|
| 1 | **Item Search** | Staff answer "is it in stock, and where?" during a customer call | SuiteQL over inventory by location, serial numbers, incoming POs and backorders; the list filters instantly as you type; sorted Available → Backorder → Incoming; Excel download |
| 2 | **Price List Check** | Distributor price lists took hours to check by hand | Compares the supplier list with NetSuite item prices, applies each brand's RRP formula, highlights changes and updates only what changed (retail and quantity-1 price together) |
| 3 | **Customer Statement** | Customer balance questions needed a slow report | A button on the customer record opens a statement with running balance, aging buckets and a drill-down to every invoice, payment and credit |
| 4 | **Vendor Statement** | Supplier reconciliation | Same pattern for vendors: bills, payments and open items, clickable through to each transaction |
| 5 | **Quick Quote** | Quotes took too many clicks on the standard form | A POS-style search and cart with live VAT totals that creates a real NetSuite Estimate using existing prices and the sales rep's location |
| 6 | **VAT Report** | VAT return preparation and audit questions | UAE VAT201 boxes built from NetSuite data, each box checked against the GL, with a drill-down to the transactions behind it |
| 7 | **Transaction Search** | Saved searches had to be re-run and edited for every question | One screen for sales orders, invoices, purchases and journals that updates as you type; NetSuite-style date ranges; detailed or summary view by transaction, customer, account or business point; taxable / VAT / total with tax-code, customer-type and open-only filters; journal debit/credit by ledger with memo search; Excel download |
| 8 | **Serial Tracker** | "Where are the units from this PO?" took hours across GRNs, transfers and delivery notes | Enter a PO, GRN or serial list: each serial's status (sold, delivered not invoiced, packed not shipped, in stock or demo), DN, customer, sales order, invoice and payment status, current location, and its full movement history |
| 9 | **Cheque Writer** | A separate desktop app was used to print supplier cheques, retyping every amount | A Print Cheque button on the Bill Payment opens a cheque window filled from NetSuite: amount in words (AED and fils), crossing options, live preview, millimetre layout per bank calibrated to the printer's centre feed, and a plain-paper test mode |

All nine tools are reached from one **custom center tab**. Each one appears only to the roles that need it, controlled through deployment audiences.

## Technical highlights

- **SuiteScript 2.1** Suitelets and User Event scripts (record buttons)
- **SuiteQL** through `N/query`, with joins across transactions, inventory balances, inventory numbers and the GL
- Client-side filtering and sorting for instant search on large item lists
- Pages are **read-only by design** wherever the tool only reports, so they can't change data by accident
- Role-based access through **script deployment audiences** and center tab links
- UAE VAT logic, including reverse charge on imports, zero-rated exports and tourist refunds
- Inventory number (serial) tracing through `inventoryassignment` and `inventorynumberlocation`
- Journal lines from `transactionaccountingline` for ledger-level debit and credit
- Print layouts in millimetres for physical stationery (bank cheques), with per-printer calibration

## How I built it

I gather the requirements from the business users, design the logic and the accounting treatment, and test everything in production-safe steps (the account has no sandbox). I write the SuiteScript with **AI-assisted development (Claude)**, then review, test and deploy each script myself and maintain it as the business changes.

## About me

**Nissam CP**, Oracle NetSuite Certified Administrator · SuiteFoundation
NetSuite Administrator & Functional Consultant, Dubai, UAE. 12+ years in UAE ERP and accounting systems.

- Portfolio: [cpnissam.github.io](https://cpnissam.github.io)
- LinkedIn: [linkedin.com/in/nissamcp](https://www.linkedin.com/in/nissamcp)
- Email: cpnissam@gmail.com
