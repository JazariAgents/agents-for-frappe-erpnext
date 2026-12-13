# Capabilities — CRM and the sales pipeline

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `crm.lead` | Capture leads | api | yes | reversible | CRM Lead | https://docs.frappe.io/crm/lead |
| `crm.deal` | Move deals through the pipeline | api | yes | reversible | CRM Deal | https://docs.frappe.io/crm/deal |
| `crm.task` | Track CRM tasks | api | yes | reversible | CRM Task | https://docs.frappe.io/crm/task |
| `crm.note` | Keep notes on a deal | api | yes | reversible | — | https://docs.frappe.io/crm/note |
| `crm.organization` | Track organizations | api | yes | reversible | CRM Organization | https://docs.frappe.io/crm/organization |
| `crm.emailtemplate` | Reply with email templates | browser | yes | reversible | — | https://docs.frappe.io/crm/email-template |
| `crm.telephony` | Log calls against a deal | browser | yes | reversible | — | https://docs.frappe.io/crm/call-log |
| `crm.sla` | Set a CRM service level agreement | browser | yes | reversible | — | https://docs.frappe.io/crm/service-level-agreement |
| `crm.status` | Customize deal statuses | browser | yes | reversible | — | https://docs.frappe.io/crm/custom-statuses |
| `crm.webform` | Capture leads from a web form | browser | yes | reversible | — | https://docs.frappe.io/crm/capturing-leads/web-form |
| `crm.team` | Invite your sales team | browser | yes | reversible | — | https://docs.frappe.io/crm/inviting-your-team |
| `crm.whatsapp` | Message a contact on WhatsApp | browser | yes | irreversible | — | https://docs.frappe.io/crm/whatsapp |
| `crm.opportunity` | Work an opportunity in ERPNext | api | yes | reversible | Opportunity | https://docs.frappe.io/erpnext/opportunity |
| `crm.campaign` | Run a campaign | browser | yes | reversible | Campaign | https://docs.frappe.io/erpnext/campaign |
| `crm.emailcampaign` | Send an email campaign | browser | yes | irreversible | Email Campaign | https://docs.frappe.io/erpnext/email-campaign |
| `crm.newsletter` | Send a newsletter | browser | yes | irreversible | Newsletter | https://docs.frappe.io/erpnext/newsletter |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Capture leads**: **Path:** open https://your-site/crm → **Leads** in the sidebar
- **Move deals through the pipeline**: **Path:** https://your-site/crm → **Deals** in the sidebar **On this screen:** On a first visit Frappe CRM opens an email setup screen; connect email or choose **Skip setup**.
- **Track CRM tasks**: **Path:** https://your-site/crm (the Frappe CRM interface), the *Task* screen
- **Keep notes on a deal**: **Path:** open https://your-site/crm → **Notes** in the sidebar
- **Track organizations**: **Path:** https://your-site/crm → **Organizations** in the sidebar
- **Reply with email templates**: **Path:** https://your-site/crm (the Frappe CRM interface), the *Email Template* screen
- **Log calls against a deal**: **Path:** https://your-site/crm (the Frappe CRM interface), the *Call Log* screen
- **Set a CRM service level agreement**: **Path:** https://your-site/crm → your name at the top left → **Settings** → **SLA Policies**
- **Customize deal statuses**: **Path:** https://your-site/desk → type *CRM Lead Status* or *CRM Deal Status* in the search bar at the top
- **Capture leads from a web form**: **Path:** https://your-site/crm → your name at the top left → **Settings** → **Forms**
- **Invite your sales team**: **Path:** https://your-site/crm → your name at the top left → **Settings** → **Users**, then **Invite User**
- **Message a contact on WhatsApp**: **Path:** **Needs Frappe's WhatsApp integration app**, which is not part of Frappe CRM and was not on the test site. Check `installed_apps` first; if it is missing, say so instead of looking for the screen
- **Work an opportunity in ERPNext**: **Path:** https://your-site/app → **Home > CRM > Sales Pipeline > Opportunity**
- **Run a campaign**: **Path:** https://your-site/app → **Home > CRM > Campaign > Campaign**
- **Send an email campaign**: **Path:** https://your-site/app → **Home > CRM > Campaign > Email Campaign**
- **Send a newsletter**: **Path:** **Not part of Frappe v16 itself**: Newsletter moved out of the framework into a separate app. Check `installed_apps` first; if it is missing, say so instead of looking for the screen
