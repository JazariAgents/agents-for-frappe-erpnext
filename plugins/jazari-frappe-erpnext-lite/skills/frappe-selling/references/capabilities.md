# Capabilities — Selling, delivery and point of sale

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `sell.quotation` | Send a quotation | api | yes | reversible | Quotation | https://docs.frappe.io/erpnext/quotation |
| `sell.salesorder` | Confirm a sales order | api | yes | irreversible | Sales Order | https://docs.frappe.io/erpnext/sales-order |
| `sell.deliverynote` | Ship goods with a delivery note | api | yes | irreversible | Delivery Note | https://docs.frappe.io/erpnext/delivery-note |
| `sell.picklist` | Pick stock for an order | api | yes | reversible | Pick List | https://docs.frappe.io/erpnext/pick-list |
| `sell.packingslip` | Pack an order | api | yes | reversible | Packing Slip | https://docs.frappe.io/erpnext/packing-slip |
| `sell.shipment` | Book a shipment | api | yes | irreversible | Shipment | https://docs.frappe.io/erpnext/shipment |
| `sell.deliverytrip` | Plan a delivery trip | api | yes | reversible | — | https://docs.frappe.io/erpnext/delivery-trip |
| `sell.return` | Process a sales return | api | yes | irreversible | — | https://docs.frappe.io/erpnext/sales-return |
| `sell.customer` | Create and manage customers | api | yes | reversible | Customer | https://docs.frappe.io/erpnext/customer |
| `sell.customergroup` | Group customers | browser | yes | reversible | — | https://docs.frappe.io/erpnext/customer-group |
| `sell.territory` | Organise territories | browser | yes | reversible | Territory | https://docs.frappe.io/erpnext/territory |
| `sell.pricelist` | Maintain price lists | api | yes | reversible | — | https://docs.frappe.io/erpnext/price-lists |
| `sell.itemprice` | Set item prices | api | yes | reversible | — | https://docs.frappe.io/erpnext/item-price |
| `sell.pricingrule` | Apply a pricing rule | browser | yes | reversible | — | https://docs.frappe.io/erpnext/pricing-rule |
| `sell.promotional` | Run a promotional scheme | browser | yes | reversible | — | https://docs.frappe.io/erpnext/promotional-scheme |
| `sell.coupon` | Issue coupon codes | browser | yes | reversible | — | https://docs.frappe.io/erpnext/coupon-code |
| `sell.loyalty` | Run a loyalty program | browser | yes | reversible | — | https://docs.frappe.io/erpnext/loyalty-program |
| `sell.salesperson` | Track sales people and commission | browser | yes | reversible | — | https://docs.frappe.io/erpnext/sales-person |
| `sell.creditlimit` | Enforce a customer credit limit | browser | yes | reversible | — | https://docs.frappe.io/erpnext/credit-limit |
| `sell.pos` | Sell at the point of sale | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/point-of-sale |
| `sell.posprofile` | Configure a POS profile | browser | yes | reversible | POS Profile | https://docs.frappe.io/erpnext/pos-profile |
| `sell.posconsolidate` | Consolidate POS invoices | browser | yes | irreversible | — | https://docs.frappe.io/erpnext/pos-invoice-consolidation |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Sell at the point of sale**: **On this screen:** Set up a **POS Profile** first; the Point of Sale screen asks for one. **Also read:** https://docs.frappe.io/erpnext/point-of-sale/setup **Also read:** https://docs.frappe.io/erpnext/pos-workflows
