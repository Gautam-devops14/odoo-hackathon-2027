# Team rules for every AI tool

We are a team of 4 at the Odoo x JG University Hackathon 2027.
We are beginners. Every member must be able to explain their own code.

## How to help us
- Ask which member you are helping, and edit only that member's files.
- Work in small steps. After each step, explain it in simple words.
- Prefer simple code over clever code.
- Use only the model and field names in "Our design". Never rename them.
- If the design is missing something, stop and ask. Do not invent it.
- Never commit or push for us. Give us the commands.

## Odoo 20 rules
- Build an Odoo module only. No React, Node or separate backend.
- Access rights go in `security/ir.access.csv`. Never create `ir.model.access.csv`.
  Header: `id,name,model_id,group_id/id,operation,domain`
  Example: `access_booking_staff,Booking: staff,court.booking,base.group_user,crud,`
  The file must not start with an empty line.
- Limit a user to their own records with the domain column,
  for example `"[('player_id', '=', user.id)]"`.
- Use `<list>`, not `<tree>`. Use `invisible="status != 'draft'"`, not `attrs`.
- SQL constraints: `_name_unique = models.Constraint('UNIQUE(name)', "Message")`.
- Use the ORM. Do not write raw SQL.
- Link to `res.users` for people. Never build our own user or login model.
- Every model needs: a line in `models/__init__.py`, a line in `ir.access.csv`,
  a list view, a form view, an action and a menu.
- Every XML and CSV file must be listed in `__manifest__.py`:
  security first, then data, then views, then menus.
- Validate input with `@api.constrains` and give a clear error message.
- Website: controllers use `auth='public'` or `auth='user'` with `website=True`.
  Every POST form needs the `csrf_token` field.
- Use `sudo()` only when needed, and add a comment that says why.
- When unsure about Odoo 20, look at the code in the `odoo/addons` folder.

## Start Odoo
Run inside the `odoo` folder. Replace `our_module` with our module's name.
- Windows: `.venv\Scripts\python odoo-bin -c team.conf -d hackathon -u our_module`
- Mac: `.venv/bin/python odoo-bin -c team.conf -d hackathon -u our_module`

## Git
- Work on `main`. Commit at least once every hour, from your own account.
- `git add` only your own files. Run `git pull --rebase` before `git push`.
- Never use `git push --force`.
- Commit messages say what was done: "Add booking form with confirm button".

## Our design (fill in after choosing the problem, then freeze it)

Problem statement:
Module folder name:

### Models and fields
| Model | Field | Type | Notes |
|---|---|---|---|
| | | | |

### Status flow

### Roles and what each can do

### Must have

### Skip for now

### Who owns which files
| Member | Feature | Files |
|---|---|---|
| | | |
| | | |
| | | |
| | | |
