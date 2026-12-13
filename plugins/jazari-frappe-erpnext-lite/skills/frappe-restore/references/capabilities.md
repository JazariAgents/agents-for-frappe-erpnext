# Capabilities — Undo and restore

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `bench.backup` | Back up a site | bench | no | reversible | — | https://docs.frappe.io/framework/user/en/bench/reference/backup |
| `bench.restore` | Restore a site from a backup | bench | yes | irreversible | — | https://docs.frappe.io/framework/user/en/bench/reference/restore |
| `bench.partialrestore` | Restore selected tables only | bench | yes | irreversible | — | https://docs.frappe.io/framework/user/en/bench/reference/partial-restore |
| `cloud.site.backup` | Back up a Frappe Cloud site | browser | no | reversible | — | https://docs.frappe.io/cloud/sites/backups |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Back up a Frappe Cloud site**: **Path:** open https://frappecloud.com/dashboard → **Backups** in the sidebar
