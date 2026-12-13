# Capabilities — Buying and procurement

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `buy.supplier` | Create and manage suppliers | api | yes | reversible | Supplier | https://docs.frappe.io/erpnext/supplier |
| `buy.materialrequest` | Raise a material request | api | yes | reversible | Material Request | https://docs.frappe.io/erpnext/material-request |
| `buy.rfq` | Send a request for quotation | api | yes | irreversible | Request for Quotation | https://docs.frappe.io/erpnext/request-for-quotation |
| `buy.supplierquotation` | Record a supplier quotation | api | yes | reversible | Supplier Quotation | https://docs.frappe.io/erpnext/supplier-quotation |
| `buy.purchaseorder` | Place a purchase order | api | yes | irreversible | Purchase Order | https://docs.frappe.io/erpnext/purchase-order |
| `buy.purchasereceipt` | Receive goods | api | yes | irreversible | Purchase Receipt | https://docs.frappe.io/erpnext/purchase-receipt |
| `buy.purchasereturn` | Return goods to a supplier | api | yes | irreversible | — | https://docs.frappe.io/erpnext/purchase-return |
| `buy.landedcost` | Add landed costs | api | yes | reversible | — | https://docs.frappe.io/erpnext/landed-cost-voucher |
| `buy.subcontracting` | Run subcontracting | browser | yes | reversible | — | https://docs.frappe.io/erpnext/subcontracting |
| `buy.scorecard` | Score suppliers | browser | yes | reversible | Supplier Scorecard | https://docs.frappe.io/erpnext/supplier-scorecard |
| `buy.blanketorder` | Agree a blanket order | api | yes | reversible | Blanket Order | https://docs.frappe.io/erpnext/blanket-order |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

