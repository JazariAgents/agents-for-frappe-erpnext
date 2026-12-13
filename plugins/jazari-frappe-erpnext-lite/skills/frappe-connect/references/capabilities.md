# Capabilities — Connect to a Frappe site

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `api.connect` | Test the site connection | api | no | reversible | `GET /api/v2/method/ping` | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.token` | Authenticate with API key and secret | api | no | reversible | `GET /api/method/frappe.auth.get_logged_user` | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.password` | Log in with username and password | api | no | reversible | `POST /api/method/login` — reference only: the user runs it, never ask for, type or send a password | https://docs.frappe.io/framework/user/en/api/rest |
| `api.auth.oauth2` | Authenticate with OAuth 2 | api | no | reversible | **the user only**: they set up an OAuth Client in the Desk; never create one yourself, because the answer holds its client secret | https://docs.frappe.io/framework/oauth2 |
| `api.keys.generate` | Generate API key and secret for a user | browser | no | reversible | **the user only**, in the Desk: never call `generate_keys` or any method that returns a secret | https://docs.frappe.io/framework/user/en/guides/integration/how_to_setup_token_based_auth |
| `api.doctype.meta` | Read DocType metadata to discover a site's schema | api | no | reversible | `GET /api/v2/doctype/{doctype}/meta` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.doctype.count` | Count records of a DocType | api | no | reversible | `GET /api/v2/doctype/{doctype}/count` | https://docs.frappe.io/framework/user/en/guides/integration/rest_api |
| `api.ratelimit` | Respect the site's rate limits | api | no | reversible | — | https://docs.frappe.io/framework/deployment/rate-limiting |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Authenticate with OAuth 2**: **A client secret is the user's to copy.** If an OAuth Client is set up, the user reads its secret themselves; never read, copy or repeat it.
- **Generate API key and secret for a user**: **The user does this, never Claude.** Do not click Generate Keys or call `generate_keys` yourself, even with browser control, and never read, copy or repeat the secret.
- **Respect the site's rate limits**: **Path:** No screen: rate limits are set by the server administrator in `site_config.json` (see the page), and the agent only reads the limit headers.
