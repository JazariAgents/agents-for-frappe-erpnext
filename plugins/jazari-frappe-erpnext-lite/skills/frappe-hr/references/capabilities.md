# Capabilities — HR and payroll

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `hr.employee` | Create employee records | api | yes | reversible | Employee | https://docs.frappe.io/hr/employee |
| `hr.onboarding` | Onboard a new employee | browser | yes | reversible | Employee Onboarding | https://docs.frappe.io/hr/employee-onboarding |
| `hr.separation` | Run employee separation | browser | yes | reversible | Employee Separation | https://docs.frappe.io/hr/employee-separation |
| `hr.attendance` | Mark attendance | api | yes | reversible | Attendance | https://docs.frappe.io/hr/attendance |
| `hr.autoattendance` | Automate attendance from check-ins | browser | yes | reversible | — | https://docs.frappe.io/hr/auto-attendance |
| `hr.checkin` | Record employee check-ins | api | yes | reversible | Employee Checkin | https://docs.frappe.io/hr/employee-checkin |
| `hr.shift` | Plan shifts | browser | yes | reversible | Shift Type | https://docs.frappe.io/hr/shift-type |
| `hr.leavetype` | Define leave types | browser | yes | reversible | Leave Type | https://docs.frappe.io/hr/leave-type |
| `hr.leavepolicy` | Set a leave policy | browser | yes | reversible | Leave Policy | https://docs.frappe.io/hr/leave-policy |
| `hr.leaveallocation` | Allocate leave | api | yes | reversible | Leave Allocation | https://docs.frappe.io/hr/leave-allocation |
| `hr.leaveapplication` | Approve a leave application | api | yes | reversible | Leave Application | https://docs.frappe.io/hr/leave-application |
| `hr.holidaylist` | Maintain the holiday list | browser | yes | reversible | Holiday List | https://docs.frappe.io/hr/holiday-list |
| `hr.salarystructure` | Build a salary structure | browser | yes | reversible | Salary Structure | https://docs.frappe.io/hr/salary-structure |
| `hr.salarycomponent` | Define salary components | browser | yes | reversible | Salary Component | https://docs.frappe.io/hr/salary-component |
| `hr.payrollentry` | Run payroll | api | yes | irreversible | Payroll Entry: follow `references/recipe.md` | https://docs.frappe.io/hr/payroll-entry |
| `hr.salaryslip` | Issue salary slips | api | yes | irreversible | Salary Slip | https://docs.frappe.io/hr/salary-slip |
| `hr.expenseclaim` | Process expense claims | api | yes | reversible | Expense Claim | https://docs.frappe.io/hr/expense-claim |
| `hr.advance` | Give an employee advance | api | yes | reversible | Employee Advance | https://docs.frappe.io/hr/employee-advance |
| `hr.appraisal` | Run an appraisal cycle | browser | yes | reversible | Appraisal Cycle | https://docs.frappe.io/hr/appraisal-cycle |
| `hr.jobopening` | Post a job opening | api | yes | reversible | Job Opening | https://docs.frappe.io/hr/job-opening |
| `hr.jobapplicant` | Track job applicants | api | yes | reversible | Job Applicant | https://docs.frappe.io/hr/job-applicant |
| `hr.taxexemption` | Collect tax exemption declarations | browser | yes | reversible | — | https://docs.frappe.io/hr/employee-tax-exemption-declaration |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Automate attendance from check-ins**: **Path:** https://your-site/desk → type *Shift Type* in the search bar at the top, open the shift, and tick **Enable Auto Attendance**
- **Run payroll**: **Also read:** https://docs.frappe.io/hr/salary-structure **Also read:** https://docs.frappe.io/hr/salary-slip
