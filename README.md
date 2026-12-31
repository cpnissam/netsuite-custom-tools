# NetSuite Custom Business Tools — SuiteScript 2.1

Ten Suitelets I designed and run in production at a Dubai-based audio retailer, plus a new stock alert in its test phase, so that sales, accounts and management can get answers in seconds instead of running reports by hand.

### [▶ See all eleven use cases](https://cpnissam.github.io/netsuite-custom-tools/)

Each one opens its own page with a short video, the problem, and how the tool works.

[![Stock Alert](use-cases/stock-alert.jpg)](https://cpnissam.github.io/netsuite-custom-tools/use-cases/stock-alert.html)

**New: Stock Alert. Save the order. Every location knows.** Each location gets an email with only its own items to keep aside, as soon as the sales order is saved. Built and in its test phase.

<table>
<tr><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/item-search.html"><img src="use-cases/item-search-card.jpg" alt="Item Search"></a><br><b>“Is it in stock?” Answered on the call.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/item-search.html">▶ Item Search</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/quick-quote.html"><img src="use-cases/quick-quote-card.jpg" alt="Quick Quote"></a><br><b>Customer waiting? Quote ready.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/quick-quote.html">▶ Quick Quote</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/price-list-check.html"><img src="use-cases/price-list-check-card.jpg" alt="Price List Check"></a><br><b>The supplier changed prices. Which ones?</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/price-list-check.html">▶ Price List Check</a></td></tr>
<tr><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/customer-statement.html"><img src="use-cases/customer-statement-card.jpg" alt="Customer Statement"></a><br><b>“How much do they owe?” One button.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/customer-statement.html">▶ Customer Statement</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/vendor-statement.html"><img src="use-cases/vendor-statement-card.jpg" alt="Vendor Statement"></a><br><b>Supplier balance doesn’t match? Find out why.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/vendor-statement.html">▶ Vendor Statement</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/cheque-writer.html"><img src="use-cases/cheque-writer-card.jpg" alt="Cheque Writer"></a><br><b>NetSuite already knows the amount. Why type it again?</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/cheque-writer.html">▶ Cheque Writer</a></td></tr>
<tr><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/vat-report.html"><img src="use-cases/vat-report-card.jpg" alt="VAT Report"></a><br><b>“Where did this number come from?” Click it.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/vat-report.html">▶ VAT Report</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/transaction-search.html"><img src="use-cases/transaction-search-card.jpg" alt="Transaction Search"></a><br><b>Which invoice was it? Just start typing.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/transaction-search.html">▶ Transaction Search</a></td><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/serial-tracker.html"><img src="use-cases/serial-tracker-card.jpg" alt="Serial Tracker"></a><br><b>The shipment arrived. Where is every unit now?</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/serial-tracker.html">▶ Serial Tracker</a></td></tr>
<tr><td width="33%" valign="top"><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/daily-schedule.html"><img src="use-cases/daily-schedule-card.jpg" alt="Daily Schedule"></a><br><b>One click. The whole team knows.</b><br><a href="https://cpnissam.github.io/netsuite-custom-tools/use-cases/daily-schedule.html">▶ Daily Schedule</a></td></tr>
</table>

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
| 10 | **Daily Schedule** | The technician and delivery schedule was sent to the team as screenshots every day | Jobs from calendar events for today, tomorrow or any period; filters as you type; links to call, message or open the map; a Copy for WhatsApp button turns the list into one picture to paste in the group |
| 11 | **Stock Alert** (in testing) | After saving an order, someone had to call each location to keep the items aside | A User Event on the sales order groups the lines by location, checks committed stock with SuiteQL and emails each team only its own items: Reserve, Waiting Stock, Changed or Release; a test mode sends every email to one person first |

All ten tools are reached from one **custom center tab**. Each one appears only to the roles that need it, controlled through deployment audiences.

## Technical highlights

- **SuiteScript 2.1** Suitelets and User Event scripts (record buttons)
- **SuiteQL** through `N/query`, with joins across transactions, inventory balances, inventory numbers and the GL
- Client-side filtering and sorting for instant search on large item lists
- Pages are **read-only by design** wherever the tool only reports, so they can't change data by accident
- Role-based access through **script deployment audiences** and center tab links
- UAE VAT logic, including reverse charge on imports, zero-rated exports and tourist refunds
- Inventory number (serial) tracing through `inventoryassignment` and `inventorynumberlocation`
- Journal lines from `transactionaccountingline` for ledger-level debit and credit
- Pictures drawn in the browser (canvas) and copied to the clipboard, with a download when the browser blocks copying
- Print layouts in millimetres for physical stationery (bank cheques), with per-printer calibration

## How I built it

I gather the requirements from the business users, design the logic and the accounting treatment, and test everything in production-safe steps (the account has no sandbox). I write the SuiteScript with **AI-assisted development (Claude)**, then review, test and deploy each script myself and maintain it as the business changes.

## About me

**Nissam CP**, Oracle NetSuite Certified Administrator · SuiteFoundation
NetSuite Administrator & Functional Consultant, Dubai, UAE. 12+ years in UAE ERP and accounting systems.

- Portfolio: [cpnissam.github.io](https://cpnissam.github.io)
- LinkedIn: [linkedin.com/in/nissamcp](https://www.linkedin.com/in/nissamcp)
- Email: cpnissam@gmail.com
