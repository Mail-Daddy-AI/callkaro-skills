# Team Members & Permissions
<!-- graph-summary: Team members and permissions: ck team permissions (the central list of permission keys with what each unlocks), list/add/update/remove members, custom roles, grant/revoke, the no-escalation rule, passwords via Forgot password. MCP tools list_permissions, update_team_member (adding a member is dashboard/CLI only). -->

A team member is a login on the account with a set of **permissions**. Never invent a
permission key: take them from `ck team permissions` (MCP: `list_permissions`), which comes from the
platform's single permission catalog and says what each one unlocks.

## Levels (cumulative)
`View` reads · `Create` reads, creates and edits · `Delete` also deletes · `Denied` = none (not stored).

## Commands

```bash
ck team permissions [--json]          # keys, what each unlocks, levels, built-in roles
ck team list [--json]
ck team add --name "Asha" --email asha@acme.com --role tester --without-password
ck team add --name "Asha" --email asha@acme.com --permissions "agents=View,calls=Create"
ck team add --name "Asha" --email asha@acme.com --permissions @perms.json   # prompts for a password on a terminal
ck team update <id> --name "Asha K"                       # send only what changes
ck team update <id> --grant "crm=Create" --revoke "billing,webhook"   # change some, keep the rest
ck team update <id> --role tester                         # replace all permissions with a role's
ck team update <id> --permissions "agents=View"           # replace all permissions
ck team remove <id> [--yes]
ck team roles list [--json]
ck team roles create --name "QA Lead" --permissions "agents=View,simulations=Create"
```

- Use one of `--role`, `--permissions` or `--grant/--revoke` per update.
- `--role` takes a built-in role (Junior FDE, Tester) or a custom role by name.
- Roles can't be edited after creation; create a new one.
- `list` also shows API Platform (`maas*`) permissions; this command group edits only the voice platform's. The API Platform has its own team page.

## Rules the server enforces
- **No escalation.** You can grant only levels you hold yourself. Master-admin-only permissions (Advanced Functions, Fine Tune, Prompt Tune, Logs) need a master admin. A key left unchanged on an update is not a grant.
- Unknown keys and levels other than View/Create/Delete/Denied are refused, naming the key.
- You can't remove yourself. Emails must be unique.
- Password policy applies when one is set (min length, a letter and a number).

## Passwords
Never put a password in an agent payload, chat message or command line. The CLI prompts (hidden) or reads
`--password-stdin`; `--without-password` sets none, and the member then signs in with **Forgot password**
(an OTP is emailed).

## MCP
MCP can **not** add a team member: that needs a password, which must not pass through the chat.
`add_team_member` only returns the steps for the dashboard (Settings → Team → Add Member) or `ck team add`.
Everything else works over MCP: `list_permissions`, `list_team_members`, `list_team_roles`,
`update_team_member` (`role`/`permissions`/`grant`/`revoke`; no password changes),
`remove_team_member` (asks for confirmation) and `create_team_role`.
