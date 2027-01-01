# Team rules for every AI tool

We are a team of 4 at the **Odoo x JG University Hackathon 2027** (virtual round: 2 Jan 2027).
We are beginners. Every member must be able to explain their own code.

- Repo: `https://github.com/Gautam-devops14/odoo-hackathon-2027`
- Local path (Windows): `C:\Development\odoo-hackathon-2027`
- Config file (outside repo, never commit): `C:\Development\odoo.conf`

## How to help us
- Ask which member you are helping, and edit **only** that member's files.
- Never edit `__manifest__.py`, `__init__.py`, `security/groups.xml`, or `security/ir.access.csv` unless helping **Bhavya (Lead)**.
- Work in small steps. After each step, explain what changed in simple words.
- Prefer simple code over clever code. Do NOT add extra pip packages.
- Use only the model names, field names, and route URLs in "Our design". Never rename them.
- If the design is missing something, stop and ask. Do not invent it.
- Never commit or push for us. Give us the exact commands.
- When fixing an error, fix only the current member's file and explain why in 2 lines.

## Odoo 20.0 rules (Python 3.12+, PostgreSQL 16+)
- Build an **Odoo module only**. No React, Node, or separate backend.
- PostgreSQL user must be `odoo` (Odoo refuses to connect as `postgres`). Only code goes in Git, never the database.
- **Security trap:** Access rights go in `security/ir.access.csv`. Never create `ir.model.access.csv` (even Odoo 20's `scaffold` and most tutorials get this wrong).
  - Header: `id,name,model_id,group_id/id,operation,domain`
  - Operations: combinations of `c` (create), `r` (read), `u` (update), `d` (delete), e.g. `crud`, `cru`, `r`.
  - Example: `access_booking_staff,Booking: staff,equipment.booking,base.group_user,crud,`
  - Portal own-records example: `access_booking_portal,Booking: own,equipment.booking,base.group_portal,r,"[('partner_id', '=', user.partner_id.id)]"`
  - The file must not start with an empty line.
- **Views (XML):**
  - Use `<list>`, not `<tree>`.
  - Use `invisible="state != 'draft'"`, not `attrs="..."`.
  - Every model needs: an entry in `models/__init__.py`, a row in `ir.access.csv`, a list view, a form view, an action, and a menu.
- **Models (Python):**
  - SQL constraints: `_name_uniq = models.Constraint('UNIQUE(name)', "Message")`.
  - Use the ORM. Do not write raw SQL.
  - Link to `res.users` / `res.partner` for people. Never build a custom user/login model.
  - Validate input with `@api.constrains` and raise a clear `ValidationError`.
  - Do NOT use deprecated APIs: no `name_get` (use `display_name`), no `read_group` (use `_read_group` / `formatted_read_group`), no `t-raw` (use `t-out`).
- **Manifest load order (`__manifest__.py`):**
  1. `security/groups.xml`
  2. `security/ir.access.csv`
  3. `views/*_views.xml`
  4. `views/menus.xml`
  5. `views/portal_templates.xml`
  - Only add Odoo modules in `depends` that we actually use (`base`, `mail`, `portal`, `website`, etc.).
- **Website & Customer Portal:**
  - Controllers use `auth='public'` or `auth='user'` with `website=True`.
  - Use `t-out` in QWeb templates (never `t-raw`).
  - Every HTML `<form method="post">` must include the hidden `csrf_token` field.
  - Use `sudo()` only when needed, with a 1-line comment explaining why.
- When unsure about Odoo 20 syntax, check the official source inside the local `odoo/addons` folder.

## Run Odoo commands
Replace `our_module` with our module folder name and `C:\path\to\odoo` with your Odoo 20 folder.

- **First-time install (creates DB + demo data):**
  - Windows: `python C:\path\to\odoo\odoo-bin -c C:\Development\odoo.conf -d hack -i our_module --with-demo`
  - Mac: `.venv/bin/python odoo-bin -c team.conf -d hack -i our_module --with-demo`
- **After every code change or pull:**
  - Windows: `python C:\path\to\odoo\odoo-bin -c C:\Development\odoo.conf -d hack -u our_module --dev=all`
  - Mac: `.venv/bin/python odoo-bin -c team.conf -d hack -u our_module --dev=all`
- **If your local DB breaks:** Don't debug Postgres — switch `-d hack` to `-d hack2` and run the first-time install command.
- **Open:** `http://localhost:8069` (login: `admin` / `admin`).

## Git workflow
- Each member works on **their own branch** (see table below) — never push directly to `main`.
- Commit & push every 30–45 minutes: `git add <your files>` → `git commit -m "Short clear message"` → `git push -u origin <your-branch>`.
- Never use `git push --force`.
- **Merge every 1–2 hours** via GitHub Pull Request in this exact order:
  1. `feature/core` (Bhavya — models + security)
  2. `feature/controllers` (Gautam — portal routes)
  3. `feature/views` (Angel — internal XML)
  4. `feature/frontend` (Aeni — portal XML)
- Before opening a PR, run `git fetch && git merge origin/main`, run `-u our_module --dev=all`, then push.
- **Final hour:** Feature freeze. Fresh clone of `main` → install on brand-new DB → test as both Admin and Portal Customer.

## Who owns which files
| Member | Track | Branch | Owns (files) |
|---|---|---|---|
| **Bhavya (Lead)** | Python + Integration | `feature/core` | `__manifest__.py`, all `__init__.py`, `models/*.py`, `security/groups.xml`, `security/ir.access.csv`, PR merges |
| **Gautam** | Python (Portal & Controllers) | `feature/controllers` | `controllers/*.py`, `demo/demo.xml` |
| **Angel** | XML — Internal (Backend) | `feature/views` | `views/*_views.xml`, `views/menus.xml` |
| **Aeni** | XML — Frontend (Portal) | `feature/frontend` | `views/portal_templates.xml` |

## Our design (fill in after choosing the problem, then freeze it)

Problem statement:
Module folder name:
Dependencies (`depends`):

### Models and fields
| Model | Field | Type | Notes |
|---|---|---|---|
| | | | |

### Portal routes & QWeb variables (Gautam ↔ Aeni contract)
| Route URL | Method | Template ID | Variables passed |
|---|---|---|---|
| | | | |

### Status flow

### Roles and what each can do

### Must have

### Skip for now
