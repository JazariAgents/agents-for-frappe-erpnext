# Capabilities — REST API, webhooks and automation

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page. The first 23 were fetched on 2026-08-31 while this plugin was built; the four `api.automation.*` rows were added on 2026-11-14 from Frappe's newer pages and run on a live v16.56 site. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `api.connect` | Test the site connection | api | no | reversible | `GET /api/v2/method/ping` | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.token` | Authenticate with API key and secret | api | no | reversible | `GET /api/method/frappe.auth.get_logged_user` | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.password` | Log in with username and password | api | no | reversible | `POST /api/method/login` — reference only: the user runs it, never ask for, type or send a password | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.oauth2` | Authenticate with OAuth 2 | api | no | reversible | **the user only**: they set up an OAuth Client in the Desk; never create one yourself, because the answer holds its client secret | https://docs.frappe.io/framework/oauth2 |
| `api.keys.generate` | Generate API key and secret for a user | browser | no | reversible | **the user only**, in the Desk: never call `generate_keys` or any method that returns a secret | https://docs.frappe.io/framework/user/en/guides/integration/how_to_setup_token_based_auth |
| `api.doc.list` | List documents of any DocType | api | no | reversible | `GET /api/v2/document/{doctype}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/listing_documents |
| `api.doc.filter` | Filter and select fields in a list call | api | no | reversible | `GET /api/resource/{doctype}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/listing_documents |
| `api.doc.create` | Create a document through the API | api | no | reversible | `POST /api/v2/document/{doctype}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/manipulating_documents |
| `api.doc.read` | Read one document through the API | api | no | reversible | `GET /api/v2/document/{doctype}/{name}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/manipulating_documents |
| `api.doc.update` | Update a document through the API | api | yes | reversible | `PUT /api/v2/document/{doctype}/{name}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/manipulating_documents |
| `api.doc.delete` | Delete a document through the API | api | yes | recreate | `DELETE /api/v2/document/{doctype}/{name}` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api/manipulating_documents |
| `api.doc.submit` | Submit a document through the API | api | yes | irreversible | `POST /api/v2/document/{doctype}/{name}/method/submit` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.doc.cancel` | Cancel a submitted document | api | yes | irreversible | `POST /api/v2/document/{doctype}/{name}/method/cancel` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.doctype.meta` | Read DocType metadata to discover a site's schema | api | no | reversible | `GET /api/v2/doctype/{doctype}/meta` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.doctype.count` | Count records of a DocType | api | no | reversible | `GET /api/v2/doctype/{doctype}/count` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.method.rpc` | Call a whitelisted method on a document | api | yes | irreversible | `POST /api/v2/method/run_doc_method` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.file.upload` | Upload a file through the API | api | no | reversible | `POST /api/v2/method/upload_file` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.ratelimit` | Respect the site's rate limits | api | no | reversible | — | https://docs.frappe.io/framework/deployment/rate-limiting |
| `api.webhook.create` | Create a webhook on document events | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/guides/integration/webhooks |
| `api.webhook.secret` | Secure a webhook with a shared secret | browser | no | reversible | — | https://docs.frappe.io/framework/user/en/guides/integration/webhooks |
| `api.realtime` | Publish and listen to realtime events | api | no | reversible | — | https://docs.frappe.io/framework/user/en/api/realtime |
| `api.background.jobs` | Queue and monitor background jobs | api | no | reversible | — | https://docs.frappe.io/framework/user/en/api/background_jobs |
| `api.scheduler` | Diagnose the scheduler | bench | no | reversible | — | https://docs.frappe.io/framework/user/en/bench/guides/diagnosing-the-scheduler |
| `api.automation.build` | Build an Automation Flow, switched off | api | no | reversible | Automation Flow: `POST /api/v2/document/Automation%20Flow` — read `references/automation-flows.md` first | https://docs.frappe.io/framework/automations |
| `api.automation.test` | Test-run an Automation Flow on a real record | api | no | reversible | Automation Flow: `POST /api/v2/method/frappe.automation_engine.api.trial_run` | https://docs.frappe.io/framework/automations/steps-and-actions |
| `api.automation.enable` | Turn an Automation Flow on or off | api | yes | irreversible | Automation Flow: `PUT /api/v2/document/Automation%20Flow/{name}` with `enabled` 1 or 0 — only after a clear yes | https://docs.frappe.io/framework/automations/triggers-and-conditions |
| `api.automation.runs` | Read an Automation Flow's run history | api | no | reversible | Automation Run: `GET /api/v2/method/frappe.automation_engine.api.get_runs` | https://docs.frappe.io/framework/automations |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- Automation Flows require Frappe Framework **v16.36 or newer**. Turning one on is marked irreversible because what it sends or changes while on cannot be recalled; the switch itself can be turned off again.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Authenticate with OAuth 2**: **A client secret is the user's to copy.** If an OAuth Client is set up, the user reads its secret themselves; never read, copy or repeat it.
- **Generate API key and secret for a user**: **The user does this, never Claude.** Do not click Generate Keys or call `generate_keys` yourself, even with browser control, and never read, copy or repeat the secret.
- **Respect the site's rate limits**: **Path:** No screen: rate limits are set by the server administrator in `site_config.json` (see the page), and the agent only reads the limit headers.
- **Publish and listen to realtime events**: **Path:** No screen: realtime events are used from app code (see the page); there is nothing to click.
- **Build, test and switch on an Automation Flow**: **Path:** https://your-site/app → type **Automation Flow** in the search box at the top → **New** (Frappe v16.36 and later) **Before ticking Enabled, and only after the user's yes:** say what the flow will do on its own and who it acts as (Run As is Automation User, which is Administrator unless changed). See `references/automation-flows.md`. **Reversibility:** irreversible once enabled (what it sends cannot be recalled); the flow itself is switched off again by clearing Enabled
