# Run payroll — the tested recipe

Tested on a live site with the REST calls below. In this edition make each one through Frappe's MCP server
or frappectl, as `${CLAUDE_PLUGIN_ROOT}/skills/frappe-connect/references/adapters/calls.md` explains, with
the same safety steps as every other change. Never write your own code that calls the site.

## Run payroll: the tested recipe

Run on a live Frappe HR 16.53 site on 2026-11-14: four employees, four salary slips, one accrual journal
entry. Creating a Payroll Entry alone makes no slips; these are the steps the Desk's buttons perform.

**Before the first payroll run, check these three settings. Each one stopped the test run:**

1. **Holiday lists are assigned, not just set.** On Frappe HR 16 an employee's or company's holiday list
   comes from a submitted **Holiday List Assignment** (`applicable_for` Company or Employee, `assigned_to`,
   `holiday_list`, `from_date`). Setting `holiday_list` on the Employee or the Company is not enough.
   Page: https://docs.frappe.io/hr/hr/leave-management/holiday-list-assignment.
2. **The payroll payable account must have account type Payable.** ERPNext's standard chart creates
   "Payroll Payable" without it.
3. **Every salary component needs an account for the company** (its `accounts` table).

Then:

1. `POST /api/v2/document/Payroll%20Entry` with `company`, `posting_date`, `payroll_frequency`, `start_date`,
   `end_date`, `currency`, `exchange_rate`, `payroll_payable_account` and `cost_center`.
2. Snapshot the Payroll Entry before every later step on it, then
   `POST /api/v2/document/Payroll%20Entry/<name>/method/fill_employee_details`. It fills the employee list
   **in the answer only** (`docs[0].employees`); it does not save it. Save it:
   `PUT /api/v2/document/Payroll%20Entry/<name>` with that `employees` list.
3. Submit the entry (`.../method/submit`). This creates the draft salary slips.
4. `POST /api/v2/document/Payroll%20Entry/<name>/method/submit_salary_slips`. This submits the slips and
   posts the accrual journal entry. It is irreversible: cancel the slips and the journal entry to undo it.
5. **Re-read the entry after steps 3 and 4.** Both calls can answer OK while the work fails: the entry then
   shows `status` = `Failed` and the reason in `error_message`. Read it to the user word for word.

Employees are picked by company, currency, payroll frequency, dates **and** the payroll payable account
on their Salary Structure Assignment. If none are found, check those match.
