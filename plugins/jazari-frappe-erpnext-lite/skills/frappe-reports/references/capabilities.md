# Capabilities — Reports, dashboards and Insights

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `rep.generalledger` | Read the general ledger | browser | no | reversible | — | https://docs.frappe.io/erpnext/general-ledger |
| `rep.balancesheet` | Produce a balance sheet | browser | no | reversible | — | https://docs.frappe.io/erpnext/balance-sheet |
| `rep.pandl` | Produce a profit and loss report | browser | no | reversible | — | https://docs.frappe.io/erpnext/profit-and-loss-report |
| `rep.cashflow` | Produce a cash flow report | browser | no | reversible | — | https://docs.frappe.io/erpnext/cash-flow-report |
| `rep.receivables` | Age receivables and payables | browser | no | reversible | — | https://docs.frappe.io/erpnext/accounts-receivable-and-payable |
| `rep.accountingreports` | Use the standard accounting reports | browser | no | reversible | — | https://docs.frappe.io/erpnext/accounting-reports |
| `rep.salesanalytics` | Analyse sales | browser | no | reversible | — | https://docs.frappe.io/erpnext/sales-analytics |
| `rep.custom` | Build a custom report | browser | yes | reversible | — | https://docs.frappe.io/erpnext/making-custom-reports |
| `rep.autoemail` | Email a report on a schedule | browser | yes | reversible | — | https://docs.frappe.io/erpnext/auto-email-reports |
| `rep.dashboards` | Build ERPNext dashboards | browser | yes | reversible | — | https://docs.frappe.io/erpnext/erpnext-dashboards |
| `ins.datasource` | Connect a data source in Insights | browser | yes | reversible | — | https://docs.frappe.io/insights/connect-data/add-data-source |
| `ins.query` | Write a query in Insights | browser | yes | reversible | — | https://docs.frappe.io/insights/querying/overview |
| `ins.expressions` | Use expressions in a query | browser | yes | reversible | — | https://docs.frappe.io/insights/querying/expressions |
| `ins.chart` | Chart a result in Insights | browser | yes | reversible | — | https://docs.frappe.io/insights/charts/overview |
| `ins.dashboard` | Publish an Insights dashboard | browser | yes | reversible | — | https://docs.frappe.io/insights/dashboards/overview |
| `ins.sharing` | Share a dashboard and control access | browser | yes | reversible | — | https://docs.frappe.io/insights/dashboards/sharing-and-access-control |
| `ins.permissions` | Set Insights permissions | browser | yes | reversible | — | https://docs.frappe.io/insights/permissions-access-control/overview |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Use the standard accounting reports**: **On this screen:** The other statements sit beside it in the same Reports section, and in the **Financial Reports** sidebar.
- **Connect a data source in Insights**: **Path:** https://your-site/insights → **Data Sources** in the sidebar
- **Write a query in Insights**: **Path:** https://your-site/insights → **Workbooks** in the sidebar. On Insights v3 a query lives inside a workbook; there is no separate Queries screen
- **Use expressions in a query**: **Path:** https://your-site/insights → **Workbooks** → open the query → **Column Expression**
- **Chart a result in Insights**: **Path:** https://your-site/insights → **Workbooks** → open the workbook and add a chart to the query
- **Publish an Insights dashboard**: **Path:** https://your-site/insights → **Dashboards** in the sidebar
- **Share a dashboard and control access**: **Path:** https://your-site/insights → open the dashboard → **Share**
- **Set Insights permissions**: **Path:** https://your-site/insights → open the dashboard or workbook → **Share** → **Teams with access**. Teams themselves are *Insights Team* records (type it in the Desk search bar)
