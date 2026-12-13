# Capabilities — Support tickets and service levels

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `hd.ticket` | Handle support tickets | api | yes | reversible | HD Ticket | https://docs.frappe.io/helpdesk/ticket |
| `hd.sla` | Set service level agreements | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/service-level-agreement |
| `hd.team` | Route tickets to teams | browser | yes | reversible | HD Team | https://docs.frappe.io/helpdesk/team |
| `hd.routing` | Route tickets automatically | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/ticket-routing |
| `hd.priority` | Set ticket priorities | browser | yes | reversible | HD Ticket Priority | https://docs.frappe.io/helpdesk/ticket-priority |
| `hd.tickettype` | Define ticket types | browser | yes | reversible | HD Ticket Type | https://docs.frappe.io/helpdesk/ticket-type |
| `hd.agent` | Invite and manage agents | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/agent |
| `hd.savedreplies` | Answer faster with saved replies | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/saved-replies |
| `hd.kb` | Publish knowledge base articles | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/knowledge-base |
| `hd.email` | Connect a support email account | browser | yes | reversible | — | https://docs.frappe.io/helpdesk/email-communication |
| `hd.issue` | Track an issue in ERPNext | api | yes | reversible | Issue | https://docs.frappe.io/erpnext/issue |
| `hd.warranty` | Handle a warranty claim | api | yes | reversible | Warranty Claim | https://docs.frappe.io/erpnext/warranty-claim |
| `hd.maintenance` | Schedule maintenance visits | api | yes | reversible | Maintenance Schedule | https://docs.frappe.io/erpnext/maintenance-schedule |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Handle support tickets**: **Path:** https://your-site/helpdesk → **Tickets** in the sidebar
- **Set service level agreements**: **Path:** https://your-site/helpdesk (the Frappe Helpdesk interface), the *Service Level Agreement* screen
- **Route tickets to teams**: **Path:** https://your-site/helpdesk → your name at the top left → **Settings** → **Teams**
- **Route tickets automatically**: **Path:** https://your-site/helpdesk → your name at the top left → **Settings** → **Assignment Rules**
- **Set ticket priorities**: **Path:** open https://your-site/helpdesk → **HD Ticket Priority** in the sidebar
- **Define ticket types**: **Path:** https://your-site/desk → type *HD Ticket Type* in the search bar at the top
- **Invite and manage agents**: **Path:** https://your-site/helpdesk → your name at the top left → **Settings** → **Agents**, then **Invite Agents**
- **Answer faster with saved replies**: **Path:** https://your-site/helpdesk → your name at the top left → **Settings** → **Saved Replies** (record type *HD Saved Reply*)
- **Publish knowledge base articles**: **Path:** https://your-site/helpdesk → **Knowledge Base** in the sidebar
- **Connect a support email account**: **Path:** https://your-site/helpdesk → your name at the top left → **Settings** → **Email Accounts**
- **Track an issue in ERPNext**: **Path:** https://your-site/app → **Home > Support > Issues > Issue**
- **Handle a warranty claim**: **Path:** https://your-site/app → **Home > Support > Warranty > Warranty Claim**
- **Schedule maintenance visits**: **Path:** https://your-site/app → **Home > Support > Maintenance > Maintenance Schedule**
