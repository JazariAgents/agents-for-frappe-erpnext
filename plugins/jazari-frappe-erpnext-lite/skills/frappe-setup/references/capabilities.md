# Capabilities — Set up a company and go live

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `setup.company` | Set up a company | browser | no | reversible | — | https://docs.frappe.io/erpnext/company-setup |
| `setup.getting.started` | Run the ERPNext getting-started checklist | guide | no | reversible | — | https://docs.frappe.io/erpnext/getting-started-with-erpnext |
| `setup.fiscalyear` | Set the fiscal year | browser | yes | reversible | Fiscal Year | https://docs.frappe.io/erpnext/fiscal-year |
| `setup.coa` | Set up the chart of accounts | browser | yes | reversible | — | https://docs.frappe.io/erpnext/chart-of-accounts |
| `setup.currency` | Configure currencies and exchange rates | browser | yes | reversible | — | https://docs.frappe.io/erpnext/currency-exchange-settings |
| `setup.naming` | Configure naming series | browser | yes | reversible | Document Naming Settings: Single DocType. `PUT /api/v2/document/Document%20Naming%20Settings/Document%20Naming%20Settings` with `transaction_type` and `naming_series_options`, then `POST /api/v2/document/Document%20Naming%20Settings/Document%20Naming%20Settings/method/update_series` to apply. Read the current list first. | https://docs.frappe.io/erpnext/naming-series |
| `setup.letterhead` | Add a letter head | browser | yes | reversible | Letter Head | https://docs.frappe.io/erpnext/letter-head |
| `setup.email` | Connect an email account | browser | yes | reversible | Email Account | https://docs.frappe.io/erpnext/email-account |
| `setup.emailtemplate` | Create an email template | browser | yes | reversible | Email Template | https://docs.frappe.io/erpnext/email-template |
| `setup.systemsettings` | Change system settings | browser | yes | reversible | — | https://docs.frappe.io/erpnext/system-settings |
| `setup.globaldefaults` | Set global defaults | browser | yes | reversible | — | https://docs.frappe.io/erpnext/global-defaults |
| `setup.assignmentrule` | Assign documents automatically | browser | yes | reversible | Assignment Rule | https://docs.frappe.io/erpnext/assignment-rule |
| `setup.autorepeat` | Repeat a document on a schedule | browser | yes | reversible | Auto Repeat | https://docs.frappe.io/erpnext/auto-repeat |
| `setup.notifications` | Send notifications on events | browser | yes | reversible | Notification | https://docs.frappe.io/erpnext/notifications |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Configure naming series**: **On this screen:** Choose the transaction in **Select Transaction**, edit **Series List for this Transaction**, then press **Update**.
