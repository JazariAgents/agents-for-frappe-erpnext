# Calls: how this edition reaches the site

## Contents

- the six calls, and how each is made
- read the record type before writing
- Settings, reports, returns and drafts
- lists and paging
- create the next document from the previous one
- errors

Each skill's `references/capabilities.md` names, for every capability, the DocType to work with or the call
to make. This edition never makes a REST call itself and never handles an API key: each call below is made
through Frappe's MCP connector (`mcp.md`) or `frappectl` (`frappectl.md`), the two files beside this one,
which give the exact tool or command. Never write your own code that calls the site.
Source: https://docs.frappe.io/framework/user/en/guides/integration/rest_api

## The six calls everything is made of

Frappe gives every DocType the same calls, so these reach ERPNext, HR, CRM, Helpdesk and any custom app.

| What | REST call (API v2) | Through MCP | Through frappectl |
|---|---|---|---|
| list | `GET /api/v2/document/{doctype}` | `list_documents` | `doc list` |
| read one | `GET /api/v2/document/{doctype}/{name}` | `get_document` | `doc get` |
| create | `POST /api/v2/document/{doctype}` | `create_document` | `doc create` |
| update | `PUT /api/v2/document/{doctype}/{name}` | `update_document` | `doc update` |
| delete | `DELETE /api/v2/document/{doctype}/{name}` | `delete_document` | `doc delete` |
| submit / cancel | `POST /api/v2/document/{doctype}/{name}/method/submit` · `.../method/cancel` | `call_document_method` | `doc submit` / `doc cancel` |

