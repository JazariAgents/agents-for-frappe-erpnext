# Capabilities — Accounting, invoicing and tax

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `acc.salesinvoice` | Raise a sales invoice | api | yes | irreversible | Sales Invoice | https://docs.frappe.io/erpnext/sales-invoice |
| `acc.purchaseinvoice` | Record a purchase invoice | api | yes | irreversible | Purchase Invoice | https://docs.frappe.io/erpnext/purchase-invoice |
| `acc.creditnote` | Issue a credit note | api | yes | irreversible | Sales Invoice | https://docs.frappe.io/erpnext/credit-note |
| `acc.debitnote` | Issue a debit note | api | yes | irreversible | Purchase Invoice | https://docs.frappe.io/erpnext/debit-note |
| `acc.paymententry` | Record a payment entry | api | yes | irreversible | Payment Entry | https://docs.frappe.io/erpnext/payment-entry |
| `acc.paymentrequest` | Send a payment request | api | yes | irreversible | — | https://docs.frappe.io/erpnext/payment-request |
| `acc.journalentry` | Post a journal entry | api | yes | irreversible | Journal Entry | https://docs.frappe.io/erpnext/journal-entry |
| `acc.paymentterms` | Set payment terms | browser | yes | reversible | — | https://docs.frappe.io/erpnext/payment-terms |
| `acc.bankreconciliation` | Reconcile the bank | browser | yes | reversible | — | https://docs.frappe.io/erpnext/bank-reconciliation |
| `acc.paymentreconciliation` | Reconcile payments against invoices | browser | yes | reversible | — | https://docs.frappe.io/erpnext/payment-reconciliation |
| `acc.openingbalance` | Enter opening balances | browser | yes | reversible | — | https://docs.frappe.io/erpnext/opening-balance |
| `acc.openinginvoices` | Import opening invoices | browser | yes | reversible | — | https://docs.frappe.io/erpnext/opening-invoice-creation-tool |
| `acc.costcenter` | Set up cost centers | browser | yes | reversible | Cost Center | https://docs.frappe.io/erpnext/cost-center |
| `acc.budget` | Set and track a budget | browser | yes | reversible | — | https://docs.frappe.io/erpnext/budget |
| `acc.dimensions` | Use accounting dimensions | browser | yes | reversible | — | https://docs.frappe.io/erpnext/accounting-dimensions |
| `acc.multicurrency` | Handle multi-currency accounting | guide | no | reversible | — | https://docs.frappe.io/erpnext/multi-currency-accounting |
| `acc.periodclose` | Close an accounting period | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/period-closing-voucher |
| `acc.freeze` | Freeze accounting entries | browser | yes | reversible | — | https://docs.frappe.io/erpnext/freeze-accounting-entries |
| `acc.deferred` | Set up deferred revenue and expense | browser | yes | reversible | — | https://docs.frappe.io/erpnext/deferred-accounting |
| `acc.dunning` | Chase overdue invoices with dunning | api | yes | irreversible | Dunning | https://docs.frappe.io/erpnext/dunning |
| `acc.soa` | Send a statement of accounts | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/process-statement-of-accounts |
| `acc.subscription` | Bill customers on a subscription | api | yes | irreversible | Subscription | https://docs.frappe.io/erpnext/subscription |
| `acc.assets` | Manage fixed assets | api | yes | reversible | Asset | https://docs.frappe.io/erpnext/asset |
| `acc.depreciation` | Run asset depreciation | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/asset-depreciation |
| `acc.shareholder` | Track shareholders and share transfers | browser | yes | reversible | — | https://docs.frappe.io/erpnext/share-transfer |
| `tax.setup` | Set up taxes | browser | yes | reversible | — | https://docs.frappe.io/erpnext/setting-up-taxes |
| `tax.salestemplate` | Create a sales tax template | browser | yes | reversible | Sales Taxes and Charges Template | https://docs.frappe.io/erpnext/sales-taxes-and-charges-template |
| `tax.purchasetemplate` | Create a purchase tax template | browser | yes | reversible | — | https://docs.frappe.io/erpnext/purchase-taxes-and-charges-template |
| `tax.itemtemplate` | Set item-level tax | browser | yes | reversible | Item Tax Template | https://docs.frappe.io/erpnext/item-tax-template |
| `tax.category` | Use tax categories | browser | yes | reversible | Tax Category | https://docs.frappe.io/erpnext/tax-category |
| `tax.rule` | Apply tax rules automatically | browser | yes | reversible | Tax Rule | https://docs.frappe.io/erpnext/tax-rule |
| `tax.withholding` | Set up withholding tax | browser | yes | reversible | Tax Withholding Category | https://docs.frappe.io/erpnext/tax-withholding-category |
| `tax.uaevat` | Set up UAE VAT | browser | yes | reversible | — | https://docs.frappe.io/erpnext/uae-vat-setup |
| `tax.ksavat` | Set up KSA VAT reporting | browser | yes | reversible | — | https://docs.frappe.io/erpnext/simplified_ksa_vat_management_and_reporting |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Freeze accounting entries**: **On this screen:** On the Accounts Settings form, the date field is **Accounts Frozen Till Date**.
- **Set up KSA VAT reporting**: **Path:** **Not part of ERPNext v16.** KSA VAT Setting and the KSA VAT report moved out of ERPNext into a separate app (Frappe's `KSA` app; ZATCA e-invoicing apps are made by other vendors). Check `installed_apps` first. If none of them is installed, say so plainly and do not improvise the report.
