# Capabilities — Loans and lending

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `loan.product` | Set up a loan product | browser | yes | reversible | Loan Product | https://docs.frappe.io/lending/loan-product |
| `loan.application` | Process a loan application | browser | yes | reversible | Loan Application | https://docs.frappe.io/lending/loan-application |
| `loan.disbursement` | Disburse a loan | browser | yes | irreversible | Loan Disbursement | https://docs.frappe.io/lending/loan-disbursement |
| `loan.repayment` | Record a loan repayment | browser | yes | irreversible | Loan Repayment | https://docs.frappe.io/lending/loan-repayment |
| `loan.interest` | Accrue interest | browser | yes | irreversible | — | https://docs.frappe.io/lending/loan-interest-accrual |
| `loan.security` | Manage loan security | browser | yes | reversible | Loan Security | https://docs.frappe.io/lending/loan-security |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

