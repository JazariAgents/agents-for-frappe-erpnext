# bench adapter — Run bench — sites, apps, backups, deploys

## Contents

- how to run these
- commands used by this skill
- the three that end sites

bench runs on the server, over SSH or a terminal — not over HTTP. Ask the user to run these, or run them
only where this session genuinely has shell access to that server. On Frappe Cloud there is no bench
directory: use the dashboard equivalents in the frappe-cloud skill.

## Commands used by this skill

| Capability | Command | Destroys? | Official page (read this) |
|---|---|---|---|
| Understand bench and the bench directory | `bench version` | no | https://docs.frappe.io/framework/user/en/bench |
| Run bench CLI commands | `bench --help` | no | https://docs.frappe.io/framework/user/en/bench/bench-commands |
| Run site-scoped framework commands | `bench --site {site} --help` | no | https://docs.frappe.io/framework/user/en/bench/frappe-commands |
| Create a site with bench new-site | `bench new-site {site}`: give the user this command without `--admin-password` or `--db-root-password`, so bench asks them, and let them run it | no | https://docs.frappe.io/framework/user/en/bench/reference/new-site |
| Drop a site | `bench drop-site {site}` | YES — recreate | https://docs.frappe.io/framework/user/en/bench/reference/drop-site |
| Back up a site | `bench --site {site} backup` | no | https://docs.frappe.io/framework/user/en/bench/reference/backup |
| Restore a site from a backup | `bench --site {site} restore {path}` | YES — irreversible: replaces the whole database, take a fresh backup first | https://docs.frappe.io/framework/user/en/bench/reference/restore |
| Restore selected tables only | `bench --site {site} partial-restore /full/path/to/<name>-partial-database.sql.gz` — needs a **partial** backup made with `bench --site {site} backup --only "DocType A,DocType B"` (a full backup is refused: *Full backup file detected*), and the backup's full path (a path relative to the bench folder is refused as *Invalid path*). Tested on Frappe 16.56: only the backed-up tables went back; everything else was kept. | YES — irreversible: overwrites the selected tables, take a fresh backup first | https://docs.frappe.io/framework/user/en/bench/reference/partial-restore |
| Run migrations after an update | `bench --site {site} migrate` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/reference/migrate |
| Reinstall a site from scratch | `bench --site {site} reinstall` | YES — recreate | https://docs.frappe.io/framework/user/en/bench/reference/reinstall |
| List the apps installed on a site | `bench --site {site} list-apps` | no | https://docs.frappe.io/framework/user/en/bench/reference/list-apps |
| Uninstall an app from a site | `bench --site {site} uninstall-app {app}` | YES — recreate | https://docs.frappe.io/framework/user/en/bench/reference/uninstall-app |
| Read and change site configuration | `bench --site {site} set-config {key} {value}` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/reference/set-config |
| Show the current site configuration | `bench --site {site} show-config`: do not run it yourself, because its output holds the database password and the encryption key; ask the user to run it and tell you the one setting they need | no | https://docs.frappe.io/framework/user/en/bench/reference/show-config |
| Execute a Python method on a site | `bench --site {site} execute {dotted.path}` | YES — irreversible | https://docs.frappe.io/framework/user/en/bench/reference/execute |
| Trim unused database tables | `bench --site {site} trim-database` | YES — recreate | https://docs.frappe.io/framework/user/en/bench/reference/trim-database |
| Set up a production environment | `sudo bench setup production {user}` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/guides/setup-production |
| Run several sites on one bench | `bench config dns_multitenant on` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/guides/setup-multitenancy |
| Configure HTTPS for a site | `sudo bench setup lets-encrypt {site}` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/guides/configuring-https |
| Add a custom domain to a site | `bench setup add-domain {domain} --site {site}` | YES — reversible | https://docs.frappe.io/framework/user/en/bench/guides/adding-custom-domains |
| Understand the bench Procfile | `cat Procfile` | no | https://docs.frappe.io/framework/user/en/bench/resources/bench-procfile |
| Check background services | `bench doctor` | no | https://docs.frappe.io/framework/user/en/bench/resources/background-services |

## The three that end sites

- `bench drop-site` archives the site and drops its database. A full backup is taken first unless
  `--no-backup` is passed — never pass it.
- `bench restore` replaces the whole database. Everything created after that backup is gone.
  Downgrades are refused by Frappe.
- `bench reinstall` wipes the site and installs it fresh. There is no partial version of this.

Always run `bench --site {site} backup` first and tell the user where the file landed.

