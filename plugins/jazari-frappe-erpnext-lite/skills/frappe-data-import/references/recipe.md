# Import a spreadsheet — the tested recipe

Tested on a live site with the REST calls below. In this edition make each one through Frappe's MCP server
or frappectl, as `${CLAUDE_PLUGIN_ROOT}/skills/frappe-connect/references/adapters/calls.md` explains, with
the same safety steps as every other change. Never write your own code that calls the site.

## Import a spreadsheet: the tested recipe

This is Frappe's own Data Import, driven through the API. Every step was run on a live Frappe 16.56 site.
It gives the dry run this skill promises: the preview checks every row and saves nothing.

1. **Upload the file.** `POST /api/v2/method/upload_file` as `multipart/form-data` with `file` (a `.csv` or
   `.xlsx`) and `is_private` = `1`. Keep the `file_url` from the answer.
2. **Make the import record.** `POST /api/v2/document/Data%20Import` with `reference_doctype` (for example
   `Customer`), `import_type` (`Insert New Records` or `Update Existing Records`) and `import_file` (the
   `file_url`). Its name contains spaces and colons: URL-encode it in every later call.
3. **Dry run.** `POST /api/v2/document/Data%20Import/<name>/method/get_preview_from_template`. The answer
   lists the columns it matched, the rows, and `warnings` (a wrong value, an unknown column). **Nothing is
   saved.** Show the user the row count and every warning.
4. **Fix every warning first.** If there is any warning, the import is accepted in step 5 but **never runs**:
   it stays `Pending` with no log. Correct the file, upload it again, and repeat from step 2.
5. **Snapshot, then sample, then the rest.** Snapshot the Data Import record and, for `Update Existing Records`,
   every record the file changes. The dry run shows only the first 10 rows, so read the IDs from the file
   itself and save each of those records in full: **use a `.csv` file for an update import of more than 10
   rows**, because you cannot read the rows of an `.xlsx` or a Google Sheet. If you cannot list every record
   the import changes, do not start it: ask the user to start it from the Data Import screen, after telling
   them which records have no snapshot. Import a file with the first few rows, check them, then a file with
   the remaining rows (the full file again would import the first rows twice):
   `POST /api/v2/method/frappe.core.doctype.data_import.data_import.form_start_import` with
   `{"data_import": "<name>"}`. It runs in the background, so the scheduler and workers must be running.
6. **Check the result.** Read the record's `status` (`Success`, `Partial Success`, `Error`) and the log:
   `GET /api/v2/document/Data%20Import%20Log` filtered on `data_import`. Each row says `success` and the
   record it made. Re-read a few of those records from the site before telling the user it worked.

More than 25 rows stops and shows the count first, as the guardrails say. An import adds records; it does
not undo itself. To remove an import, the records it made must be deleted one by one (recreate class).
