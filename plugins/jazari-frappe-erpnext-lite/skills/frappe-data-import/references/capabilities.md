# Capabilities — Bulk import and migration

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `imp.dataimport` | Import records from a spreadsheet | browser | yes | reversible | Data Import: follow `references/recipe.md` | https://docs.frappe.io/erpnext/data-import |
| `imp.dataexport` | Export records to a spreadsheet | browser | no | reversible | — | https://docs.frappe.io/erpnext/data-export |
| `imp.bulkupdate` | Update many records at once | browser | yes | reversible | — | https://docs.frappe.io/erpnext/bulk-update |
| `imp.bulkrename` | Rename records in bulk | browser | yes | reversible | — | https://docs.frappe.io/erpnext/bulk-rename |
| `imp.coaimport` | Import a chart of accounts | browser | yes | reversible | Chart of Accounts Importer: `PUT /api/v2/document/Chart%20of%20Accounts%20Importer/Chart%20of%20Accounts%20Importer` — Single DocType, update only | https://docs.frappe.io/erpnext/chart-of-accounts-importer |
| `imp.masters` | Import accounting masters | browser | yes | reversible | — | https://docs.frappe.io/erpnext/import-accounting-masters |
| `imp.balances` | Import advances, payments and balances | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/import-advances-unallocated-payments-bank-stock-and-asset-balances |
| `imp.legacy` | Prepare and map legacy data | guide | no | reversible | — | https://docs.frappe.io/erpnext/prepare-and-map-legacy-data |
| `imp.validate` | Validate a migration | guide | no | reversible | — | https://docs.frappe.io/erpnext/validate-the-migration |
| `imp.quickbooks` | Migrate from QuickBooks | browser | yes | reversible | — | https://docs.frappe.io/erpnext/quickbooks-migrator |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Import advances, payments and balances**: **On this screen:** Advances and unallocated payments are Payment Entries; bank, stock and asset balances follow the steps in the page.
- **Migrate from QuickBooks**: **Path:** **Not available on ERPNext v16.** The QuickBooks Migrator was removed. Export the QuickBooks lists to spreadsheets and load them with **Data Import** (the frappe-data-import skill) instead. Tell the user this before starting.
