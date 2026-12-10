# NetSuite Custom Business Tools — SuiteScript 2.1

Six Suitelets I designed and run in production at a Dubai-based audio retailer, so that sales, accounts and management can get answers in seconds instead of running reports by hand.

![Item Search preview](preview-item-search.gif)

### ▶ Watch the 90-second demo

[![Watch the demo](thumbnail.jpg)](https://cpnissam.github.io/netsuite-custom-tools/)

*Click the image to play the video.*

> All screens in the demo are recreated with **sample data**. No company or customer data is shown.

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

All six tools are reached from one **custom center tab**. Each one appears only to the roles that need it, controlled through deployment audiences.

## Technical highlights

- **SuiteScript 2.1** Suitelets and User Event scripts (record buttons)
- **SuiteQL** through `N/query`, with joins across transactions, inventory balances, inventory numbers and the GL
- Client-side filtering and sorting for instant search on large item lists
- Pages are **read-only by design** wherever the tool only reports, so they can't change data by accident
- Role-based access through **script deployment audiences** and center tab links
- UAE VAT logic, including reverse charge on imports, zero-rated exports and tourist refunds

## How I built it

I gather the requirements from the business users, design the logic and the accounting treatment, and test everything in production-safe steps (the account has no sandbox). I write the SuiteScript with **AI-assisted development (Claude)**, then review, test and deploy each script myself and maintain it as the business changes.

## About me

**Nissam CP**, Oracle NetSuite Certified Administrator · SuiteFoundation
NetSuite Administrator & Functional Consultant, Dubai, UAE. 12+ years in UAE ERP and accounting systems.

- Portfolio: [cpnissam.github.io](https://cpnissam.github.io)
- LinkedIn: [linkedin.com/in/nissamcp](https://www.linkedin.com/in/nissamcp)
- Email: cpnissam@gmail.com
