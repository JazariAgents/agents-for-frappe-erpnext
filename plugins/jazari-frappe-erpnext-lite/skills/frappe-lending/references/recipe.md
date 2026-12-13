# A loan from product to repayment — the tested recipe

Tested on a live site with the REST calls below. In this edition make each one through Frappe's MCP server
or frappectl, as `${CLAUDE_PLUGIN_ROOT}/skills/frappe-connect/references/adapters/calls.md` explains, with
the same safety steps as every other change. Never write your own code that calls the site.

## A loan from product to repayment: the tested recipe

Run on a live Frappe Lending 16.8 site on 2026-11-14, start to finish.

**Set up once per company before the first loan product** (the first attempt failed without it):

1. A **Loan Demand Offset Order** (the order in which a collection pays off what is due), for example
   `{"title": "Standard", "components": [{"demand_type": "EMI (Principal + Interest)"}, {"demand_type": "Penalty"}, {"demand_type": "Charges"}]}`.
2. On the **Company**, Lending tab: set the four `collection_offset_sequence_for_...` fields to it.
   Page: https://docs.frappe.io/lending/loan-management/setup/company-level-setup.
3. The accounts the product posts to: a loan account and interest and penalty receivable and accrued
   accounts (Asset), interest, penalty and suspense income accounts (Income), plus the disbursement and
   payment accounts. Ask the user which accounts to use; create any that are missing only after a yes.

Then:

1. `POST /api/v2/document/Loan%20Product` with the code, name, rate, company, `is_term_loan`,
   `repayment_schedule_type` and the accounts above.
2. `POST /api/v2/document/Loan%20Application`, set `status` to `Approved` once the user approves it, then submit.
3. Make the loan **from the application**: `POST /api/v2/method/lending.loan_management.doctype.loan_application.loan_application.create_loan`
   with `{"source_name": "<application>"}`, save the answer as a Loan, and submit it.
4. Disburse **from the loan**: `POST /api/v2/method/lending.loan_management.doctype.loan.loan.make_loan_disbursement`
   with `{"loan": "<loan>", "as_dict": 1}`, save the answer as a Loan Disbursement, and submit it. The loan's
   status becomes `Disbursed`.
5. Repayment **from the loan**: `POST /api/v2/method/lending.loan_management.doctype.loan.loan.make_repayment_entry`
   with `loan`, `applicant_type`, `applicant`, `loan_product`, `company`, `loan_disbursement` and `"as_dict": 1`;
   set `amount_paid`, save it as a Loan Repayment, and submit it.

Submitting a loan, a disbursement or a repayment posts to the ledger: irreversible, as everywhere else.