Plus: the record type's fields (`GET /api/v2/doctype/{doctype}/meta`: `get_doctype_schema`, `frappectl doctype
show`), a count (`/count`: `count_documents`), any whitelisted method (`/api/v2/method/<dotted.path>`:
`call_method`, `frappectl method call`), and a file upload (`upload_file`: `frappectl file`, or the Desk; the
MCP server has no file tool).

**When submit or cancel answers "not whitelisted" (403).** On v16, **Journal Entry** and **Stock
Reconciliation** replace the standard submit and cancel, so the calls above are refused for them (tested on
ERPNext 16.55). Use Frappe's general methods instead, through `call_method` or `frappectl api method/...`:

- submit: read the document, then `frappe.client.submit` with `{"doc": <the whole document as read>}`
- cancel: `frappe.client.cancel` with `{"doctype": "<DocType>", "name": "<name>"}`

It is still a submit or a cancel: the same reversibility and the same safety steps.

## Read the record type before writing

**Never guess a DocType name or a field name.** Find the record type with `search_doctypes` (or `frappectl
doctype list`), then read its fields with `get_doctype_schema` (`frappectl doctype show "<DocType>" --json`):
the fields, their types, which are mandatory, and the child tables. It also says whether this user may
create, write, submit or delete, so check it before promising an action. Build the record from that.

A create is a flat JSON object of fieldname → value; child tables are arrays of objects on the parent, as in
Frappe's documented Lead example: `{"lead_name": "Mustermann"}`.

- **Settings are Single DocTypes** (Manufacturing, Stock, Selling, Accounts, System and Website Settings and
  the other `... Settings`). Each holds exactly one record, named like the DocType: update it, never create
  it. The schema shows `issingle: 1`.
- **Reports are not DocTypes.** Balance Sheet, Profit and Loss, General Ledger and the rest run through the
  method `frappe.desk.query_report.run` with `report_name` and `filters` (the answer has `message.columns`
  and `message.result`), or `frappectl report run`, or in the Desk. **frappe-reports** has the filters that
  were tested.
- **A return is not its own DocType.** A credit note, debit note or sales or purchase return is the same
  DocType with the return flag set and negative quantities: make it with the return mapper below, never by
  copying the original by hand or inventing a `... (return)` type.
- **Only a submitted document reaches the ledger**; a create alone leaves a draft.
- **"Please set the document name"**: this record type is named by the user (POS Profile, Email Template,
  Notification, Assignment Rule and others). Put the chosen name in the record as `"name": "..."` (tested
  on v16).

## Lists and paging

Ask only for the fields you need; without them only `name` comes back. Filters are SQL-style conditions,
`[["DocType","field","=","value"]]` (`-f field=value` or `--filters-json` in frappectl). A list returns 20 rows
unless told otherwise and says `has_next_page`: raise `start` for the next page (`--all` in frappectl), and
stop when a page comes back short.
Source: https://docs.frappe.io/framework/user/en/guides/integration/rest_api/listing_documents

## Create the next document from the previous one

In ERPNext a sale or a purchase is a chain: quotation, order, delivery, invoice, payment. Each document must
be **made from the one before it**, the way the Desk's **Create** button does it. A document posted fresh with
the same items is **not linked**: on a live site a delivery note posted on its own left its sales order at 0%
delivered and its quotation still "Open" (tested on ERPNext 16.55).

1. Call the mapper with the earlier document's name: `call_method` with `{"source_name": "<name>"}`, or
   `frappectl api method/<mapper> -F source_name=<name> -X POST`. The answer is the new document, filled in
   and linked, **not yet saved**.
2. Change only what the user asked for (dates, quantities, warehouse), then save it (`create_document`, or
   `frappectl doc create` with the answer on standard input) and submit it as usual.
3. Re-read the earlier document and check its status moved on (for example `per_delivered`, `per_billed`).

| From → to | Mapper | Arguments |
|---|---|---|
| Quotation → Sales Order | `erpnext.selling.doctype.quotation.quotation.make_sales_order` | `source_name` |
| Sales Order → Delivery Note | `erpnext.selling.doctype.sales_order.sales_order.make_delivery_note` | `source_name` |
| Sales Order → Sales Invoice | `erpnext.selling.doctype.sales_order.sales_order.make_sales_invoice` | `source_name` |
| Delivery Note → Sales Invoice | `erpnext.stock.doctype.delivery_note.delivery_note.make_sales_invoice` | `source_name` |
| Sales Invoice → credit note | `erpnext.accounts.doctype.sales_invoice.sales_invoice.make_sales_return` | `source_name` |
| Delivery Note → sales return | `erpnext.stock.doctype.delivery_note.delivery_note.make_sales_return` | `source_name` |
| Material Request → Purchase Order | `erpnext.stock.doctype.material_request.material_request.make_purchase_order` | `source_name` |
| Purchase Order → Purchase Receipt | `erpnext.buying.doctype.purchase_order.purchase_order.make_purchase_receipt` | `source_name` |
| Purchase Order → Purchase Invoice | `erpnext.buying.doctype.purchase_order.purchase_order.make_purchase_invoice` | `source_name` |
| Purchase Receipt → Purchase Invoice | `erpnext.stock.doctype.purchase_receipt.purchase_receipt.make_purchase_invoice` | `source_name` |
| Purchase Invoice → debit note | `erpnext.accounts.doctype.purchase_invoice.purchase_invoice.make_debit_note` | `source_name` |
| Purchase Receipt → purchase return | `erpnext.stock.doctype.purchase_receipt.purchase_receipt.make_purchase_return` | `source_name` |
| Sales or Purchase Invoice → Payment Entry | `erpnext.accounts.doctype.payment_entry.payment_entry.get_payment_entry` | `dt`, `dn` |
| Work Order → Stock Entry (transfer or manufacture) | `erpnext.manufacturing.doctype.work_order.work_order.make_stock_entry` | `work_order_id`, `purpose`, `qty` |

Every row above was run on the live site and moved the earlier document's status on. A **credit note** made
this way keeps its own balance by default (**Update Outstanding for Self** is ticked), so the original invoice
still shows the full amount owed: untick it before saving to reduce the invoice, or reconcile the two
afterwards with Payment Reconciliation. Say which to the user.

## Errors

- **403**: the signed-in user lacks the role, or the method is not whitelisted. Name the missing permission.
  From ERPNext 16.36 and 16.50 more actions also check permission on the records they touch (the account,
  warehouse, asset, work order or project), so a user who could do this on an older site may now be refused.
  Say which record type the error names; do not retry and do not switch to another user.
- **401 with "Access not allowed from this IP Address"**: not a bad sign-in. The user has a Restrict IP list,
  and from Frappe 16.33 that list applies to API keys and OAuth too. Someone with access adds this computer's
  address on the User record.
- **A validation error (HTTP 417)**: repeat the site's reason to the user word for word.
- **429**: rate limited, by the site's overall budget or by one method's own limit; `Retry-After` says when to
  resume. From Frappe 16.53 a method's limit follows the method, not the address. Wait; never retry in a loop.
  Source: https://docs.frappe.io/framework/deployment/rate-limiting
- **A submitted document (docstatus 1) rejects edits.** Amend or cancel instead, and say which before acting.
- **The site is older than v16**, or `/api/v2/` answers 404: this edition cannot reach it through MCP or
  frappectl. Work through the Desk with the user.
