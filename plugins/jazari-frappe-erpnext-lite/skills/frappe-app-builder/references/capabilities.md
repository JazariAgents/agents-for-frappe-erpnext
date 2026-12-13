# Capabilities — Build a Frappe app from scratch

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `app.create` | Create a new Frappe app | bench | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/create-an-app |
| `app.site.create` | Create a new site for an app | bench | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/create-a-site |
| `doctype.create` | Create a DocType | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/create-a-doctype |
| `doctype.features` | Turn on DocType features | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/doctype-features |
| `doctype.types` | Choose the right kind of DocType | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/types-of-doctype |
| `doctype.fieldtypes` | Pick the right field type | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/doctypes/fieldtypes |
| `doctype.naming` | Set how documents are named | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/doctypes/naming |
| `doctype.controller` | Write controller methods | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/controller-methods |
| `doctype.formscript` | Add a form script | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/tutorial/form-scripts |
| `doctype.child` | Use a child table | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/doctypes/child-doctype |
| `doctype.virtual` | Use virtual doc fields | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/virtual_docfield |
| `app.hooks` | Wire app behaviour with hooks | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/python-api/hooks |
| `app.database.api` | Query data with the database API | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/api/database |
| `app.document.api` | Work with documents in Python | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/api/document |
| `app.querybuilder` | Build safe queries with the query builder | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/api/query-builder |
| `app.jinja` | Render templates with the Jinja API | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/api/jinja |
| `app.portal.pages` | Build portal and web pages | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/portal-pages |
| `app.webform` | Publish a web form | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/web-form |
| `app.testing` | Test an app before release | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/testing |
| `app.architecture` | Understand the framework architecture | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/architecture |
| `app.directory` | Read an app's directory structure | guide | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/directory-structure |
| `app.assets` | Bundle app assets | bench | no | reversible | — | https://docs.frappe.io/framework/user/en/basics/asset-bundling |
| `setup.printformat` | Build a print format | browser | yes | reversible | — | https://docs.frappe.io/erpnext/print-format-builder |
| `setup.customfield` | Add a custom field | browser | yes | reversible | Custom Field | https://docs.frappe.io/erpnext/custom-field |
| `setup.customizeform` | Customize a form | browser | yes | reversible | — | https://docs.frappe.io/erpnext/customize-form |
| `setup.clientscript` | Add a client script | browser | yes | reversible | — | https://docs.frappe.io/erpnext/client-scripts |
| `setup.workflow` | Set up an approval workflow | browser | yes | reversible | — | https://docs.frappe.io/erpnext/workflow |
| `app.studio` | Design an app screen in Frappe Studio | browser | yes | reversible | — | https://docs.frappe.io/studio/editor-interface |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Create a DocType**: **Also read:** https://docs.frappe.io/framework/user/en/basics/doctypes
- **Set how documents are named**: **On this screen:** Naming is set on the DocType form; rules that apply to existing DocTypes are **Document Naming Rule** records.
- **Build a print format**: **PDF engine:** how the format comes out as a PDF depends on **Print Settings → PDF Generator** (`wkhtmltopdf`, `chrome` or `PlutoPrint`). Sites created on Frappe 16.55 or later start on `chrome`. Check a real PDF, not only the screen preview, before calling a format finished.
- **Set up an approval workflow**: **Also read:** https://docs.frappe.io/erpnext/easy-steps-to-setup-workflow **Also read:** https://docs.frappe.io/erpnext/workflows
- **Design an app screen in Frappe Studio**: **Path:** https://your-site/studio (Frappe Studio), the *Editor Interface* screen **Not checked on a live site:** the Studio app was not on the test site; this path is the documentation's.
