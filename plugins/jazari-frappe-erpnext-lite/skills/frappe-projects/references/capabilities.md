# Capabilities — Projects, tasks and timesheets

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `proj.project` | Run a project | api | yes | reversible | Project | https://docs.frappe.io/erpnext/project |
| `proj.task` | Manage tasks | api | yes | reversible | Task | https://docs.frappe.io/erpnext/tasks |
| `proj.timesheet` | Record timesheets | api | yes | reversible | Timesheet | https://docs.frappe.io/erpnext/timesheets |
| `proj.template` | Start from a project template | browser | yes | reversible | Project Template | https://docs.frappe.io/erpnext/project-template |
| `proj.costing` | Track project costing | browser | no | reversible | — | https://docs.frappe.io/erpnext/project-costing |
| `proj.profitability` | Measure project profitability | browser | no | reversible | — | https://docs.frappe.io/erpnext/project-profitability |
| `proj.billing` | Bill a customer from a timesheet | api | yes | irreversible | — | https://docs.frappe.io/erpnext/sales-invoice-from-timesheet |
| `proj.activitycost` | Set activity costs | browser | yes | reversible | Activity Cost | https://docs.frappe.io/erpnext/activity-cost |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Measure project profitability**: **On this screen:** Set the report's **Project** filter to see one project. ERPNext v16 has no separate Project Profitability report.
