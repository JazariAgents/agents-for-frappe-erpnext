# Capabilities — Website, shop and content

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `web.website` | Set up the website | browser | yes | reversible | — | https://docs.frappe.io/erpnext/website |
| `web.webpage` | Publish a web page | browser | yes | reversible | Web Page | https://docs.frappe.io/erpnext/web-page |
| `web.blog` | Publish a blog post | browser | yes | reversible | Blog Post | https://docs.frappe.io/erpnext/blog-post |
| `web.theme` | Change the website theme | browser | yes | reversible | Website Theme | https://docs.frappe.io/erpnext/website-theme |
| `web.seo` | Set up SEO for the website | guide | no | reversible | — | https://docs.frappe.io/erpnext/how-to-setup-seo-for-your-website-on-erpnext |
| `web.shoppingcart` | Run the shopping cart | browser | yes | reversible | Webshop Settings: Needs the Webshop app. `PUT /api/v2/document/Webshop%20Settings/Webshop%20Settings` — Single DocType, update only | https://docs.frappe.io/erpnext/shopping-cart |
| `web.websiteitem` | Publish items to the shop | browser | yes | reversible | Website Item | https://docs.frappe.io/erpnext/website_item |
| `web.builder` | Build pages with Frappe Builder | browser | yes | reversible | — | https://docs.frappe.io/builder/setting-up |
| `web.builderdata` | Bind data to a Builder page | browser | yes | reversible | — | https://docs.frappe.io/builder/data-script |
| `web.wiki` | Publish a wiki space | browser | yes | reversible | — | https://docs.frappe.io/wiki-v2/wiki-settings |
| `web.drive` | Share files with Frappe Drive | browser | yes | reversible | — | https://docs.frappe.io/drive/files |
| `web.driveteams` | Share a Drive team folder | browser | yes | reversible | — | https://docs.frappe.io/drive/teams |
| `web.driveaccess` | Control file access in Drive | browser | yes | reversible | — | https://docs.frappe.io/drive/file-access |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Publish a blog post**: **Path:** **Needs Frappe's Blog app** (on v16 the blog moved out of the framework). With it installed: https://your-site/desk → type *Blog Post* in the search bar at the top
- **Run the shopping cart**: **Path:** **Needs the Webshop app** (the shop moved out of ERPNext in v15). With it installed: https://your-site/desk → type *Webshop Settings* in the search bar at the top
- **Publish items to the shop**: **Path:** **Needs the Webshop app.** With it installed: https://your-site/desk → type *Website Item* in the search bar at the top
- **Build pages with Frappe Builder**: **Path:** https://your-site/builder → **All Pages** → **New**
- **Bind data to a Builder page**: **Path:** https://your-site/builder → open the page → page settings → **Data Script**
- **Publish a wiki space**: **Path:** https://your-site/wiki-app → **Create Wiki Space**. Site-wide options are in *Wiki Settings* (type it in the Desk search bar)
- **Share files with Frappe Drive**: **Path:** https://your-site/drive (Frappe Drive), the *Files* screen **Not checked on a live site:** the Drive app was not on the test site; this path is the documentation's.
- **Share a Drive team folder**: **Path:** https://your-site/drive (Frappe Drive), the *Teams* screen **Not checked on a live site:** the Drive app was not on the test site; this path is the documentation's.
- **Control file access in Drive**: **Path:** https://your-site/drive (Frappe Drive), the *Sharing* screen **Not checked on a live site:** the Drive app was not on the test site; this path is the documentation's.
