# Capabilities — Manufacturing and production

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `mfg.bom` | Build a bill of materials | api | yes | reversible | BOM | https://docs.frappe.io/erpnext/bill-of-materials |
| `mfg.bomcreator` | Design a BOM with the BOM creator | browser | yes | irreversible | BOM Creator: read the page, then `get_doctype_schema`; a `design_file` field means the rebuilt screen (ERPNext 16.53 and later) | https://docs.frappe.io/erpnext/bom-creator-new |
| `mfg.bomupdate` | Update BOMs in bulk | browser | yes | reversible | BOM Update Tool: `PUT /api/v2/document/BOM%20Update%20Tool/BOM%20Update%20Tool` — Single DocType, update only | https://docs.frappe.io/erpnext/bom-update-tool |
| `mfg.workorder` | Run a work order | api | yes | irreversible | Work Order | https://docs.frappe.io/erpnext/work-order |
| `mfg.jobcard` | Record work on a job card | api | yes | irreversible | Job Card | https://docs.frappe.io/erpnext/job-card |
| `mfg.productionplan` | Plan production | api | yes | reversible | Production Plan | https://docs.frappe.io/erpnext/production-plan |
| `mfg.mrp` | Plan material requirements | guide | no | reversible | — | https://docs.frappe.io/erpnext/material-requirements-planning-mrp |
| `mfg.workstation` | Set up workstations | browser | yes | reversible | — | https://docs.frappe.io/erpnext/workstation |
| `mfg.operation` | Define operations and routing | browser | yes | reversible | — | https://docs.frappe.io/erpnext/routing |
| `mfg.capacity` | Plan capacity | guide | no | reversible | — | https://docs.frappe.io/erpnext/capacity-planning |
| `mfg.plantfloor` | Watch the plant floor | browser | no | reversible | — | https://docs.frappe.io/erpnext/plant-floor |
| `mfg.scrap` | Handle scrap and disassembly | browser | yes | reversible | — | https://docs.frappe.io/erpnext/scrap-management |
| `mfg.settings` | Configure manufacturing settings | browser | yes | reversible | Manufacturing Settings: `PUT /api/v2/document/Manufacturing%20Settings/Manufacturing%20Settings` — Single DocType, update only | https://docs.frappe.io/erpnext/manufacturing-settings |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Design a BOM with the BOM creator**: **Two screens exist. Look before you click.** ERPNext 16.53 rebuilt this tool. If the form has a **Design File** field and the tabs Design, Costing and Details, it is the new one: follow the official page. If it shows only a tree with an item dialog, the site is older: follow https://docs.frappe.io/erpnext/bom-creator instead. **What Create BOMs does:** in the background it makes and **submits** one BOM for every assembly in the tree, lowest level first. The line under the tree says how many. Tell the user that number and get a yes before clicking; submitted BOMs are cancelled, never edited. **Producing an item at each operation:** the tick box is labelled *Produce Item per Operation* or *Produce an Item at Each Operation* depending on the patch. Tick it only when each operation makes an item the user keeps in stock. It needs Operation and Workstation Type records, and creates a single BOM that lists the operations and what each one makes. **If it fails:** the status turns Failed, the reason is in Error Log on the Details tab, and no BOM from that run is kept. Fix the cause and click Create BOMs again. **Reversibility:** reversible until Create BOMs is clicked, irreversible after (the BOMs are submitted)
- **Handle scrap and disassembly**: **On this screen:** Scrap items are a table on the BOM; whether scrap is taken from the BOM is set in **Manufacturing Settings**.
