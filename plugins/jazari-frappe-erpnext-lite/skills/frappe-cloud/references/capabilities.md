# Capabilities — Frappe Cloud — sites, benches, servers

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `cloud.site.create` | Create a site on Frappe Cloud | browser | no | reversible | — | https://docs.frappe.io/cloud/sites/creating-a-new-site |
| `cloud.bench.create` | Create a bench group on Frappe Cloud | browser | no | reversible | — | https://docs.frappe.io/cloud/benches/create-new |
| `cloud.bench.concepts` | Understand benches and bench groups | guide | no | reversible | — | https://docs.frappe.io/cloud/what-are-benches-and-bench-groups |
| `cloud.bench.update` | Update a bench group | browser | yes | reversible | — | https://docs.frappe.io/cloud/benches/updating_a_bench |
| `cloud.app.custom` | Add a custom app to a bench | browser | yes | reversible | — | https://docs.frappe.io/cloud/benches/custom-app |
| `cloud.server.new` | Create a server | browser | no | reversible | — | https://docs.frappe.io/cloud/servers/new |
| `cloud.site.backup` | Back up a Frappe Cloud site | browser | no | reversible | — | https://docs.frappe.io/cloud/sites/backups |
| `cloud.site.migrate` | Move a site between benches or servers | browser | yes | reversible | — | https://docs.frappe.io/cloud/site/site-migrations/move-site-to-different-server-or-bench |
| `cloud.domain` | Add a custom domain to a Frappe Cloud site | browser | yes | reversible | — | https://docs.frappe.io/cloud/sites/custom-domains |
| `cloud.billing` | Manage billing and payments | browser | yes | irreversible | — | https://docs.frappe.io/cloud/billing/bill-payments |
| `cloud.ssh` | Connect to a bench over SSH | browser | no | reversible | — | https://docs.frappe.io/cloud/benches/ssh |
| `cloud.marketplace` | Install a marketplace app | browser | yes | reversible | — | https://docs.frappe.io/cloud/installing-an-app |
| `cloud.publishapp` | Publish an app to the marketplace | browser | yes | reversible | — | https://docs.frappe.io/cloud/marketplace/publishing-an-app-to-marketplace |
| `cloud.siteplan` | Change a site plan | browser | yes | reversible | — | https://docs.frappe.io/cloud/how-to-change-a-site-plan |
| `cloud.serverscript` | Enable server scripts on a site | browser | yes | reversible | — | https://docs.frappe.io/cloud/enable-server-script |
| `cloud.logs` | Read site and bench logs | browser | no | reversible | — | https://docs.frappe.io/cloud/logs |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Create a site on Frappe Cloud**: **Path:** open https://frappecloud.com/dashboard → **Sites** in the sidebar
- **Create a bench group on Frappe Cloud**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Creating a new bench* screen
- **Update a bench group**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Updating a Bench* screen
- **Add a custom app to a bench**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *How to install a custom app* screen
- **Create a server**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Creating new server* screen
- **Back up a Frappe Cloud site**: **Path:** open https://frappecloud.com/dashboard → **Backups** in the sidebar
- **Move a site between benches or servers**: **Path:** open https://frappecloud.com/dashboard → **Migrations** in the sidebar
- **Add a custom domain to a Frappe Cloud site**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Custom Domains* screen
- **Manage billing and payments**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Bill Payments* screen
- **Connect to a bench over SSH**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *SSH Access* screen
- **Install a marketplace app**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Installing an app* screen
- **Publish an app to the marketplace**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Publishing an App to Marketplace* screen
- **Change a site plan**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Change a site plan* screen
- **Enable server scripts on a site**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Enable Server Script* screen
- **Read site and bench logs**: **Path:** the Frappe Cloud dashboard (https://frappecloud.com/dashboard), the *Logs* screen
