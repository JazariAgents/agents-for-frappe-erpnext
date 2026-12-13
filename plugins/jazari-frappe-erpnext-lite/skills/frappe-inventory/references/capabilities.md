# Capabilities — Inventory and stock

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `stock.item` | Create and manage items | api | yes | reversible | Item | https://docs.frappe.io/erpnext/item |
| `stock.itemgroup` | Group items | browser | yes | reversible | Item Group | https://docs.frappe.io/erpnext/item-group |
| `stock.variants` | Create item variants | browser | yes | reversible | — | https://docs.frappe.io/erpnext/item-variants |
| `stock.attribute` | Define item attributes | browser | yes | reversible | Item Attribute | https://docs.frappe.io/erpnext/item-attribute |
| `stock.bundle` | Sell a product bundle | browser | yes | reversible | Product Bundle | https://docs.frappe.io/erpnext/product-bundle |
| `stock.uom` | Manage units of measure | browser | yes | reversible | — | https://docs.frappe.io/erpnext/uom |
| `stock.warehouse` | Set up warehouses | api | yes | reversible | Warehouse | https://docs.frappe.io/erpnext/warehouse |
| `stock.entry` | Make a stock entry | api | yes | irreversible | Stock Entry | https://docs.frappe.io/erpnext/stock-entry |
| `stock.reconciliation` | Reconcile physical stock | api | yes | irreversible | Stock Reconciliation | https://docs.frappe.io/erpnext/stock-reconciliation |
| `stock.openingstock` | Load opening stock | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/opening-stock |
| `stock.batch` | Track batches | api | yes | reversible | Batch | https://docs.frappe.io/erpnext/batch |
| `stock.serial` | Track serial numbers | api | yes | reversible | Serial No | https://docs.frappe.io/erpnext/serial-no |
| `stock.bundleserial` | Use the serial and batch bundle | api | yes | reversible | — | https://docs.frappe.io/erpnext/serial-and-batch-bundle |
| `stock.valuation` | Choose a valuation method | guide | no | reversible | — | https://docs.frappe.io/erpnext/fifo-and-moving-average |
| `stock.perpetual` | Run perpetual inventory | guide | no | reversible | — | https://docs.frappe.io/erpnext/perpetual-inventory |
| `stock.reservation` | Reserve stock for an order | browser | yes | reversible | — | https://docs.frappe.io/erpnext/stock-reservation |
| `stock.putaway` | Set putaway rules | browser | yes | reversible | Putaway Rule | https://docs.frappe.io/erpnext/putaway-rule |
| `stock.quality` | Inspect incoming quality | api | yes | reversible | Quality Inspection | https://docs.frappe.io/erpnext/quality-inspection |
| `stock.settings` | Configure stock settings | browser | yes | reversible | — | https://docs.frappe.io/erpnext/stock-settings |
| `stock.ledger` | Read the stock ledger | browser | no | reversible | — | https://docs.frappe.io/erpnext/stock-ledger |
| `stock.levelreport` | Check stock levels | browser | no | reversible | — | https://docs.frappe.io/erpnext/stock-level-report |
| `stock.closing` | Close a stock period | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/stock-closing-entry |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Create item variants**: **On this screen:** Variants are made from a template Item: tick **Has Variants**, add the attributes, then **Create > Variant**.
- **Check stock levels**: **On this screen:** Stock Balance and Warehouse Wise Stock Balance are the other stock-level reports on v16.
