# Capabilities — Courses and students

## Contents

- capability table (id, mode, destructive, source)
- version notes

Every row was confirmed against an official Frappe documentation page fetched on 2026-08-31 while this plugin was built. Nothing that could not be traced to a page is in this plugin at all. **DocType or call**: what to work with, made as `calls.md` in **frappe-connect** explains; **—**: read the page, then find the record type with `search_doctypes`.

| id | Capability | Mode | Destructive | Reversibility | DocType or call | Source URL |
|---|---|---|---|---|---|---|
| `lms.course` | Create a course | browser | yes | reversible | — | https://docs.frappe.io/learning/create-a-course |
| `lms.chapter` | Add chapters and lessons | browser | yes | reversible | — | https://docs.frappe.io/learning/add-a-chapter |
| `lms.batch` | Run a batch of learners | browser | yes | reversible | — | https://docs.frappe.io/learning/create-a-batch |
| `lms.liveclass` | Host a live class | browser | yes | reversible | — | https://docs.frappe.io/learning/create-a-live-class |
| `lms.quiz` | Assess learners with quizzes | browser | yes | reversible | — | https://docs.frappe.io/learning/quizzes |
| `lms.assignment` | Set assignments | browser | yes | reversible | — | https://docs.frappe.io/learning/assignments |
| `lms.certificate` | Issue certificates | browser | yes | irreversible | — | https://docs.frappe.io/learning/issue-a-certificate |
| `lms.program` | Group courses into a program | browser | yes | reversible | — | https://docs.frappe.io/learning/add-a-program |
| `lms.payments` | Charge for a course | browser | yes | reversible | — | https://docs.frappe.io/learning/setting-up-payment-gateway |
| `edu.student` | Enrol students | browser | yes | reversible | Student | https://docs.frappe.io/education/student |
| `edu.program` | Set up programs and courses | browser | yes | reversible | Program | https://docs.frappe.io/education/program |
| `edu.fees` | Collect fees | browser | yes | irreversible | Fees | https://docs.frappe.io/education/fees |
| `edu.assessment` | Run assessments | browser | yes | reversible | — | https://docs.frappe.io/education/assessment-introduction |

## Version notes

- In this edition these calls go through the MCP server (Frappe v16.53 and later) or frappectl (v16 and later). On an older site, work through the Desk with the user.
- ERPNext v16 and Frappe HR v16 track the framework major; CRM, Helpdesk, Insights, Builder and Learning have their own version lines.

## In the Desk

Open a record type by typing its name in the search bar at the top. Paths that differ, and notes from checking these steps on a live v16.55 site:

- **Create a course**: **Path:** https://your-site/lms → **Courses** in the sidebar → **New Course** **On this screen:** On a first visit Frappe Learning asks how you heard about it; choose **Skip for now**.
- **Add chapters and lessons**: **Path:** https://your-site/lms → **Courses** → open the course → **Add Chapter**
- **Run a batch of learners**: **Path:** https://your-site/lms → **Batches** in the sidebar
- **Host a live class**: **Path:** https://your-site/lms → **Batches** → open the batch → **Live Class**. It needs Zoom or Google Meet set up first, under your name → **Settings**
- **Assess learners with quizzes**: **Path:** https://your-site/lms → **Quizzes** in the sidebar
- **Set assignments**: **Path:** https://your-site/lms → **Assignments** in the sidebar
- **Issue certificates**: **Path:** https://your-site/lms → **Certifications** in the sidebar
- **Group courses into a program**: **Path:** https://your-site/lms → **Programs** in the sidebar **Not checked on a live site:** the Education app was not on the test site; this path is the documentation's.
- **Charge for a course**: **Path:** open https://your-site/lms → **Payment Gateway** in the sidebar
- **Enrol students**: **Path:** https://your-site/app → **Home > Education > Student > Student** **Not checked on a live site:** the Education app was not on the test site; this path is the documentation's.
- **Set up programs and courses**: **Path:** https://your-site/app → **Home > Education > Masters > Program** **Not checked on a live site:** the Education app was not on the test site; this path is the documentation's.
- **Collect fees**: **Path:** https://your-site/app → **Home > Education > Fees > Fees** **Not checked on a live site:** the Education app was not on the test site; this path is the documentation's.
- **Run assessments**: **Path:** https://your-site/app (the Desk), the *Assessment* screen **Not checked on a live site:** the Education app was not on the test site; this path is the documentation's.
